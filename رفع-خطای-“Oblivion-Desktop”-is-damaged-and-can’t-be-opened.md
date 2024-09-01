To fix the "Oblivion Desktop is damaged and can't be opened" error on macOS, run the following command in Terminal:

`sudo spctl --master-disable`

`xattr -cr /Applications/Oblivion-Desktop.app`

The related issue: https://github.com/bepass-org/oblivion-desktop/issues/206#issuecomment-2131312223