<p align="center">
  <img src="assets/banner.png" alt="Esperanta Klavaro: an Esperanto keyboard for iOS" width="100%">
</p>

# Esperanta Klavaro

An Xcode project for an Esperanto keyboard on iOS: a custom keyboard extension that would type the letters ĉ, ĝ, ĥ, ĵ, ŝ and ŭ.

> This is an early scaffold and is archived. The keyboard extension is still the Xcode template (`KeyboardViewController.swift` with a "Next Keyboard" button), the container app is a placeholder, and no Esperanto layout exists yet.

## Layout

| Path | Contents |
| --- | --- |
| `Esperanta Klavaro/` | The container app. |
| `Esperanto Keyboard/` | The keyboard extension target. |
| `Esperanta KlavaroTests/`, `Esperanta KlavaroUITests/` | Test targets. |

## Build

Open `Esperanta Klavaro.xcodeproj` in Xcode and run the app on an iOS simulator. The deployment target needs raising to iOS 15 on current Xcode. Then add the keyboard in Settings, General, Keyboard, Keyboards.

## Looking for a working Esperanto keyboard?

The same author's [esperantaskanaduko.com](https://github.com/Vaporjawn/esperantaskanaduko.com) project covers typing Esperanto on the web.
