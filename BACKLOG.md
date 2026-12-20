# Rusul backlog

Ideas for Rusul, each with a suggested plan. This is a proposal for discussion:
nothing here is decided, and the order can change.

Size is a rough guess: **S** is a small change, **M** touches several parts of
the app, **L** should be split into smaller pull requests.

## Overview

| # | Item | Size | Needs first |
|---|---|---|---|
| 1 | [Review the context texts](#1-review-the-context-texts) | L | PR #55 |
| 2 | [Improve the context colours](#2-improve-the-context-colours) | S | PR #55 |
| 3 | [Filter contexts by prophet and topic](#3-filter-contexts-by-prophet-and-topic) | M | PR #55 |
| 4 | [Word summary menu](#4-word-summary-menu) | M | PR #54 |
| 5 | [Workspace layout, like a code editor](#5-workspace-layout-like-a-code-editor) | L | 4 |
| 6 | [AI assistant beside the text](#6-ai-assistant-beside-the-text) | L | An AI provider; 5 for its place on screen |
| 7 | [Own database](#7-own-database) | L | A decision on the database |
| 8 | [Login and accounts](#8-login-and-accounts) | M | 7 |
| 9 | [Study sessions](#9-study-sessions) | M | 7 and 8 to save to an account |
| 10 | [Tabs inside a session](#10-tabs-inside-a-session) | M | 9 |

## Suggested order

1. **Now:** 2, 3 and 4. They need no backend work. The review (1) can run
   alongside them, a few suras at a time.
2. **Next:** 7, then 8. Accounts and saved sessions build on them.
3. **Then:** 9 and 10.
4. **Try early, as an experiment:** 5, on a separate page, so the current app
   stays as it is. Add 6 once the layout feels right.

---

## Contexts (السياقات)

### 1. Review the context texts

**Goal:** the contexts of all 114 suras are accurate and reviewed by a person.

**Today:** all 2,553 passages are a first draft. Outside sura 16, the borders
were set from the opening words of the verses, not from their full text.

**Plan**
1. Agree on what a reviewer checks: borders, theme, title.
2. Record a review state per sura (draft or reviewed) and show it in the app.
3. Start with the short suras to test the process, then go on in small groups.
4. One pull request per group, so each is easy to read and discuss.

**Done when:** every sura is marked reviewed and `npm run check:contexts` passes.

### 2. Improve the context colours

**Goal:** contexts are easy to tell apart and comfortable to read.

**Today:** there are 27 theme colours, so some look alike.

**Plan**
1. Collect examples where neighbouring contexts look too similar.
2. Group related themes into colour families, so a colour also says something
   about the meaning.
3. Check text contrast in light and dark mode, and for colour-blind readers.
4. Consider a setting for colour strength.

**Done when:** neighbouring contexts are clearly different in every sura, in both
modes, and no verse moves when the colours are switched on.

### 3. Filter contexts by prophet and topic

**Goal:** choose إبراهيم, موسى or a topic, and see every context about it.

**Today:** each passage has one theme. There is no information about people.

**Plan**
1. **Topics first:** they can use the existing themes, so no new data is needed.
2. **Prophets:** add optional tags to each passage, such as `ibrahim` or `musa`.
   A passage can have more than one.
3. Suggest tags from the names in the verses, then check them by hand. Many
   passages speak about a prophet without naming him.
4. In a sura: keep the chosen contexts coloured and fade the others.
5. Across the Quran: list the matching contexts by sura, each linking to its verses.

**Done when:** choosing a prophet or topic works inside a sura and across the
Quran, and the checker reports unknown tags.

---

## Reading and analysis

### 4. Word summary menu

**Goal:** click a word in the sura or verse view and get a short summary of its
aspects: dictionary, letters, derivatives (مشتقات) and more.

**Today:** in the verse view, a click opens a side panel with the dictionary and
the `رتل` search. In the sura view, a click selects the whole verse.

**Plan**
1. Build one menu for both views, with a short line per aspect:
   - root and first dictionary meaning
   - letters and their meanings
   - number of derivatives, with the most frequent ones
   - number of occurrences and suras
2. Clicking a line opens the full view of that aspect.
3. Start with the verse view. Then choose a gesture for the sura view that does
   not clash with selecting a verse or with double-click.
4. Use a bottom sheet on phones.

**To decide:** how a word is selected in the sura view (click, long press or
right-click).

**Done when:** the menu works in both views, by mouse, touch and keyboard.

### 5. Workspace layout, like a code editor

**Goal:** the Quran text is in the centre like source code, with the assistant
beside it and the aspects (letters, dictionary and so on) in a panel below.

**Today:** these tools are on separate pages, tabs and drawers.

**Plan**
1. Draw a simple mockup and agree on it.
2. Build it on its own page, for example `/workspace`, with existing components.
3. Selecting a word or verse updates every panel.
4. Let readers resize and hide panels, and remember their choice.
5. On phones, show one panel at a time.
6. Try it with a few readers before deciding if it replaces the current view.

**Done when:** a reader can study a word without leaving the text, and we have
feedback for a decision.

### 6. AI assistant beside the text

**Goal:** ask questions about the selected word, verse or context.

**Today:** the chat in the notes view (`UserChat.vue`) is a placeholder that
returns a fixed reply.

**Plan**
1. Agree on how it should answer. Following Rusul's philosophy, it points to
   verses, roots and repeated words, and leaves the conclusion to the reader.
2. Choose an AI provider and a monthly budget.
3. Call it from the Express backend only, so the key never reaches the browser.
4. Send the selected text with each question, taken from our own data.
5. Link every verse it mentions, and check that the reference exists.
6. Add usage limits per reader.

**Done when:** answers link to real verses, AI text is clearly labelled, and
costs are limited.

---

## Backend

### 7. Own database

**Goal:** our own database structure, behind our own backend, instead of Supabase.

**Today:** the app talks to Supabase directly for login, `user_notes` and
`user_settings`. The Express backend reads the Quran from JSON files and has no
database.

**Plan**
1. Choose the database. Suggestion: PostgreSQL. Supabase runs on it too, so the
   existing tables can be moved more easily.
2. Agree on the first tables:
   - `users`, `user_settings`
   - `notes` (linked to a word, verse or context)
   - `sessions`, `session_tabs`, `saved_searches`
3. Keep the Quran text in its files. It does not change, and that is simple.
4. Manage changes to the structure with migration files in git.
5. Add API routes in Express, then move notes and settings over one at a time.
6. Export the Supabase data and test the move on a copy first.
7. Set up automatic backups before real users depend on it.

**To decide:** where it is hosted, and whether to replace Supabase completely or
keep it for login only.

**Done when:** notes and settings work through our API and no data is lost.

### 8. Login and accounts

**Goal:** readers have an account that keeps their notes, settings and sessions.

**Today:** email, Google and Facebook login exist through Supabase.

**Plan**
1. Check what works today and list what is missing.
2. Use a proven login library or service. Do not write password handling ourselves.
3. Cover sign-up, email confirmation, password reset and sign-out.
4. Make sure the backend only returns a reader's own data.
5. Let readers export and delete their data.
6. Plan how existing accounts move over.

Reading and searching should stay open without an account.

**Done when:** the full login flow works, and one reader cannot open another
reader's data.

---

## Study sessions

### 9. Study sessions

**Goal:** start a session, give it a title, work in it, stop, and return to it later.

**Today:** the app keeps only the last five searches, in the browser.

**Plan**
1. Define a session: title, start and end, tabs, searches and notes.
2. Add the steps: start, name, pause or stop, save, reopen, rename, delete.
3. Save automatically, so nothing is lost if the browser closes.
4. Save what was searched, not the full results, to keep sessions small.
5. Add a page with all sessions and a search by title.

**Possible shortcut:** a first version can save in the browser only, without
waiting for 7 and 8. Sessions would move to the account later.

**Done when:** a saved session reopens exactly where the reader stopped.

### 10. Tabs inside a session

**Goal:** keep several suras, verses and searches open side by side.

**Plan**
1. A tab holds one view: a sura, a verse or a search.
2. Open, close, reorder and rename tabs.
3. Each tab remembers its place in the text.
4. Change the parts of the app that assume only one open sura or search. This is
   most of the work.
5. Keep links and the Back button working.

**Done when:** switching tabs keeps each one's place, and tabs are saved with
the session.

---

## Questions for Kais

1. Does this order fit your plans for Rusul?
2. Database: where should it run, and should Supabase go completely?
3. AI assistant: do we want one, and who pays for it?
4. Who can help review the context texts?
