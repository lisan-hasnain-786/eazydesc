A fix for the Mac app. The Windows app is unchanged, so its download is still 1.1.0.

## Fixed on Mac

- Closing Preferences or the API key window after opening it from the menu bar takes you back to the app you were in. Before, VoiceOver was left with no window.
- The arrow keys read the description and the answers by line, word and character.
- If an answer is cut short, EazyDesc says so.

## Downloads

- `EazyDesc-1.1.1-mac.zip`: macOS 14 or later, Apple silicon and Intel. Not notarized by Apple, so macOS blocks it the first time: open **System Settings > Privacy & Security** and choose **Open Anyway**. If you are replacing an earlier version, macOS may need the permissions granted again.
- `EazyDesc-1.1.0-windows-x64.zip`: Windows 10 or 11, 64-bit. If Windows warns, choose **More info**, then **Run anyway**.
- `SHA256SUMS.txt`: checksums.

Needs your own Claude API key from console.anthropic.com.

## What was checked

The automated Mac tests passed on a GitHub test Mac, and the built app opened there. Speech from VoiceOver was not checked by a person.
