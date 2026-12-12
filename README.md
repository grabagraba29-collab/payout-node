# Payout release check (Node liveness, JavaScript)

A small Node liveness project (JavaScript) for this. Confirms the person before a large payout is released.

A selfie is matched against the account photo and the payout is held until it passes.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Running it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Worth knowing

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

If the scores look strange, the SDK docs are the place to start.
