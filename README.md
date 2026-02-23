# potato-test

Public test repository for Raspberry Pi Imager distribution.

## Custom Imager URL (Pi 5-only, recommended)

Use this URL in Raspberry Pi Imager custom repository:

`https://raw.githubusercontent.com/slomin/potato-test/main/potato-imager-repo-pi5-v2.json`

If your client has cache issues, use the commit-pinned URL:

`https://raw.githubusercontent.com/slomin/potato-test/46599cc/potato-imager-repo.json`

## Notes

- Large image file is published as a **GitHub Release asset** (not committed to git history).
- JSON points to the release asset URL and includes size + checksums.
- Device filtering is set to **Raspberry Pi 5** tags (`pi5-64bit`, `pi5-32bit`).
