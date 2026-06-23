# expo-enode-link-sdk

An Expo Module integration for Enode's Link SDK

This package wraps:

- Android: [`io.enode:linkkit:1.0.7`](https://central.sonatype.com/artifact/io.enode/linkkit)
- iOS: [`EnodeLinkKit 1.0.12`](https://github.com/enode/enode-link-ios)

See Enode's official docs at https://developers.enode.com/docs/link-sdks/introduction for the underlying SDK reference.

## Android

The Enode SDK requires Android SDK version 34+ and the minimum SDK 24+. It is required to add this to your app's `app.json` under `plugins`.

```json
"plugins": [
  [
    "expo-build-properties",
    {
      "android": {
        "minSdkVersion": 24,
        "compileSdkVersion": 34,
        "targetSdkVersion": 34,
        "buildToolsVersion": "34.0.0"
      }
    }
  ],
  // your other plugins, if any
]
```

If not already installed, you'll also need to install `expo-build-properties`

```
npx expo install expo-build-properties
```

### App theme

Enode's link sdk uses the MaterialComponents android app theme, `expo-enode-link-sdk` provides an expo plugin for setting the android app theme. Add the following to your `app.json`

```json
"plugins": [
    [
        "@youssefhenna/expo-enode-link-sdk", "Theme.MaterialComponents.DayNight.NoActionBar"
    ]
]
```

## IOS

The enode SDK uses bluetooth and therefore you need to add this in your app's `app.json` under `ios`.

```json
"ios": {
  "infoPlist": {
    "NSBluetoothAlwaysUsageDescription": "Our app requires Bluetooth to connect with energy devices, enabling efficient device management and enhanced user experience."
  },
  // your other ios configuration, if any
}
```

Additionally the Enode SDK requires iOS deployment target 14+. It is required to add this to your app's `app.json` under `plugins`.

```json
"plugins": [
  [
    "expo-build-properties",
    {
      "ios": {
        "deploymentTarget": "14.0"
      }
    }
  ],
  // your other plugins, if any
]
```

`EnodeLinkKit` is not published to the public CocoaPods trunk — it is distributed as a tagged git source by Enode. Because CocoaPods does not allow podspecs to declare an external `:git` source for their dependencies, your app's `Podfile` must explicitly pin it. The easiest way to do that with Expo is via the `extraPods` field of `expo-build-properties`:

```json
"plugins": [
  [
    "expo-build-properties",
    {
      "ios": {
        "deploymentTarget": "14.0",
        "extraPods": [
          {
            "name": "EnodeLinkKit",
            "git": "https://github.com/enode/enode-link-ios.git",
            "tag": "1.0.12"
          }
        ]
      }
    }
  ]
]
```

If you maintain your own `ios/Podfile` (for example in a bare workflow), add the equivalent line directly:

```ruby
pod 'EnodeLinkKit', :git => 'https://github.com/enode/enode-link-ios.git', :tag => '1.0.12'
```

This is the same plugin used in the Android config and not a separate one. The final config of this plugin should look something like this:

```json
"plugins": [
      [
        "expo-build-properties",
        {
          "android": {
            "minSdkVersion": 24,
            "compileSdkVersion": 34,
            "targetSdkVersion": 34,
            "buildToolsVersion": "34.0.0"
          },
          "ios": {
            "deploymentTarget": "14.0",
            "extraPods": [
              {
                "name": "EnodeLinkKit",
                "git": "https://github.com/enode/enode-link-ios.git",
                "tag": "1.0.12"
              }
            ]
          }
        }
      ]
    ]
```

## Usage

Install the package

```
npx expo install @youssefhenna/expo-enode-link-sdk
```

Import the package

```ts
import * as ExpoEnodeLinkSDK from "@youssefhenna/expo-enode-link-sdk";
```

Listen to the result events by:

```tsx
React.useEffect(() => {
  const resultListener = ExpoEnodeLinkSDK.listenToResult(
    (code, errorMessage) => {
      // Add your code here to handle the result
    },
  );
  return () => resultListener.remove();
}, []);
```

Launch/Show the Enode Link UI

```ts
ExpoEnodeLinkSDK.show("<YOUR_TOKEN_HERE>");
```
