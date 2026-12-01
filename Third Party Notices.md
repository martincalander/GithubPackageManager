# Third-Party Notices

Github Package Manager bundles the third-party libraries and artwork described
below. Git remains an external tool supplied separately by the user.

## Bundled Software

### Harmony 2.4.1 and Harmony 2.4.2

- Project: [Harmony](https://github.com/pardeike/Harmony)
- License: MIT License
- Role: Editor-only patches for specific Unity Package Manager methods

Unity's plugin define constraints select the patching implementation. The
original `ThirdParty/GithubPackageManager.Harmony.dll` is Harmony 2.4.1 for .NET
Framework 4.7.2 and requires `!ENABLE_CORECLR`. Its audited bytes, GUID, and
explicit assembly reference are preserved. It matches `lib/net472/0Harmony.dll`
in the official [Lib.Harmony 2.4.1 package](https://www.nuget.org/packages/Lib.Harmony/2.4.1):

```text
353daafec180bb8e7bbe4da78f2a7cdc78067392e3a4e79dc8e7af295f2371e6
```

`ThirdParty/CoreCLR/GithubPackageManager.Harmony.dll` is Harmony 2.4.2 for
.NET 10 and requires `ENABLE_CORECLR`. It is the unmodified
`lib/net10.0/0Harmony.dll` from the official
[Lib.Harmony 2.4.2 package](https://www.nuget.org/packages/Lib.Harmony/2.4.2).
Only its filename is changed. It is an explicitly referenced Editor-only plugin
and is excluded from players. This selection does not expand the package's
validated Unity version matrix.

Both binaries are byte-identical to the Harmony builds that Minimal Editor
ships. Unity 7000.0.0a23 references every Editor plugin from one MSBuild
entry-point project, and two different assemblies named `0Harmony` cannot be
compiled together. Shipping the same build lets both packages share one Harmony.

#### CoreCLR Artifact Provenance

The DLL is extracted from the exact official NuGet package above. The
[artifact manifest](https://github.com/martincalander/GithubPackageManager/blob/main/.github/scripts/coreclr_harmony_artifacts.json)
records the download URL, archive SHA-256, source path, and DLL SHA-256.
Repository validation checks the packaged DLL hash and importer constraints.

| Packaged file | SHA-256 |
| --- | --- |
| `ThirdParty/CoreCLR/GithubPackageManager.Harmony.dll` | `fd77b88724f4104440df0cf979a851d35eec75ea3a7e86297d04abe47c71aff6` |

#### MIT License

Copyright (c) 2017 Andreas Pardeike

The Harmony 2.4.2 build includes these libraries under the same MIT terms:

- [MonoMod](https://github.com/MonoMod/MonoMod): Copyright (c) 2015 - 2020
  0x0ade; package metadata also credits 0x0ade and DaNike.
- [Mono.Cecil](https://github.com/jbevain/cecil): Copyright (c) 2008 - 2015
  Jb Evain; Copyright (c) 2008 - 2011 Novell, Inc.
- [Iced](https://github.com/icedland/iced): Copyright (C) 2018-present iced
  project and contributors.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Bundled Artwork

### Git Logomark

- Files: `Documentation~/Images/GithubPackageManagerCover.png`,
  `Documentation~/Images/GithubPackageManagerSocialPreview.png`,
  `Editor/GitEditorWindowIcon.png`, and `Editor/GitEditorWindowIconLight.png`
- Original Git logomark creator: Jason Long
- Source: [Git logo downloads](https://git-scm.com/community/logos)
- License: [Creative Commons Attribution 3.0 Unported](https://creativecommons.org/licenses/by/3.0/)
- Use: the cover adapts the official mark into artwork for repository
  documentation. The cover and social preview use the box-and-Git artwork
  exported from Martin Calander's Figma design. The Package Manager GitHub
  Sources row retains the original one-color variants for dark and light skins.

## External Tools

### Git

- Website: [git-scm.com](https://git-scm.com/)
- License: GNU General Public License version 2
- Role: reading local repository metadata to identify installed submodules

## Unity Module

### Unity UIElements

- Package: `com.unity.modules.uielements`
- Role: extending Unity's native Package Manager interface

The Unity module is provided by the Unity Editor installation and is not
redistributed by this repository.

## Trademarks

Unity is a trademark of Unity Technologies. GitHub is a trademark of GitHub,
Inc. Git and the Git logo are either registered trademarks or trademarks of
Software Freedom Conservancy, Inc., corporate home of the Git Project. All
trademarks belong to their respective owners. This independent project is not
endorsed by those organizations.
