---
title: December 2026 Status Update
date: 2027-01-01
authors:
- kattni
categories:
- Buzz
---

In December, we released new versions of Toga, Briefcase, and `xbuild`, moved Toga's Android backend to Material 3, and added code signing for Android apps.

<!-- more -->

## What we've done

- We published [Toga 0.6.0](https://github.com/beeware/toga/releases/tag/v0.6.0), [Briefcase 0.4.8](https://github.com/beeware/briefcase/releases/tag/v0.4.8), and [`xbuild` 0.5.1](https://github.com/beeware/xbuild/releases/tag/v0.5.1).
- We moved Toga's Android backend to Material 3, so widgets follow the app's theme. This covers [buttons](https://github.com/beeware/toga/pull/4914), [text inputs](https://github.com/beeware/toga/pull/4924), [selections](https://github.com/beeware/toga/pull/4925), [date and time inputs](https://github.com/beeware/toga/pull/4929), [switches](https://github.com/beeware/toga/pull/4923), [sliders](https://github.com/beeware/toga/pull/4921), [progress bars](https://github.com/beeware/toga/pull/4919), [activity indicators](https://github.com/beeware/toga/pull/4920), [dividers](https://github.com/beeware/toga/pull/4922), [dialogs](https://github.com/beeware/toga/pull/4928), and [`DetailedList` menus](https://github.com/beeware/toga/pull/4927). Android projects now need the Material library (1.12.0 or later) and a Material 3 base theme.
- We [added separate light and dark mode colors for Android apps](https://github.com/beeware/briefcase/pull/3168) to Briefcase. New Toga projects now use a Material 3 theme that follows the device's light or dark mode.
- We [added code signing to `briefcase package android`](https://github.com/beeware/briefcase/pull/2724), using either a new or an existing keystore.
- We [completed the implementation of Scaffolds for Android](https://github.com/beeware/toga/pull/4887), following on from the iOS and macOS work in November.
- We [added an `alt_label` property to widgets](https://github.com/beeware/toga/pull/4946). It sets the text that screen readers use to describe a widget, or hides a decorative widget from screen readers.
- We made text in Toga apps follow the system text size [on iOS](https://github.com/beeware/toga/pull/4947) and [on Android](https://github.com/beeware/toga/pull/4949), including when it changes while the app is running. Changing the font size also [no longer resets a running Android app](https://github.com/beeware/briefcase-android-gradle-template/pull/142).
- We [added an `App.high_contrast` property](https://github.com/beeware/toga/pull/4945), so apps can check whether the user has turned on high contrast.
- We [added dark mode support to Toga's Windows backend](https://github.com/beeware/toga/pull/4730) for apps using .NET Core 10.
- We [added altitude and accuracy to the positions reported by Toga's location service](https://github.com/beeware/toga/pull/4961).
- We [fixed a crash on macOS when rows are added to a `Table` before it's displayed](https://github.com/beeware/toga/pull/4900).
- We [limited `DetailedList` titles and subtitles to their first line of text](https://github.com/beeware/toga/pull/4963).
- We [stopped a long press on an Android `DetailedList` row from selecting that row](https://github.com/beeware/toga/pull/4967).
- We [made disabled widgets on Android use the theme's disabled colors](https://github.com/beeware/toga/pull/4932), so disabled buttons are easier to read.
- We [made the icon on Android error dialogs easier to see in light mode](https://github.com/beeware/toga/pull/4931).
- We [fixed window screenshots being cut off on iOS](https://github.com/beeware/toga/pull/4913) when the window's content has a margin.
- We [corrected iOS location errors that referred to the camera](https://github.com/beeware/toga/pull/4994).
- We [made `WebView` treat an empty string as no URL](https://github.com/beeware/toga/pull/4915), rather than as an invalid URL.
- We [updated Toga's web backend to PyScript 2026.7.3](https://github.com/beeware/toga/pull/3891), and [configured it to use a version of Pyodide without a known `asyncio` bug](https://github.com/beeware/toga/pull/4942).
- We corrected text inputs on Toga's web backend, so they [call their focus handlers](https://github.com/beeware/toga/pull/4936), [call `on_change` once for each change to the text](https://github.com/beeware/toga/pull/4937), and [allow placeholders to be read and cleared](https://github.com/beeware/toga/pull/4934).
- We corrected windows on Toga's web backend, so they [report whether they're visible](https://github.com/beeware/toga/pull/4938), and [call their `on_show` and `on_hide` handlers](https://github.com/beeware/toga/pull/4940).
- We [ensured that a new `Selection` on the web starts with an item selected](https://github.com/beeware/toga/pull/4939).
- We ensured that [`Selection`](https://github.com/beeware/toga/pull/4917) and [`ScrollContainer`](https://github.com/beeware/toga/pull/4918) widgets have a unique ID on the page when running on the web.
- We [prevented an error when creating file dialogs on the web](https://github.com/beeware/toga/pull/4935). These dialogs aren't implemented on the web yet, so they show a warning instead.
- We [removed the APIs that were deprecated in Toga 0.5.7 and earlier](https://github.com/beeware/toga/pull/4930).
- We [fixed an error when using the `enabled` property of a Toga Chart on macOS](https://github.com/beeware/toga-chart/pull/348).
- We [made Briefcase detect configuration changes that mean an app needs to be re-created](https://github.com/beeware/briefcase/pull/3165).
- We [added a `bundle_identifier` setting to Briefcase](https://github.com/beeware/briefcase/pull/3194). This allows an app to keep an existing app store listing that uses a different ID on each platform.
- We [added support for entitlements in iOS apps](https://github.com/beeware/briefcase/pull/3183), such as the one needed for push notifications.
- We [added a `google_services_json` setting for Android apps](https://github.com/beeware/briefcase/pull/3182) that use Firebase, such as for receiving push messages.
- We [added a cross-platform permission for notifications](https://github.com/beeware/briefcase/pull/3179).
- We increased Briefcase's [default minimum iOS version to 17.0](https://github.com/beeware/briefcase/pull/3151), and its [default Android target to API level 37](https://github.com/beeware/briefcase-android-gradle-template/pull/141).
- We [ensured that the default minimum OS version is enforced for iOS and macOS apps](https://github.com/beeware/briefcase/pull/3170) that don't define one.
- We [added a check that a support package matches the version of Python running Briefcase](https://github.com/beeware/briefcase/pull/3174).
- We [switched new Briefcase projects to Toga 0.6](https://github.com/beeware/briefcase/pull/3180).
- We [updated the default Flatpak runtimes for new projects](https://github.com/beeware/briefcase/pull/3184).
- We [improved how the server used by `briefcase run web` handles paths](https://github.com/beeware/briefcase/pull/3206), including percent-encoded paths and path fragments.
- We [fixed the use of `requirement_installer_args` when building Android apps on Windows](https://github.com/beeware/briefcase-android-gradle-template/pull/108).
- We [corrected the cleanup of old log files in Windows apps](https://github.com/beeware/briefcase-windows-VisualStudio-template/pull/140).
- We corrected the cleanup of macOS apps, so that unneeded files aren't included in [app bundles](https://github.com/beeware/briefcase-macOS-app-template/pull/118) or [Xcode projects](https://github.com/beeware/briefcase-macOS-Xcode-template/pull/147).
- We fixed the use of subprocesses in packaged macOS apps, in both the [app](https://github.com/beeware/briefcase-macOS-app-template/pull/122) and [Xcode](https://github.com/beeware/briefcase-macOS-Xcode-template/pull/152) templates.
- We published updated [Apple support packages](https://github.com/beeware/Python-Apple-support/releases), and updated Briefcase's [iOS](https://github.com/beeware/briefcase-iOS-Xcode-template/pull/102), [macOS](https://github.com/beeware/briefcase-macOS-app-template/pull/120), [Windows](https://github.com/beeware/briefcase-windows-app-template/pull/133), and [Linux](https://github.com/beeware/briefcase-linux-flatpak-template/pull/94) templates to use the latest support packages.
- We switched to Google's mirror of Maven Central for Android downloads in [Briefcase](https://github.com/beeware/briefcase-android-gradle-template/pull/140), [`xbuild`](https://github.com/beeware/xbuild/pull/122), [`cibuildwheel`](https://github.com/pypa/cibuildwheel/pull/3081), and [CPython](https://github.com/python/cpython/pull/163391). This avoids the rate limits that were causing CI failures.
- We [updated the list of screenshots needed to distribute an iOS app](https://github.com/beeware/briefcase/pull/3176) in Briefcase's documentation.
- We [updated the Fedora examples in Briefcase's documentation to Fedora 45](https://github.com/beeware/briefcase/pull/3193).
- We [added support for Python 3.16 to `xbuild`](https://github.com/beeware/xbuild/pull/125).
- We [added support for 32-bit ARM Android environments on Python 3.11 to `xbuild`](https://github.com/beeware/xbuild/pull/120).
- We [made it possible to run `pip` in an Android `xbuild` environment on Windows](https://github.com/beeware/xbuild/pull/119).
- We [fixed an error when using `xbuild` on versions of Python before 3.11.4](https://github.com/beeware/xbuild/pull/118).
- We [improved how CPython's iOS testbed handles site packages](https://github.com/python/cpython/pull/162194), so that they can be found by sub-interpreters. We also fixed a problem this caused with importing an app's own code, in [CPython](https://github.com/python/cpython/pull/163957), [`cibuildwheel`](https://github.com/pypa/cibuildwheel/pull/3109), and [`xbuild`](https://github.com/beeware/xbuild/pull/124).
- We [added support for tvOS, watchOS, and visionOS to `packaging`](https://github.com/pypa/packaging/pull/1611).
- We [updated the <nospell>XZ</nospell> compression library that we build for Apple platforms to 5.8.5](https://github.com/beeware/cpython-apple-source-deps/pull/100).
- We [updated the BeeWare tutorial](https://github.com/beeware/beeware-tutorial/pull/99) to match the latest Briefcase project template, and the way Briefcase now selects mobile devices.
- We [added a guide to submitting a blog post](https://github.com/beeware/beeware.github.io/pull/844) to the BeeWare website.
- We [added automated comments on issues and pull requests](https://github.com/beeware/.github/pull/418) that let contributors know when the team is away, or when a pull request has failed some basic checks.
- We fixed the workflow that updates translations for [BeeWare's documentation](https://github.com/beeware/beeware-docs-tools/pull/296), [tutorial](https://github.com/beeware/beeware-tutorial/pull/101), and [website](https://github.com/beeware/beeware.github.io/pull/848).

Much of this work is due to the contributions of members of the BeeWare community. Thanks to <nospell>Akshat Lakhera ([@akshat-lakhera](https://github.com/akshat-lakhera)), [@emladjan](https://github.com/emladjan), Máté Gyöngyösi ([@gy-mate](https://github.com/gy-mate)), Hugo van Kemenade ([@hugovk](https://github.com/hugovk)), Joshua King ([@jkingok](https://github.com/jkingok)), Johanan Oppong Amoateng ([@JohananOppongAmoateng](https://github.com/JohananOppongAmoateng)), Maciej Zieliński ([@MaciejZiel](https://github.com/MaciejZiel)), Luis Palacios ([@moondial-pal](https://github.com/moondial-pal)), Matt Van Horn ([@mvanhorn](https://github.com/mvanhorn)), and Roshan Banisetti ([@Roshan1299](https://github.com/Roshan1299))</nospell> for their code and documentation contributions this month.

## What's next?

Next, we're looking at Toga. We'll be reviewing several long-awaited navigation and mobile device features, and a slew of bug fixes.

For navigation, there's a new `DetailContainer` widget for [iOS](https://github.com/beeware/toga/pull/4952) and [Android](https://github.com/beeware/toga/pull/4954), which lets the user select an item from a list and see more about it on its own page. For mobile devices, there are APIs for [scheduling alarms and notifications](https://github.com/beeware/toga/pull/4944), [receiving push messages](https://github.com/beeware/toga/pull/4951), and [selling in-app purchases](https://github.com/beeware/toga/pull/5008) on iOS and Android. Most of the bug fixes are for Android, including fixes for tabs, and for text that should follow the system font size. There's also a large set of PRs adding GTK4 support to Toga's widgets.

Most of these PRs come from the author of this post, who has been a rather busy bee, submitting an ever-growing list for Russell to look at (52 on Toga alone!).

## Want to get involved?

Want to get involved? We curate issues that should be approachable for first-time contributors to BeeWare. They're all relatively minor changes, but would provide a big improvement to the lives of BeeWare users:

- If you're interested in the tooling for deploying applications to various platforms, take a look at [Briefcase](https://github.com/beeware/briefcase/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).
- Or, if you're interested in GUI widgets, take a look at [Toga](https://github.com/beeware/toga/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).

These lists can also be filtered by platform - so you can find issues that are specific to your preferred operating system. Pick one of these tickets, drop a comment on the ticket to let others know you're looking at it, and try your hand at a PR! We have a [guide on setting up a Briefcase development environment](https://briefcase.beeware.org/en/latest/how-to/contribute/how/dev-environment/); but if you need any additional assistance or guidance, you can ask on the ticket, or join us on the [BeeWare Discord server](https://beeware.org/bee/chat/).
