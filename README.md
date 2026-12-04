# Slow Reverb: Android app

App kholte hi phone ki saari audio files (10 second se lambi) list mein aa jati hain.
Kisi gaane par tap karo, wo slowed + reverb mein bajega.

- Speed slider: 0.50x se 1.00x (speed ke saath pitch bhi neeche jati hai)
- Reverb slider: 0 se 100%
- Presets: Normal, Slowed, Super slow
- Next/previous, seek bar

## APK kaise banayein (bina Android Studio ke, GitHub se muft)
1. github.com par account banao aur "New repository" banao.
2. "uploading an existing file" par click karke is folder ki SAARI files upload karo (.github folder bhi).
3. Repo mein "Actions" tab kholo. "Build APK" chalega, 3-5 minute lagenge.
4. Green tick aane par run kholo, neeche "Artifacts" mein SlowReverb-APK download karo.
5. Zip kholo, app-debug.apk phone par install karo ("Install unknown apps" allow karna parega).

## Android Studio se
Folder ko Android Studio mein Open karo, sync hone do, phir Build > Build APK(s).
