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
   - Enable SMB in **Control Panel → File Services → SMB**. Set `NAS_USER` and `NAS_PASSWORD` to a dedicated DSM account with Read/Write permission on the `photo` shared folder and the existing archive path. The password must not contain commas because CIFS mount options are comma-separated.
   - Keep `PUID`/`PGID` set to the numeric process identity used by the project. They control the IDs presented inside the CIFS mount and the local model-cache mount; SMB access on the NAS is authorized by `NAS_USER` and its DSM permissions.
4. Keep `data/model-cache` beside `docker-compose.yml` and make it writable by `PUID`/`PGID`. Only the archive folder (`NAS_SHARE`/`NAS_ARCHIVE_PATH`) is mounted into the container, over SMB 3.0 with `file_mode=0644` and `dir_mode=0755`. **The folder must already exist**, or the mount fails. The container checks for write access before loading the model or polling IMAP, and retries while the folder is not writable. Temp files and final images are written in the same directory before an atomic rename.
   - If Docker cannot mount the share, the container does not start at all, and the restart policy does not retry it. This can happen after a NAS reboot if SMB is not ready yet. To cover that, add a **Task Scheduler** boot-up task (user `root`) with `sleep 120; docker start reolink-alert-filter`.
   - Docker stores the mount options with the volume. After changing any `NAS_*`, `PUID`, or `PGID` value, stop the project, delete the container and the `archive-share` volume, then build again. Deleting this volume does not delete the files on the NAS share.
   - The SMB password is visible in plain text to NAS administrators through `docker volume inspect`.
5. Build and start the project. The image installs CPU-only PyTorch and downloads `yolov8n.pt` at build time. Check the project logs in Container Manager for `Archive path is writable` before expecting email processing. Qualifying images are saved before email delivery under `00_Reolink/<camera>/` with flat UTC timestamp filenames such as `2026.12.17_13.50.00_camera-alert.jpg`. Unknown camera names are stored under `Unknown/`. False triggers are not saved. No automatic archive deletion is configured.

The SMB mount is intended to let DSM observe file creation through its SMB service so Synology Photos and Drive can index new images. Verify this on the NAS after deployment: send a qualifying camera alert and check both apps without manually re-indexing. If CIFS mount creation fails, confirm SMB is enabled, the NAS IP/share/account are correct, and the SMB account can write to the target directory. Do not weaken DSM or Windows authentication settings to make the mount work.

To validate the Python code and tests locally, run:

```sh
python -m unittest discover -s tests -v
```
