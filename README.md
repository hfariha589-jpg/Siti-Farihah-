name: Build Android APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Kode
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.5'
          channel: 'stable'

      - name: Install Flet
        run: pip install flet==0.25.2 requests

      - name: Build APK
        run: flet build apk --project "HaiKuliah" --org "com.rafikha.haikuliah"

      - name: Upload File APK
        uses: actions/upload-artifact@v4
        with:
          name: HaiKuliah-Android-APK
          path: build/apk/*.apk
