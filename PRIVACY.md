# Privacy Policy — GGwrt CCTV

Last updated: 2026-12-30

GGwrt CCTV is a feature of the GGwrt router management application. It lets a user connect their own Google Drive account to store CCTV recordings.

## Data accessed

- The application requests the Google Drive scope `https://www.googleapis.com/auth/drive` only to create, upload and read files in the user's own Google Drive, as directed by the user.
- CCTV recordings and camera snapshots are stored in the user's own Google Drive (or on local USB storage). The application developer does not receive, store or have access to these files.
- The OAuth refresh token is stored only on the user's own router in `/etc/rclone/rclone.conf` with restricted permissions (600). It is never sent to the application developer.

## Data sharing

We do not sell, share or transfer Google user data to third parties. Google user data is used only to provide the Drive upload feature requested by the user.

## Data retention and deletion

The user can disconnect the application at any time from Google Account permissions (<https://myaccount.google.com/permissions>) and delete recordings from their own Google Drive. Removing the token from the router (`/etc/rclone/rclone.conf`) stops all access.

## Contact

For privacy questions or data deletion requests: johnmalay5518@gmail.com
