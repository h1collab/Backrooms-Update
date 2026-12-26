# Backrooms Update — infrastructure test

**TEST ONLY. NO PRODUCTION UPDATE.** This is a standalone static infrastructure verification repository, not the game source repository and not an application distribution channel.

- Stable status: [version.json](version.json) and [stable channel](channels/stable/version.json). Production update and client activation are disabled.
- Separate [test metadata](channels/test/version.json), [detached test signature](channels/test/version.sig), [test public key](channels/test/test-public.pem) and [synthetic JSON fixture](channels/test/fixture.json). The fixture was newly authored for transport/integrity testing; it is not game content and is never applicable to a real game build.
- The initial test uses static Pages files, not a published GitHub Release. No APK, executable code, game assets, player data, production signing material, credentials or automatic updater client are hosted here.

The test signature covers exact raw UTF-8 bytes of the test metadata. Verify against the separate test-only public key, then verify the fixture's byte count and SHA-256. Do not trust the key as a production authority or accept an expired manifest. A valid test signature does not authorize an update to any game.
