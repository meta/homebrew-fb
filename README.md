Facebook Homebrew Tap
=====================

This is a [Homebrew][brew] tap for formulae for software developed by Facebook.


Setup
-----

Using these formulae requires Homebrew, which in turn requires Xcode. If you
have not yet installed Homebrew, see the appendix at the end of this
document.

Once homebrew is installed, simply run:

    brew tap meta/fb
    brew trust meta/fb

Current Homebrew refuses formulae from a tap you have not trusted, along with
the dependencies they pull in from it. If you tapped `facebook/fb` before
GitHub renamed the facebook organization to meta, run `brew update` instead of
`brew tap meta/fb`: Homebrew moves the tap to `meta/fb` but drops its trust, so
`brew trust meta/fb` is still needed.

Some of these formulae may require OS X 10.10 (Yosemite) or higher.


Use
---

To install software, just use `brew install` with the name of the formula. You
may wish to run `brew update` before hand to get the latest version of the
formulae. For example, to install the latest version of the thrift compiler:

    brew update
    brew install fbthrift-compiler

or to install the Buck build system from the latest HEAD commit:

    brew install --HEAD buck

To upgrade software:

    brew update
    brew upgrade    # upgrade all software installed with Homebrew
    brew upgrade fbthrift-compiler   # update just the thrift compiler

Watchman is now provided by Homebrew core. If you installed this tap's
`2020.08.17.00` release, switch to the maintained package with:

    brew update
    brew reinstall homebrew/core/watchman

`brew upgrade watchman` alone leaves the old release installed.

The `idb`, `idb-cli`, and `idb-companion` formulae remain available in this tap.
They do not depend on Watchman. Only users who separately installed this tap's
Watchman formula need to migrate it.


Swift packages
--------------

This repository is also a Swift package offering [idb][idb]'s libraries
(`FBSimulatorControl`, `FBDeviceControl`, and the rest), each a product made
of the prebuilt XCFrameworks attached to an idb release. Its `Package.swift`
is rendered for each release, like the idb formulae, and each idb release is
tagged here (a prerelease such as `v1.5.0.b5` as `v1.5.0-b5`):

    .package(url: "https://github.com/facebook/homebrew-fb", from: "1.7.0")

and in a target's dependencies:

    .product(name: "FBSimulatorControl", package: "homebrew-fb")

The libraries need macOS 15. Their runtime resources (the simulator guests and
shims) ship separately, in the release's `idb-libraries.macos-arm64.tar.gz`;
idb's documentation covers where they go.


Contributing
------------

Please file bug reports and feature requests as GitHub issues against the individual project, not this repository - however, we do accept pull requests here.

To do development on these formulae, first fork the repository on GitHub. Add
your fork as a remote to your local clone:

    cd "$(brew --repository meta/fb)"
    git remote add me git@github.com:YOUR_GITHUB_USERNAME/homebrew-fb.git
    git fetch me

To propose changes, push to your fork (e.g. with `git push me +main`) and
submit pull request on GitHub.

If you do not work for Facebook, you will need to [submit a Contributor License
Agreement ("CLA")][cla]. You only need to do this once to work on any of
Facebook's open source projects.

We follow Homebrew's [standard coding style][style].


Appendix: overview of installing Homebrew
-----------------------------------------

To install Homebrew, follow the instructions on [Homebrew's website][brew] or
in its [installation documentation][installation]. The installer picks the
default location for your platform.


References
----------
`brew help`, `man brew`, or the Homebrew [documentation][].

[brew]: http://brew.sh/
[installation]: https://docs.brew.sh/Installation
[idb]: https://github.com/facebook/idb
[cla]: https://code.facebook.com/cla
[style]: https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Formula-Cookbook.md
[documentation]: https://github.com/Homebrew/homebrew/tree/master/share/doc/homebrew#readme

License
-------
This project uses BSD 3-Clause License, as found in the [LICENSE](https://github.com/facebook/homebrew-fb/blob/main/LICENSE) file.
