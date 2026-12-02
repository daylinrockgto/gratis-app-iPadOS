# Gratis for iPad

This repo is a pointer. It holds no code and should not get any.

iPhone and iPad are one app on the App Store. A single build covers both, so the iPad cannot be a separate product. That app builds from the same Xcode project as the Apple TV app, a fork of `jellyfin/Swiftfin` whose `Swiftfin` scheme targets iPhone and iPad together. The code lives in `daylinrockgto/gratis-app-tvOS`.

## If you are Claude Code

- Do not create an Xcode project here.
- Do iPad work in `daylinrockgto/gratis-app-tvOS`, scheme `Swiftfin`.
- The plan and the brand rules are in the hub repo `daylinrockgto/gratis`. Read `docs/ARCHITECTURE.md` there for why the Apple apps share one repo.
- iPad work starts after the Apple TV app ships. It is milestone M7 in `docs/TVOS-ROADMAP.md`.
