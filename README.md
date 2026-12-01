# ZipView

ZipView turns a website ZIP into a working local preview on Ubuntu. It finds the website inside the archive, extracts a working copy, and starts a local server. You can watch build and server logs in the app and open the preview in your browser. Essentially Netlify but free and local.

## Download and install

The package targets **Ubuntu 24.04 or later on 64-bit Intel or AMD PCs** (`amd64`). Node.js and npm are bundled. APT installs system dependencies such as GTK, WebKitGTK, and PostgreSQL.

1. Download [zipview_1.3.2-1_amd64.deb](https://github.com/Elesde25/ZipView/releases/download/v1.3.2-1/zipview_1.3.2-1_amd64.deb) and [SHA256SUMS](https://github.com/Elesde25/ZipView/releases/download/v1.3.2-1/SHA256SUMS) to the same folder.
2. Open a terminal in that folder and run:

   ```bash
   sha256sum -c SHA256SUMS && sudo apt install ./zipview_1.3.2-1_amd64.deb
   ```

3. Open **Zipview** from your applications menu or run `zipview` as your regular user.

See [all releases](https://github.com/Elesde25/ZipView/releases) for downloads and release notes. The package revision `1.3.2-1` upgrades an existing `1.3.2` installation through APT.

## Preview a website

1. Choose **Import ZIP** or drag a local `.zip` file onto the window.
2. If the archive contains multiple websites, choose one from **Website root**.
3. Enable **I trust this ZIP** for projects you trust, then choose **Prepare & start**.
4. When the preview is ready, choose **Open preview**. Choose **Stop** to stop the preview and its managed database.

| Project | What the ZIP needs |
| --- | --- |
| Static HTML | An `index.html` file and its assets. |
| Vite | A `package.json` that declares Vite and defines a `build` script. |
| Next.js | A `package.json` that declares Next.js and defines `build` and `start` scripts. Development mode uses `dev`. |

Vite and Next.js projects may need internet access to install dependencies. Projects that use API keys or external services still need their own configuration. ZipView can also start a dedicated local PostgreSQL database for supported projects.

## Running trusted projects

Importing an archive does not execute its code. After you confirm trust and start a preview, project scripts run with your user permissions. ZipView does not sandbox them. Leave **Install scripts** off unless a trusted dependency requires its install hook.

ZipView stores imported projects and logs in `${XDG_DATA_HOME:-$HOME/.local/share}/zipview`. Removing an imported project deletes its working copy and managed database. Your original ZIP is kept.

## Troubleshooting and uninstalling

- To see startup messages, run `zipview` in a terminal. Project output is also saved to `projects/<id>/preview.log` inside ZipView’s data folder.
- For a blank or frozen window, try `WEBKIT_DISABLE_DMABUF_RENDERER=1 zipview`.
- To uninstall the app, run `sudo apt remove zipview`. Your user data remains on disk.
- To report a problem, [open a GitHub issue](https://github.com/Elesde25/ZipView/issues/new). Include your Ubuntu version, ZipView version, project type, and relevant log lines. Remove credentials before sharing logs.

ZipView is released under the [MIT License](LICENSE). The package includes bundled runtime license notices.
