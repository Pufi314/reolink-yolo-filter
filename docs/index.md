# Reolink email alert filter

## Files

- `watcher.py` — IMAP polling, YOLOv8 classification, SMTP forwarding, and camera-organized photo archiving.
- `Dockerfile` and `docker-compose.yml` — CPU-only container build, SMB archive mount, and model-configuration mount.
- `requirements.txt` — Python runtime dependencies.
- `.env.example` — configuration template; copy it to `.env` and fill in credentials.
- [Active PRD](001-reolink-email-security-filter.md) — behaviors and implementation decisions.

## Synology Container Manager setup

1. Create a shared folder for this service, then place the project files in a project directory under it. In Container Manager, create a **Project** from that directory using `docker-compose.yml`.
2. In File Station, copy `.env.example` to a file named `.env` in the project directory, then open `.env` in a text editor and replace the example values:
   - `IMAP_SERVER` is the mail provider's IMAP hostname (typically TLS port 993); `IMAP_USER` is the dedicated camera-alert inbox address, and `IMAP_PASSWORD` is that inbox's password or app password. Enable IMAP access for the mailbox if the provider requires it.
   - `SMTP_SERVER` is the provider's authenticated outgoing-mail hostname; `SMTP_PORT` should be its STARTTLS submission port, commonly `587`. This service uses STARTTLS, not implicit-TLS port `465`. `SMTP_USER` and `SMTP_PASSWORD` are the credentials for that sending account; they can differ from the IMAP credentials.
   - `TARGET_EMAIL` is the recipient list for forwarded alerts. Separate multiple addresses with commas, for example `you@example.com, family@example.com`; each qualifying alert goes to every listed recipient.
   - `CONFIDENCE_THRESHOLD` is the default detection threshold, between `0.0` and `1.0` (for example, `0.5`). You can override it for individual cameras with `CAMERA_CONFIDENCE_THRESHOLDS`, using comma-separated `CameraName:value` pairs, such as `Sprcha:0.3,Chata:0.4`. Use only the configured names `Sprcha`, `Chata`, `Altanok`, `Sad`, and `Gang`; omitted cameras use the default. Lower values are more permissive and may forward more borderline detections; higher values are stricter and may reduce false alerts.
   - If your account uses multi-factor authentication, create a provider-approved app password for IMAP and SMTP rather than using your normal sign-in password. The optional `POLL_INTERVAL_SECONDS` and `RECONNECT_DELAY_SECONDS` control inbox polling and retry delays.

   Keep the real `.env` private; Compose uses it for configuration, and `.gitignore` excludes it from Git. The SMB password is used by Docker to mount the share and is not passed into the application container. Do not start the service with the untouched example credentials.
