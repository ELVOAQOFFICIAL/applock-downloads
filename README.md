<img src="images/icon.png" width="72" alt="">

# AppLock

AppLock covers the apps you choose until you verify with Touch ID, Windows Hello or a passcode. Everything else on your computer stays open.

**[Website](https://applock.elvoaq.com)** · **[Download for Mac](https://github.com/ELVOAQOFFICIAL/applock-downloads/releases/latest/download/AppLock.dmg)** · **[Download for Windows](https://github.com/ELVOAQOFFICIAL/applock-downloads/releases/latest/download/AppLock.exe)** · [All versions](https://github.com/ELVOAQOFFICIAL/applock-downloads/releases)

![Calendar on a Mac, locked by AppLock](images/mac-locked.jpg)

## What it does

- **Protects the apps you pick.** Add an app from a list and switch its protection on or off.
- **Locks each app on its own terms:** every time you leave it, after one minute to one hour without use, or only when you lock it yourself.
- **Locks at once** from the menu bar (Mac), the notification area (Windows), or with a shortcut that works in every app: **Shift+Command+L** on a Mac, **Windows+Shift+L** on Windows.
- **Hides the whole window.** There is no blurred version to guess from. Clicks and typing do not reach a locked app, and opening it from the Dock or the taskbar brings up the lock.
- **Keeps the window a window.** You can move, resize, minimize or close a locked window without unlocking it.
- **Verifies through your system.** Touch ID or your Mac password on a Mac; face, fingerprint or PIN with Windows Hello. A passcode is an optional second way in.
- **Locks itself, too (Mac).** Give AppLock a settings password of its own, so that nobody else can open it, change what is protected or quit it. The password for your apps does not open AppLock, and the other way round.
- **Follows your system's light or dark appearance,** or the one you choose.

![AppLock's list of applications on a Mac](images/mac-applications.jpg)

![The page that decides who can open AppLock itself](images/mac-access.jpg)

![AppLock's list of applications on Windows](images/windows-applications.png)

## Price

On a Mac, AppLock is free for up to five applications, with every feature. A license removes the limit. It is one payment, not a subscription. The [website](https://applock.elvoaq.com/#license) says what it costs and whether it is on sale already; until it is, there is no limit. AppLock for Windows is free without a limit.

## Requirements

| | |
|---|---|
| **Mac** | macOS 14 or newer, Apple silicon (M1 or later) |
| **Windows** | Windows 11, 64-bit |

## First start

AppLock is not signed with paid developer certificates yet, so your system may warn you. Only continue with files from this page or from [applock.elvoaq.com](https://applock.elvoaq.com). Each release lists the checksums of its files.

**Mac**

1. Open `AppLock.dmg` and drag AppLock to Applications.
2. Try to open AppLock once, then go to System Settings, Privacy & Security, and choose **Open Anyway**.
3. Allow AppLock under Accessibility. It uses this to move, resize and close locked windows, and to have the cover ready before you switch to a locked app. Locking works without it.

**Windows**

1. Save `AppLock.exe` where you want to keep it. There is no installer.
2. Open it. If Windows warns you, choose **More info**, then **Run anyway**.
3. Set up Windows Hello or an AppLock passcode under Security. Without one of them there would be no way to unlock, so AppLock does not lock anything yet.

## Privacy

- macOS and Windows do the verification. AppLock only learns whether it succeeded and never receives your fingerprint, face, PIN or password.
- There is no account, and AppLock sends no usage data. On a Mac it goes online only for the license: to read the price near the free limit, and once to check a key you enter.
- If you set a passcode or a settings password, only a salted hash of it is stored, on your computer.

## What it cannot do

AppLock is for a computer that other people sit at, or that you walk away from. It works while it is running, in your own session.

- It does not encrypt files. Someone with technical knowledge and access to your account can end AppLock or remove its files, which also removes the settings password. Keep using a login password and disk encryption.
- On a Mac, an app in full screen stays covered, but Mission Control can show a small picture of it.
- On Windows, AppLock cannot fully control programs that run as administrator.

## Feedback and help

Problems, suggestions and any other feedback are welcome.

- **[Problem](https://github.com/ELVOAQOFFICIAL/applock-downloads/issues/new?template=problem.yml)**
- **[Request](https://github.com/ELVOAQOFFICIAL/applock-downloads/issues/new?template=suggestion.yml)**
- **[Comment](https://github.com/ELVOAQOFFICIAL/applock-downloads/issues/new?template=experience.yml)**
- [View all entries](https://github.com/ELVOAQOFFICIAL/applock-downloads/issues?q=is%3Aissue)

These are public and need a GitHub account. Without one, for private matters, and for security problems, write to [support@elvoaq.com](mailto:support@elvoaq.com) or use the [form on the website](https://applock.elvoaq.com/#feedback). AppLock is made by [ELVOAQ](https://elvoaq.com).
