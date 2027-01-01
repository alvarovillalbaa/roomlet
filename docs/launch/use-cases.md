# Five ways to use Roomlet

These are practical scenarios for the native design. Check the [README](../../README.md) for platform requirements and verified behavior. The [offline exercise](index.html) covers one concept independently.

## 1. Compare logical and allocated sizes

Sort a selected local folder by logical size, then by the on-disk estimate. A large sparse file may change position. Record both numbers before deciding whether the file deserves a closer look.

## 2. Review two cuts of a recording

Filter by the shared filename, compare the relative paths and select only the exact file under review. Inspect the selection and choose Keep Files if ownership is uncertain. File size alone cannot establish that two videos are duplicates.

## 3. Investigate an incomplete scan

If the operation was cancelled or bounded, treat the results as partial. Choose a smaller local subfolder and rescan before making a decision. A missing result gives no evidence that the file is absent.

## 4. Respond to a changed file

If a file changes after the scan, review the skipped or failed entry. Avoid reusing the stale list. Scan again and check the new metadata and location before selecting it again.

## 5. Check capacity after cleanup

Following an intentional Trash action, inspect individual outcomes and refresh the observed available space. Trash still occupies storage. Keep any later OS cleanup decision separate and avoid presenting file-size sums as reclaimed bytes.

[Product contract](../../docs/specs/product.md) · [Contributing](../../CONTRIBUTING.md) · [MIT](../../LICENSE)
