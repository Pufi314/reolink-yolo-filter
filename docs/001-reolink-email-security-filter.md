Status: implementation

# Reolink Email Security Filter

## Overview

Build a standalone Python service for Synology NAS that monitors a dedicated Reolink alert inbox, classifies attached JPEG images with a local YOLOv8 Nano model, and forwards only person or animal alerts. Qualifying images are backed up on the NAS in per-camera folders.

## User stories

- As a camera owner, I want person detections forwarded promptly so I can respond to people at the remote site.
- As a camera owner, I want animal detections forwarded promptly while insects and other false triggers remain silent.
- As a camera owner, I want qualifying camera images backed up in folders organized by camera.
- As a Synology administrator, I want to configure and operate the service through Container Manager without putting credentials in the image.

## UI/UX

The service has no interactive UI. It exposes its status through container logs and is configured with a `.env` file and Docker Compose. The setup guide will explain configuring environment values, starting the container, and checking logs.

## Technical approach

- Python 3.11 slim container with `imaplib`, `smtplib`, Pillow, and `ultralytics`; use `yolov8n.pt` and CPU inference by default.
- Poll the configured IMAP inbox for unprocessed messages, parse MIME attachments, and evaluate each JPEG independently. Reconnect after transient failures with bounded connection timeouts and retry delay.
- Use SMTP with TLS and `SMTP_USER`/`SMTP_PASSWORD` to send a new email to all comma-separated addresses in `TARGET_EMAIL`, attaching the original image. Set the forwarded subject to only the recognized camera name in brackets (for example, `[Sprcha]`), extracted from the source subject.
- Use the model's COCO classes and the camera-specific threshold from `CAMERA_CONFIDENCE_THRESHOLDS`, falling back to `CONFIDENCE_THRESHOLD`. Forward an image if it contains any qualifying person or supported animal detection; do not distinguish between these detections in the email subject or body. Images with neither are discarded without notification.
- Recognize the five configured camera names (`Sprcha`, `Chata`, `Altanok`, `Sad`, `Gang`) as case-insensitive whole words in the incoming subject. If a name is found, use only that canonical name in brackets as the forwarded subject. Otherwise, preserve the original source subject.
- Save every qualifying image before SMTP delivery to `<ARCHIVE_DIR>/<camera>/YYYY.MM.DD_HH.MM.SS_camera-alert.jpg`, using the source email's Date header normalized to UTC. Store unknown camera names under `<ARCHIVE_DIR>/Unknown/`. If multiple distinct images map to the same timestamp, append a numeric collision suffix such as `-2`.
- If SMTP delivery fails, keep the already archived image and leave the source email unprocessed for retry. Archive writes are idempotent for a retry of the same image.
- Mount only the configured archive folder of the NAS share over SMB 3.0 at `/data/archive`, so the container cannot see the rest of the share. Keep the separate Ultralytics runtime configuration/cache on its local persistent mount. This routes archive writes through DSM's SMB service so Photos and Drive index them automatically (confirmed on the target NAS). A direct bind mount was rejected because Photos and Drive did not pick up its files, and command-line re-indexing did not help.
- Before loading the model or polling IMAP, verify that the archive path is writable and retry with a clear warning while it is unavailable.
- Configure IMAP and SMTP host/account settings, comma-separated destinations, and default/per-camera confidence thresholds through environment variables and Compose. `ANIMAL_STRIDE` is omitted because the user confirmed it was a mistake and all animal images must be analyzed.

### Decisions

- Chose to save every qualifying image in a flat per-camera folder using a UTC timestamp filename; no date subfolders or automatic retention cleanup.
- Save qualifying images before attempting email delivery so temporary SMTP failures do not prevent photo backup.
- Use an `Unknown` archive folder when the source subject contains no configured camera name, while preserving the original subject in the forwarded email.
- Chose authenticated SMTP with TLS; SMTP credentials are separate from the IMAP inbox credentials.
- Treat each JPEG attachment as an independent image and notification; do not skip animal images.
- Use only the camera name in the forwarded subject, with no alert-type label or original subject text.
- On a transient processing or delivery failure, leave the message unprocessed for retry. Delivery is best-effort and may duplicate a notification if SMTP accepted it but the connection failed before the service recorded success.

## Data model / state shape

- IMAP message: source mailbox identifier, message identifier, source subject, and zero or more JPEG attachments.
- Image result: attachment bytes, detected class names and confidence scores, and one outcome: qualifying person/animal alert or discard.
- Camera identity: one of `Sprcha`, `Chata`, `Altanok`, `Sad`, or `Gang`, parsed from the source email subject.
- Archive path: `<ARCHIVE_DIR>/<camera>/YYYY.MM.DD_HH.MM.SS_camera-alert.jpg`, UTC timestamps, numeric suffixes for distinct timestamp collisions, and `Unknown` for unrecognized cameras.
- Runtime configuration: IMAP server/user/password, SMTP server/port/user/password, recipient list, default confidence threshold, optional per-camera confidence thresholds, and archive mount path. SMB mount credentials and NAS paths are read from `.env`, not baked into the image or passed to the application container.

## Behaviors

- `shouldForwardQualifyingCameraImagesWithCameraSubject`: Each image with a person or supported animal detection at or above the confidence threshold is sent to the destination with its recognized camera name in brackets as the subject, or the original source subject if no known name is found.
  Type: api
- `shouldDiscardImagesWithoutPersonOrAnimal`: Images containing only insects, shadows, tree motion, or other non-person/non-animal detections produce no notification.
  Type: api
- `shouldArchiveEveryQualifyingImageInItsCameraFolder`: Each person/animal image that passes the filter is saved in its camera folder with the specified timestamped filename before SMTP delivery; unknown cameras use `Unknown`.
  Type: api
- `shouldKeepArchivedImageWhenEmailDeliveryFails`: If email delivery fails, the qualifying image remains archived and the source email is left unprocessed for retry without creating duplicate archive files for that image.
  Type: api
- `shouldUsePerCameraConfidenceThresholds`: Each camera uses its configured threshold override when present and otherwise uses the global confidence threshold.
  Type: api
- `shouldSendAlertsToEveryConfiguredRecipient`: Every forwarded alert is addressed to all comma-separated addresses in `TARGET_EMAIL`.
  Type: api
- `shouldRetryInboxProcessingAfterTransientNetworkFailure`: IMAP/SMTP timeouts or temporary network failures cause reconnection and retry without permanently consuming the source message.
  Type: api
- `shouldLoadRuntimeConfigurationFromEnvironment`: The service reads credentials, endpoints, destination, and confidence threshold at runtime and reports missing or invalid required configuration clearly.
  Type: api
- `shouldRunFromSynologyContainerManager`: The supplied Dockerfile and Compose configuration build and run the service with a documented environment-file setup, SMB archive mount, and persistent model-cache mount.
  Type: api

## Out of scope

- Telegram notifications.
- Automatic NAS archive retention/deletion policy.
- Web dashboard, camera-side configuration, or cloud inference.
- GPU-specific acceleration.
- Notifications for objects outside person and supported COCO animal classes.

## Retrospective

- To be completed after implementation.
