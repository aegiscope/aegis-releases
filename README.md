# AEGIS installers

AEGIS is penetration testing software for a company's own web, API and mobile systems. It is published by [AEGISCOPE](https://aegiscope.dev).

This repository holds the installers and their signed checksums. It contains no source code.

- **Download:** see the [releases](https://github.com/aegiscope/aegis-releases/releases). If the list is empty, no version has been published yet.
- **Licence:** you can install AEGIS and look around without one. Running a test needs a licence or a 30-day trial: [ask for a trial](https://aegiscope.dev/en#contact).
- **Authorised testing only:** use AEGIS on your own systems, or with their owner's written agreement.

## Check your download

Put the installer, `aegis-signing-key.asc`, `SHA256SUMS` and `SHA256SUMS.asc` in the same folder, then run:

```
gpg --import aegis-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

The signature must be good and come from this key:

`8C9C 08F7 3701 2301 570F 0B19 089A 8739 257F 2D78`

If it does not, do not install the file, and write to security@aegiscope.dev.

© 2027 AEGISCOPE. All rights reserved.
