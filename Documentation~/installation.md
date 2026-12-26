# Installation and Compatibility

`main` contains package status, sources, link-based submodule installation,
safe fast-forward submodule updates, and safe submodule package removal. The former management workflow is preserved on
[`legacy`](https://github.com/martincalander/GithubPackageManager/tree/legacy).

## Install from Git

In **Window > Package Management > Package Manager**, choose **+ > Install
package from git URL...** and enter:

```text
https://github.com/martincalander/GithubPackageManager.git#main
```

The equivalent entry in `Packages/manifest.json` is:

```json
{
  "dependencies": {
    "com.martincalander.githubpackagemanager": "https://github.com/martincalander/GithubPackageManager.git#main"
  }
}
```

Merge this entry into the existing manifest rather than replacing unrelated
dependencies. Git must be available to the Unity Editor process. `main` follows
the current upstream branch. Keep `enableLockFile` set to `true` in this
workspace and leave `Packages/packages-lock.json` untracked. With the lock file
off, Unity 7 alpha 23 unpacks every Git package again on each open and the
startup compile often fails. The lock file holds the package on the commit it
resolved; **Window > Package Management > Update Git Packages** moves it to
the newest one.

## Install from OpenUPM

Version `0.9.0` introduces the renamed package. The
[metadata request](https://github.com/openupm/openupm/pull/7200) keeps signed
GitHub Release tracking, changes the archive prefix, and adds a redirect from
the old package page. Registry publication requires that request to be merged.
Use the Git installation above while publication is pending, or install the
signed `.tgz` from [GitHub Releases](https://github.com/martincalander/GithubPackageManager/releases)
with Package Manager's **Install package from tarball...** action.

Once published, install `com.martincalander.githubpackagemanager` from OpenUPM.
With [OpenUPM CLI](https://openupm.com/docs/getting-started-cli/) installed, run:

```bash
openupm add com.martincalander.githubpackagemanager
```

If upgrading from an earlier package name, remove that dependency first as
described in [migration](#migrating-from-earlier-package-names). The planned page
redirect does not change dependency keys in existing manifests.
Existing `0.8.1` packages, release tarballs, and bootstrap downloads retain the
earlier name and workflow.

## Install from a Local Checkout

Clone the current source into a stable folder:

```bash
git clone --branch main https://github.com/martincalander/GithubPackageManager.git
```

In Package Manager, choose **+ > Install package from disk...** and select the
checkout's root `package.json`. Keep this checkout outside the project's
`Assets` and `Packages` directories when installing it as a local dependency.
Unity reads changes directly from that folder. Avoid committing a
machine-specific local dependency path into a shared project manifest.

## Install as a Submodule

If the manager is already available, use **+ > Install package as Git submodule...**
and enter a repository URL. See the [user guide](user-guide.md#add-from-a-git-link).
To install the manager itself initially, use Git:

From the root of a Git-tracked Unity project, run:

```bash
git submodule add -b main https://github.com/martincalander/GithubPackageManager.git Packages/com.martincalander.githubpackagemanager
```

This creates an editable embedded package. Review and commit the `.gitmodules`
entry and package gitlink in the parent project. The parent gitlink pins the
actual commit; the branch setting does not update it automatically. Once
installed, Package Manager can update and remove it safely.

If the package is already installed, use Unity or Git to change that existing
installation first. Do not create a second copy with the same package ID.

## Prerequisites

### Unity

See the [verification records](../.github/CONTRIBUTING.md) for the exact tested
commits, Unity versions, platforms, checks, and untested targets.

The compatibility gate retains exact Unity `6000.3.22f1`, Unity `6000.5.*f1`
final releases, exact `6000.6.0f1` and `6000.6.2f1`, exact `6000.7.0b1` and
`6000.7.0b2` betas, and the exact `7000.0.0b1` and `7000.0.0b2` betas. All
`7000.0.0a*` alpha revisions are eligible when `*` is a positive integer
without leading zeros.
For example, `7000.0.0a11` and `7000.0.0a12` pass the version gate, while
`7000.0.0a0`, `7000.0.0a011`, and `7000.1.0a1` do not.

Each native feature independently checks its required Package Manager APIs at
runtime. A changed or missing API disables the affected feature. Alpha eligibility
does not mean every revision has been tested, and these API checks cannot prove
that a future Editor behaves identically. Unity 7 betas, finals, other minor or
patch versions, Unity `6000.4`, and other `6000.6` releases remain unsupported.

The manifest uses `unity: 6000.3` with `unityRelease: 22f1` because it can express
only a minimum eligibility version. All package assemblies are Editor-only.

### Git

Git is needed for local submodule detection, project submodule management, and
UPM Git dependencies. Confirm that Git is available with:

```bash
git --version
```

Official downloads are available at [git-scm.com](https://git-scm.com/downloads).
The status view does not use GitHub CLI or require GitHub account setup. Git or
Unity may still require repository access when you install private packages.

## First Open

Open **Window > Package Management > Package Manager**. Installed package
submodules receive **Submodule** labels. Select an installed package to use its
**Repository** link when available. It appears first beside Unity's Documentation,
Changelog, and Licenses links.
Choose **Sources > GitHub** to view installed GitHub submodules and UPM Git
dependencies. The source is available even when no package is selected.

There is no Welcome window or Preferences setup. The status view reads local
installed state. Explicit install, update, and removal actions use Git. See the
[user guide](user-guide.md) for details.

## Team Clone Setup

Clone a project and initialize its registered submodules with:

```bash
git clone --recurse-submodules <project-url>
```

For an existing clone:

```bash
git submodule update --init --recursive
```

The extension does not initialize submodules automatically. Each teammate and
CI identity needs Git access to the relevant repositories. After initialization,
let Unity finish importing and refresh Package Manager.

## Update or Remove

Use Package Manager to update or remove an ordinary UPM installation of this
package. If installed as a submodule, choose **Update** from its **Manage** menu
to move it to the latest commit of its branch, or use Git to select another
revision. Use Package Manager **Remove** to remove the submodule package and Git
registration together. Review and commit the parent changes afterwards.

The extension still blocks Unity's raw embedded-folder deletion for unverified
Git checkouts. Its submodule removal action requires clean, published work.
Review [CHANGELOG.md](../CHANGELOG.md) before changing versions.

## Earlier Workflow and Published Releases

Use [`legacy`](https://github.com/martincalander/GithubPackageManager/tree/legacy)
if you need the previous remote discovery, conversion, or dependency planning
workflows. It preserves the former `main`; the existing `v0.8.1` release is an
older tagged snapshot of that product direction. Their installation instructions
are in the [legacy installation guide](https://github.com/martincalander/GithubPackageManager/blob/legacy/Documentation~/installation.md).

| Source | Contents |
| --- | --- |
| Git URL ending in `#main` or a current checkout | Status, sources, direct install, update, and removal |
| Git URL ending in `#legacy` | Former `main` with the fuller management workflow |
| `v0.8.1` Git tag, OpenUPM `0.8.1`, or signed release `.tgz` | Published earlier workflow |
| `GitSubmoduleManagerInstaller-0.8.1.unitypackage` | Bootstrap for the earlier OpenUPM release |

The old bootstrap rejects Unity 7 and is preserved with its build tools on
[`legacy`](https://github.com/martincalander/GithubPackageManager/tree/legacy/Installer~).
It is no longer included or built on `main`. Use the standard Git installation
above or the renamed signed release for the simplified Unity 7 integration. Signed release tarballs contain
a release-only attestation; Git and local-folder installs use source without
that attestation.

### Moving from Legacy

Finish earlier installation, conversion, or removal operations before switching.
The simplified version does not resume those operations or own their recovery
files. Retain and inspect that evidence with Git before changing installations.
The existing installed packages remain in place.

### Migrating from Earlier Package Names

The current package name is `com.martincalander.githubpackagemanager`.
For a UPM dependency, remove the earlier `com.martincalander.gitsubmodulemanager`
or `com.martincalander.gitpackagemanager` dependency key from
`Packages/manifest.json` and use:

```json
"com.martincalander.githubpackagemanager": "https://github.com/martincalander/GithubPackageManager.git"
```

Let Unity resolve and import the renamed package. Keep only one installation.
For a submodule, move its checkout to
`Packages/com.martincalander.githubpackagemanager` with `git mv`, update its
`.gitmodules` path and repository URL, and run `git submodule sync`. Commit the
renamed gitlink and registration together. The native **Update** action rejects
package identity changes, so this rename requires that explicit migration.

Downstream assembly definitions should reference
`MartinCalander.GithubPackageManager.Editor`; the matching source namespace is
`MartinCalander.GithubPackageManager.Editor`. The former management window,
Preferences, and legacy mutation recovery services are not present on `main`.
