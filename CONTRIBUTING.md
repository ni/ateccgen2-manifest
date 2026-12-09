# Contributing to ateccgen2-manifest

Thank you for your interest in contributing! This repository holds the
[repo](https://gerrit.googlesource.com/git-repo) manifest
([ateccgen2-manifest.xml](./ateccgen2-manifest.xml)) used to assemble the
OE-Core / Yocto (kirkstone) layers needed to build the ATECCGEN2 RCU image.

## Prerequisites

### Repo

Install the `repo` bootstrap binary:

```
$ mkdir ~/bin
$ export PATH=~/bin:$PATH
$ curl https://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
```

Alternatively, on Ubuntu, `repo` may be installed as part of the `phablet-tools` package.

### Git

Install Git and configure your user name and e-mail. Example for Debian-based systems:

```
$ sudo apt install git
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

## Making changes

1. Fork this repository (or create a branch if you have write access).
2. Make your changes to [ateccgen2-manifest.xml](./ateccgen2-manifest.xml).
3. Verify the build still works (see [Testing your changes](#testing-your-changes)).
4. Open a pull request against `main`.

### Manifest conventions

When adding or updating a `<project>` entry, follow the existing style:

- Pin third-party layers to a specific commit SHA in `revision`, and set
  `upstream` to the branch the commit comes from (e.g. `kirkstone`).
- Precede each project with comments stating the branch and a link to the
  pinned commit, for example:

  ```xml
  <!-- meta-openembedded: Branch kirkstone -->
  <!-- https://github.com/openembedded/meta-openembedded/commit/<sha> -->
  <project name="meta-openembedded.git" path="layers/meta-openembedded" remote="oe" revision="<sha>" upstream="kirkstone"/>
  ```

- Place layers under `layers/` via the `path` attribute.
- Reuse an existing `<remote>` where possible; add a new one only when needed.
- Keep all layers on a compatible Yocto release.

## Testing your changes

Create a directory for your OE-Core setup and sync the manifest from your branch:

```
$ mkdir ${HOME}/oe-core
$ cd ${HOME}/oe-core
$ repo init -u https://github.com/ni/ateccgen2-manifest.git -b $GITBRANCH -m ateccgen2-manifest.xml
$ repo sync
```

Replace `$GITBRANCH` with the branch you want to sync the manifest from, e.g. `main`
or your feature branch. If testing from a fork, replace the URL with your fork's URL.

Source the `export` file to set up the environment:

```
$ . export
```

Build the image:

```
$ bitbake ateccgen2-minimal-image
```

Please confirm that `repo sync` and the image build complete successfully before
requesting a review, and mention what you tested in the pull request description.

## Code review

All pull requests are reviewed by the code owners listed in [CODEOWNERS](./CODEOWNERS).

## Reporting security issues

Do not report security vulnerabilities through public issues. See
[SECURITY.md](./SECURITY.md) for instructions.

## License

By contributing, you agree that your contributions will be licensed under the
terms of the [LICENSE](./LICENSE) file in this repository.
