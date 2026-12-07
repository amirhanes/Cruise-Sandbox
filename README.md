# Cruise Sandbox 1.0
Independent offline Android simulation. No original game code, network permissions, real purchases or external overlays.

## Build on GitHub
Create a repository, extract this ZIP and upload its contents (including the hidden .github directory) to the repository root. Open Actions > Build sandbox APK > Run workflow. After a successful run, download the cruise-sandbox-apk artifact, extract it and install app-debug.apk. Android may request permission to install unknown apps. Debug signing is for testing only.

Local build: JDK 17, Gradle 8.9, Android SDK 35; run gradle assembleDebug.

## Manual acceptance tests
Toggle unlimited coins and buy an upgrade; toggle off and verify underlying balance. Toggle diamonds and verify display. Compare voyage progress at 1x and 10x. Toggle unlock all. Test both mock ad paths. Test mock premium with flag off and on. Toggle debug and MOD button. Close and reopen to check persistence. Reset and check defaults.

Not compiled or tested on a device in the authoring environment.
