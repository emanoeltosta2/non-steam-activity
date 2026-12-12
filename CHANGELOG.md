# Changelog

## 1.0.5

- Treat a missing `config/stplug-in` folder as an empty Lua Tools library instead of a plugin error. This is expected after a clean Steam installation before Lua Tools adds a game.

## 1.0.4

- Allow five minutes for Steam to launch the Lua Tools game before the activity monitor times out.

## 1.0.3

- Copy cached Steam artwork to the hidden monitor shortcut before launch.
- Recognize `library_capsule` cache filenames and bound Steam artwork API work.

## 1.0.2

- Preserve immediate game launching while activity-monitor setup runs independently.
- Skip Steam artwork URL methods unavailable in newer Steam clients.
- Keep artwork application asynchronous and bounded.

## 1.0.0

- Respect the original game's Steam Private setting before creating or starting its activity helper.
- Stop only the helper when a running game becomes private; preserve normal Steam and desktop-shortcut game launches.
- Omit activity until Steam's private-app list is available, and recheck privacy after asynchronous launch preparation.
- Continue privacy enforcement during backend errors and ignore completion of replaced monitor sessions.
- Add seven privacy regression tests (14 tests total). Built against the installed Steam client's private-app query observer and BIsAppPrivate API; live profile behavior still requires verification in Steam.

## 0.4.9

- Fix detection when Lua Tools has exactly one game: accept the numeric AppID produced by JSON parsing the backend response.
- Use the typed Millennium backend call so the compiler supplies the plugin name.
- Remove the unnecessary override of `RunGame.toString()` so the launch wrapper remains inspectable.
- Include the compiled frontend in the repository and installation archives.
- Pin development dependencies and use `npm ci` to preserve the working compiler versions.
- Add AppID regression tests, Windows packaging, SHA-256 checksums and a GitHub validation workflow.
- Document the distinction between a missing compiled plugin and a Steam interface running without Millennium.

Validation: seven AppID regression cases passed; the frontend compiled successfully. On Windows with Millennium 3.4.1, Iron Blight launched with the helper process, and the user confirmed that the non-Steam activity appeared. Desktop shortcut launching and unusual game launchers were not revalidated for this release.

Publication check: Windows Defender quarantined an earlier compiled candidate as `Trojan:Script/Ulthar.A!ml`. After removing the unnecessary function-string override and rebuilding, a custom scan of the new frontend reported no threats with real-time protection enabled (security intelligence 1.459.133.0). This is a result for that file and scanner version, not a guarantee against future detections. The earlier candidate was not published as a release.
