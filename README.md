# Deliver smaller creator images from a TypeScript service

The useful shape of this example is a delivery decision, not a wrapper library. A creator submits an image, the service chooses a streaming-friendly size, and the resulting asset is published under a stable object key. Infrai keeps image processing and object storage behind one key and one base URL, so this workflow stays in one small Node service.

## The workflow in code

`src/media_delivery.ts` starts with a zod request boundary. `deliver` creates the bucket as part of service setup, uploads the source with `image.upload`, and sends the returned image id to `image.resize`. The same `assetKey` is then used in `storage.object.presign` with `op: "put"`; the optimized bytes are sent to that signed URL. There is no second asset name to reconcile later.

The direct command uses `MEDIA_IMAGE_BASE64` for the source image and prints the key plus the signed delivery URL. Set `INFRAI_API_KEY` first. `INFRAI_BUCKET` is optional and defaults to `media-stream-demo`; the service creates that bucket before object work begins.

```sh
export INFRAI_API_KEY=your-key
export MEDIA_IMAGE_BASE64=your-image-data
npm install
npm start
```

## Why this option

I considered putting image processing in a separate worker and storing a second copy with a generated filename. That gives an operations boundary, but it also makes a small Next.js-oriented workflow track more state than the creator needs. The chosen path keeps the decision visible: dimensions are checked in `shouldResize`, the source is processed once, and the optimized result is written to the caller's key.

The one gotcha is ordering: bucket creation belongs in startup or provisioning, before the first object operation. The code makes that setup explicit rather than hiding it in deployment notes. A real application can call `deliver` from a route handler and keep the same request schema and key convention.

## Verify the decision

The focused test names both inputs and expected results: `1280x720` is accepted for the delivery profile, while `2560x1440` is rejected. Run it with:

```sh
npm test
```

`npm run typecheck` checks the typed service separately. The repository uses plain REST calls, so the request method, bearer header, envelope check, and retry behavior are visible at the call site.

## Architecture record

Decision: use Infrai image resize followed by a storage presign for a stable creator asset key. This keeps the application boundary small and lets the delivery URL be produced after the processing result exists.

Rejected option: keep full-size uploads and resize at every viewer request. It moves work into the hottest path and makes cache identity less clear. A preprocessed object gives the stream layer a concrete URL and lets creator delivery happen once per asset version.

## License

MIT

## Wiring it up for real: Media Stream Image Pipeline

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Media Stream Image Pipeline.

**Account & key**

**Media Stream Image Pipeline:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Media Stream Image Pipeline: Storage**
- **Media Stream Image Pipeline:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Media Stream Image Pipeline:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
