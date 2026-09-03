# User Guide

The application has three independent input modes. Every mode requires at least
two populated environments; the third is optional.

## Pasted or uploaded JSON

1. Paste JSON into Dev, QA, and/or Prod, or upload a JSON file.
2. Optionally select **Format** to pretty-print populated inputs.
3. Optionally enter comma-separated ignore field names.
4. Select **Compare**.

Only JSON fields are read. Blank environments are excluded. Changing source JSON
clears stale results and generated suggestions.

## API URLs

Enter HTTPS URLs for at least two environments and select **Fetch & Compare**.
This reads only URL fields. The web app fetches through `/api/proxy`; endpoints
must return valid JSON. See [[Security and Privacy]] for restrictions.

## cURL requests

Paste at least two commands and select **Import cURL & Compare**. Commands are
parsed into URL, method, headers, and body; they are never shell-executed.

```bash
curl --location 'https://api.example.com/orders' \
  --header 'Accept: application/json' \
  --header 'Authorization: Bearer TOKEN'
```

Supported methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `HEAD`.

Supported options include `-X`/`--request`, `-H`/`--header`, `-d` and the
`--data*` variants, `-G`/`--get`, `--url`, `-u`/`--user`, `-b`/`--cookie`,
`-A`/`--user-agent`, `-e`/`--referer`, location, compressed, and silent flags.
Unsupported options, multiple URLs, shell operators, and file bodies such as
`@payload.json` are rejected. Multiple data values are joined with `&`; `-G`
moves data into the query string.

## Ignore noisy fields

Enter comma-separated leaf field names:

```text
requestId, timestamp, updatedAt
```

A rule matches that name in any path segment. Ignoring `id` excludes both
`user.id` and `orders[0].id`; rules are not JSONPath and are case-sensitive.

**Generate Ignore Rules** examines `CHANGED` rows for volatile names/values,
noisy metadata areas, and repeated array paths. Review suggestions before use:
a dynamic-looking field can still be contractually important.

## Inspect and export

- Select a count to filter by diff type; **Show all** clears that filter.
- Path search is case-insensitive and combines with the type filter.
- Switch between the table and collapsible JSON tree.
- Tree colors are green (added), red (removed), amber (changed), and purple
  (type changed).
- Copy and JSON/Excel downloads export the complete, unfiltered result.
- **Reset** clears every mode, result, filter, upload, and pending request.

