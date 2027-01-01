# Contributing to Roomlet

Read [the repository instructions](AGENTS.md), [current evidence and known limits](README.md) and [the product contract](docs/specs/product.md) first. Keep each pull request focused on one change.

Read [the core contract](docs/specs/core-contract.md). Maintain explicit folder selection, metadata-only scanning, empty initial selection and immediate revalidation before each native Trash operation. Keep logical size, allocated estimates and measured capacity separate. Never exercise live filesystem or Trash behavior as an incidental check. Keep sealed release guides and prior evidence unchanged.

## Review checklist

- Describe a reproducible problem or an observable documentation improvement. Include expected and actual behavior, the platform and any relevant tool versions. Use fictional examples and remove private information.
- Check the diff with `git diff --check`. For [the offline exercise](docs/launch/index.html), open the HTML locally in a browser. Try a narrow and a wide viewport, keyboard navigation and the interaction below. Keep the example standalone and free of external requests.
- Select Sample.img and the Drafts copy of Cut.mov. Confirm 2,510 MB estimated on disk and 5,460 MB logical, then choose Keep all files and verify an empty selection.
- Follow the repository’s Storage Guard and authorization boundaries for native work. List the checks that ran and any that remain unverified. Keep historical evidence intact and separate browser checks from native results.

[MIT license](LICENSE)
