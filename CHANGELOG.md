# Edition releases

RIDA editions have separate package/application versions. A shared product name does not mean their version numbers advance together.

| Edition | Version documented here | Distribution |
| --- | --- | --- |
| Python | 3.0.2 | [PyPI](https://pypi.org/project/rida-format/3.0.2/) |
| Node.js | 3.0.2 | [npm](https://www.npmjs.com/package/rida-format/v/3.0.2) |
| RIDA Studio for Mac | 3.0.2 | [GitHub Release](https://github.com/Qasraf/rida/releases/tag/studio-v3.0.2) |

## Python and Node.js 3.0.2

- Aligned the Python and Node.js package versions.
- Both packages can read encrypted and unencrypted datasets created by either edition, including existing files with either index header layout. Encrypted files still use their original keys.

## RIDA Studio 3.0.2

- Reads older and current indexes from Python and Node.js, including encrypted and unencrypted datasets.
- Developer ID signed and Apple-notarized DMG for Apple Silicon Macs.

## RIDA Studio 2.0.2

- Updated the final RIDA branding and rounded macOS application icon.
- Set the disk image volume icon and the local Finder DMG file icon.
- Developer ID signed, notarized by Apple and supplied with its approval ticket attached.
- Apple Silicon arm64 build.
- Includes source selection, scans, separate/shared/all group outputs, Auto setup suggestions, build settings, optional encryption, read/inspect tools and local processing.

Raw DMG downloads do not reliably preserve the Finder file's custom-icon metadata across all browsers/filesystems. The installed app's bundled icon is part of the app. A ZIP alternative preserves the DMG's Finder metadata when extracted with macOS tools.

For the full Python and Node release history, consult their public package pages and the changelog included in the package. No claim is made that these documentation examples were newly benchmarked on every operating system.
