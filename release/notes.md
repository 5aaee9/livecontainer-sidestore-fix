Unofficial LiveContainer + SideStore build with automatic sign-in retries, inspired by and ported from [BariStore](https://github.com/barismd/BariStore) (MIT).

- **503:** uses a device string Apple accepts.
- **-29004:** creates a new identity and retries, up to 40 times.
- **Servers:** skips anisette servers that are down and tries the next one.
- **Account safety:** stops at once on a wrong password, rate limit or locked account.

**Before you install**

- Not made or supported by the SideStore, LiveContainer or BariStore teams. Please report problems here, not to them.
- Sign-in and refresh were tested on one iPhone. Sign-in can still fail if Apple refuses every identity.
- On-Device Anisette itself is not fixed. Sign-in uses servers first.
- The changes were written with AI help. Read them in `patches/`, or fork this repository and build the IPA yourself.
- Updating to an official release removes these changes.

**Install:** sign `LiveContainer+SideStore.ipa` with iLoader or BariStore. `SHA256SUMS.txt` has its checksum.

The source is this repository's patches on top of the SideStore and LiveContainer commits named in `.github/workflows/build.yml`.
