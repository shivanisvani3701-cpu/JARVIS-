name: Build APK
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Unzip project
        run: unzip -q Jarvis_Android_Project.zip
      - name: Add API key
        run: echo "GEMINI_API_KEY=${{ secrets.GEMINI_API_KEY }}" > Jarvis/local.properties
      - name: Build
        working-directory: Jarvis
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: Jarvis-APK
          path: Jarvis/app/build/outputs/apk/debug/app-debug.apk
