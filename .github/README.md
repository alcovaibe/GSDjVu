# GSDjVu

GSDjVu adds two Ghostscript drivers that separate foreground objects from the background of PDF and PostScript pages. This lets a DjVu file keep text and line art sharp while compressing the background at a lower resolution.

> **Unofficial mirror.** [alcovaibe](https://github.com/alcovaibe) maintains this copy.
> The [upstream repository](https://sourceforge.net/p/djvu/gsdjvu-git/) and [bug tracker](https://sourceforge.net/p/djvu/bugs/) are on SourceForge.

[Original README and build instructions](../README) · [djvudigital manual](../djvudigital.1) · [Upstream overview](https://djvu.sourceforge.net/gsdjvu.html)

## Converting documents

- `djvumask` writes a black-and-white mask that identifies foreground pixels.
- `djvusep` writes the foreground and background layers for the [DjVuLibre](https://github.com/alcovaibe/DjVuLibre) encoder `csepdjvu`.

With the drivers and DjVuLibre tools installed, run `djvudigital input.pdf output.djvu`. Open the result in [DjView](https://github.com/alcovaibe/DjView).

## History and licensing

AT&T Labs Research released the original driver in June 2005. Léon Bottou [archived the AT&T files](../att/README) on 24 June and adapted the driver for DjVuLibre.

The GSDjVu source distribution uses the [Common Public License 1.0](../COPYING.CPL). Bottou also made his changes to the AT&T code available under [GNU GPL version 2 or later](../COPYING.GPL).
That additional permission covers his changes only. Read [COPYING](../COPYING) before building or redistributing GSDjVu, especially when combining it with Ghostscript.

## Using the archive

The notes in [GitHub Releases](https://github.com/alcovaibe/GSDjVu/releases) list the original [SourceForge files](https://sourceforge.net/projects/djvu/files/GSDjVu/) and their upload dates.
Choose the asset whose name matches the release notes. GitHub generates the two **Source code** archives separately from the Git tag.

Save `SHA256SUMS` from the same release alongside your download. With GNU Coreutils, run this command in that directory and look for `OK` next to the filename.

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

**Version 1.5.** SourceForge published the tarball without a Git tag. This mirror added the tag [`sourceforge-1.5`](https://github.com/alcovaibe/GSDjVu/releases/tag/sourceforge-1.5) at the [original commit](https://github.com/alcovaibe/GSDjVu/commit/5509b1802895c9e2b0c1b8ee63de04abac9a4359) recorded in that tarball.

Imported [issues](https://github.com/alcovaibe/GSDjVu/issues?q=is%3Aissue) are a selection from the shared DjVu trackers.
Their descriptions record the original reporter, date and SourceForge link. GitHub timestamps reflect the import.
