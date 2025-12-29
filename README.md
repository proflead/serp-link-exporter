# SERP Link Exporter

SERP Link Exporter is a simple Chrome extension that extracts links from Google Search results and copies them to your clipboard. It supports organic results, ads, or both. You can remove duplicate URLs, strip tracking parameters, and export in plain text, CSV, or Markdown.

## Why this extension

- Copy Google Search links fast.
- Separate organic results and ads.
- Clean URLs (remove utm_* and ad tracking).
- Works locally and does not send data.

## Features

- Extract organic result URLs.
- Extract ad URLs from top and bottom ad blocks.
- Output formats: plain text, CSV, Markdown.
- Options: remove duplicate URLs, remove tracking parameters.
- Shows result counts in the popup.

## How it works

The content script reads the Google Search results page DOM. It detects organic result blocks and ad containers, then sends the data to the popup UI. The popup formats and copies the results to your clipboard.

## Install (unpacked)

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the `serp-link-exporter` folder.

## Use

1. Open a Google Search results page (`https://www.google.* /search`).
2. Click the extension icon.
3. Choose what to include and the output format.
4. Click **Copy to Clipboard**.

## Output formats

Plain text:

```
https://example.com
https://another.com
```

CSV:

```
type,position,title,domain,url
organic,1,Example Title,example.com,https://example.com
ad,1,Ad Title,ads.com,https://ads.com
```

Markdown:

```
- [Example Title](https://example.com)
```

## URL cleaning rules

When “Remove tracking parameters” is on, these are removed:

- `utm_*`
- `gclid`
- `fbclid`
- `msclkid`

The base URL is preserved.

## Project structure

- `manifest.json`: Chrome extension manifest (MV3).
- `content.js`: Extracts organic and ad results from the page.
- `popup.html`, `popup.css`, `popup.js`: Popup UI and copy logic.
- `icons/`: Extension icons.

## Privacy

This extension runs only on Google Search pages. It does not send data, store data, or make network requests.

## Support

Created by [proflead.dev](https://proflead.dev).
Support the author: https://github.com/sponsors/proflead/
