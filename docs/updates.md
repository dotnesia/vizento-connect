# Updates

Vizento Connect looks for a new version at most once a day, in the latest release of this repository.

A new version is installed only when all of these hold:

- the release notice (`update.json`) carries a valid Ed25519 signature of the release key built into your copy;
- its version number is higher than the one installed;
- the download has the size and SHA-256 stated in the notice;
- the downloaded program starts and reports that version.

By default you are only told that a version exists; nothing changes until you say `Vizento Update`. With automatic updating on, whoever holds the release key can change what runs on your computer without asking. The previous version is kept, and `Vizento Rollback` puts it back (and switches automatic updating off).

After an update, reopen your sessions. Until a new one is there, the old process keeps reading, so no messages go unread.
