# BarBoss — agent guide

BarBoss is a macOS menu bar manager (`LSUIElement` utility). On macOS 27 it hides chosen apps automatically; on macOS 14–26 it uses `⌘-drag` behind the BarBoss separator. Global hotkey `⌘⇧B`. It ships as a Developer ID signed, notarized DMG with Sparkle updates from `https://barboss.artsvit.com/appcast.xml`.

## Project map

- `BarBoss/`: the app. `BarBossVisibilityAgent/`: helper agent for hiding items.
- `project.yml`: XcodeGen spec for `BarBoss.xcodeproj` (bundle `com.barboss.app`, `SUFeedURL`).
- `landing/`: website, `appcast.xml`, and `BarBoss.dmg`. Cloudflare Worker `barboss-landing` (`wrangler.jsonc`, route `barboss.artsvit.com`).
- `script/build_and_run.sh`: Debug build and run. `scripts/build_dmg.sh`: signed, notarized DMG plus appcast. Icon and DMG background generators in `scripts/`.

## Commands

| Task | Command |
| --- | --- |
| Generate project | `xcodegen generate` |
| Build and run Debug | `./script/build_and_run.sh` |
| Release DMG + appcast | `./scripts/build_dmg.sh` |
| Deploy landing | `npx wrangler deploy` (only with the user's yes) |

## Rules

- Keep both menu bar modes working: macOS 27 per-app hiding and the macOS 14–26 separator mode. The deployment target is macOS 14.
- Do not add a floating bar UI back; it was removed on purpose.
- Never commit notarization credentials. `build_dmg.sh` uses the Keychain profile `BarBossNotarization`.
- A release changes `landing/appcast.xml` and `landing/BarBoss.dmg`. The site serves them after a landing deploy.

## Verify before handoff

- `git diff --check`, a Debug build, and a run. Check the menu bar items hide and reveal, the hotkey, hover reveal, and the Settings window.
- Ask the user to check the other macOS mode if you can test only one.

## Git and release

- Branch `main`. `origin` pushes to Gitea and GitHub (`gitea` is an extra remote). Release commits: "release: publish BarBoss <version>".
- Release with the `release` skill.

## Skills

- `build-and-run`: build, run, and check the app.
- `release`: build the notarized DMG, update the appcast, deploy the landing.
- `log-papercut`: record friction with docs, scripts, or skills in `.agents/papercuts.md`.

When the user gives a durable rule, add it to this file.
