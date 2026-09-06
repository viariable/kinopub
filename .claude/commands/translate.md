---
description: Rebuild a new kino.watch APK into an English-translated, side-by-side-installable build
---

Follow **AGENTS.md** in this repo's root, completely and in order, to turn a freshly
dropped original `kino.watch` APK into a translated, patched, re-signed build. That file
is the authoritative runbook — read it in full before doing anything, don't rely on memory
of a previous run, since obfuscated names change between app versions.

Argument (optional): `$ARGUMENTS` — path to the new original APK. If not given, look for
the most recently added `*.apk` file in the project root that is not already one of this
pipeline's own outputs (outputs are typically named `*-en.apk` / `*-signed.apk` /
`*-aligned.apk`), and confirm with the user before proceeding if it's ambiguous which file
is the fresh input.

Do the following, in this order:

1. **Sanity-check the input file.** Run `file <apk>` and confirm it reports `Zip archive
   data`. If it reports `HTML document` or anything else, stop and tell the user the
   download is wrong (AGENTS.md §Pitfall 0) — do not attempt to decompile it.

2. **Decompile** with `apktool d <apk> -o <name>-decompiled -f`.

3. **Apply `translation-memory.json` first.** Load it and do exact-match replacements
   across the resource files listed in AGENTS.md §1 and the smali `\uXXXX`-escaped strings
   in §2. This should cover the large majority of strings without needing fresh
   translation, since UI copy is mostly stable release to release.

4. **Find what's new.** Run both verification greps from AGENTS.md §8 (the resource-level
   Cyrillic scan and the smali `\uXXXX` scan, the latter with **zero path exclusions** —
   re-read §2's warning about R8 hiding app code inside `androidx.*`/`com.google.*`-looking
   packages before assuming a clean scan means nothing's left). Translate anything not
   already covered by the memory file. Watch for the aapt2 apostrophe-escaping gotcha in
   §1 before the first rebuild attempt.

5. **Re-apply the six structural patches from scratch** — do not reuse old class/method
   names from a prior run, they will not exist in a re-obfuscated build. Rediscover each by
   the patterns described in AGENTS.md:
   - §3: neutralize the anti-tamper logic bomb
   - §4: rename the package/applicationId and every provider authority (manifest +
     hardcoded literals in code + `searchable.xml`) for side-by-side install, and bump
     `app_name`
   - §5: patch the `Item` model's title getter to prefer the post-`/` (original-language)
     half of the combined title string — then search for *every* `SerializedName("title")`
     field across the tree and repeat the patch on any other independently-consumed model
     (e.g. the Watch History screen uses its own separate DTO chain, not the shared `Item`
     model — this bit us once already, don't assume one fix covers every screen)
   - §6a: patch the audio-track selector to prefer an English-labeled track when no
     per-movie choice is already remembered — match a bare `"EN"` substring, not `"(EN)"`
     with parentheses (see the §6a gotcha: real label text turned out to be plain
     `"ENG #03"`-style with no punctuation, and an over-specific match silently matched
     nothing with no error) — mind the register-format gotcha documented there for any
     smali edit, not just this one
   - §6b: patch the subtitle-track selector so nothing auto-selects on a fresh title unless
     a per-movie choice was already remembered manually (remove the forced+`"RUS"`-label
     auto-pick path) — confirm this is still the wanted behavior before reapplying blindly,
     it was an explicit preference, not the only reasonable default
   - §6c: a *different* file/concern from §6a/§6b — the manual track-picker dialog's row
     ordering (pin `"Оригинал"`→`"Original"`-rewritten audio tracks first, then
     English-matching tracks, for both the audio and subtitle dialogs — same bare-`"EN"`-not-
     `"(EN)"` gotcha applies here too). Check first whether the subtitle
     branch still has its own pre-existing sort infrastructure to extend, and whether the
     audio branch still lacks one (may need the same collect-into-list-then-sort
     restructuring as before, or may already be simpler if a future version unifies both
     branches) — this was the largest/riskiest of the six patches, most likely culprit if
     the audio or subtitle picker dialog crashes or misbehaves

6. **Rebuild, zipalign, sign, verify** per AGENTS.md §7.

7. **Run the full verification checklist** in AGENTS.md §8 before reporting completion.

8. **Refresh `translation-memory.json`** per AGENTS.md §9 (diff pristine-original vs.
   finished build; don't hand-transcribe) so the next `/translate` run has to do even less
   work.

If any assumption in AGENTS.md doesn't hold for this new APK (resource file moved/renamed,
a described pattern isn't found, an unexpected build error) — stop and ask rather than
improvising silently, and propose updating AGENTS.md with whatever changed once resolved.
