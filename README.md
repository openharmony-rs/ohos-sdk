# OpenHarmony SDK mirror

The OpenHarmony SDK is available for download via links in the OpenHarmony release notes.
However, the speed of these downloads can often be too slow for use in CI environments.
Hence, this repository provides a mirror of the released OpenHarmony SDKs, allowing quick downloads
in Github actions.

## Split archives and SHA256

GitHub limits release assets to 2 GiB, so larger archives (notably
`ohos-sdk-windows_linux-public.tar.gz`) are split with `split -b 2GB`.
Reassemble the original archive with `cat` in volume order, then verify
**that concatenated file** against the matching `*.sha256` sidecar:

```bash
cat ohos-sdk-windows_linux-public.tar.gz.aa \
    ohos-sdk-windows_linux-public.tar.gz.ab \
    > ohos-sdk-windows_linux-public.tar.gz
echo "$(cat ohos-sdk-windows_linux-public.tar.gz.sha256) ohos-sdk-windows_linux-public.tar.gz" \
  | sha256sum --check
```

The sidecar contains only the hex digest of the original (concatenated)
archive — the same checksum published by Huawei and checked by
`download_sdk.sh`.

GitHub also shows a SHA256 next to every uploaded asset. For the sidecar
itself, that value is the hash of the checksum *file*, not of the archive.
On the [v6.1](https://github.com/openharmony-rs/ohos-sdk/releases/tag/v6.1)
release those two values are:

| What | SHA256 |
| --- | --- |
| Concatenated `ohos-sdk-windows_linux-public.tar.gz` (sidecar / Huawei) | `b833b75a64ee46bbd7880921abbb49b733ec5c8171b6684c9b524d57f624cee0` |
| GitHub digest of `ohos-sdk-windows_linux-public.tar.gz.sha256` | `a13fa920bb8a592e325ab13de3d91bda701e445d03cf295bda69eee5ee7cd3ad` |

Compare `sha256sum` of the concatenated archive to the first row (or use
the command above). The split volumes `.aa` / `.ab` have their own
per-file GitHub digests and are expected to match those, not the archive
hash.
