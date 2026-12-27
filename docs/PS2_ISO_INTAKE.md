# PS2 ISO intake checklist

Do this on the laptop with the ISO stored outside the Git repository.

1. Confirm the image came from a disc you own and that local use is permitted where you live.
2. Record filename, exact byte size and SHA-256.
3. Inspect the ISO filesystem read-only.
4. Locate and record `SYSTEM.CNF` and the executable path it references.
5. Produce a file inventory: path, size, extension, first 16 bytes (magic/signature).
6. Identify archives and likely model, texture, animation and audio containers.
7. Preserve the original ISO unchanged; work from copies of individual files.
8. Do not upload the ISO or extracted proprietary content to GitHub or a public host.

Do not bypass encryption, copy protection, console security or access controls. If a format is undocumented, first research its public documentation and record what is observable.
