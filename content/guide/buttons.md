---
sidebar_position: 4
---

# Buttons

Three buttons, so you can pick the look and platform support you need. All of them are exported from `react-native-nitro-google-signin` and use the same import on every platform.

| Component | iOS | Android | Web | Notes |
| --------- | :-: | :-----: | :-: | ----- |
| [`GoogleSignInButton`](/docs/guide/google-sign-in-button) | native | native | Google's button | Signs in by itself (`onSignInSuccess`). Also takes `webOptions`. |
| [`GoogleLogoButton`](#googlelogobutton) | yes | yes | yes | Custom-drawn, logo with **no background box**, light, dark and neutral themes. You wire `onPress`. |
| [`WebGoogleSigninButton`](#webgooglesigninbutton) | renders nothing | renders nothing | Google's button | Same options as `webOptions`, plus `onError`. |

| iOS (`GoogleSignInButton` on top, then `GoogleLogoButton`) | Web |
| :---: | :---: |
| ![Buttons on iOS](/img/guides/buttons-ios.png) | ![Buttons on web](/img/guides/buttons-web.png) |

## `GoogleLogoButton`

A button that follows Google's branding guidelines, drawn in React Native so it looks the same on iOS, Android and web. The Google "G" sits directly on the button with no white square behind it.

```tsx
import { GoogleLogoButton, GoogleOneTapSignIn } from 'react-native-nitro-google-signin'

<GoogleLogoButton
  theme="dark"
  shape="circular"
  label="Continue with Google"
  textStyle={{ fontFamily: 'Roboto' }}
  onPress={() => GoogleOneTapSignIn.signIn()}
/>
```

It is only a button: `onPress` is yours, so call `signIn()`, `createAccount()` or `presentExplicitSignIn()` (or use `useGoogleSignInFromButton`).

| Prop | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `label` | `string` | `'Sign in with Google'` | Button text. For `variant="icon"` it is the accessibility label. |
| `variant` | `'standard' \| 'icon'` | `'standard'` | Logo and label, or logo only. |
| `shape` | `'rectangular' \| 'circular'` | `'rectangular'` | `circular` gives a pill, or a circle for the icon variant. |
| `theme` | `'light' \| 'dark' \| 'neutral'` | `'light'` | White with border, dark with border, or light gray with no border. |
| `textStyle` | `StyleProp<TextStyle>` | weight 500, 14 | Style of the label. |

It also accepts every React Native `Pressable` prop (`onPress`, `disabled`, `style`, `testID`, …). Disabled buttons are dimmed.

**Font.** Google's guidelines ask for Roboto, weight 500. Bundle Roboto in your app and pass `textStyle={{ fontFamily: 'Roboto' }}`; otherwise the platform font is used.

## `WebGoogleSigninButton`

Google's official button, for web only. On iOS and Android it renders `null`, so you can place it next to the native buttons without a platform check.

```tsx
import { WebGoogleSigninButton } from 'react-native-nitro-google-signin'

<WebGoogleSigninButton
  theme="filled_blue"
  text="continue_with"
  shape="pill"
  onError={(e) => console.warn(e)}
/>
```

| Prop | Type | Description |
| ---- | ---- | ----------- |
| `type` | `'standard' \| 'icon'` | Logo and text, or logo only. |
| `theme` | `'outline' \| 'filled_blue' \| 'filled_black'` | Default `outline`. Google draws a white box behind the logo in the two filled themes. |
| `size` | `'large' \| 'medium' \| 'small'` | Button height. |
| `text` | `'signin_with' \| 'signup_with' \| 'continue_with' \| 'signin'` | Label. |
| `shape` | `'rectangular' \| 'pill' \| 'circle' \| 'square'` | `circle` and `square` apply to `type="icon"`. |
| `width` | `number` | Pixel width. |
| `locale` | `string` | BCP-47 locale such as `fr`. |
| `logoAlignment` | `'left' \| 'center'` | Logo position. |
| `onError` | `(error: Error) => void` | Called when the button can't be rendered, for example if Google's script fails to load. |

It waits for `GoogleOneTapSignIn.configure()` and for Google's script. A successful sign-in reaches the same credential listeners as `GoogleSignInButton`.

## Which one to use

- **Same behaviour everywhere, least code:** `GoogleSignInButton`.
- **A logo with no background box, or a custom look:** `GoogleLogoButton` + `onPress`.
- **Google's own web button with the full option set:** `WebGoogleSigninButton`, or `webOptions` on `GoogleSignInButton`.
