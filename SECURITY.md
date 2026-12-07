# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub. Open this repository's **Security** tab and choose **Report a vulnerability**. Please don't open a public issue for a security problem.

You can expect an acknowledgement within a few days. This is a small project, so fixes are best effort. You'll be credited in the advisory unless you ask otherwise.

## Supported versions

Only the latest release in this repository is supported. Previews don't update themselves, so please check that you're on the newest version before reporting.

## Scope

In scope:

- A way for a web page to read, change or switch off AdGone's settings or filtering.
- A way for a web page to run code with the extension's permissions.
- Network requests that send anything about you or your browsing beyond what the [privacy policy](PRIVACY.md) describes.
- A downloaded file in this repository that doesn't match the source code published next to it.

Out of scope:

- An ad, tracker or site that isn't blocked. Please open a normal issue for that.
- Bugs in uBlock Origin itself that also happen without AdGone. Please report those to the [uBlock Origin project](https://github.com/gorhill/uBlock).
- Someone with access to your unlocked device or browser profile changing the extension.
