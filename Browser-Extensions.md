# Browser Extensions

Firefox, Chrome, Edge, and Safari Web Extension source packages reproduce the
core workflow in a popup without a JavaScript build step.

## Store installation

- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/api-response-comparator/)
- [Chrome](https://chromewebstore.google.com/detail/api-response-comparator/fklnkeifmldmabcnncchkfnkgdbmjgen)
- [Edge](https://microsoftedge.microsoft.com/addons/detail/api-response-comparator/lagllcliimlaodacbjgliehjnfmffhjb)

## Load locally

**Chrome:** open `chrome://extensions`, enable Developer mode, select **Load
unpacked**, and choose `browser-extension/chrome`.

**Edge:** open `edge://extensions`, enable Developer mode, select **Load
unpacked**, and choose `browser-extension/edge`.

**Firefox:** open `about:debugging#/runtime/this-firefox`, select **Load Temporary
Add-on**, and choose `browser-extension/firefox/manifest.json`. It is removed
when Firefox restarts.

## Safari wrapper

On macOS, run from the repository root:

```bash
xcrun safari-web-extension-converter browser-extension/safari/web-extension \
  --project-location browser-extension/safari/xcode
```

Open the generated Xcode project, configure bundle IDs and signing, run the
containing app, and enable it in Safari. Archive in Xcode for distribution.

## Important differences

- Requests go directly from the extension to user-provided HTTPS targets.
- Drafts and preferences persist in extension-local storage.
- Extension Excel output is a dependency-free, Excel-compatible `.xls` table;
  the web app creates a styled workbook with ExcelJS.
- Reset also invalidates pending URL and cURL requests.

See [[Security and Privacy]] before using credentials or production payloads.

