# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately
through GitHub:
<https://github.com/Neural-Dataworks/ndw-iot-firmware/security/advisories/new>

Include the image `kind` and revision, what you observed and, if you can, how to
reproduce it. This is a small project maintained on a best-effort basis, so we
cannot promise a response time. We will acknowledge your report and tell you
what we plan to do about it.

## Scope

In scope: the firmware source, the published images, and the build and publish
pipeline (including `manifest.json`, which a flasher uses to decide what to
write to a board).

Images are meant to hold no keys, credentials or account data; device keys are
programmed over USB after flashing. If you find a secret in the repository or
in an image, report it the same way.

## Supported versions

Only the latest published revision of each image is supported.
