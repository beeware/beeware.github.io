---
title: December 2026 Status Update
date: 2027-01-01
authors:
- kattni
categories:
- Buzz
---

Progress in December was slowed by to the end-of-year break, but we have been able to make a number of major improvements to Toga, Briefcase, and `xbuild`.

<!-- more -->

## What we've done

- We published [Toga 0.6.0](https://github.com/beeware/toga/releases/tag/v0.6.0), [Briefcase 0.4.8](https://github.com/beeware/briefcase/releases/tag/v0.4.8), and [`xbuild` 0.5.1](https://github.com/beeware/xbuild/releases/tag/v0.5.1).
- We moved Toga's Android backend to Material 3, so widgets follow the app's theme. This covers [buttons](https://github.com/beeware/toga/pull/4914), [text inputs](https://github.com/beeware/toga/pull/4924), [selections](https://github.com/beeware/toga/pull/4925), [date and time inputs](https://github.com/beeware/toga/pull/4929), [switches](https://github.com/beeware/toga/pull/4923), [sliders](https://github.com/beeware/toga/pull/4921), [progress bars](https://github.com/beeware/toga/pull/4919), [activity indicators](https://github.com/beeware/toga/pull/4920), [dividers](https://github.com/beeware/toga/pull/4922), [dialogs](https://github.com/beeware/toga/pull/4928), and [`DetailedList` menus](https://github.com/beeware/toga/pull/4927). Android projects now need the Material library (1.12.0 or later) and a Material 3 base theme.
- We [added separate light and dark mode colors for Android apps](https://github.com/beeware/briefcase/pull/3168) to Briefcase. New Toga projects now use a Material 3 theme that follows the device's light or dark mode.
- We [added automated code signing for Briefcase Android projects](https://github.com/beeware/briefcase/pull/2724).
- We [completed the implementation of Scaffolds for Android](https://github.com/beeware/toga/pull/4887), following on from the iOS and macOS work in November.
- We [added an `alt_label` property to widgets](https://github.com/beeware/toga/pull/4946). This improves behavior of Toga on screen readers.
- We made text in Toga apps follow the system text size [on iOS](https://github.com/beeware/toga/pull/4947) and [on Android](https://github.com/beeware/toga/pull/4949), including when it changes while the app is running. Changing the font size also [no longer resets a running Android app](https://github.com/beeware/briefcase-android-gradle-template/pull/142).
- We [added an `App.high_contrast` property](https://github.com/beeware/toga/pull/4945), so apps can check whether the user has turned on high contrast.
- We [added dark mode support to Toga's Windows backend](https://github.com/beeware/toga/pull/4730) for apps using .NET Core 10.
- We [added altitude and accuracy to the positions reported by Toga's location service](https://github.com/beeware/toga/pull/4961).
- We [fixed a crash on macOS when rows are added to a `Table` before it's displayed](https://github.com/beeware/toga/pull/4900).
- We [made disabled widgets on Android use the theme's disabled colors](https://github.com/beeware/toga/pull/4932), so disabled buttons are easier to read.
- We [fixed window screenshots being cut off on iOS](https://github.com/beeware/toga/pull/4913) when the window's content has a margin.
- We [made `WebView` treat an empty string as no URL](https://github.com/beeware/toga/pull/4915), rather than as an invalid URL.
- We [updated Toga's web backend to PyScript 2026.7.3](https://github.com/beeware/toga/pull/3891), and [configured it to use a version of Pyodide without a known `asyncio` bug](https://github.com/beeware/toga/pull/4942).
- We corrected text inputs on Toga's web backend, so they [call their focus handlers](https://github.com/beeware/toga/pull/4936), [call `on_change` once for each change to the text](https://github.com/beeware/toga/pull/4937), and [allow placeholders to be read and cleared](https://github.com/beeware/toga/pull/4934).
- We corrected windows on Toga's web backend, so they [report whether they're visible](https://github.com/beeware/toga/pull/4938), and [call their `on_show` and `on_hide` handlers](https://github.com/beeware/toga/pull/4940).
- We [ensured that a new `Selection` on the web starts with an item selected](https://github.com/beeware/toga/pull/4939).
- We ensured that [`Selection`](https://github.com/beeware/toga/pull/4917) and [`ScrollContainer`](https://github.com/beeware/toga/pull/4918) widgets have a unique ID on the page when running on the web.
- We [fixed an error when using the `enabled` property of a Toga Chart on macOS](https://github.com/beeware/toga-chart/pull/348).
- We [made Briefcase detect configuration changes that mean an app needs to be re-created](https://github.com/beeware/briefcase/pull/3165).
- We [added a `bundle_identifier` setting to Briefcase](https://github.com/beeware/briefcase/pull/3194). This allows an app to keep an existing app store listing that uses a different ID on each platform.
- We [added support for entitlements in iOS apps](https://github.com/beeware/briefcase/pull/3183), such as the one needed for push notifications.
- We [added support for configuring Google Play Services in Android apps](https://github.com/beeware/briefcase/pull/3182).
- We [added a cross-platform permission for notifications](https://github.com/beeware/briefcase/pull/3179).
- We increased Briefcase's [default minimum iOS version to 17.0](https://github.com/beeware/briefcase/pull/3151), and its [default Android target to API level 37](https://github.com/beeware/briefcase-android-gradle-template/pull/141).
- We [ensured that the default minimum OS version is enforced for iOS and macOS apps](https://github.com/beeware/briefcase/pull/3170) that don't define one.
- We [added a check that a support package matches the version of Python running Briefcase](https://github.com/beeware/briefcase/pull/3174).
- We [updated the default Flatpak runtimes for new projects](https://github.com/beeware/briefcase/pull/3184).
- We [improved how the server used by `briefcase run web` handles paths](https://github.com/beeware/briefcase/pull/3206), including percent-encoded paths and path fragments.
- We [corrected the cleanup of old log files in Windows apps](https://github.com/beeware/briefcase-windows-VisualStudio-template/pull/140).
- We switched to Google's mirror of Maven Central for Android downloads in [Briefcase](https://github.com/beeware/briefcase-android-gradle-template/pull/140), [`xbuild`](https://github.com/beeware/xbuild/pull/122), [`cibuildwheel`](https://github.com/pypa/cibuildwheel/pull/3081), and [CPython](https://github.com/python/cpython/pull/163391). This avoids the rate limits that were causing CI failures.
- We [added support for Python 3.16 to `xbuild`](https://github.com/beeware/xbuild/pull/125).
- We [added support for 32-bit ARM Android environments on Python 3.11 to `xbuild`](https://github.com/beeware/xbuild/pull/120).
- We [made it possible to run `pip` in an Android `xbuild` environment on Windows](https://github.com/beeware/xbuild/pull/119).
- We [improved how CPython's iOS testbed handles site packages](https://github.com/python/cpython/pull/162194), so that they can be found by sub-interpreters.
- We [added support for tvOS, watchOS, and visionOS to `packaging`](https://github.com/pypa/packaging/pull/1611).
- We [updated the BeeWare tutorial](https://github.com/beeware/beeware-tutorial/pull/99) to match the latest Briefcase project template, and the way Briefcase now selects mobile devices.
- We [added automated comments on issues and pull requests](https://github.com/beeware/.github/pull/418) that let contributors know when the team is away, or when a pull request has failed some basic checks.

Much of this work is due to the contributions of members of the BeeWare community. Thanks to <nospell>Akshat Lakhera ([@akshat-lakhera](https://github.com/akshat-lakhera)), [@emladjan](https://github.com/emladjan), Máté Gyöngyösi ([@gy-mate](https://github.com/gy-mate)), Hugo van Kemenade ([@hugovk](https://github.com/hugovk)), Joshua King ([@jkingok](https://github.com/jkingok)), Johanan Oppong Amoateng ([@JohananOppongAmoateng](https://github.com/JohananOppongAmoateng)), Maciej Zieliński ([@MaciejZiel](https://github.com/MaciejZiel)), Luis Palacios ([@moondial-pal](https://github.com/moondial-pal)), Matt Van Horn ([@mvanhorn](https://github.com/mvanhorn)), and Roshan Banisetti ([@Roshan1299](https://github.com/Roshan1299))</nospell> for their code and documentation contributions this month.

## What's next?

We'll be publishing our Q1 roadmap in a couple of weeks; however, we're expecting that it will be largely focused on Toga. There are several long-awaited navigation and mobile device features that we're hoping to look at - many of which already have PRs sitting in Toga's review queue.

This includes a new `DetailContainer` widget for [iOS](https://github.com/beeware/toga/pull/4952) and [Android](https://github.com/beeware/toga/pull/4954), which lets the user select an item from a list and see more about it on its own page. `DetailContainer` builds on the scaffolding work that we've been working on for almost a year, and will unlock the ability to finally add Table and Tree widgets on mobile. We're planning to add APIs for [scheduling alarms and notifications](https://github.com/beeware/toga/pull/4944), [receiving push messages](https://github.com/beeware/toga/pull/4951), and [selling in-app purchases](https://github.com/beeware/toga/pull/5008) on iOS and Android. We're also hoping to wrap up GTK4 support for Toga, as well as addressing a number of accessibility and display bugs that have been discovered in the process of building these other features.

## Want to get involved?

Want to get involved? We curate issues that should be approachable for first-time contributors to BeeWare. They're all relatively minor changes, but would provide a big improvement to the lives of BeeWare users:

- If you're interested in the tooling for deploying applications to various platforms, take a look at [Briefcase](https://github.com/beeware/briefcase/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).
- Or, if you're interested in GUI widgets, take a look at [Toga](https://github.com/beeware/toga/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).

These lists can also be filtered by platform - so you can find issues that are specific to your preferred operating system. Pick one of these tickets, drop a comment on the ticket to let others know you're looking at it, and try your hand at a PR! We have a [guide on setting up a Briefcase development environment](https://briefcase.beeware.org/en/latest/how-to/contribute/how/dev-environment/); but if you need any additional assistance or guidance, you can ask on the ticket, or join us on the [BeeWare Discord server](https://beeware.org/bee/chat/).
