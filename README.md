# OllinOne Official Source

The Official Source: a list of App Packages the OllinOne Shop draws from.

Every App here has been reviewed by hand by the OllinOne team. An App arrives by promotion from the [Community Source](https://github.com/arthursyberg/ollinone-community-source), keeping the same `id`, and each new version is reviewed again before it is published here. A Hub that installed the App from the Community Source switches to this Source on its own once the App appears here, keeping its App Data.

The review also checks that every feature of the App works in a browser on any screen: a phone, a tablet, a monitor, or a TV with a computer plugged into it. An App that works only on some of them stays in the Community Source. The exact rule is under "Screens" in `docs/app-package.md` in the OllinOne repo.

## Layout

Every Hub clones this repository's default branch and lists one App Package per folder under `apps/`:

```
apps/<any folder name>/ollinone.yaml   the manifest
apps/<any folder name>/icon.png        the icon it names
apps/<any folder name>/screenshots/…   the screenshots it names
```

The manifest format is described in `docs/app-package.md` in the OllinOne repo. An App's `id` identifies it across versions and Sources: when an App is in both Sources, the Shop lists it once, as Official.
