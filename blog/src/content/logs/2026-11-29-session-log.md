---
title: "2026-11-29 Session Log"
date: 2026-11-29
description: "Nativ: hand-made touch selection on every reading surface, a corrected word-translation gate, and the phone A-B audio player with guest-to-account audio carry-over"
tags: ["nativ"]
---

## Topics Covered Today

- [Mobile Selection & Word Translation](#mobile-selection--word-translation) — finger selection on chat, notes and the side panel; numbered word meanings
- [Phone Audio Player & Guest Status](#phone-audio-player--guest-status) — A-B player on phones, guest audio moving to the account, a stuck "Analyzing" label

---

## Mobile Selection & Word Translation

> Phone feedback on chat and PDF selection: a drag selecting everything, the popup far from the selection, iOS's own menu covering it, unnumbered word meanings, small chat text. One commit, pushed and deployed.

### What Changed

- **Hand-made touch selection beyond the PDF**: chat messages, the note window and the side panel's memo/vocab rows now use the same long-press-and-handles selection the PDF viewer already had. Two measured causes made the browser's own selection unusable:
  - The mobile popup laid a full-screen tap-to-dismiss backdrop. Dragging a native handle across it hit-tested the backdrop, so the selection jumped to the end of the document (179 characters in both WebKit and Chromium).
  - iOS draws its Copy / Search menu beside any native selection, right over the app's popup, and no web page can turn that menu off.
- **Shared code**: the selection pieces moved out of the PDF folder into common modules. Regions opt in with a `data-touch-text` attribute; inputs, editors and buttons keep the browser's behaviour.
- **Edge cases fixed after review**: only visible words are candidates (no grabbing lines hidden behind a scroller); words split by an inline element no longer gain a stray space (`das Haus.`, `これは猫です`) while PDF runs keep theirs; the selection re-measures when its region moves (checked once per frame, about 0.001ms).
- **Scroll performance**: the non-passive `touchmove` listener is now bound only while a finger is selecting — zero listeners at idle, instead of one permanent listener per surface making every scroll wait on JavaScript.
- **Word translation gate**: when Google fails and GPT answers a word lookup, the answer is checked before it is cached forever. It now numbers bare, bulleted and CJK-numbered meanings; rejects blank, repeated and refusal meanings; allows one meaning equal to the word (Hotel → hotel); and no longer rejects anything containing "error". 18 tests, 10 of which fail on the old gate. Re-running the new gate over all 485 production rows rejected none.
- **Cache cleanup**: 9 malformed rows (blank meanings, refusals stored as meanings, `her / her / her`) deleted from production.
- **Readability**: the popup keeps line breaks in translations; phone chat text and input went from 14px to 16px.

### Key Decisions

- Hand-made selection rather than moving the popup above the selection — iOS's menu position is undocumented, so moving the popup only lowers the odds of overlap.
- Side panel regions per row, not the whole panel body — rows scrolled behind the list's edge were reachable by a drag.
- Header stays on top for now. Moving only the PDF↔chat switch into the bottom toolbar was offered; a header toggle was advised against because the tapped button jumps away.

### Lessons

- A phone test once ran stale code: the dev server kept serving an old CSS chunk after edits. When a phone result contradicts a fresh build, suspect the dev server before the code.

### Next

- [ ] Unify translation language codes (`de` and `de-DE` are cached separately)
- [ ] A "save to vocab" button next to the selection popup's translation
- [ ] Phone input is still 14px in landscape and on iPad, where iOS zooms on focus

---

## Phone Audio Player & Guest Status

> The A-B audio player came to phones, a guest's audio now follows them to their account on sign-in, and a guest "Analyzing" label that never cleared was fixed. Six commits over three days, all deployed and checked on real devices.

### What Changed

- **A-B player on phones**: each PDF gets its own on-device audio vault, and the player docks above the PDF toolbar as a two-stage sheet — a 44px collapsed bar, a one-row landscape layout, desktop untouched.
- **Vault robustness**: transient errors and deletes during an import no longer lose or strand audio.
- **Guest → account**: on sign-in, a guest's PDF audio (files, segments, connected folders) moves to the account in the background, and the PDF never waits for it. Failures are retried at start-up.
- **Stuck "Analyzing" fixed**: guests now get the same periodic index-status checks as signed-in readers, so long or scanned PDFs leave "Analyzing" without a reload. Status never moves backwards, and a 404 during another tab's upload is retried rather than stored as failed.
- **Small polish**: the sheet's first collapse now animates when it opens straight into the list.

### Key Decisions

- Guest audio moves in the background — a blank PDF while audio copies was worse than a briefly empty list.
- Guest status tracking reuses the signed-in polling path instead of a new endpoint: one code path, no backend change.

### Next

- [ ] Find why one end-to-end test fails locally while production works
- [ ] A signed-in index-status end-to-end test in CI
- [ ] Deleted audio segments can reappear if deleted during the few seconds a guest move runs
