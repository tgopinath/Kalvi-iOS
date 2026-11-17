# Kalvi for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://kalvi-learn.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar with Today, Maths, English, Science and World, back + centred title, haptics, Tamil labels); in Safari or any other browser it keeps its Kolam look. Kalvi is light-only, so the app is set to the light appearance.
Web app source: https://github.com/tgopinath/kalvi

<img src="screenshots/today.jpg" width="200" alt="Today"> <img src="screenshots/maths.jpg" width="200" alt="Maths"> <img src="screenshots/science.jpg" width="200" alt="Science"> <img src="screenshots/world.jpg" width="200" alt="World"> <img src="screenshots/tamil.jpg" width="200" alt="Maths in Tamil">

## Run it

```sh
xcodebuild -project *.xcodeproj -scheme $(basename *.xcodeproj .xcodeproj) \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/*.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` (another route) and `-KolamJS "<line>"` (runs once after loading, for screenshot set-up) on `simctl launch`.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).
