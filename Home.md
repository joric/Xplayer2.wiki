Welcome to the Xplayer2 wiki!

## Building

I use WSL2 (Ubuntu) on Windows.

Fetch the repository as `git clone --recurse-submodules https://github.com/joric/Xplayer2.git`

```sh
sudo apt update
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

