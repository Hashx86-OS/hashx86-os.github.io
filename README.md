# Hashx86 website

Static website for [Hashx86 OS](https://github.com/Hashx86-OS/Hashx86-OS).

Site URL: https://hashx86-os.github.io/

## Project history

Migrated from [`docs/index.html`](https://github.com/sdmdg/Hashx86/blob/a197e7715f6b58c46a9c94cdc6a90ed560a50507/docs/index.html)
in the [legacy repository](https://github.com/sdmdg/Hashx86), at commit
`a197e7715f6b58c46a9c94cdc6a90ed560a50507`.
The original design, attribution, and external media links are preserved.
The site URL and development build commands have been updated for the
organization repositories. The original MIT license is included in `LICENSE`.

## Site instructions

The installation, build, and VirtualBox setup instructions in `index.html`
follow the [OS README](https://github.com/Hashx86-OS/Hashx86-OS#readme).

## Local preview

No build step or dependencies are required. From this directory, run:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Fonts, icons, and demonstration videos load from
external services and require an internet connection.

## GitHub Pages

After pushing these files, open **Settings → Pages**, select **Deploy from a
branch**, and choose **main** with **/ (root)** as the publishing source.
`index.html` is served from the repository root.

See [GitHub's publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
