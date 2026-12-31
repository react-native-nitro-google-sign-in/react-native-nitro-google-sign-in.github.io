---
sidebar_position: 2
---

# Web

The same `GoogleOneTapSignIn` API runs in the browser (Expo web, react-native-web, Vite, or any bundler that resolves `.web` extensions) on top of [Google Identity Services](https://developers.google.com/identity/gsi/web). No native code and no Nitro are loaded on web, and Google's script is injected on first use.

## Setup

1. In Google Cloud, use your **Web** OAuth client and add the page origin (for example `http://localhost:8083`) under **Authorized JavaScript origins**.
2. Configure with an explicit client ID. `'autoDetect'` is native-only and is rejected on web with `DEVELOPER_ERROR`:

```ts
import { GoogleOneTapSignIn } from 'react-native-nitro-google-signin'

GoogleOneTapSignIn.configure({
  webClientId: 'YOUR_WEB_CLIENT_ID.apps.googleusercontent.com',
})
```

3. Sign in with the button (guaranteed UI) or the programmatic API:

```tsx
<GoogleSignInButton
  onSignInSuccess={(data) => console.log(data.user.email, data.idToken)}
  onSignInError={(e) => console.error(e)}
/>
```

A runnable example lives in the repo under [`example-web/`](https://github.com/react-native-nitro-google-sign-in/google-signin/tree/main/example-web); it renders the same screen as the Expo example.

## How each method behaves

| Method | On web |
| ------ | ------ |
| `checkPlayServices()` | Loads Google's script. Rejects with `PLAY_SERVICES_NOT_AVAILABLE` if it can't (offline, blocked); a later call retries. |
| `signIn()` / `createAccount()` / `presentExplicitSignIn()` | All show **One Tap**. Resolve `noSavedCredentialFound` when the browser can't show it and `cancelled` when dismissed. A new call replaces a prompt that is still open. |
| `requestScopes(scopes)` | Opens an OAuth **popup**, so call it from a click handler. With `offlineAccess: true` it returns `{ accessToken: null, serverAuthCode }`, otherwise an `accessToken`. |
| `getCurrentUser()` | Restored from `localStorage` (`nitro-google-signin:user`) until the ID token expires, usually about an hour. A session for a different client ID is ignored. |
| `getTokens()` | Returns the cached access token, or asks for a new one through the popup. Throws `SIGN_IN_REQUIRED` if signed out. |
| `signOut()` / `revokeAccess()` | Clear the stored session. |

Access tokens are kept in memory only. `iosClientId` and `signInBehavior` are ignored on web.

## Buttons

`GoogleSignInButton` renders Google's official button on web. Tune it with the `webOptions` prop (ignored on iOS and Android), or use the dedicated [`WebGoogleSigninButton`](/docs/guide/buttons#webgooglesigninbutton). See [Buttons](/docs/guide/buttons) for every button and its look.

## Troubleshooting

| Symptom | Fix |
| ------- | --- |
| `Error 401: invalid_client` ("The OAuth client was not found") | `webClientId` is wrong or a placeholder. Use a real **Web** client ID. |
| `origin_mismatch`, or One Tap never appears | Add the page origin under **Authorized JavaScript origins**. |
| `DEVELOPER_ERROR` from `configure` | Don't pass `'autoDetect'` on web. |
| `PLAY_SERVICES_NOT_AVAILABLE` | Google's script failed to load. Check the network and content blockers. |
| One Tap doesn't show after dismissals | Browsers apply a cooldown. Offer the button as the fallback. |
