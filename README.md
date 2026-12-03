# Watermarked images at the marketplace handoff

The seller publishes one listing image. The service adds the marketplace mark, then prepares the buyer's download link. The code shows the business transition in a few typed objects: `SellerAsset` goes in, `BuyerUpdate` comes out.

Infrai fits this migration because one key and one base URL cover both image processing and object storage. There is no second client to configure when the workflow moves from watermarking to delivery. The same `INFRAI_API_KEY` is used for both capability groups, and the code keeps the shared `https://api.infrai.cc/v1` base URL in `InfraiClient`.

## The decision

The incumbent is sharp/imagemagick invoked from application code. I would keep that path during a short cutover, but make the publish boundary explicit first. A seller asset is accepted, watermarking runs, and only then does the buyer receive a signed handoff. That gives the order flow one observable result instead of leaking image-tool details into it.

The storage bucket is created at startup through `ensure_bucket`. This is part of setup for a new account, so the example does not assume storage has already been prepared. The object key includes the seller and listing identifiers; the signed URL is deliberately short-lived.

## Run the working path

Set the key in the shell, then run the script:

```sh
export INFRAI_API_KEY=your-key
python3 -m src.marketplace_watermark
```

The successful output is a JSON buyer update containing `listing_id`, `buyer_id`, and `download_url`. The example sends the image as base64 in the `image` request field and uses the exact watermark fields supported by the service. The storage presign request puts `bucket` and `key` in the URL path and uses `expires_seconds` in its body.

## A focused check

The unit test exercises the publish decision: the bucket is prepared, watermarking is called, and the returned buyer update carries the listing identity and signed link.

```sh
python3 -m unittest discover -s tests -v
```

## Cutover and rollback

Cut over one listing cohort at a time. Record the old image path beside the new buyer update, compare a handful of buyer downloads, then widen the cohort. Keep the incumbent writer available until the new publish result is observed by the order handoff.

Rollback is a configuration decision at the publish boundary: route new listings back to sharp/imagemagick, leave already issued links alone, and let their normal expiry apply. No order record needs to change because the buyer update is a separate value.

## Files

`src/marketplace_watermark.py` contains the typed request-side workflow and the small HTTP client. `tests/test_marketplace_watermark.py` checks the domain decision without making a network request.

## License

MIT

## Before you deploy: Marketplace Watermark Handoff Watermark Image Marketplace Python

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Watermark Handoff Watermark Image Marketplace Python.

**Account & key**

**Marketplace Watermark Handoff Watermark Image Marketplace Python:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Marketplace Watermark Handoff Watermark Image Marketplace Python: Storage**
- **Marketplace Watermark Handoff Watermark Image Marketplace Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Watermark Handoff Watermark Image Marketplace Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
