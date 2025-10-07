To fix the "Oblivion Desktop is damaged and can't be opened" error on macOS, run the following command in Terminal:

`sudo spctl --master-disable`

`xattr -cr /Applications/Oblivion-Desktop.app`

## 🧩 Understanding `spctl --master-disable` and Why It’s Needed

macOS includes a built-in security feature called **Gatekeeper**, which only allows applications that are **code-signed and notarized by Apple** to run.  
Since **Oblivion Desktop is not signed or notarized**, macOS may prevent it from launching with an error such as:

> “Oblivion Desktop is damaged and can’t be opened.”

### 💡 Why the app isn’t signed

**Oblivion Desktop** is a **completely open-source project**, developed and maintained by a small community with **no funding, budget, or donations**.  
Because of this, we’re currently **unable to cover the annual costs** required for official **code signing and notarization** on macOS (and other platforms).  

However, despite not being signed, **Oblivion Desktop is built automatically using [GitHub Actions](https://github.com/features/actions)** — meaning each release is **compiled directly from the public source code** available in this repository.  
This ensures full transparency and confirms that **there are no hidden or malicious components** in the distributed binaries.

### 🛠️ Temporary workaround

To temporarily bypass macOS restrictions and allow Oblivion Desktop to open, you can disable Gatekeeper using:

```bash
sudo spctl --master-disable

In some cases, you may also need to clear extended attributes to remove quarantine flags:

```bash
xattr -cr /Applications/Oblivion-Desktop.app

After successfully opening Oblivion Desktop for the first time, you should re-enable Gatekeeper with:

```bash
sudo spctl --master-enable

### Important Security Note

Disabling Gatekeeper lowers your system’s security and allows any unsigned app to run — including potentially unsafe ones.
We strongly recommend only disabling it temporarily, and re-enabling it immediately after launching Oblivion Desktop.

Even though Oblivion Desktop is unsigned, it’s open-source, transparent, and safely built by GitHub Actions, so there’s no security concern in running it.

The related issue: [#206](https://github.com/bepass-org/oblivion-desktop/issues/206)