# expo-dev-launcher deep link NPE — minimal reproduction

Cold-launching a **development build** from a deep link that carries intent
categories (e.g. any Android App Link opened from a browser) crashes the dev
launcher with:

```
Error loading app: Attempt to invoke interface method
'boolean java.util.Set.addAll(java.util.Collection)' on a null object reference
```

The app then opens **without** the deep link. Firing the same link again at the
already-running app routes correctly — only the cold-launch-from-link path is
affected.

- **Platform:** Android only
- **Environment:** development build (`expo-dev-client`) — not Expo Go, not a release build
- **Package manager:** npm
- **SDK:** 56 (`expo-dev-launcher` 56.0.16). The offending code is also present on `main`.

## Steps to reproduce

This project was created with:

```bash
npx create-expo-app@latest expo-dev-launcher-deeplink-npe --template blank
cd expo-dev-launcher-deeplink-npe
npx expo install expo-dev-client
# added "scheme": "myapp" to app.json
```

Then:

1. Build and install the development build on an Android device/emulator:
   ```bash
   npx expo run:android
   ```
2. **Fully close** the app (swipe it away — it must not be running).
3. Cold-launch it via a `VIEW` intent that carries a category:
   ```bash
   adb shell am start -a android.intent.action.VIEW \
     -c android.intent.category.BROWSABLE -d "myapp://test"
   ```
4. The dev launcher screen appears. Tap your dev server (e.g. `localhost:8081`).

**Expected:** the app loads and receives the `myapp://test` deep link.

**Actual:** the launcher shows `Error loading app: ... Set.addAll(...) on a null
object reference`. Tapping the server a second time loads the app, but on the
home screen with no deep link (the pending intent was consumed and lost on the
first attempt).

### Note on the category

The `-c android.intent.category.BROWSABLE` flag is the trigger: it makes the
incoming intent's category set non-null, which is exactly what a real Android
App Link / browser-initiated link does. A plain `adb ... -d "myapp://test"`
without `-c` attaches no categories and does **not** crash — which is why the
bug only surfaces with App Links / browser launches in real apps, not with
`uri-scheme`/`adb` testing that omits categories.

## Root cause

`DevLauncherController.createAppIntent()`
(`expo-dev-launcher/android/src/debug/.../DevLauncherController.kt`) copies the
pending intent's categories onto a freshly built relaunch intent:

```kotlin
intent.categories?.let {
  categories.addAll(it)   // `categories` = the NEW intent's getCategories()
}
```

The bare `categories` resolves to the relaunch intent's `getCategories()`, which
Android returns as `null` until `addCategory()` is first called (it never
lazily allocates an empty set). When the incoming deep link carries categories,
the `?.let` body runs and `addAll` is invoked on the null target set → NPE.

The crash happens in `createAppIntent()` *before* `mode` is set to `APP` and
*after* `consumePendingIntent()` clears the registry, which is why the deep link
is lost for the rest of the session.

## Suggested fix

Use `addCategory()` (which lazily allocates the backing set) instead of
`addAll()` on a possibly-null set:

```kotlin
intent.categories?.let { categories ->
  categories.forEach { addCategory(it) }
}
```

## Regression

Introduced by https://github.com/expo/expo/pull/37172 (fixing
https://github.com/expo/expo/issues/31830), which added the category-copying
block. Still present on `main`.
