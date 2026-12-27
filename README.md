## Kotoba - Advanced Japanese ##

Android store: [Kotoba](https://play.google.com/store/apps/details?id=ee.yutani.kotoba)

### Features ###

* 169 715 words and phrases
* 150 060 sample sentences (with furigana and English translation)

### Development ###

The whole project is licensed under GPLv2.

The database creation tools are in different repository called kotoba-data. These scripts have become too complex and are difficult to further optimize. Compiled databases should be placed in assets folder.

### Building the upgraded Android app ###

The app now targets Android 16 (API 36), with Android 4.4 (API 19) as
the minimum. The build uses Android Gradle Plugin 9.4.0, Gradle 9.6.0,
and JDK 17 or newer. Install Android SDK Platform 36 and Build Tools 36.0.0,
then set `ANDROID_HOME` or add `sdk.dir=/path/to/Android/Sdk` to the ignored
`local.properties` file.

The seven `kotoba-*.kdb` files must be present in `app/src/main/assets`.
They can be extracted directly from the `assets/` directory of the original
2.10 APK using a ZIP utility; decompilation is unnecessary. The build fails
early if a required database is missing. These large assets are Git-ignored.

For a signed development APK, run:

```sh
./gradlew :app:assembleDebug
```

The result is `app/build/outputs/apk/debug/app-debug.apk`.

For a signed release, create a private signing key with `keytool` (it prompts
for a password):

```sh
mkdir -p .signing
keytool -genkeypair -keystore .signing/kotoba-release.p12 -storetype PKCS12 \
  -alias kotoba -keyalg RSA -keysize 3072 -validity 10000 \
  -dname "CN=Kotoba Personal Build"
```

Create the ignored `release-signing.properties` file with these values,
using the password chosen above for both password fields:

```properties
storeFile=.signing/kotoba-release.p12
storePassword=YOUR_PASSWORD
keyAlias=kotoba
keyPassword=YOUR_PASSWORD
```

Then run:

```sh
./gradlew :app:assembleRelease :app:lintRelease
```

The signed APK is `app/build/outputs/apk/release/app-release.apk`.
Without signing properties, the release output is unsigned and cannot be
installed directly. If a signing key and configuration already exist, reuse
them instead of generating a new key. Back up `.signing/` and
`release-signing.properties` privately to keep future builds installable as
updates. Never commit signing keys or passwords.

Copy the signed APK to the phone, open it, and allow installation from the
file manager or browser when Android asks. This personal build has a different
signature from the original Play Store app. If that app is already installed,
Android will not accept this build as an update to it; preserve any existing
learning progress before uninstalling the original.

### Credits ###

* Obenkyo app - One of the best Japanese learning apps that gave me a lot of inspiration!
* JLPT vocabulary - From Tanos web site (http://www.tanos.co.uk/jlpt/skills/vocab/) - Creative Commons "BY" license
* Sentences - Tanaka corpus (http://www.edrdg.org/wiki/index.php/Tanaka_Corpus) - Creative Commons "BY" license
* Dictionary - JMdict (http://www.edrdg.org/edrdg/licence.html) - Creative Commons "BY-SA" license
