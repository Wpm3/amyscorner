# Stop fighting the keyboard: design for drafting

People's complaints about writing on a phone fall into five problems. Four of them are problems an app can fix:

- **The keyboard rewrites and slows their words.**
- **Precise editing and revision through a window of about 150 words is miserable.**
- **Sync and crashes silently eat their work.**
- **Bloated apps make them wait, or file things, before they can type.**

The fifth, the phone's own pull on attention plus the thumb strain of long sessions, an app can only soften.

The complaints are loud and current. One "the iOS keyboard is broken" thread drew **over 600 comments** during the iOS 26 cycle ([TechRadar](https://www.techradar.com/phones/ios/youre-not-bad-at-typing-ios-26s-autocorrect-is-broken-and-theres-still-no-fix-in-ios-26-2); [Mac Observer](https://www.macobserver.com/news/ios-keyboard-is-a-mess-in-ios-26-and-users-have-had-enough/)). Obsidian users file requests titled "Reduce the time until the user can write" ([Obsidian forum](https://forum.obsidian.md/t/mobile-startup-reduce-the-time-until-the-user-can-write/57450)).

Yet drafting on a phone plainly works. A debut novel of **87,000+ words** was typed into iPhone Notes with one thumb ([Goodreads](https://www.goodreads.com/author_blog_posts/9318687-how-i-wrote-an-entire-novel-on-my-iphone)). Cell-phone novels held **the top three fiction spots** on a major Japanese wholesaler's 2007 best-seller list ([Wikipedia](https://wikipedia.com/wiki/Cellphone_novel)). So the failures sit at editing, at revision, and at the seams between capture, storage and the laptop.

That points to a two-mode app:

- **A writing page** that opens instantly with the keyboard up, autosaves plain text locally with snapshots, and has one slim toolbar for undo, cursor nudges and sentence selection.
- **A read-back mode** that reuses Unfold's sentence-by-sentence reader, clause colours and read-aloud as the revision tool.

The core is buildable from Expo SDK 58 modules. The keyboard library it needs appears to ship in Expo Go, and only widgets and Files-app integration need a native build.

**Caveat:** Reddit and full-page fetches were blocked from this environment. The evidence comes from search extracts of forums, tech press, docs and studies, and the ranking reflects how often each theme recurs, not a survey.

## The keyboard rewrites, slows and hides the writer's words

Raw speed is not the real cost:

- Phone typing averages **36.2 WPM**, about **70% of physical-keyboard speed**, in a study of 37,370 volunteers ([Aalto University](https://aalto.fi/en/news/smartphone-typing-speeds-catching-up-with-keyboards)).
- In everyday, in-the-wild use it averages only **17.5 WPM** ([Komninos et al. 2018](https://strathprints.strath.ac.uk/66313/1/Komninos_etal_HCI_2018_A_glimpse_of_mobile_text_entry_errors_and_corrective.pdf)).
- Speech beat the iOS keyboard **2.93-fold (153 vs 52 WPM)**, and the keyboard's corrected error rate was twice as high (11.22% vs 5.30%) ([Ruan et al.](https://www.arxiv.org/pdf/1608.07323)).

The real cost is attention. In the 37,000-person study, autocorrect use went with *faster* typing, but **word-prediction use went with slower typing**, because weighing suggestions takes longer than typing the letters ([Aalto University](https://aalto.fi/en/news/smartphone-typing-speeds-catching-up-with-keyboards)). Eye-tracking shows the same drain. Typists' eyes shuttle between the keyboard and the text, and the proofreading glances multiply as errors pile up ([Aalto](https://userinterfaces.aalto.fi/how-we-type-mobile/resources/how_we_type_mobile.pdf)). Every correction pulls the writer's attention away from composing the sentence.

Autocorrect is where the anger concentrates:

- The iOS 26 keyboard registered wrong letters despite correct taps. Apple's 26.4 update (March 2026) promised "improved keyboard accuracy when typing quickly" ([MacRumors](https://www.macrumors.com/2026/03/18/ios-26-4-iphone-keyboard-bug-fix/)), yet some users still saw no improvement ([MacRumors forums](https://forums.macrumors.com/threads/ios-26-4-fixes-iphone-keyboard-accuracy-bug.2479508/page-5)).
- An iPhone 17 Pro owner described autocorrect "making insane changes… not improving or learning" ([Apple Community](https://discussions.apple.com/thread/256181619)).
- Pixel owners report Gboard turning correctly spelled words into wrong ones ([TechIssuesToday](https://techissuestoday.com/has-your-typing-experience-on-gboard-degraded-google-pixel-users-claim-increase-in-errors-and-typos)).
- Fiction writers have their own version. Science-fiction and fantasy authors watch **character and place names get "corrected"** ([Novlr roadmap](https://roadmap.novlr.org/features/posts/autocorrect)), and users have long wished they could edit iOS's learned dictionary ([Six Colors, 2019](https://sixcolors.com/post/2019/11/wish-list-edit-ioss-autocorrect-dictionary/)).
- One writer simply switched off AI autocorrect that kept "fixing ridiculous changes it made to my error-free typing" ([TechRadar](https://techradar.com/computing/websites-apps/im-a-writer-who-wont-use-generative-ai-here-are-7-ai-free-tools-that-actually-support-real-writing)).

An app can't repair the system keyboard. It *can* hand writers the switch the OS buries, because React Native's `autoCorrect={false}` turns autocorrect off for one text field without touching system settings ([React Native docs](https://raw.githubusercontent.com/facebook/react-native-website/main/docs/textinput.md)).

Precise editing is the second fight:

- **Cursor placement:** since iOS 13, users report that tapping a word selects the whole word instead of placing the cursor ([Apple Community](https://discussions.apple.com/thread/250656527)), and the cursor "STILL jumps around" in iOS 17 ([Apple Community](https://discussions.apple.com/thread/255323150); [Apple Community](https://discussions.apple.com/thread/250746317?page=4)).
- **The thumb hides the caret:** on Android, the thumb covers the very spot being fixed, so people tilt the phone to see it ([Samsung Community](https://r2.community.samsung.com/t5/Galaxy-S/typing-correction-problem/m-p/977314)).
- **Undo:** on iOS it hides behind a shake that John Gruber calls impossible to discover and bad for accessibility ([Daring Fireball](https://daringfireball.net/2018/08/shake_to_undo)).
- **Markdown:** asterisks and underscores are buried in symbol layers, making Markdown "incredibly tedious on a mobile keyboard without some sort of toolbar" ([Joplin forum](https://discourse.joplinapp.org/t/feature-request-mobile-app-markdown-buttons/1709); [DEVONthink forum](https://discourse.devontechnologies.com/t/suggestion-editing-markdown-documents/20452)).
- **The keyboard covers the text:** many apps let the keyboard sit over the line being typed, in Zotero, Adobe Express and even iOS 26 Notes ([Zotero](https://forums.zotero.org/discussion/131930/android-keyboard-covering-ui-text-effectively-cant-use-app); [Adobe](https://community.adobe.com/t5/adobe-express-bugs/viewport-bug-on-mobile-android/idi-p/15543872); [Apple Community](https://discussions-jp-prz.apple.com/thread/256138091)).

Every item on that list is within an app's control.

## A 150-word window lets phones draft but not revise

A phone shows **roughly 100–150 words at a time, against 400–500 on a laptop** ([Lilach Bullock](https://www.lilachbullock.com/freelance-writing-from-your-phone/)). That one ratio explains most revision complaints:

- A Writer's Digest author found that "revising a huge swath of text on a tiny screen felt overwhelming" ([Writer's Digest](https://www.writersdigest.com/holding-time-for-creativity-in-your-hands-using-your-phone-as-a-tool-in-the-writing-process)).
- SFWA author Priya Chand drafts in waiting rooms and grocery lines, but plans structure in advance and composes sentences in her head, because phones aren't built for easy editing ([SFWA](https://sfwa.org/2024/07/09/phoning-it-in-finding-time-to-write-in-unexpected-places/)).
- One phone-novelist put the useful split precisely: the phone is "better for reading back or looking at the outline" ([Substack comment threads](https://thehyphen.substack.com/p/how-to-write-a-debut-novel-on-your/comments); [Substack comment threads](https://renanbernardo.substack.com/p/how-i-wrote-a-65000-word-novel-on/comments)).

The writers who succeed use the phone for drafting and reading. They don't use it for restructuring.

General-purpose editors also get worse as documents grow:

- Google Docs mobile reviewers describe lag on long manuscripts, and one lost **an hour of edits** that "simply disappeared both locally and remotely" ([App Store](https://apps.apple.com/gb/app/google-docs/id842842640)). An iPad Pro struggled with a 4,000-word file with a few tables ([Latenode](https://community.latenode.com/t/performance-issues-persist-with-google-docs-on-latest-ipad-pro/13065)).
- In Apple's own Journal app, "typing latency increases with entry length" ([Apple Community](https://discussions.apple.com/thread/256191620)).
- Obsidian's mobile typing is "slower and more inconsistent than other apps" ([Obsidian forum](https://forum.obsidian.md/t/mobile-obsidians-typing-speed-performance-is-slower-and-more-inconsistent-than-other-apps/111200)).
- Notion's 2021 release notes cut typing lag 20% "especially on large pages" ([Notion](https://www.notion.com/en-gb/releases/2021-04-21)).

The design rule follows: **typing cost must never scale with document length.**

The medium also shapes the writing, and that isn't a defect:

- 1,449 English learners "write significantly less on a mobile device" than on paper ([EUROCALL Review](https://files.eric.ed.gov/fulltext/EJ1257507.pdf)).
- Reviews written on smartphones are "shorter, less diverse, and more emotional" than PC-written ones ([ResearchGate](https://www.researchgate.net/publication/341080304_Understanding_the_influence_of_submission_devices_on_online_consumer_reviewsA_comparison_between_smartphones_and_PCs)).
- Japan's cell-phone novels turned the same constraint into a genre of sparse, short-burst prose that topped the 2007 charts ([Japan Times](https://japantimes.co.jp/life/2007/09/23/language/cellphone-bards-hit-bestseller-lists)).
- Mainstream authors draft this way too. Abby Jimenez writes first drafts in the Google Docs phone app so the manuscript is waiting on her laptop, though some readers recoiled at the idea ([People via AOL](https://www.aol.com/bestselling-author-revealed-she-writes-153530962.html)). E.L. James typed much of *Fifty Shades of Grey* on a BlackBerry ([Business Insider](https://www.businessinsider.in/a-lot-of-fifty-shades-of-grey-was-written-on-a-blackberry/articleshow/46279175.cms)).

A light app should embrace short units, such as pages or scenes, and treat the journey to a bigger screen as part of the job.

## Silent data loss and eight-second launches break trust first

Losing work is the complaint with the highest stakes, and it usually happens silently:

- Dominik Mayer documented iCloud Drive detecting a conflict between his Mac and iPhone and quietly keeping one version ([Mayer](https://perma-web.pages.dev/snapshots/https__www.dominikmayer.com_2023_09_icloud-drive-silently-deletes-your-content_-2023-10-05T19_08_12.290Z)). A 2026 paper quotes his diagnosis: "the core issue is the product decision to not be transparent about version conflicts" ([arXiv](https://arxiv.org/html/2602.19433v1)).
- Obsidian users report "no warning about a conflict and no duplicate" before content vanished ([Obsidian forum](https://forum.obsidian.md/t/icloud-data-loss-issue-sync-conflict-handling/113584)), and Sync overwriting newer text on iPhone ([Obsidian forum](https://forum.obsidian.md/t/obsidian-sync-on-iphone-overwrites-newer-data-causing-data-loss/85214)).
- Apple Notes rolled a note back weeks ([Apple Community](https://discussions-jp-prz.apple.com/thread/253023507)).
- In Joplin, a deletion spread to a new sync target ([Joplin forum](https://discourse.joplinapp.org/t/entire-notebook-got-deleted-how-can-i-recover-it/4728)).
- Even iA Writer concedes that with iCloud "there's very little we can do about sync problems" ([iA](https://ia.net/writer/support/help/icloud/icloud-iphone)).

Unfold already stores everything on the device and uploads nothing, so a sibling writing app can avoid this whole class of failure by design. If sync ever arrives, conflicts must be shown, never resolved silently.

Launch speed is the other trust test:

- Obsidian users file threads like "iOS 4-8 Second Boot Time" and "Extremely slow ios app wakeup" ([Obsidian forum](https://forum.obsidian.md/t/ios-4-8-second-boot-time/119292); [Obsidian forum](https://forum.obsidian.md/t/extremely-slow-ios-app-wakeup/108392)), and they have asked outright for a mobile "Lite Mode" ([Obsidian forum](https://forum.obsidian.md/t/can-we-have-a-obsidian-lite-mode-in-mobile-app/103942)).
- Notion's engineers acknowledged long-standing complaints about Android startup and slowness ([Notion blog](https://www.notion.com/blog/notion-on-android-is-now-more-than-twice-as-fast-to-launch)).
- Drafts built its reputation on the opposite. It opens ready to type, without "creating new documents, naming them, digging through folders" ([Drafts docs](https://docs.getdrafts.com/gettingstarted/)), with "no decisions required before the first keystroke" ([Blake Crosley](https://blakecrosley.com/guides/design/drafts)).

The success metric for "light" is therefore concrete: **time from tap to blinking cursor**.

Money, formats and AI complete the picture:

- **Subscriptions:** Ulysses' 2017 switch to subscriptions drew a wave of "not *another* subscription" complaints about stacked fees ([MacRumors forums](https://forums.macrumors.com/threads/ulysses-writing-app-subscription-model.2061019/); [TechCrunch](https://techcrunch.com/2017/08/11/popular-writing-app-ulysses-switches-to-subscription-model/?ncid=rss)).
- **Formats:** plain-text advocates suggest deleting the app and checking whether your files still work ([DEV](https://dev.to/alanwest/how-to-escape-note-taking-lock-in-with-plain-markdown-and-git-3lpk)).
- **AI:** Grammarly disabled its AI "Expert Review" in March 2026 after a backlash from writers ([Engadget](https://engadget.com/ai/grammarly-has-disabled-its-tool-offering-generative-ai-feedback-credited-to-real-writers-201614257.html)).

"No account, no subscription to write, plain files, nothing rewrites your words" is a feature list in itself.

## Notifications, streaks and sore thumbs work against long sessions

The phone competes with any app that runs on it. A notification costs attention even unopened: phone notifications alone "significantly disrupted performance on an attention-demanding task" ([Stothart et al. 2015](https://www.ovid.com/journals/jephp/pdf/10.1037/xhp0000100~the-attentional-cost-of-receiving-a-cell-phone-notification)). Interruption research measures the cost as "resumption lag", and finds it shorter when an interruption lands at a natural breakpoint ([Interruption science](https://en.wikipedia.org/wiki/Interruption_science)). An app can't silence the OS. But it can stop adding its own pull, and it can make re-entry cheap by showing where the writer stopped.

For ADHD writers, the friction between idea and keyboard is the whole game. Practitioner guides, mostly from app vendors, argue that capture friction is what separates people who keep notes from people who don't. They advise capturing first and organizing later ([Mem, vendor](https://get.mem.ai/guides/two-minute-capture-rule); [DEV](https://dev.to/tamsiv/why-productivity-apps-fail-with-adhd-and-the-3-principles-that-actually-work-5gm3)). iOS 18 opened Control Center, the Lock Screen and the Action button to third-party controls, so a "new page" button can sit one press from a locked phone ([MacRumors](https://www.macrumors.com/guide/ios-18-control-center)).

Pressure tools split users:

- The Most Dangerous Writing App **deletes everything if you stop typing for five seconds**. Its "hardcore mode" blurs what you've written so the inner editor can't intervene ([GitHub](https://github.com/maebert/themostdangerouswritingapp); [Wikipedia](https://en.wikipedia.org/wiki/The_Most_Dangerous_Writing_App)).
- Streak counters are widely reported to trigger a shame loop for ADHD users, where one missed day further depletes executive function ([Klarity](https://www.helloklarity.com/post/breaking-the-chain-why-streak-features-fail-adhd-users-and-how-to-design-better-alternatives); [DEV](https://dev.to/nucleusos/why-streaks-make-adhd-worse-and-what-actually-helps-5147)). The same sources concede that streaks motivate some people. Controlled evidence is missing either way.
- The useful half of "dangerous" mode is hiding past text, and it can be kept without the punishment.

Bodies push back too:

- 42% of 300 students reported thumb or wrist pain linked to texting ([PubMed](https://pubmed.ncbi.nlm.nih.gov/24932451/)).
- In a 2,000-student survey, the thumb was the second most common pain site (17.45%), and phone size was the strongest predictor ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8815661/)).

The studies are cross-sectional, but they justify supporting dictation, hardware keyboards and break nudges rather than marathon thumb sessions.

## Twelve moves for a light writing app on Expo SDK 58

"Light" should mean three things the research rewards: **instant** (tap to cursor in under a second), **local** (plain files on the device, nothing to lose in sync), and **plain** (no markup to type, no account, no AI). The organizing idea is to split drafting from revising. The phone drafts in short units, and revision happens by reading back one sentence at a time. That is exactly what Unfold already does, using `splitSentences` in `src/text/segment.ts`, `analyzeClauses` in `src/text/clauses.ts`, `ParagraphView`, and `expo-speech` read-aloud.

| # | Complaint it answers | Proposal | How (Expo SDK 58) | Expo Go? | Effort |
|---|---|---|---|---|---|
| 1 | Slow launch; capture friction | Open straight to a blank page with the keyboard up. No title, folder or account. The first line becomes the title. "Resume last page" is a setting. | Editor as the default route with `autoFocus`. Keep the PDF engine and WebViews out of the startup path. Budget: under 1 s tap-to-cursor on a mid-range Android phone. | Yes | S |
| 2 | Silent data loss | Autosave on every pause and when the app goes to the background. Session snapshots, a 30-day trash, and one-tap undo of large deletions. | `expo-file-system` `File` API ([docs](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/filesystem.mdx)), `AppState`, and the existing expo-sqlite store for the index | Yes | M |
| 3 | Lock-in, subscriptions | Plain `.txt`/`.md` files, share and export, visible in the iOS Files app, saved to a user-picked folder on Android. Free to write. | `expo-sharing`. File-system plugin options `enableFileSharing` and `supportsOpeningDocumentsInPlace` (iOS). `pickDirectoryAsync` (Android). | Plugin needs a native build | M |
| 4 | Keyboard covers the text | Typewriter positioning that holds the caret line in the upper third of the visible area | `react-native-keyboard-controller` `KeyboardAwareScrollView` ([Expo guide](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/guides/keyboard-handling.mdx)) | Appears yes* | S |
| 5 | Cursor, selection, hidden undo, buried symbols | One slim bar stuck to the keyboard: undo/redo, ◀ ▶ nudge, word jump, **select sentence**, em dash and quotes. Nothing else. | `KeyboardStickyView` (works on both platforms, whereas `inputAccessoryViewID` is iOS-only), the `selection` prop, sentence bounds from `splitSentences`, and an app-level undo stack | Appears yes* | M |
| 6 | Autocorrect mangling names | A per-document "autocorrect off" switch, remembered for fiction manuscripts. No app-added suggestion strip. | `autoCorrect` and `spellCheck` props ([RN docs](https://raw.githubusercontent.com/facebook/react-native-website/main/docs/textinput.md)) | Yes | S |
| 7 | Revision is overwhelming | **Read back in Unfold**: sentence reveal, clause colours, read-aloud. Tap a sentence to jump back into the editor at that spot. | Reuse `ParagraphView`, `segmentBlock`, `expo-speech` | Yes | M |
| 8 | Can't see structure | Reverse outline: the first sentence of every paragraph as a tappable list ([UW–Madison](https://writing.wisc.edu/handbook/revisinglongprojects/)) | `splitSentences` per paragraph | Yes | S |
| 9 | Lag on long documents | Write in "pages" (scenes), one small editor each, joined on export, with page and total word counts | One file and one `TextInput` per page | Yes | M |
| 10 | Inner editor; distraction | "Blind draft": earlier paragraphs show as faded, bars or hidden (Unfold's existing `UnrevealedStyle`). Nothing is ever deleted. Full-screen and keep-awake. | Render past paragraphs with `ParagraphView`. `expo-status-bar`, `expo-navigation-bar`, `expo-keep-awake`. | Yes | M |
| 11 | Resumption lag | "Where you left off": the last two sentences plus an optional note to self, shown on return | Mirror the reader's existing recap | Yes | S |
| 12 | Streak shame | Progress as words this session or this week. No streaks, badges or notifications. Optional 25-minute break nudge (Unfold's default). | Counter in the existing settings store | Yes | S |

\*`react-native-keyboard-controller` 1.22.7 ships in SDK 58's bundled modules. The SDK 58 reference page marks it `inExpoGo: true`, and Expo Go's own package list includes it with Reanimated 4.7.1 ([bundled modules](https://raw.githubusercontent.com/expo/expo/sdk-58/packages/expo/bundledNativeModules.json); [reference](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/keyboard-controller.mdx); [Expo Go](https://raw.githubusercontent.com/expo/expo/sdk-58/apps/expo-go/package.json)). But the general keyboard guide still says it is *not* in Expo Go. The library also needs `react-native-reanimated` as a peer dependency, which Unfold doesn't have yet. Confirm on a device before committing to it.

**Later, with a development build:**

- A home-screen or lock-screen "New page" widget. `expo-widgets` builds iOS and Android widgets but isn't in Expo Go, and Android support is opt-in ([widgets docs](https://raw.githubusercontent.com/expo/expo/sdk-58/docs/pages/versions/v58.0.0/sdk/widgets.mdx)).
- Reuse of the existing Windows builds as the big-screen revision desk.

**What not to build:**

- Sync. It's where the horror stories live.
- Rich text or Markdown syntax that writers have to type.
- Generative AI.
- Streaks.
- Any in-editor colouring done with styled `<Text>` children inside a `TextInput`. That pattern has a history of duplicated and dropped letters ([Lightrun mirror of RN issue](https://lightrun.com/answers/facebook-react-native-textinput-with-nested-text-field-for-styling-duplicates-letters-when-typing)). Sentence focus and clause colours belong in read-back and blind-draft views, outside the live editor.

**Prototype the editor screen before anything else.** Controlled `selection` and text on Android are the riskiest part. Multiline `TextInput` has known reports of jumpy scrolling and of characters dropped when typing overlaps a JavaScript re-render ([Lightrun](https://lightrun.com/answers/facebook-react-native-textinput-multiline-is-jumpy-and-flaky-when-pressing-new-line); [podcast listing](https://www.audible.de/podcast/Your-Users-Type-Faster-Than-Your-JavaScript-React-Native-Drops-the-Difference/B0H6KKM18N)).

**Ship it as a "Write" mode inside Unfold first.** That way, the write-then-read-back loop works on day one and the segmenter, themes and storage stay shared. Split it into a sibling app only if the audiences diverge.

## Conclusion

The research reframes the problem. Phones are not bad for writing. They are bad at editing, and most writing apps are bad at being phone apps: they're slow to open, they hide undo, and they gamble with sync. That makes the winning product narrower than a "mobile word processor". It's a fast, safe drafting surface paired with a reviewer that shows one sentence at a time. That second half is the unusual opportunity here. On a 150-word screen, a sentence is the natural unit, and Unfold already knows where every sentence and clause begins. That knowledge turns into sentence selection, reverse outlines, blind drafting and read-aloud review, which general-purpose editors can't easily copy.

Three numbers would show whether the design works. The first two can be measured on a bare editor prototype before any other feature work:

- **Tap-to-cursor time**, aiming for under one second.
- **Characters lost under fast typing on Android**, aiming for zero.
- **How often a drafting session ends with a read-back.**

The evidence base is forum posts, press, vendor docs and a handful of studies, not a survey of Unfold's own readers. A short round with five to eight ADHD writers on a prototype of moves 1, 4, 5 and 7 is the cheapest way to confirm the ranking before building the rest.
