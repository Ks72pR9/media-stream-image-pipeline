# Deliver smaller creator images from a TypeScript service

The instructive part of this example is the delivery decision rather than any reusable wrapper. A creator posts an image, the service selects a streaming-friendly dimension set, and the output is written under a stable object key. Infrai places image processing and object storage behind one key and one base URL, which lets the entire workflow remain inside a single small Node service without cross-service reconciliation overhead.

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

I evaluated moving image processing into a separate worker and storing a second copy under a generated filename. That construction yields an operational boundary, yet it forces a Next.js-oriented workflow to track more state than a creator flow requires. The chosen path keeps the decision legible: dimension checks occur in `shouldResize`, the source is processed exactly once, and the optimized result is written to the caller's key, preserving an exactly-once asset record.

The one ordering constraint is that bucket creation must occur during startup or provisioning, prior to the first object operation. The code surfaces that setup explicitly instead of burying it in deployment documentation. A production application may invoke `deliver` from a route handler while retaining the same request schema and key convention, which keeps audit trails consistent.

## Verify the decision

The focused test enumerates both inputs and expected outcomes: `1280x720` is accepted for the delivery profile, whereas `2560x1440` is rejected. Execute it via:

```sh
npm test
```

`npm run typecheck` checks the typed service in isolation. The repository issues plain REST calls, so the request method, bearer header, envelope validation, and retry semantics are all visible at the call site, which suits our reconciliation and audit requirements.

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