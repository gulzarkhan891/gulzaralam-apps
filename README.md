# GulzarAlam tools

[Open the web app](https://gulzaralam.com/) · [Install on mobile or desktop](https://gulzaralam.com/apps/) · [Developer API](https://gulzaralam.com/developers/)

This repository contains build scripts for the Android and Windows browser companions and language resources for the web app. The public web app opens in English. The language menu also supports Urdu, Hindi, Arabic and Spanish.

## Try a two-page PDF exercise

1. Download the [workshop sheet](https://gulzaralam.com/samples/workshop.pdf) and [pattern sheet](https://gulzaralam.com/samples/patterns.pdf).
2. Open [Merge PDF](https://gulzaralam.com/merge-pdf/) and select both sheets. Put the workshop first.
3. Save the result. Open it in a PDF viewer and check that it has two pages.
4. To make your own worksheet, use [PDF Forms](https://gulzaralam.com/pdf-forms/) to add a name field and a checkbox. Test a saved copy before sharing it.

## Run the same check in a browser module

```js
import { merge, pageCount } from 'https://gulzaralam.com/api/v1/pdf.mjs'

async function combine(firstFile, secondFile) {
  const bytes = await merge([firstFile, secondFile])
  const pages = await pageCount(bytes)
  return { pages, pdf: new Blob([bytes], { type: 'application/pdf' }) }
}
```

Pass two File objects selected in your page. The module processes the documents locally. The [tool catalogue](https://gulzaralam.com/api/v1/tools.json) lists website links. It does not receive files. See the [live example](https://gulzaralam.com/developers/) for download handling and page selection.

## Installation and builds

For daily use, install from your browser. The [preview release](https://github.com/gulzarkhan891/gulzaralam-apps/releases/tag/preview-1) includes checksums. The Android launcher uses a temporary signing key and the Windows launcher is unsigned. Both require a browser.

Language files are machine-generated from public interface text. To report a translation problem, include the page URL, language and label. Keep personal documents and form entries out of public issues.
