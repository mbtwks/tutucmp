<div align="center">

<img src="assets/favicon.png" width="48" alt="">

# Tutu Compare · 图图比较

Find duplicate and similar photos and videos locally on Windows.

**[Download for Windows (official site)](https://tt.ewtec.cn/)** · [GitHub Releases](https://github.com/mbtwks/tutucmp/releases/latest) · [Changelog](CHANGELOG.md) · [Manual (中文)](https://tt.ewtec.cn/m.html) · [UI notes (中文)](docs/boyo.md) · [简体中文](README.md)

Built with [Boyo](https://github.com/mbtwks/boyo) · C++ · XML

</div>

![Tutu Compare · 图图比较 — results and side-by-side preview](assets/snapv2.png)

## Compare before you delete

Drag in your camera folder and a backup folder, then start a search. Tutu Compare looks at visual content, so a renamed copy can still appear beside the original. Zoom to 1:1 to check details, or review similar shots in groups. Selection rules mark files for review. Deletion is a separate action.

- **Photos.** Start with the default 85% similarity threshold. Raise it if too many distinct shots appear together.
- **Videos.** Comparison uses a preview frame. If several clips share an intro, choose a later frame in settings. A frame match does not establish that two entire clips are identical.
- **Repeat scans.** A local index lets the app reuse previous work. Comparison runs on your PC without uploading your files.

## Editions

One Windows installer serves all three editions. Registration determines the available features.

| Edition | Features |
| --- | --- |
| Standard | Visual search, side-by-side review, grouped browsing and selection rules |
| Professional | Adds search by example, targeted folder comparison, batch renaming and moving to a chosen folder |
| Flagship | Adds group-level deletion and moves, plus CSV export |

[Compare editions and download from the official site (中文)](https://tt.ewtec.cn/#editions)

## Built with Boyo

Tutu Compare uses [Boyo](https://github.com/mbtwks/boyo), a C++ UI engine for Windows. XML describes the layout. C++ binds results to reusable list rows and updates the preview when the selection changes.

Explore the [showcase source](https://github.com/mbtwks/boyo/tree/main/examples/boyoshowcase), [try the demos](https://github.com/mbtwks/boyo/releases), or read the [implementation notes in Chinese](docs/boyo.md).

## Feedback and rights

Please include your Windows version, app version and steps to reproduce when filing an issue. Remove private images, paths and registration details from screenshots.

This repository contains product information and documentation. Installers are distributed through the official website and GitHub Releases. The [Boyo MIT license](https://github.com/mbtwks/boyo/blob/main/LICENSE) covers the library only. Rights to the application and its artwork remain with their respective owners.