3. Configure the SMB archive values in `.env`:
   - `NAS_IP` is the NAS's stable local IP address; reserve it in the router or configure a static address.
   - `NAS_SHARE` is the DSM shared-folder name (for this setup, `photo`); `NAS_ARCHIVE_PATH` is the folder path inside that share (`00_mix/00_Reolink`).
   - Enable SMB in **Control Panel → File Services → SMB**, and under **Advanced Settings** set **Maximum SMB protocol** to **SMB3**. With SMB2, the mount fails with `operation not supported`.
   - Set `NAS_USER` and `NAS_PASSWORD` to a dedicated, non-administrator DSM account. Allow it **SMB** under the user's **Applications** tab, give it Read/Write on the `photo` shared folder, and make sure it can write to the existing archive folder. The password must not contain commas because CIFS mount options are comma-separated.
   - Give the account pass-through permission on every parent folder of the archive (see [Parent folder permissions](#parent-folder-permissions)).
   - Keep `PUID`/`PGID` set to the numeric process identity used by the project. They control the IDs presented inside the CIFS mount and the local model-cache mount; SMB access on the NAS is authorized by `NAS_USER` and its DSM permissions.
4. Keep `data/model-cache` beside `docker-compose.yml` and make it writable by `PUID`/`PGID`. Only the archive folder (`NAS_SHARE`/`NAS_ARCHIVE_PATH`) is mounted into the container, over SMB 3.0 with `file_mode=0644` and `dir_mode=0755`. **The folder must already exist**, or the mount fails. The container checks for write access before loading the model or polling IMAP, and retries while the folder is not writable. Temp files and final images are written in the same directory before an atomic rename.
   - If Docker cannot mount the share, the container does not start at all, and the restart policy does not retry it. This can happen after a NAS reboot if SMB is not ready yet. To cover that, add a **Task Scheduler** boot-up task (user `root`) with `sleep 120; docker start reolink-alert-filter`.
   - Docker stores the mount options with the volume. After changing any `NAS_*`, `PUID`, or `PGID` value, [delete the volume](#delete-the-volume).
   - The SMB password is visible in plain text to NAS administrators through `docker volume inspect`.
5. Build and start the project. The image installs CPU-only PyTorch and downloads `yolov8n.pt` at build time. Check the project logs in Container Manager for `Archive path is writable` before expecting email processing. Qualifying images are saved before email delivery under `00_Reolink/<camera>/` with flat UTC timestamp filenames such as `2026.12.17_13.50.00_camera-alert.jpg`. Unknown camera names are stored under `Unknown/`. False triggers are not saved. No automatic archive deletion is configured.

After deployment, send a qualifying camera alert and check that the photo appears in Synology Photos and Drive without manually re-indexing.

### Why SMB instead of a folder mount

Synology Photos and Drive did not pick up files written through a direct folder (bind) mount, and command-line re-indexing (`synoindex`, `synofoto-bin-index-tool`) did not help. Files written over SMB are indexed automatically.

A bind mount also skips the permission checks on parent folders, so an archive that was writable that way can still be refused over SMB.

### Running commands on the NAS

The commands below run in **Control Panel → Task Scheduler → Create → Scheduled Task → User-defined script**, with user `root` and **Enabled** unchecked. Run each task once with **Run**, then delete it. Adjust the paths to your project directory and volume.

### Parent folder permissions

Each parent of the archive folder (here `photo` and `photo/00_mix`) must let `NAS_USER` pass through. If File Station offers no way to add the user, check the current permissions:

```sh
/usr/syno/bin/synoacltool -get /volume1/photo/00_mix
```

Task Scheduler does not show the output, so append `> /volume1/docker-projects/filter_project/acl.txt 2>&1` to keep it.

If no entry covers the user, add one that applies to that folder only. It allows passing through and reading the folder's properties, not listing its contents, and is not inherited:

```sh
/usr/syno/bin/synoacltool -add /volume1/photo/00_mix "user:Miso_docker:allow:--x---a-R-c--:---n"
```

To undo it, run `-get` again, note the number in `[ ]` before the added entry, and pass it to `-del`:

```sh
/usr/syno/bin/synoacltool -del /volume1/photo/00_mix <number>
```

Changing folder permissions in Synology Photos may remove the entry, which makes the mount fail again.

### Delete the volume

DSM's Container Manager has no volume page. Stop the project, delete the container under **Container**, then run this and build again:

```sh
/usr/local/bin/docker volume rm reolink_filter_archive-share
```

The volume name starts with the project name (here `reolink_filter`). Deleting it does not delete the files on the NAS share.

### Updating the program

`watcher.py` is copied into the image at build time. After replacing it, stop the project, delete the container and the image, then build again.

### Troubleshooting a failed mount

The end of the error in the build window gives the general cause. Hide any password before sharing it.

| Error | Check |
| --- | --- |
| `operation not supported` | **Maximum SMB protocol** is SMB3 |
| `permission denied` | Password, SMB application permission, shared-folder permission, parent folder permissions |
| `no such file or directory` | `NAS_SHARE` and `NAS_ARCHIVE_PATH`, including upper and lower case |

For the kernel's messages:

```sh
dmesg | grep -i cifs | tail -n 20 > /volume1/docker-projects/filter_project/cifs-log.txt
```

To find which folder level is refused, this tries read-only mounts using the login in `.env` and writes the result to `smb-test.txt`. Avoid repeated runs with a wrong password, because DSM Auto Block may block the address.

```sh
cd /volume1/docker-projects/filter_project || exit 1
get() { grep "^$1=" .env | tail -n 1 | cut -d= -f2- | tr -d '\r'; }
IP=$(get NAS_IP)
U=$(get NAS_USER)
P=$(get NAS_PASSWORD)
T=/tmp/smbtest
mkdir -p $T
{
  echo "user=[$U] ip=[$IP]"
  for d in photo photo/00_mix photo/00_mix/00_Reolink; do
    if PASSWD="$P" mount -t cifs "//$IP/$d" $T -o "username=$U,vers=3.0,ro"; then
      echo "OK   $d"
      umount $T
    else
      echo "FAIL $d"
    fi
  done
} > smb-test.txt 2>&1
rmdir $T
```

The script expects unquoted values in `.env`. Do not weaken DSM or Windows authentication settings to make the mount work.

## Local tests

To validate the Python code and tests locally, run:

```sh
python -m unittest discover -s tests -v
```
