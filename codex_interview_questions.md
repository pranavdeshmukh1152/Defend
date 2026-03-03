# DEFEND Interview Question Bank

## Product & System Architecture
- How would you describe DEFEND’s end-to-end user journey, from typing a message to the recipient seeing it, and where does fake-news detection slot into that flow?
- What motivated the split between on-device processing (TensorFlow Lite) and the Flask service, and how do latency, privacy, and model size constraints influence that decision?
- How does the app maintain functionality when the Flask classifier is unreachable, and what user experience should we fall back to in that case?
- Why was Firebase Firestore chosen over Realtime Database or a self-hosted backend, and how do its document structures map to chats and users?
- How do you reason about scalability when each one-to-one chat thread is stored in a collection named by concatenated sorted UIDs?

## Android Client Architecture & UX
- What responsibilities are concentrated in `UserChats` versus `ChatsDashboardActivity`, and how could you modularize them for better testability?
- How does the RecyclerView adapter in `UserChats` decide whether to render outgoing or incoming bubbles, and what happens if the local UID is missing?
- Can you outline how contacts are ingested (`ContactsActivity`) and matched to registered users, and what assumptions (e.g., `+91` country code) are baked in?
- Why does the launcher activity point to `ExampleActivity` in `AndroidManifest.xml`, and what risks does that pose for production builds?
- How are runtime permissions for contacts handled across Android versions, and what is the UX if a user permanently denies the permission?

## Machine Learning Pipeline
- What preprocessing steps run on-device before inference (tokenization, padding to length 10), and how do you handle out-of-vocabulary tokens?
- How is `mapping.txt` maintained, and what happens when the vocabulary drifts because new slang or proper nouns enter conversations?
- What does the local TFLite model (`ml/nmodel.tflite`) output, and why is its tensor serialized as a plain `Arrays.toString()` before being sent to the server?
- The Flask model expects input reshaped to `(1, 10, 50)`—what does each dimension represent, and how do we guarantee the second stage stays compatible with the on-device encoder?
- How are the six floating-point flags returned by `/get_flags` interpreted in the Android client, and where would you enforce thresholds or user-facing actions based on them?

## Security & Privacy
- Walk through how RSA keys are generated (`RSAKeyPairGenerator`) and stored (`Utils.saveKeysToSP`); what are the implications of storing 1024-bit keys in SharedPreferences?
- Why is asymmetric encryption chosen for message payloads, and would you consider a hybrid RSA + AES scheme for longer texts?
- Outgoing messages cache plaintext in `SharedPreferences` via `Utils.putMessage`; what are the privacy risks if the device is compromised, and how could they be mitigated?
- How does the app ensure that public keys are authentic and not tampered with when retrieved from Firestore?
- What threat model do we assume for the Flask API traffic, given that Retrofit targets an HTTP (not HTTPS) endpoint on a LAN IP?
- How is end-to-end encryption enforced across the Android client and Firestore, from key distribution to message decryption on the recipient’s device?
- What gaps currently exist in the end-to-end encryption story (e.g., plaintext caching, key rotation, attachments), and how would you shore them up for a production launch?

## Backend Flask Service
- What role does `app.py` play once it receives the encoded tensor string, and how does it sanitize or validate that payload before inference?
- Why is the model loaded globally at module import time, and how does that interact with Gunicorn workers specified in `Procfile`?
- How would you extend `/get_flags` to return structured JSON (e.g., labels plus confidence) instead of a space-delimited string, and what Android changes would follow?
- What monitoring or logging would you add on the Flask side to detect malformed requests or model drift?
- How do you plan to secure the `/get_flags` endpoint against unauthorized use or abuse, especially if it gets exposed beyond a trusted network?

## Data Modeling & Firestore
- How are user documents structured (UID, phone, public key, chats array), and what invariants need to hold for chat initiation to succeed?
- Describe how messages are ordered (via `Comparable<Message>` using `Date`) and how Firestore snapshot listeners keep RecyclerView updates in sync.
- FieldValue `arrayUnion` is used to append receiver IDs to the sender’s `chats` list—what happens when two users start chatting simultaneously, and are there race conditions?
- Where and how would you persist delivery/read receipts (`Transaction` model) if you were to activate that feature?
- How does the app ensure indexes exist for queries like `whereEqualTo("phoneNo", phoneNumber)`, and what happens to cold-start latency if they do not?

## Networking & Reliability
- Retrofit currently posts a raw string body; would you consider a typed request object, and how might that help with future versioning?
- What retry or timeout strategy should be applied to the `/get_flags` call, and how would you surface failures to the user?
- How does the app behave when Firestore listeners fail or return cached data because the device is offline?
- What is the impact of enabling `android:usesCleartextTraffic="true"` in `AndroidManifest.xml`, and how would you transition to HTTPS without breaking local development?
- How would you instrument networking (both Retrofit and Firestore) to diagnose latency spikes or errors in the field?

## Testing & Quality
- What unit tests would you write for `preprocessText` to ensure padding, token lookups, and edge cases (emoji, punctuation) behave as expected?
- How can you mock RSA encryption/decryption flows for instrumentation tests without exposing real keys?
- Which parts of the pipeline are currently difficult to test automatically, and how would you refactor to make them more testable?
- What load or stress testing would you run on the Flask model to estimate throughput before deploying to production?
- How would you validate that Firestore security rules align with the app’s expectations about who can read/write which chat documents?

## Deployment & Ops
- How is the Flask service packaged for production (Gunicorn via `Procfile`), and what environment variables or secrets does it depend on?
- What CI/CD pipeline would you design for the Android module, particularly around signing, versioning, and distributing to testers?
- How would you ship updates to the TFLite model (`ml/nmodel.tflite`) without forcing a full app upgrade?
- If you containerize the Flask app, what base image and runtime optimizations would you apply to keep cold starts low?
- How would you monitor model compatibility so that a newly deployed server model stays in sync with the encoder version baked into the APK?

## Future Work & Trade-offs
- What would it take to add group chats, and how would the data model and encryption strategy change?
- How could you provide transparency to users about why a message was flagged, given only numerical outputs from the classifier?
- If you internationalize beyond `+91` phone numbers, where in the codebase would you need to adjust normalization, display, and server data?
- What edge cases around message length, attachments, or Unicode scripts could break the current tokenization and encryption pipeline?
- How would you architect a moderation appeals workflow where flagged messages can be reviewed without exposing raw plaintext to the server?
