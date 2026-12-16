# scoop-bucket

[Scoop](https://scoop.sh) manifest for [infiniterm](https://infiniterm.app): terminal, editor and diff cards on an infinite zoomable canvas. The Windows build is experimental and not code-signed.

```powershell
scoop bucket add infiniterm https://github.com/ekinertac/scoop-bucket
scoop install infiniterm/infiniterm
```

Update with `scoop update infiniterm`. Close the app first.

The manifest is generated on each release, so changes made here are overwritten. Report problems in [ekinertac/infiniterm](https://github.com/ekinertac/infiniterm/issues).

## alttab

[alttab](https://github.com/ekinertac/alttab) is a macOS-style app switcher for Windows: alt+tab between apps, alt+tilde between windows of one app. Not code-signed.

```powershell
scoop bucket add ekinertac https://github.com/ekinertac/scoop-bucket
scoop install ekinertac/alttab
```

If you already added this bucket as `infiniterm`, run `scoop update` and then `scoop install infiniterm/alttab`. To update, quit alttab from the tray, then run `scoop update alttab`.
