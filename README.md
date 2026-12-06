name: APK yig'ish

on:
  push:
    branches: [main, master]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true

      - name: Eng yangi arxivni ochish
        run: |
          ZIP=""; BEST=0
          for f in *.zip; do
            T=$(git log -1 --format=%ct -- "$f")
            if [ "${T:-0}" -gt "$BEST" ]; then BEST=$T; ZIP="$f"; fi
          done
          echo "Arxiv: $ZIP"
          unzip -q -o "$ZIP" -d /tmp/src
          SRC=$(dirname "$(find /tmp/src -name pubspec.yaml | head -n 1)")
          echo "SRC=$SRC" >> "$GITHUB_ENV"
          cp -r "$SRC/lib" "$SRC/pubspec.yaml" .

      - name: Doimiy imzo kalitini tiklash
        run: |
          if [ -f ci-signing/debug.keystore ]; then
            mkdir -p ~/.android
            cp ci-signing/debug.keystore ~/.android/debug.keystore
            echo "Saqlangan kalit ishlatiladi"
          else
            echo "Birinchi yig'ish: kalit yaratiladi va saqlanadi"
          fi

      - name: Android loyihasini yaratish va sozlash
        run: |
          flutter create . --org uz.fara --project-name yodla --platforms android
          rm -rf test
          python3 "$SRC/tools/patch_android.py" "$SRC"

      - name: Paketlarni yuklash
        run: flutter pub get

      - name: APK yig'ish
        run: flutter build apk --release

      - name: Releases bo'limiga joylash
        uses: softprops/action-gh-release@v2
        with:
          tag_name: v1.1.${{ github.run_number }}
          name: Yodla v1.1.${{ github.run_number }}
          files: build/app/outputs/flutter-apk/app-release.apk

      - name: Imzo kalitini repozitoriyada saqlash (faqat birinchi marta)
        run: |
          if [ ! -f ci-signing/debug.keystore ] && [ -f ~/.android/debug.keystore ]; then
            mkdir -p ci-signing
            cp ~/.android/debug.keystore ci-signing/debug.keystore
            git config user.name "github-actions"
            git config user.email "github-actions@users.noreply.github.com"
            git add ci-signing/debug.keystore
            git commit -m "Doimiy imzo kaliti [skip ci]"
            git push
          fi
