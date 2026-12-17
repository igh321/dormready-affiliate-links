# DormReady shopping links

The DormReady iOS app reads the [live manifest](https://igh321.github.io/dormready-affiliate-links/v2/manifest.json) to find the published shopping links.

## Reading a release

1. Read `affiliateRevision` and the file list from `v2/manifest.json`.
2. Fetch each category from `v2/releases/<affiliateRevision>/<filename>`.
3. Verify each file's byte count and SHA-256 digest against the manifest before using the release.

[Revision 24](v2/releases/24/) was the first release in this format. It contains 695 untagged offers in nine categories.

## Publishing updates

Generate and review each update with the DormReady release tools. Publish the new category files under a higher revision number and switch the manifest in the same approved commit. Keep previously published releases unchanged. After deployment, verify the live files against the reviewed release.

## License

These configurations are provided for use with the DormReady iOS app.
Affiliate links support the continued development of DormReady.
