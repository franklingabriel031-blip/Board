name: APK
on: [push, workflow_dispatch]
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
          gradle-version: '8.9'
      - run: |
          unzip BoardCoachAI.zip
          cd BoardCoachAI
          curl -sSfL https://github.com/official-stockfish/Stockfish/releases/download/sf_17.1/stockfish-android-armv8.tar | tar -x
          mv stockfish/stockfish-android-armv8 app/src/main/jniLibs/arm64-v8a/libstockfish.so
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: BoardCoachAI-apk
          path: BoardCoachAI/app/build/outputs/apk/debug/app-debug.apk
