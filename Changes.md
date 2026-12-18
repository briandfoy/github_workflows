# Changes

These are the changes for [brian's Perl module GitHub workflows](https://github.com/briandfoy/github_workflows).

## 20261218.001

* Ubuntu, macOS, and Windows only test pull requests from forks. The
push already tests branches in the same repository, so each commit was
tested twice. The branch name rules now apply to those pull requests
too, since they only get the push run.
* Run the coverage tests in parallel, since coverage makes a serial run
of the tests several times slower

## 20261215.001

* Ubuntu runs in my `ghcr.io/perlreview/5.*-modules-amd64` images, for
perl 5.8 through 5.44, on `ubuntu-latest`
* Windows runs on `windows-2022` and `windows-2025`
* Cache the Perl modules between runs, deleting the old cache entry so
the save can replace it. On Windows, cache all of Strawberry Perl. The
Windows and macOS cache keys include the perl version. Pull requests
don't delete or save the cache.
* Add the `actions: write` permission that the cache deletion needs
* Update to `actions/checkout@v7`, `actions/cache@v6`,
`actions/attest-build-provenance@v4`, and `softprops/action-gh-release@v3`
* Coverage steps can fail without failing the build, and ignore
`Makefile.PL`. Ubuntu (perl 5.20 and later) and Windows upload to
Coveralls in parallel mode, with a `coveralls` job that closes the
build. Windows runs coverage unless the `WINDOWS_SKIP_COVERAGE`
repository variable is set.
* Use the `https://www.cpan.org` mirror everywhere
* Retry `apt-get` commands
* Ignore branches with `freebsd` in the name
* Lint the workflows with ryl as well as yamllint

## 20250126.001

* Windows doesn't like cpanm installing App::Cpan because it thinks
the files are busy. So, just don't do that.
* Add `UBUNTU_EXTRA_APT_GET` env var for extra packages to install

## 20250125.002

* Add environment variables EXTRA_CPANM_MODULES, with platform-specific versions `MACOS_*`, `UBUNTU_*`, and `WINDOWS_*`, which allows use to do things to install DBD::mysql@4.053 when
needed.

## 20250101.001

* Ignore `SECURITY.md` and `README.md` in linux, macos, and windows workflows

## 20220125.002

* other workflows don't trigger on a release branch
* in the release workflow, do not trigger on the master branch. This leads to a [bad tag refs/head/master](https://github.com/actions/create-release/issues/13) as well as duplicate artifacts.

## 20220125.001

* adding a release workflow
