# LahmacunHolding F-Droid repository

This repository builds a signed F-Droid repository from APK assets attached to
published GitHub Releases and publishes it with GitHub Pages.

## One-time signing setup

1. On a trusted machine, create and securely back up a PKCS#12 keystore. Keep
   the passwords out of shell arguments so `keytool` prompts for them:

   ```sh
   keytool -genkeypair -v -keystore fdroid-keystore.p12 \
     -storetype PKCS12 -alias lahmacunholding -keyalg RSA -keysize 4096 \
     -validity 10000
   ```

   PKCS#12 uses the same password for the keystore and private key.
2. In **Settings → Secrets and variables → Actions**, create these repository
   secrets: `FDROID_KEYSTORE_BASE64` (the single-line Base64 encoding of the
   keystore), `FDROID_KEYSTORE_PASSWORD`, `FDROID_KEY_PASSWORD` (same value for
   this PKCS#12 keystore), and `FDROID_KEY_ALIAS` (`lahmacunholding`). Do not
   commit the keystore or its passwords. On Linux, produce the Base64 value
   with `base64 -w 0 fdroid-keystore.p12`.
3. Get the repository fingerprint with:

   ```sh
   keytool -list -v -keystore fdroid-keystore.p12 \
     -storetype PKCS12 -alias lahmacunholding
   ```

   Copy the `SHA256` fingerprint. The keystore signs only the F-Droid indexes;
   APK signatures from Releases are not changed.
4. Enable GitHub Pages with **GitHub Actions** as the build and deployment
   source, then run the **Build and publish F-Droid repository** workflow once.
   In F-Droid or Droid-ify, add
   `https://zlfysytn-eng.github.io/lahmacunholding-fdroid/repo` and verify the
   displayed signing fingerprint against the SHA-256 fingerprint above.