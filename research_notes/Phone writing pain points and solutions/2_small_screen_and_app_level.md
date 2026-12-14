# Small-screen and app-level frustrations with mobile writing apps

Method note: findings come from search-result extracts (forums, app-store review summaries, vendor docs, tech press). Full pages couldn't be fetched from this container, and Reddit was blocked for the search tool.

## What makes long documents and revision hard on a phone?

### Takeaway
A phone shows roughly a quarter of what a laptop shows. Writers find drafting on a phone workable, but they find revising a whole draft there overwhelming. Big general-purpose editors also get laggy as a document grows.

### Cited Findings
- "A phone shows you roughly 100 to 150 words at a time depending on font size. A laptop screen shows 400 to 500." The same guide says editing is worse than drafting on mobile. — [Lilach Bullock, freelance writing from your phone](https://www.lilachbullock.com/freelance-writing-from-your-phone/)
- A Writer's Digest author: "When I finished the first draft of my book, the idea of revising a huge swath of text on a tiny screen felt overwhelming for me." They found the phone "best kept for certain parts of the writing process." — [Writer's Digest](https://www.writersdigest.com/holding-time-for-creativity-in-your-hands-using-your-phone-as-a-tool-in-the-writing-process)
- SFWA author Priya Chand (July 2024) says phones aren't built for easy editing. She plans a piece's overall structure ahead of time and composes sentences in her head before typing. — [SFWA "Phoning It In"](https://sfwa.org/2024/07/09/phoning-it-in-finding-time-to-write-in-unexpected-places/)
- A phone-novelist found the phone "better for reading back or looking at the outline" (one of two Substack comment threads). — [Substack comments A](https://thehyphen.substack.com/p/how-to-write-a-debut-novel-on-your/comments); [Substack comments B](https://renanbernardo.substack.com/p/how-i-wrote-a-65000-word-novel-on/comments)
- Google Docs mobile: reviewers say "it starts lagging a bit if my document begins getting too long," with trouble around 10,000+ words. Another user hit trouble with a ~4,000-word document with tables on an iPad Pro. One reviewer lost about an hour of edits that "simply disappeared both locally and remotely" while adding to the end of a large document. Suggested edits can't be *made* from the phone apps. — [Google Docs App Store listing](https://apps.apple.com/gb/app/google-docs/id842842640); [Latenode community](https://community.latenode.com/t/performance-issues-persist-with-google-docs-on-latest-ipad-pro/13065); [PCWorld](https://www.pcworld.com/article/2994994/android/6-google-docs-tips-for-android-ios.html)
- Android Google Docs with 200+ page documents: scrolling is "jumpy". Print layout scrolls but turns off editing. — [Android Central forums](https://forums.androidcentral.com/threads/scrolling-google-docs.856403)
- Apple's own Journal app: "Journal app typing latency increases with entry length." — [Apple Community](https://discussions.apple.com/thread/256191620)
- Obsidian mobile: "[Mobile] Obsidian's typing speed performance is slower and more inconsistent than other apps." — [Obsidian forum](https://forum.obsidian.md/t/mobile-obsidians-typing-speed-performance-is-slower-and-more-inconsistent-than-other-apps/111200)
- Notion's April 2021 release notes say typing lag "decreased by 20%… (especially on large pages)." So long-page lag was a known issue. — [Notion releases 2021-04-21](https://www.notion.com/en-gb/releases/2021-04-21)
- Product Hunt thread: "I'm tired of using Notion on my commute. Typing on my phone is too inconvenient." — [Product Hunt](https://www.producthunt.com/discussions/i-m-tired-of-using-notion-on-my-commute-typing-on-my-phone-is-too-inconvenient-any-solutions)
- Standard revision advice for long drafts is the "reverse outline": one line per paragraph, so you can see the structure without scrolling. — [UW–Madison Writing Center](https://writing.wisc.edu/handbook/revisinglongprojects/)

### Inferences
- A light writing app should own the drafting moment and the "read it back" moment. It shouldn't try to be a full revision suite on a 6-inch screen.
- A reverse-outline view (first sentence of each paragraph, tappable) fits the small screen well. Unfold already has sentence segmentation and paragraph structure.
- Typing latency must not grow with document length. Splitting a long piece into scenes or sections, each its own editor instance, avoids it.

### Gaps
- I found no systematic benchmark of typing latency vs document length across apps. The evidence is per-app complaints.

## How do sync failures and data loss show up, and how much do people fear them?

### Takeaway
Silent data loss is the complaint with the highest stakes. iCloud conflicts that the editor never surfaces, sync that overwrites newer text, and deletions that spread across devices all appear repeatedly. Several apps answer with local version history.

### Cited Findings
- Dominik Mayer (2023), "iCloud Drive Silently Deletes Your Content": iCloud detected a conflict between versions on Mac and iPhone and couldn't merge them. Editors without conflict handling let iCloud pick a version silently, and recent edits were lost. A 2026 arXiv paper quotes him: "the core issue is the product decision to not be transparent about version conflicts." — [Mayer blog snapshot](https://perma-web.pages.dev/snapshots/https__www.dominikmayer.com_2023_09_icloud-drive-silently-deletes-your-content_-2023-10-05T19_08_12.290Z); [arXiv 2602.19433](https://arxiv.org/html/2602.19433v1)
- Obsidian user: "there was no warning about a conflict and no duplicate or 'conflict file' was created, and the original content seemed permanently lost." — [Obsidian forum](https://forum.obsidian.md/t/icloud-data-loss-issue-sync-conflict-handling/113584). Also "Obsidian Sync on iPhone Overwrites Newer Data, Causing Data Loss." — [Obsidian forum](https://forum.obsidian.md/t/obsidian-sync-on-iphone-overwrites-newer-data-causing-data-loss/85214)
- An Apple Notes user reported syncing rolled a note back to a version from weeks earlier. — [Apple Community](https://discussions-jp-prz.apple.com/thread/253023507)
- A Joplin user found that switching sync targets spread a deletion to the new target. Another recovered notes by exporting from a second phone that still had them. — [Joplin forum](https://discourse.joplinapp.org/t/entire-notebook-got-deleted-how-can-i-recover-it/4728); [Joplin forum](https://discourse.joplinapp.org/t/how-to-get-deleted-notes-back-app-deleted-notes/41986)
- "Lost writing due to faulty syncing" (Scrivener). — [Literature & Latte forum](https://forum.literatureandlatte.com/t/lost-writing-due-to-faulty-syncing/47045)
- iA Writer says it relies on Apple's APIs, so "there's very little we can do about sync problems." If a conflict occurs, "Writer will ask you to choose one or more versions to keep." — [iA Writer iCloud help](https://ia.net/writer/support/help/icloud/icloud-iphone). iA Writer on Android keeps a local backup of edits for recovering lost work. — [iA support](https://ia.net/?p=22707)
- LiteWriter moves deleted chapters to a recycle bin and can restore from snapshots. — [LiteWriter docs](https://onelitecore.github.io/LiteWriter/en/docs/data-recovery)
- First-person phone-novelist account: lost a significant chunk of the text "when a toddler opened the app." The search extract didn't name which result page this came from, so the attribution is unconfirmed and the claim was left out of the report. — [Goodreads author blog (candidate)](https://www.goodreads.com/author_blog_posts/634914-how-2?tab=book)

### Inferences
- Unfold already stores locally and uploads nothing. A local-first writing app avoids most of these failure modes by design. It can add continuous autosave, a per-document version history ("snapshots"), and a trash bin.
- If sync is ever added, conflicts must be *shown*, never silently resolved.
- The "toddler opened the app" case argues for an easy undo of large deletions and for snapshots, not for passcodes.

### Gaps
- I found no prevalence data. These are failure anecdotes, but they recur across many apps.

## What do people dislike about slow launch, bloat and capture friction?

### Takeaway
Users measure a writing app by the time from tap to typing. Obsidian users report 4–10 second mobile launches and explicitly ask for a "lite" mode. Drafts built its identity on opening straight to a blank page with the keyboard up.

### Cited Findings
- Obsidian forum requests: "Mobile, startup: Reduce the time until the user can write" and "Can we have a Obsidian Lite Mode in Mobile App." — [Obsidian forum](https://forum.obsidian.md/t/mobile-startup-reduce-the-time-until-the-user-can-write/57450); [Obsidian forum](https://forum.obsidian.md/t/can-we-have-a-obsidian-lite-mode-in-mobile-app/103942)
- Reported Obsidian mobile startups: 4.8 s for a 1,406-file vault; 5–10+ s for a paying Sync user; about 8 s on an iPhone 17 in 2026 ("iOS 4-8 Second Boot Time"). — [Obsidian forum](https://forum.obsidian.md/t/ios-4-8-second-boot-time/119292); [Obsidian forum](https://forum.obsidian.md/t/extremely-slow-ios-app-wakeup/108392); [Obsidian forum](https://forum.obsidian.md/t/obsidian-android-slow-startup-performance-and-misleading-startup-time-breakdown/95793)
- An older developer reply (2021): "things are just slow on older Android phones… there isn't much we can do." — [Obsidian forum](https://forum.obsidian.md/t/bug-android-app-extremely-slow-to-launch/28271)
- Notion's engineering blog acknowledged long-standing feedback that its Android app was hard to use because of startup time and slowness. — [Notion blog](https://www.notion.com/blog/notion-on-android-is-now-more-than-twice-as-fast-to-launch)
- Drafts' docs: "When you first launch drafts, it opens ready for you to type so you can jot down your thoughts without fumbling around creating new documents, naming them, digging through folders." — [Drafts docs](https://docs.getdrafts.com/gettingstarted/). App Store: "Drafts opens to a new page with the keyboard ready." — [App Store](https://apps.apple.com/us/app/drafts/id1236254471)
- A design analysis of Drafts: "Every app open presents a new empty draft with no navigation, no file picker, and no decisions required before the first keystroke… the app's most common state is empty." — [Blake Crosley design guide](https://blakecrosley.com/guides/design/drafts)
- A counterpoint in Drafts reviews: a user disliked the automatic new draft on returning to the app and couldn't find how to turn it off. — [App Store reviews (search extract)](https://apps.apple.com/gb/app/id1236254471)

### Inferences
- The success metric for a "light" app: time from tap to cursor blinking, under ~1 second on a mid-range Android phone.
- Default to "resume where I was" or "new page", but make it a setting. Users disagree about the Drafts model.

### Gaps
- I couldn't read the forum threads in full (host blocked), so I don't have direct quotes about losing the thought while waiting.

## What do people dislike about pricing, lock-in, and features they didn't ask for?

### Takeaway
People resent stacking subscriptions and proprietary formats, and they increasingly resent generative-AI features in writing tools. Plain-text or Markdown files that outlive the app are the trusted alternative.

### Cited Findings
- Ulysses' 2017 switch to subscription met heavy pushback. Commenters said "one single subscription doesn't do that but many of them combined do" and "I don't think I can justify *another* subscription." Others defended it as fair for daily use. The search extract didn't confirm which thread page holds each quote. — [MacRumors forums](https://forums.macrumors.com/threads/mac-and-ios-writing-app-ulysses-transitions-to-subscription-model.2061019/page-2); [TechCrunch](https://techcrunch.com/2017/08/11/popular-writing-app-ulysses-switches-to-subscription-model/?ncid=rss). This material is mostly from 2017.
- Plain-text advocates suggest a portability test: delete the app and check whether the files still work. "If the tool insists on importing your files into its own format, walk away." — [DEV: escape note-taking lock-in](https://dev.to/alanwest/how-to-escape-note-taking-lock-in-with-plain-markdown-and-git-3lpk)
- HN commenters prefer apps that are "a folder of plain text files" (Notational Velocity/nvAlt/Obsidian style). — [Hacker News](https://news.ycombinator.com/item?id=49866597)
- Grammarly disabled its AI "Expert Review" feature (March 2026) after backlash from writers whose names it used as AI personas. — [Engadget](https://engadget.com/ai/grammarly-has-disabled-its-tool-offering-generative-ai-feedback-credited-to-real-writers-201614257.html); [AppleInsider](https://appleinsider.com/articles/26/03/12/grammarly-wisely-killed-off-feature-that-plagiarized-top-writers-voices)
- TechRadar ran a piece by "a writer who won't use generative AI" listing AI-free tools. — [TechRadar](https://techradar.com/computing/websites-apps/im-a-writer-who-wont-use-generative-ai-here-are-7-ai-free-tools-that-actually-support-real-writing)
- Substack's AI detector (2026) drew writer backlash over false positives. — [eWeek](https://www.eweek.com/de/news/substack-ai-detector-writer-backlash/)

### Inferences
- A "light" app can turn these into positioning. No account, no subscription required to write, plain-text export or storage, and no generative AI rewriting the writer's words.

### Gaps
- I found no recent (2025–2026) survey quantifying subscription fatigue specifically for writing apps.
