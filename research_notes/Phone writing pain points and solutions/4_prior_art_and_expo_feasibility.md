# Prior art and Expo SDK 58 feasibility

Method note: app features come from search-result extracts of App Store listings, docs and reviews. Expo and React Native capabilities were checked against the source repositories on GitHub (the `sdk-58` branch of expo/expo, and the react-native-website docs) and the npm registry, since docs.expo.dev itself couldn't be fetched from this container.

## What do well-liked writing apps already do about these complaints?

### Takeaway
Existing apps have already solved parts of this. iA Writer has sentence focus, a custom keyboard row and typewriter scrolling. Drafts opens to a blank page. Some apps add snapshots and trash bins. But no single "light" app combines them, and none uses sentence structure the way Unfold does.

### Cited Findings
- iA Writer's Focus Mode "dims everything but the current sentence or paragraph, helping you stay in the flow." Its keyboard has "a custom keyboard with often-used keys placed in an extra row," and users can "rearrange your keys, or pick new ones from the extensive list." — [iA Writer App Store](https://apps.apple.com/app/id775737172); [MacStories iPhone review](https://www.macstories.net/reviews/ia-writer-for-iphone-review/)
- Typewriter mode: "the view is framed and automatically scrolled so that the caret is always in the middle of the screen". This was described for desktop, and I didn't confirm it for iPhone. — [Medium review of iA Writer](https://medium.com/human-reference/ia-writer-review-978016d4b727)
- A complaint about iA Writer on iPad: in focus mode, tapping the screen "instantly moves the text. This is jarring and disorienting." — [iA Writer App Store reviews](https://apps.apple.com/gb/app/id775737172)
- Drafts opens to a new empty draft with the keyboard ready, and sends text elsewhere afterwards. — [Drafts docs](https://docs.getdrafts.com/gettingstarted/); [Blake Crosley design analysis](https://blakecrosley.com/guides/design/drafts)
- LiteWriter keeps deleted chapters in a recycle bin and restores from snapshots. iA Writer on Android keeps local edit backups. — [LiteWriter docs](https://onelitecore.github.io/LiteWriter/en/docs/data-recovery); [iA support](https://ia.net/?p=22707)
- OS-level workarounds that users already rely on: spacebar-trackpad cursor movement and the iOS 13 three-finger undo swipe. — [Apple Community](https://discussions.apple.com/thread/250746317?page=4); [Gadget Hacks](https://ios.gadgethacks.com/how-to/undo-redo-typing-with-ios-13s-new-gestures-0201481/)

### Inferences
- The gap a new app could fill: a "light" app (instant launch, no account, local-first, plain text) that uses sentence-level structure as a writing aid. Unfold's segmenter already provides that structure.

### Gaps
- I couldn't confirm current iPhone availability of iA Writer's typewriter mode.

## Which Expo SDK 58 / React Native 0.88 building blocks address each complaint?

### Takeaway
Nearly everything proposed can be built with modules already in Expo SDK 58. The one meaningful new dependency is `react-native-keyboard-controller` with Reanimated, and it appears to be included in Expo Go for SDK 58. Widgets and lock-screen entry points need a development build. Rich styling *inside* a TextInput is the riskiest part.

### Cited Findings
- `react-native-keyboard-controller` 1.22.7 is in SDK 58's `bundledNativeModules.json`. The SDK 58 reference page lists `platforms: ['android', 'ios', 'expo-go']` and `inExpoGo: true`, and Expo Go's sdk-58 `package.json` lists it, along with `react-native-reanimated` 4.7.1 and `react-native-worklets` 0.13.0. — [bundledNativeModules.json (sdk-58)](https://raw.githubusercontent.com/expo/expo/sdk-58/packages/expo/bundledNativeModules.json); [keyboard-controller.mdx (v58)](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/keyboard-controller.mdx); [Expo Go package.json (sdk-58)](https://raw.githubusercontent.com/expo/expo/sdk-58/apps/expo-go/package.json)
- **Conflict:** the unversioned Expo keyboard-handling guide still says "The Keyboard Controller library is not included in Expo Go" and lists a development build as a prerequisite. The versioned reference page and Expo Go's package list say otherwise. — [keyboard-handling.mdx (sdk-58 branch)](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/guides/keyboard-handling.mdx)
- The library's peer dependency is `react-native-reanimated >=3.0.0`. Unfold doesn't currently depend on Reanimated. — npm registry (`npm view react-native-keyboard-controller@1.22.7 peerDependencies`); [Unfold package.json](../../package.json)
- The library provides `KeyboardAwareScrollView`, `KeyboardToolbar` (customizable), `KeyboardStickyView`, `KeyboardExtender`, `KeyboardBackgroundView`, `OverKeyboardView` and `KeyboardAvoidingView`. — [library README](https://raw.githubusercontent.com/kirillzyusko/react-native-keyboard-controller/main/README.md); [Expo guide](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/guides/keyboard-handling.mdx)
- React Native `TextInput` exposes:
  - `autoCorrect` ("If `false`, disables auto-correct. The default value is `true`.")
  - `spellCheck` (iOS, which "disables spell-check style (i.e. red underlines)" and is inherited from `autoCorrect`)
  - `selection` and `onSelectionChange`
  - `inputAccessoryViewID` (iOS only)
  - `smartInsertDelete` (iOS), `disableKeyboardShortcuts` (iOS) and `scrollEnabled` (iOS)
  - the methods `clear()` and `isFocused()`

  — [react-native-website textinput.md](https://raw.githubusercontent.com/facebook/react-native-website/main/docs/textinput.md)
- Styled `<Text>` children inside `TextInput` have a history of bugs, for example duplicated letters after RN 0.70 (reported for @mention styling). — [Lightrun mirror of RN issue](https://lightrun.com/answers/facebook-react-native-textinput-with-nested-text-field-for-styling-duplicates-letters-when-typing)
- Multiline `TextInput` performance issues reported:
  - Controlled-input round trips can drop characters when typing overlaps a JS re-render.
  - There are Android multiline bugs.
  - Multiline inputs can scroll jumpily on new lines.

  — [Audible podcast listing](https://www.audible.de/podcast/Your-Users-Type-Faster-Than-Your-JavaScript-React-Native-Drops-the-Difference/B0H6KKM18N); [gist](https://gist.github.com/codewithpassion/d2d1a3e4d94c547e6b343ea5e9fe9845); [Lightrun](https://lightrun.com/answers/facebook-react-native-textinput-multiline-is-jumpy-and-flaky-when-pressing-new-line)
- DOM components (`'use dom'`) use `@expo/dom-webview` by default on SDK 56+, and they support Expo Go. Native modules "can be optimized to support DOM components, [but] this optimization has not been implemented yet." This would be a route to a web-based editor engine. — [dom-components.mdx (sdk-58)](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/guides/dom-components.mdx)
- `expo-widgets` (~58.0.33) builds Android and iOS home-screen widgets and iOS Live Activities. Details:
  - It is not available in Expo Go.
  - Android is opt-in via `enableAndroid`.
  - Widget code runs in an isolated runtime with no hooks, app state or async work.
  - It supports Lock Screen accessory families on iOS.
  - Interactive `Button`s need iOS 17+.

  — [widgets.mdx (v58)](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/widgets.mdx)
- `expo-file-system` (SDK 58):
  - `File`/`Directory` classes with sync and async reads and writes, streams, and `move`/`copy`.
  - `pickDirectoryAsync`/`pickFileAsync` on Android.
  - iOS config-plugin options `supportsOpeningDocumentsInPlace` and `enableFileSharing`. These make the app's Documents folder visible in the Files app.

  Unfold's current `app.json` sets `LSSupportsOpeningDocumentsInPlace: false`. — [filesystem.mdx (v58)](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/filesystem.mdx); [Apple UIFileSharingEnabled](https://developer.apple.com/tutorials/data/documentation/bundleresources/information-property-list/uifilesharingenabled.md)
- Also in SDK 58's bundled list: `expo-clipboard`, `expo-sharing`, `expo-haptics`, `expo-keep-awake`, `expo-sqlite`, `expo-speech` (text-to-speech), `expo-navigation-bar`, `expo-status-bar`. — [bundledNativeModules.json (sdk-58)](https://raw.githubusercontent.com/expo/expo/sdk-58/packages/expo/bundledNativeModules.json)
- Unfold already ships a dependency-free, Hermes-safe sentence and clause segmenter, themes that pass WCAG AA, Atkinson Hyperlegible and Lexend fonts, an expo-sqlite settings store, keep-awake, haptics, text-to-speech, and Windows/desktop builds. — [Unfold README](../../README.md)

### Inferences
- Toolbar above the keyboard on both platforms: use `KeyboardStickyView` or `KeyboardToolbar`, since `inputAccessoryViewID` is iOS-only.
- "Autocorrect off while drafting" is a one-prop toggle (`autoCorrect={false}`). It's per field, so it doesn't change system settings.
- Cursor nudge, select sentence and jump: set `selection` from JS, using the segmenter's sentence boundaries. Test the controlled-selection behaviour on Android early.
- Sentence focus *while typing* is risky with styled TextInput children. Two safer options: (a) a "focus view" on blur or pause, rendered by Unfold's existing `ParagraphView`, or (b) a transparent TextInput over a styled Text mirror. (b) is unverified, from general knowledge, so prototype it first.
- Local-first storage as plain `.md`/`.txt` files in Documents, visible in the Files app on iOS and in a user-picked folder on Android, gives portability without building sync.

### Gaps
- I didn't verify `KeyboardExtender` or `KeyboardToolbar` customization APIs in detail, or whether Expo Go's bundled RNKC needs any extra setup. The library docs site wasn't reachable.
- I didn't verify whether `expo-widgets` supports iOS 18 Control Center "controls" (ControlWidget). Its docs mention home-screen and lock-screen widget families and Live Activities only.
