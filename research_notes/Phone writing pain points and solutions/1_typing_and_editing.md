# Typing and editing frustrations when writing on a phone

Method note: Reddit is blocked for the search tool, and full-page fetches failed because this container's network allows only a short list of hosts. These findings come from search-result extracts of forums (Apple Community, Samsung, Obsidian, Joplin, DEVONthink, Zotero), tech press, and research abstracts. Quotes are as the search tool returned them.

## How slow and error-prone is phone typing, really?

### Takeaway
Phone typing is roughly 30% slower than a physical keyboard at best (lab), and far slower in everyday use. About one in nine keystrokes gets corrected. Speech is about 3x faster than the iOS keyboard, but it brings its own errors.

### Cited Findings
- A MobileHCI 2019 study of 37,370 volunteers found an average of 36.2 WPM on phones with 2.3% uncorrected errors, and the fastest reached 85 WPM. People typed about 70% as fast on phones as on physical QWERTY keyboards. — [Aalto University news](https://aalto.fi/en/news/smartphone-typing-speeds-catching-up-with-keyboards); [Cambridge repository](https://www.repository.cam.ac.uk/items/809c909b-9301-4cad-955d-998bdce7e0e0)
- In the same study, over 74% typed with two thumbs, which was the strongest predictor of speed. Autocorrect use correlated *positively* with speed, but word-prediction use correlated *negatively*: "the time spent thinking about the word suggestions often outweighs the time it would take you to type the letters." — [Aalto University news](https://aalto.fi/en/news/smartphone-typing-speeds-catching-up-with-keyboards); [ScienceDaily](https://sciencedaily.com/releases/2019/10/191002075925.htm)
- A field (in-the-wild) study measured an average of only 17.51 WPM (σ=5.40) in everyday mobile typing. — [Komninos et al., HCI 2018](https://strathprints.strath.ac.uk/66313/1/Komninos_etal_HCI_2018_A_glimpse_of_mobile_text_entry_errors_and_corrective.pdf)
- Speech recognition was 2.93x faster than the built-in iOS keyboard for English (153 vs 52 WPM), with a corrected error rate of 5.30% vs 11.22%. The speech condition left slightly more errors in the final text. — [Ruan et al., arXiv 1608.07323](https://www.arxiv.org/pdf/1608.07323)
- A 2017 follow-up found speech corrected error rates 16.7% lower than the keyboard in English (3.93% vs 4.72%). — [Ruan et al., Ubicomp 2017](https://faculty.washington.edu/wobbrock/pubs/ubicomp-17.pdf)
- In an eye-tracking study, glances at the text-entry area (where the typed text appears) increased with the number of errors. Eyes shuttle between keyboard and text, and error detection and correction draw visual attention. — [Aalto "How we type mobile"](https://userinterfaces.aalto.fi/how-we-type-mobile/resources/how_we_type_mobile.pdf)
- Anecdotal: "from the 90-100/110+WPM I can do on a real keyboard to the 40-45WPM I get on a phone." — [Lemmy comment](https://lemmy.world/comment/619013)

### Inferences
- Speed is not the main problem for a "light" writing app. The bigger issue is how much of the writer's attention goes into fixing errors instead of composing.
- Word-prediction strips may cost more than they save for fluent writers. An app can't remove the OS suggestion strip, but it can avoid adding its own suggestion UI.

### Gaps
- I couldn't read the full papers (the hosts were DNS-blocked), so the error-type breakdowns (where errors cluster, backspace frequency) aren't captured.

## What do people dislike about autocorrect and the keyboard itself?

### Takeaway
Autocorrect is the most visible complaint. In 2025–2026 both major keyboards (iOS 26 and Gboard on Pixel) drew waves of "it's not just you" coverage. Creative writers have a specific problem: invented names and words get "corrected".

### Cited Findings
- A Reddit thread titled "It's not just you, the iOS keyboard is broken" drew over 600 comments. Users describe wrong letters registering despite correct taps, lag, and "the" typed without the "e". — [TechRadar](https://www.techradar.com/phones/ios/youre-not-bad-at-typing-ios-26s-autocorrect-is-broken-and-theres-still-no-fix-in-ios-26-2); [Mac Observer](https://www.macobserver.com/news/ios-keyboard-is-a-mess-in-ios-26-and-users-have-had-enough/)
- Apple's iOS 26.4 notes promised "improved keyboard accuracy when typing quickly" (March 2026). — [MacRumors](https://www.macrumors.com/2026/03/18/ios-26-4-iphone-keyboard-bug-fix/). Some users said afterward that they saw no improvement. — [MacRumors forum thread](https://forums.macrumors.com/threads/ios-26-4-fixes-iphone-keyboard-accuracy-bug.2479508/page-5)
- An iPhone 17 Pro owner: autocorrect is "making insane changes and suggestions constantly and not improving or learning." — [Apple Community](https://discussions.apple.com/thread/256181619)
- Pixel owners report Gboard autocorrect changing correctly spelled words into wrong ones, across Pixel 4XL to Pixel 9 Pro XL. One summary says Google shipped a "tap-to-undo" fix in October 2025 and that users drifted to SwiftKey and Typewise. These are secondary sites. — [TechIssuesToday](https://techissuestoday.com/has-your-typing-experience-on-gboard-degraded-google-pixel-users-claim-increase-in-errors-and-typos); [Let's Data Science](https://letsdatascience.com/news/gboard-prompts-users-to-abandon-keyboard-f2ef3774)
- A writer turned off AI-based autocorrect that "had me constantly fixing ridiculous changes it made to my error-free typing." — [TechRadar](https://techradar.com/computing/websites-apps/im-a-writer-who-wont-use-generative-ai-here-are-7-ai-free-tools-that-actually-support-real-writing)
- On the Novlr writing app's roadmap, a request notes that science-fiction and fantasy writers "could see their character and place names accidentally overridden" by autocorrect. — [Novlr roadmap](https://roadmap.novlr.org/features/posts/autocorrect)
- People whose names are commonly autocorrected campaigned for fixes (2024). — [Slashdot](https://tech.slashdot.org/story/24/05/22/2015206/people-with-commonly-autocorrected-names-call-for-tech-firms-to-fix-problem)
- Long-standing wish: a way to edit the iOS autocorrect dictionary. — [Six Colors wish list](https://sixcolors.com/post/2019/11/wish-list-edit-ioss-autocorrect-dictionary/)

### Inferences
- The OS keyboard is outside the app's control. But an app *can* set `autoCorrect`/`spellCheck` per text field. It can offer a per-project "names and invented words" list. And it can make it trivial to turn autocorrect off for drafting without changing system settings.
- Trust is low: writers blame themselves ("you're not bad at typing") for OS bugs. An app that visibly protects the writer's words (e.g. highlights recent auto-changes so they can be reverted) would address a felt need. That idea needs a technical feasibility check: RN only sees the text after the change.

### Gaps
- I found no reliable numbers on how many people disable autocorrect.

## What do people dislike about cursor placement, selection, undo and formatting?

### Takeaway
Precise editing is the second big pain. Placing the cursor mid-word, selecting exactly the right span, undoing, and typing Markdown symbols all fight the finger-on-glass model. The thumb hides the very spot being edited.

### Cited Findings
- After iOS 13, users said tapping a word selects the whole word instead of placing the cursor, and they can't place it mid-word. — [Apple Community "Editing text in iOS 13"](https://discussions.apple.com/thread/250656527); [Apple Community "Placing cursor middle of word - iOS 13"](https://discussions.apple.com/thread/250746317?page=4)
- "Cursor STILL jumps around ios 17 & 17.01 upgrades." — [Apple Community](https://discussions.apple.com/thread/255323150)
- The common workaround is the spacebar trackpad (press and hold space, then slide). One user called it a stopgap: "this cannot be the solution." — [Apple Community thread set, via search extract; exact thread not confirmed](https://discussions.apple.com/thread/250746317?page=4)
- Android: holding the thumb over the text hides the cursor, so the user has to tilt the phone to see it. — [Samsung Community](https://r2.community.samsung.com/t5/Galaxy-S/typing-correction-problem/m-p/977314)
- Shake to Undo: John Gruber argues it is "impossible to discover through exploration of the on-screen UI", bad for accessibility, and risks the phone flying out of your hand. — [Daring Fireball](https://daringfireball.net/2018/08/shake_to_undo). A Tom's Guide writer: "This iPhone feature drives me insane." — [Tom's Guide](https://www.tomsguide.com/how-to/how-to-turn-off-shake-to-undo-on-iphone). Apple added a three-finger swipe undo in iOS 13. — [Gadget Hacks](https://ios.gadgethacks.com/how-to/undo-redo-typing-with-ios-13s-new-gestures-0201481/)
- Markdown symbols are buried. The Apple keyboard makes it "time-consuming to get to the various symbols one needs to use (asterisks, underscores, and so forth)." — [DEVONthink forum](https://discourse.devontechnologies.com/t/suggestion-editing-markdown-documents/20452). "Markdown is incredibly tedious on a mobile keyboard without some sort of toolbar." — [Joplin forum](https://discourse.joplinapp.org/t/feature-request-mobile-app-markdown-buttons/1709)
- Users ask for auto-pairing of Markdown syntax on iOS and Markdown-aware soft keyboards. — [Obsidian forum](https://forum.obsidian.md/t/auto-pair-markdown-syntax-on-obsidian-mobile-for-ios/20818); [Obsidian forum](https://forum.obsidian.md/t/feature-soft-keyboard-enhanced-to-support-markdown/55420)
- Some Android users switch keyboards (Unexpected Keyboard: symbols "a small swipe away"). — [Joplin forum](https://discourse.joplinapp.org/t/useful-keyboard-on-android-for-typing-markdown-unexpected-keyboard/23368)

### Inferences
- An app can fix much of this inside its own UI. Options: a toolbar above the keyboard with cursor-nudge arrows, word-jump, select-sentence, undo and redo buttons, and the few symbols the writer actually uses. Or skip markup entirely and write plain text.
- Undo should be a visible button, not a hidden gesture.

### Gaps
- I found no quantitative data on how often selection mistakes happen.

## What do people dislike about dictation as an alternative?

### Takeaway
Dictation is fast, but writers complain about invented punctuation, mid-sentence capitals, and misheard names. Cleaning up afterwards eats the speed gain.

### Cited Findings
- iPhone users report random commas and capital letters mid-sentence after updates, and having to fix whole phrases that dictation "seems to have invented." — [Apple Community "iPhone dictation adding random commas after update"](https://discussions.apple.com/thread/254440812?page=4); [Apple Community "Nonsensical punctuation with dictation"](https://discussions.apple.com/thread/254931135)
- The usual workaround is to turn off auto-punctuation and say punctuation aloud. Some users report that this setting has disappeared in newer iOS versions (unconfirmed). — [Apple Community](https://discussions-jp-prz.apple.com/thread/255341545)
- One phone-novelist found the phone "better for reading back or looking at the outline," and dictated while walking. The search extract didn't say which of two Substack comment threads this came from. — [Substack comments A](https://thehyphen.substack.com/p/how-to-write-a-debut-novel-on-your/comments); [Substack comments B](https://renanbernardo.substack.com/p/how-i-wrote-a-65000-word-novel-on/comments)

### Inferences
- Dictation works best as a capture channel for rough drafts, with a cleanup pass later. A light app shouldn't build its own speech recognition. The system keyboard's mic already works in any text field.

### Gaps
- I couldn't read the full Substack pieces (blocked host), so the details of the phone-novelist accounts are thin.

## What do people dislike about the keyboard covering the text?

### Takeaway
When the keyboard opens, it can cover the line being typed or force awkward scrolling. This is an app bug (no keyboard-inset handling), and it's especially common on Android.

### Cited Findings
- Zotero Android: the app doesn't resize, so "the keyboard (Gboard) is always covering the screen." — [Zotero forums](https://forums.zotero.org/discussion/131930/android-keyboard-covering-ui-text-effectively-cant-use-app)
- Adobe Express Android: "The keyboard overlays the bottom section of the canvas, hiding editable text." — [Adobe Community](https://community.adobe.com/t5/adobe-express-bugs/viewport-bug-on-mobile-android/idi-p/15543872)
- An app builder: the same screen works on iOS but not Android. — [Adalo forum](https://forum.adalo.com/t/android-bug-keyboard-covers-text-input-field-and-screen-doesn-t-move-up-urgent/59961)
- iOS too: "How can I stop keyboard from hiding text in iOS 26 Notes app?" — [Apple Community](https://discussions-jp-prz.apple.com/thread/256138091)
- Discourse: the mobile keyboard covers the interface and blocks scrolling. — [Discourse Meta](https://meta.discourse.org/t/mobile-keyboard-covers-interface-and-does-not-allow-the-user-to-scroll/363505/8)

### Inferences
- An app can fix this itself. Use keyboard-aware layout, and keep the caret line in the upper-middle of the visible area ("typewriter" positioning).

### Gaps
- None material.
