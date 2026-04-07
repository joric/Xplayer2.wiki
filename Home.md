Welcome to the Xplayer2 wiki! This is about [XPlayer2](https://github.com/Xandir150/Xplayer2/) fork for Android TV. I use it with RayNeo Pocket TV and VITURE One Lite.

* Related Issue: https://github.com/Xandir150/Xplayer2/issues/8
* Staging tree: https://github.com/joric/Xplayer2/tree/android-tv
* Binary releases: https://github.com/joric/Xplayer2/releases

## Other players

XPlayer2 is essentially the only good open-source Android player with OU-SBS conversion. There are other players worth noticing: [DDDPlayer](https://github.com/usmanec/dddplayer) (Cardboard VR), [DiME 3D Player](https://dime-3d-player.ru.uptodown.com/android) (closed source), [VaR's VR Video Player](https://play.google.com/store/apps/details?id=com.abg.VRVideoPlayer) (rather old), [iPlay VR Player](https://play.google.com/store/apps/details?id=com.panagola.app.iplay).

## Pictures

![xplayer2](https://github.com/user-attachments/assets/3fa3f630-3b8c-4182-b0cc-233d9388af0e)
<br>_Besides OU-SBS conversion, XPlayer2 also supports outer-clipped letterbox OU videos (Shift button to fix the image)._

## TODO

* Use exclusively Leanback views maybe? Pretty sure you can navigate between views without keycode handlers.

## Building

I use WSL2 (Ubuntu) on Windows. Real Windows has multiple issues with gradle and backslashes in paths.

```sh
wsl --install -d Ubuntu --location E:\WSL\Ubuntu
sudo apt update
git clone --recurse-submodules https://github.com/joric/Xplayer2.git
mkdir -p ~/Android/cmdline-tool
wget https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip
sudo apt install unzip
unzip commandlinetools-linux-*.zip -d cmdline-tools
mv cmdline-tools/cmdline-tools cmdline-tools/latest
echo 'export ANDROID_HOME=$HOME/Android' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator' >> ~/.bashrc
source ~/.bashrc 
sudo apt install openjdk-17-jdk -y
sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0" "ndk;27.0.12077973" "emulator"
sdkmanager --licenses
cd ~/Xplayer2/
code .
./gradlew :app:assembleDebug --stacktrace
```

Use emulator on Windows from Android Studo -> More Actions -> Virtual Device Manager -> Create Device -> Google TV (Android 12).
Add to wslconfig:
```sh
[wsl2]
networkingMode=mirrored
```
Then apk install [apk] will install and run on windows simulator.

`code.` in WSL prompt installs VS Studio. Then install Android Launcher and use Ctrl+Shift+P, Run & Stream Logs.

To build using Github actions you would need secrets (you don't need a Play Store account).
```
ANDROID_KEYSTORE_BASE64
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD
```

To generate a key:
`keytool -genkey -v -keystore my-release-keystore.jks -alias key-alias -keyalg RSA -keysize 2048 -validity 100000`

Then Base64 it with `base64 -w0 my-release-keystore.jks` and use as BASE64 secret.
Keystore and key passwords are matching. key alias is in keytool parameters.
Then use repository settings to add secrets. Then just git tag v1.0.6-dev && git push origin --tags.

## VITURE

VITURE SDK supports 2D/3D switching. You don't have to download the latest one, 1.0.1 seems buggy, 1.0.7 is good:

* https://static.viture.dev/external-file/sdk/viture_android_sdk_v1.0.7.tar.xz (direct link)
* https://first.viture.com/developer/viture-sdk-for-android (old SDK)
* https://www.viture.com/developer (new SDK, wants email)

Read the documentation on how to implement 2D/3D switching in your project. It's pretty easy. The call you want is:

```java
        binding.switch3d.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton compoundButton, boolean b) {
                if (mSdkInitSuccess == Constants.ERROR_INIT_SUCCESS) {
                    mArManager.set3D(b);
                }
            }
        });
```