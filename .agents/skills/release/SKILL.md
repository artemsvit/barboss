---
name: release
description: Release BarBoss - bump the version, build the signed and notarized DMG and Sparkle appcast with scripts/build_dmg.sh, deploy the landing to barboss.artsvit.com, and check the live feed. Use when the user asks to release or publish BarBoss.
---

# Release BarBoss

## Steps

1. Agree the version and build with the user. Set them in `project.yml`, then `xcodegen generate`.
2. Build, sign, notarize, and write the appcast.
   Run: `./scripts/build_dmg.sh`
   Check: the script prints "Updated landing/appcast.xml and landing/BarBoss.dmg".
3. Check the DMG.
   Run: `xcrun stapler validate landing/BarBoss.dmg` and `git diff landing/appcast.xml`
   Check: stapled; the appcast has the new version with an EdDSA signature.
4. Get the user's yes, then deploy the landing.
   Run: `npx wrangler deploy`
5. Check the live feed.
   Run: `curl -fsS https://barboss.artsvit.com/appcast.xml | grep -m2 -i version`
   Check: the new version appears.
6. Commit as "release: publish BarBoss <version>" when the user asks.

## Error recovery

| Problem | Fix |
| --- | --- |
| Notarization fails | Check the Keychain profile `BarBossNotarization` exists (`xcrun notarytool history --keychain-profile BarBossNotarization`). |
| Sparkle says no update | The build number did not increase, or the appcast was not deployed. |
| Xcode not found | The script picks an Xcode; set `DEVELOPER_DIR` to a valid one. |
