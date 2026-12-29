# TaxNestX downloads

TaxNestX prepares Canadian federal and Ontario income tax returns for your household, in plain questions,
and fills in CRA's official forms. Everything stays on your computer, in a file encrypted with your password.

This repository holds only the finished app and its signed updates. There is no source code here.

## Install (Mac with Apple silicon)

1. Open the latest release under **Releases** and download `TaxNestX-<version>-macos-arm64.dmg`.
2. Open the .dmg and drag **TaxNestX** into **Applications**.
3. Double-click TaxNestX. Until the app is notarized by Apple, macOS may say **"TaxNestX is damaged and can't be
   opened"**. The file isn't damaged: macOS blocks downloaded apps that aren't notarized. To open it anyway, run this
   once in Terminal, then double-click again:

   ```
   xattr -dr com.apple.quarantine /Applications/TaxNestX.app
   ```

## Updates

On the start screen, click **Check for updates** (or tick "Check when TaxNestX starts"). Updates are signed;
the app refuses any update whose signature doesn't match. Checking for updates sends no tax information.

TaxNestX isn't certified for NETFILE yet: print and mail your return, or enter the same numbers in
NETFILE-certified software.
