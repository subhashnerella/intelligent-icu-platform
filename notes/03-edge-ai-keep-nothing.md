# Edge AI on ICU carts when the hospital says "keep nothing"

Our study's bedside carts are Windows PCs on wheels. Each has an RGB camera, a depth camera, a Bluetooth environmental sensor and a wrist accelerometer. The cart records in 5-minute segments and runs AI models on each one: face detection, facial action units for pain, and patient position. Then it sends the results to MongoDB.

Midway through the study, hospital IT set a hard rule: **patient data may not stay on the cart**. This note describes how the [recording system](https://github.com/subhashnerella/RealTimeSystem_I2CU-ADAPT) met that rule without losing data.

## Delete only after the result is safe

The new default, the *inference-only* storage mode, deletes each recording together with its AI result file, but only once MongoDB has confirmed it holds the result. Until then, nothing is deleted:

- While the cart can't reach MongoDB, recordings and results wait on the cart, and the upload is retried every 10 minutes.
- If the AI fails on a recording, the recording is deleted, because it will never have a result.
- An old recording with no result anywhere is kept and reported on the Settings page. It is never deleted silently.
- Every MongoDB record carries the storage mode it was saved under.

The ordering matters. "Delete, then upload" can lose data; "upload, confirm, then delete" can only be late.

## When data must be kept, encrypt everything

The other mode, *store and transfer*, keeps recordings until they are copied to the hospital's shared drive. In that mode every file kept on the cart is GPG-encrypted. A file is plain only while it is still being written or read:

- depth frames, until the AI has processed them
- an AI result, until it reaches MongoDB
- a sensor CSV, until its segment closes

A sweep every 10 minutes encrypts anything left behind, such as files from a crash. Raw video reaches the shared drive only over the hospital's wired network. If the cable is unplugged mid-copy, the rest is copied the next time it is plugged in.

## Patient identity

The cart knows which patient is in the bed. That record is protected at each step:

- **On disk**, it is encrypted with Windows DPAPI, so only that PC can read it.
- **In transit to MongoDB**, it is encrypted with AES-256-GCM, using a key shared by the carts and the monitoring dashboard.
- **On each AI result**, the cart attaches a keyed hash of the patient ID (`patient_ref`) instead of the ID itself. Results can still be grouped by patient, but the ID never appears in the results.

## Who can change the rules

Only admins can switch storage modes. The backend checks the Windows user signed in on the cart against MongoDB, so a direct API call can't bypass the check. While MongoDB is unreachable, nobody can switch. The mode also can't change mid-recording.

## Updating a fleet without interrupting care

The carts update themselves every night from tagged releases. A `/busy` endpoint reports whether anything is recording or still processing, and the updater waits for it to be idle. Releases marked `[force]` install even mid-recording, for urgent fixes. A `/version` endpoint reports the release and commit each cart is running.

The lesson: in a hospital, the hard requirements are often about data handling, not model accuracy. Write the order of operations down and make every step retryable. Then the safe outcome is also the default.
