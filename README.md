name: Build Social Account Check APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'social-account-check*.zip'
      - '.github/workflows/android.yml'

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 45

    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Java 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK packages
        run: |
          yes | sdkmanager --licenses >/dev/null
          sdkmanager "platform-tools" "platforms;android-36.1" "build-tools;36.0.0"

      - name: Extract Android project
        shell: bash
        run: |
          set -euo pipefail
          ZIP_PATH="$(find . -maxdepth 1 -type f -iname 'social-account-check*.zip' -print -quit)"
          if [[ -z "$ZIP_PATH" ]]; then
            echo "لم أجد ملف social-account-check ZIP في جذر المستودع. ارفع ملف المشروع ZIP بجانب هذا المجلد." >&2
            exit 1
          fi
          mkdir -p source
          unzip -q "$ZIP_PATH" -d source
          GRADLEW_PATH="$(find source -type f -name gradlew -print -quit)"
          if [[ -z "$GRADLEW_PATH" ]]; then
            echo "لم أجد gradlew داخل ملف ZIP. تأكد أنك رفعت مشروع Android الأصلي كاملاً." >&2
            exit 1
          fi
          PROJECT_DIR="$(dirname "$GRADLEW_PATH")"
          echo "PROJECT_DIR=$PROJECT_DIR" >> "$GITHUB_ENV"
          chmod +x "$GRADLEW_PATH"

      - name: Create temporary debug signing key
        run: |
          keytool -genkeypair -v \
            -keystore "$PROJECT_DIR/debug.keystore" \
            -storepass android \
            -alias androiddebugkey \
            -keypass android \
            -keyalg RSA \
            -keysize 2048 \
            -validity 10000 \
            -dname "CN=Android Debug,O=Android,C=US"

      - name: Build debug APK
        run: |
          cd "$PROJECT_DIR"
          ./gradlew --no-daemon --stacktrace :app:assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: Social-Account-Check-APK
          path: ${{ env.PROJECT_DIR }}/app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
          retention-days: 7
