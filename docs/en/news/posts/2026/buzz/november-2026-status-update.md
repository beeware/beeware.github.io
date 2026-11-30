---
title: November 2026 Status Update
date: 2026-12-01
authors:
- freakboy3742
categories:
- Buzz
---

In November, we added initial support for Python 3.16, wrapped up some major community packaging work, and made several long-awaited improvements.

<!-- more -->

## What we've done

- We added initial support for Python 3.16 across the BeeWare suite of tools. We're now running BeeWare without any patches against CPython itself.
- We finalized the addition of [Android support in Pillow](https://github.com/python-pillow/Pillow/pull/10233). The next Pillow release (expected in early January) will include official Android wheels.
- We received approval to move [Android and iOS to Tier 2 support in NumPy](https://github.com/numpy/numpy/pull/33334). The work to do this is almost complete; we expect that the next NumPy release (in mid December) will include official iOS and Android wheels.
- We submitted a PR to [add official Android and iOS wheels to Brotli](https://github.com/google/brotli-wheels/pull/27).
- We [added support for running iOS apps on physical devices](https://github.com/beeware/briefcase/pull/3114). Part of this change involved changing how logs are captured from iOS apps; we no longer have to run iOS logs through the Apple system log, which will improve the reliability of log capture when under load.
- We [added the ability to select an Android system image](https://github.com/beeware/briefcase/pull/2843) and [a device type](https://github.com/beeware/briefcase/pull/3163) when creating a new Android emulator, allowing the creation of tablets, folding devices, and other device profiles.
- We [fixed configuration lookup for Android emulators that have been renamed](https://github.com/beeware/briefcase/pull/3136).
- We [preserved Chaquopy's bytecode caches during Android cleanup](https://github.com/beeware/briefcase/pull/3161), avoiding unnecessary re-installation of requirements on subsequent builds.
- We [added support for declaring a default app](https://github.com/beeware/briefcase/pull/3130) that `briefcase run` and `briefcase dev` will use in projects with multiple apps.
- We [deprecated `author` and `author_email` in favor of the PEP 621 `authors` setting](https://github.com/beeware/briefcase/pull/3131).
- We [enabled the `conda-pypi` channel by default for Conda-based projects](https://github.com/beeware/briefcase/pull/3154).
- We [added support for iOS versions that have multiple simulator runtimes](https://github.com/beeware/briefcase/pull/3155), as introduced by the iPhone Duo on iOS 27.2.
- We [modified Briefcase to preserve the macOS `.app` bundle in the `dist` folder during ZIP notarization](https://github.com/beeware/briefcase/pull/3164). This means it is now possible to resume a notarization run for Briefcase with only the contents of the `dist` folder.
- We [documented the SSL and proxy environment variables honored by Briefcase](https://github.com/beeware/briefcase/pull/3115), and improved the error messages for invalid certificate and proxy configurations.
- We [added support for packaging on Nobara Linux](https://github.com/beeware/briefcase/pull/3149).
- We [ensured project bootstraps generate Ruff-compliant code](https://github.com/beeware/briefcase/pull/3144), and [finalized the switch of the project template to Ruff](https://github.com/beeware/briefcase-template/pull/281).
- We [allowed for spaces in the path of iOS projects](https://github.com/beeware/briefcase-iOS-Xcode-template/pull/98).
- We fixed a subtle bug with iOS apps by modifying Briefcase apps to [release the GIL when running an iOS application](https://github.com/beeware/briefcase-iOS-Xcode-template/pull/91), and [modifying Rubicon ObjC to avoid nesting the run loop when the GIL has been released](https://github.com/beeware/rubicon-objc/pull/847).
- We [replaced `dmgbuild`'s use of `hdiutil` with `diskutil`](https://github.com/dmgbuild/dmgbuild/pull/303), as `hdiutil` has been deprecated in macOS 27. As a result, `dmgbuild` now requires macOS 14 or later. Briefcase has been [updated to use this new `dmgbuild` version](https://github.com/beeware/briefcase/pull/3156).
- We [completed the implementation of Scaffolds for iOS and macOS](https://github.com/beeware/toga/pull/4605), the first step of the app navigation plan we published at the start of the year. Work on scaffolds for all remaining platforms is in draft form.
- We made it possible for apps to override the handling of platform lifecycle events [on iOS](https://github.com/beeware/toga/pull/4870) and [on Android](https://github.com/beeware/toga/pull/4894), and [added an Android hook for handling the Back button](https://github.com/beeware/toga/pull/4907).
- We [added a mechanism for application code to replace the backend implementation of a widget or other component at runtime](https://github.com/beeware/toga/pull/4905).
- We [added pre-change notifications to data sources](https://github.com/beeware/toga/pull/4844), so listeners can prepare for a change before it happens.
- We [added a `Key.CONTROL` modifier](https://github.com/beeware/toga/pull/4884) for the physical Control key on every platform.
- We [added a Panel backend for Toga-Positron](https://github.com/beeware/toga/pull/4899), allowing [Panel](https://panel.holoviz.org) apps to be packaged as Toga apps.
- We [improved the mechanism used to dismiss the keyboard panel on iOS](https://github.com/beeware/toga/pull/4737).
- We [made GTK labels clip text that doesn't fit their bounds, adding an ellipsis where possible](https://github.com/beeware/toga/pull/4451).
- We [ensured the Tab key moves focus out of read-only `TextInput` and `NumberInput` widgets on GTK](https://github.com/beeware/toga/pull/4779).
- We [added support for JPEG encoding of images with an alpha channel on GTK](https://github.com/beeware/toga/pull/4798).
- We [made `DetailedList` titles larger than subtitles on Windows and Qt](https://github.com/beeware/toga/pull/4777).
- We [honored `color` and `background_color` on the iOS `DetailedList`](https://github.com/beeware/toga/pull/4911).
- We [fixed the alignment of content inside explicitly sized nested boxes](https://github.com/beeware/toga/pull/4869).
- We [prevented `SplitContainer` from orphaning its content when an invalid assignment is made](https://github.com/beeware/toga/pull/4633).
- We [fixed type hint inconsistencies in `DocumentSet`](https://github.com/beeware/toga/pull/4846).
- We [corrected project names in Toga's examples so they don't raise Briefcase warnings](https://github.com/beeware/toga/pull/4776).
- We made Toga's testbed more resilient, [tolerating large screen sizes in scroll tests](https://github.com/beeware/toga/pull/4780) and [allowing for either size order of maximized and full screen windows](https://github.com/beeware/toga/pull/4909).
- We added [GTK and Qt](https://github.com/beeware/toga-console/pull/2) and [Windows](https://github.com/beeware/toga-console/pull/4) backends to [Toga Console](https://github.com/beeware/toga-console), a widget for displaying the output of a pipe-like source; and [added support for typed input](https://github.com/beeware/toga-console/pull/5).
- We [prevented external links from replacing the slide deck in Podium](https://github.com/beeware/podium/pull/104).
- We added [support for setting a minimum OS version](https://github.com/beeware/xbuild/pull/116) and [support for installing pre-releases](https://github.com/beeware/xbuild/pull/117) to `xbuild`.
- We [fixed the linking of `libpython` for iOS `abi3` builds in Maturin](https://github.com/PyO3/maturin/pull/3366).
- We [ensured that iOS extension modules build with Maturin set the correct `@rpath` install name](https://github.com/PyO3/maturin/pull/3368).
- We [prevented `mimalloc` from making system calls directly on Android](https://github.com/python/cpython/pull/158530).
- We [clarified the documentation of Android API levels](https://github.com/python/cpython/pull/162506) in CPython.
- We [quoted paths in CPython's Apple testbed](https://github.com/python/cpython/pull/162180), so that it can be used in directories that contain spaces.

Much of this work is due to the contributions of members of the BeeWare community. Thanks to <nospell>Rahul Patel ([@100jinwoo001](https://github.com/100jinwoo001)), [@aaravgauba](https://github.com/aaravgauba), Nash Aschenbath ([@Aschenbath](https://github.com/Aschenbath)), Jainam h.maru ([@Dev9269](https://github.com/Dev9269)), [@Diyor-S](https://github.com/Diyor-S), Garvit Sharma ([@garvitshrma](https://github.com/garvitshrma)), Karen Rincon ([@Gise23](https://github.com/Gise23)), Joshua King ([@jkingok](https://github.com/jkingok)), John ([@johnzhou721](https://github.com/johnzhou721)), Mgs. Tabrani ([@mgstabrani](https://github.com/mgstabrani)), Luis Palacios ([@moondial-pal](https://github.com/moondial-pal)), Niklas Mertsch ([@NMertsch](https://github.com/NMertsch)), Roshan Banisetti ([@Roshan1299](https://github.com/Roshan1299)), Saurav Kumar ([@Sauvi72](https://github.com/Sauvi72)), Abhishek Jha ([@SpinachDigital](https://github.com/SpinachDigital)), and Zaret ([@xXZaretXx](https://github.com/xXZaretXx))</nospell> for their code and documentation contributions this month.

## What's next?

We're not expecting a lot of progress in December, as the team will be taking a break over the end-of-year holiday period. In the time we do have, we're hoping to complete the initial Scaffold refactor in Toga; and we're hoping to do some work on making Chaquopy more modular, so that the components it uses to build Android applications (such as `pip`, `certifi`, and Python itself) can be updated without needing a full Chaquopy release. December will also see releases of both Briefcase and Toga, following our bi-monthly release schedule.

## Want to get involved?

Want to get involved? We curate issues that should be approachable for first-time contributors to BeeWare. They're all relatively minor changes, but would provide a big improvement to the lives of BeeWare users:

- If you're interested in the tooling for deploying applications to various platforms, take a look at [Briefcase](https://github.com/beeware/briefcase/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).
- Or, if you're interested in GUI widgets, take a look at [Toga](https://github.com/beeware/toga/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).

These lists can also be filtered by platform - so you can find issues that are specific to your preferred operating system. Pick one of these tickets, drop a comment on the ticket to let others know you're looking at it, and try your hand at a PR! We have a [guide on setting up a Briefcase development environment](https://briefcase.beeware.org/en/latest/how-to/contribute/how/dev-environment/); but if you need any additional assistance or guidance, you can ask on the ticket, or join us on the [BeeWare Discord server](https://beeware.org/bee/chat/).
