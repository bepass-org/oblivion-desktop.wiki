To fix the "Oblivion Desktop is damaged and can't be opened" error on macOS, run the following command in Terminal:

`sudo spctl --master-disable`

`xattr -cr /Applications/Oblivion-Desktop.app`

The related issue: [#206](https://github.com/bepass-org/oblivion-desktop/issues/206)