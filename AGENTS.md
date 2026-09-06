# kino.watch APK — English translation pipeline

This repo takes an original (Russian-language) `kino.watch` Android APK and produces
a re-signed, English-translated build that can be installed **side-by-side** with the
original app. This document is the complete runbook: follow it top to bottom on a new
APK drop and every known pitfall from the first pass is called out so it doesn't cost
time again.

A `/translate` project command wraps this whole pipeline — see `.claude/commands/translate.md`.
`translation-memory.json` holds every Russian→English string pair discovered so far;
reuse it first, only translate what's new.

## 0. Prerequisites

- `apktool` (tested with 2.11.0)
- Android SDK `build-tools` with `zipalign` and `apksigner` (tested with 35.0.0), typically
  at `~/Library/Android/sdk/build-tools/<version>/`
- A debug keystore at `~/.android/debug.keystore` (password `android`, alias
  `androiddebugkey`). This is created automatically by Android Studio/Gradle. If missing:
  ```
  keytool -genkey -v -keystore ~/.android/debug.keystore -storepass android \
    -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 \
    -dname "CN=Android Debug,O=Android,C=US"
  ```
- `python3` for all bulk text-processing steps below (do not hand-edit hundreds of strings).

## High-level pipeline

1. Decompile: `apktool d NEW.apk -o work-decompiled -f`
2. Apply resource-level translations (§1) — mostly reusable from `translation-memory.json`
3. Apply hidden smali-level string translations (§2) — same memory file, but expect new
   hits; **the naive search misses almost everything**, read §2 carefully
4. Re-apply the six structural code patches from scratch (§3, §4, §5, §6a, §6b, §6c) — obfuscated
   class/method names are **not stable** across app versions, so these must be
   rediscovered by pattern, not by reusing old file paths
5. Rebuild → zipalign → sign → verify (§7)
6. Run the verification checklist (§8) before declaring done
7. Refresh `translation-memory.json` (§9)

---

## §1. Resource-level translation (data-driven, mostly stable across versions)

App-specific Russian text lives in these resource locations (as opposed to compiled-in
AndroidX/library defaults, which are already in English and must **not** be touched):

- `res/values/strings.xml` — contains ~450 entries but only a subset (~166 last time) are
  actual app strings; the rest are English AndroidX/ExoPlayer/Material library strings
  (`abc_*`, `exo_*`, `mtrl_*`, `m3_*`, etc.) mixed into the same file. Only translate the
  Cyrillic ones.
- `res/values/arrays.xml` — `<string-array>` items (settings dropdowns, filter dropdowns)
- `res/menu/drawer_view.xml`, `res/menu/speed_menu.xml` — hardcoded
  `android:title="..."` instead of `@string` references
- `res/xml/preferences_settings.xml` — hardcoded `android:title="..."` on several
  `<Preference>`/`<CheckBoxPreference>` entries
- `res/layout/*.xml` and `res/layout-land/*.xml` — hardcoded `android:text="..."` in
  several activity layouts. Last time: `activity_filter`, `activity_activate`,
  `activity_search`, `activity_isee`, `activity_settings`, `activity_tv`,
  `activity_speedtest` (+ `layout-land` variant), `activity_history`,
  `activity_collections`, `movie_info_table` (+ `layout-land` variant), `app_bar_main`.

**Do NOT touch** `res/values-XX/strings.xml` (XX = `ru`, `kk`, `ky`, `mn`, `be`, `bg`, `mk`,
`uk`, `sr`, …). These contain Cyrillic too, but they're legitimate AndroidX/library
translations for *other* device locales, not app content — the app's own strings have no
locale-specific overrides, so translating the default `res/values/` is sufficient
regardless of the device's language setting.

**Finding all targets:**
```
grep -rlP '[\x{0400}-\x{04FF}]' res | grep -v '^res/values-'
```

**Gotcha — aapt2 apostrophe escaping.** Any translated string containing an unescaped `'`
(e.g. `Don't show again`) fails the `apktool b` resource-compile step with
`error: unescaped apostrophe in string`. Escape as `Don\'t`, or leave the whole value
wrapped in double quotes if it already was (`"Don't"` is valid as-is). Scan for this
before rebuilding — it's a wasted build cycle otherwise.

---

## §2. Hidden hardcoded strings in smali — the big gotcha

**Do not trust a clean result from a raw Cyrillic-byte search in smali.** It is entirely
possible for
```
grep -rlP '[\x{0400}-\x{04FF}]' smali smali_classes2
```
to come back with **zero hits while hundreds of hardcoded Russian UI/error strings still
exist**, because baksmali sometimes disassembles non-ASCII `const-string` literals as
literal `\uXXXX` ASCII escape text rather than raw UTF-8 bytes. Search for the escape
pattern instead:
```
grep -rlP '\\u04[0-9a-fA-F]{2}' smali smali_classes2
```
(Cyrillic is U+0400–U+04FF.) This found 234 real strings across ~80 files last time.
Decode with:
```python
import re
def decode(s):
    return re.sub(r'\\u([0-9a-fA-F]{4})', lambda m: chr(int(m.group(1), 16)), s)
```
Leave other escapes (`\n`, `\"`, `\\`) untouched — those are literal two-character
sequences smali itself uses to represent newlines/quotes inside a single-line string
literal; don't try to interpret or reflow them.

**Second gotcha — do not exclude by package-name prefix.** R8 obfuscation can relocate the
app's *own* classes into package paths that look exactly like third-party libraries. Last
time, genuine app UI/error strings were sitting inside:
- `smali/androidx/room/*.smali`
- `smali/androidx/appcompat/app/*.smali`
- `smali/androidx/constraintlayout/motion/widget/*.smali`
- `smali_classes2/com/google/firebase/crashlytics/internal/*.smali`
- `smali_classes2/com/google/android/material/snackbar/*.smali`

A first pass that filtered out `androidx/*` and `com/google/*` missed 11 real strings.
**Scan the entire `smali/` and `smali_classes2/` tree with zero path exclusions.** Then
manually check each hit's *decoded content*, not its file path: genuine library data reads
as regex/technical junk in one enormous literal (the one true library hit last time was
`androidx/core/util/PatternsCompat.smali`'s real IANA-TLD regex — it happens to contain
Cyrillic ccTLD codes like `рф|рус|укр` inside a giant character class, but it's obviously
not natural-language prose and it's a `.field` constant / huge single string, not a
short UI-sized `const-string`).

**Register-name gotcha.** Some `const-string` lines use `p0`/`p1`/`p2` (method parameter
registers) instead of `v0`/`v1`/... . A regex anchored only to `v\d+` silently misses
these — match `[pv]\d+`.

**Applying the fix, precisely:** for each `(file, line)` hit, capture the *exact* quoted
literal as it appears in the file (`\uXXXX`, `\n`, `\"` escapes intact), decode only the
`\uXXXX` parts to read it, look up/produce an English translation, then do a literal text
replacement of `"<original-escaped-text>"` → `"<english-text>"` directly in the file. Do
not try to re-encode the English side (plain ASCII needs no escaping); if the original had
a `\n` or `\"` at a given position, just place equivalent plain text around it in the new
string — do not decode it into a real newline byte.

---

## §3. Anti-tamper "logic bomb" — must neutralize on every rebuild

This app hashes its own signing certificate at startup (and again at least once more, e.g.
on video-playback start) and compares it against a hardcoded expected value (obfuscated via
XOR against two lookup tables). Since we sign with a different (debug) key, this check
**will fail on every rebuild**. On failure it schedules a `Handler.postDelayed` with a
**random 20–180 second delay** running a `Runnable` that throws one of three exceptions
(`IllegalStateException`, `NullPointerException`, `IndexOutOfBoundsException`) on the main
thread — an unrecoverable, randomly-timed force-close, deliberately dressed up to look like
an unrelated crash rather than a tamper check.

**Symptom:** the app force-closes once, roughly 20 seconds to 3 minutes after launch (often
first blamed on video playback, because a second independent trigger point also exists near
the player).

**Do not assume old class/method names still apply — R8 remaps them every build.**
Rediscover by pattern:
1. Find the cert-hash check itself:
   ```
   grep -rn "PackageInfo;->signatures\|SigningInfo;->getSigningCertificateHistory\|Signature;->toByteArray" smali smali_classes2
   ```
   The app's `Application` class (`watch/kino/App.smali` — this name is stable, it's
   referenced by literal string in `AndroidManifest.xml`'s `android:name="watch.kino.App"`)
   does one of these near startup, comparing a computed hash to a scrambled constant.
2. Find the branch taken when the comparison **fails** (the `if-nez`/`if-eqz` path that does
   *not* mean "signature ok") — it calls into a small utility class.
3. In that class, look for `Ljava/util/Random;->nextInt` combined with
   `Landroid/os/Handler;->postDelayed` — that's the bomb's signature, independent of naming.
4. Confirm: the scheduled `Runnable`'s `run()` method `throw`s a `new-instance` exception
   (possibly via a random branch across 2–3 exception types).
5. **Patch:** reduce the *outer scheduling method* (the one with `Random` + `Handler`) to a
   no-op — `.locals 0` / `return-void`, nothing else. Leave the certificate-reading code
   elsewhere alone; it may be legitimately reused for e.g. Facebook/Google SDK key-hash
   purposes and isn't part of the bomb.

There may be more than one call site into the scheduling method (there were two last time —
one from `App` startup, one from a video-related class). That's fine: the method is
normally guarded by a one-shot static boolean, so neutralizing the single method disarms it
regardless of how many places call it.

---

## §4. Package identity — required for side-by-side install

Signing with a different key already breaks a normal upgrade-install over the original;
changing `package=` on top of that is what makes a true side-by-side install possible.
Renaming `package=` alone is **not enough** — Android requires every
`<provider android:authorities="...">` and every custom `<permission android:name="...">`
to be globally unique across *all* installed apps, and those authority strings tend to be
duplicated as raw literals elsewhere in the code.

Rediscover from scratch each time (the literal domain `watch.kino` is the actual Kotlin
package of the app's classes, so it's likely stable, but verify):

1. ```
   grep -o 'package="[^"]*"' AndroidManifest.xml
   grep -o 'android:authorities="[^"]*"' AndroidManifest.xml
   ```
   Rename `package=` and every authority to a new suffix (used `watch.kino` →
   `watch.kino.en`), plus the custom `<permission>`/`<uses-permission>` name.
2. **Don't stop at the manifest.** Some providers re-declare their own authority as a
   literal string in code, for their internal `UriMatcher`. Last time:
   `watch/kino/data/VideoProvider.smali` had `const-string v1, "watch.kino"`. Find these
   with `grep -rn '"watch\.kino"' smali smali_classes2` (exact quoted match) and update them
   too, or the provider silently stops matching incoming URIs.
3. `res/xml/searchable.xml` also hardcodes the authority for Android global-search
   suggestions (`android:searchSuggestAuthority`, `android:searchSuggestIntentData=
   "content://..."`) — update in lockstep.
4. Bump `res/values/strings.xml` → `app_name` (e.g. append ` (EN)`) so the two installs are
   visually distinguishable in the launcher.
5. Java/Kotlin class names (`Lwatch/kino/...`) do **not** need to change — `applicationId`
   is independent of the actual code package in Android. Leave all class references alone.

---

## §5. Movie/show titles are server-driven — not fixable by resource/code text alone

The content catalog (titles, plot, cast, etc.) comes from a v1 REST API (a "kinopub"/
"kino.pub"-family backend; the app supports switching mirror domains — Settings → Server —
and `kino.watch` is just one mirror). The API's `Item.title` field is a **combined string**:
`"Russian Title / Original Title"`. Confirmed two ways: the live website visibly splits it
into separate `.iv-title-ru` / `.iv-title-orig` elements, and the app's *own* code already
does `title.split("/")[0].trim()` in two dialogs to isolate the Russian half. There is no
separate `title_orig`/`nameEn` field anywhere in the model, and no `lang`/`locale` request
parameter exists on any endpoint in the Retrofit API interface.

**Fix:** locate the `Item` model class — search the Retrofit interface (grep for
`v1/items/{id}` or similar) for a GET method returning a wrapper type with an `"item"`
`@SerializedName`, then find that wrapped class's `title`-mapped field and its getter (last
time: class `ab/c0.smali`, field `s`, getter `B()` — names will change on a new build,
rediscover via the `@SerializedName("title")` annotation). Patch that **one getter** — all
UI call sites go through it (confirmed 13–18 sites: grid adapters, search, bookmarks,
Android TV recommendations, info screen, player title bar) — to prefer the text after the
first `"/"` (trimmed), falling back to the untouched original when no `/` is present
(native-language content with no separate original title):

```
if title != null:
    parts = title.split("/")
    if len(parts) > 1:
        title = parts[1].trim()
return title
```

Smali pattern (register count/usage will vary — this is the shape, not literal names):
```smali
.method public final B()Ljava/lang/String;
    .locals 4
    iget-object v0, p0, Lab/c0;->s:Ljava/lang/String;
    if-eqz v0, :cond_0
    const-string v1, "/"
    invoke-virtual {v0, v1}, Ljava/lang/String;->split(Ljava/lang/String;)[Ljava/lang/String;
    move-result-object v1
    array-length v2, v1
    const/4 v3, 0x1
    if-le v2, v3, :cond_0
    aget-object v2, v1, v3
    invoke-virtual {v2}, Ljava/lang/String;->trim()Ljava/lang/String;
    move-result-object v0
    :cond_0
    return-object v0
.end method
```

This is a single, low-risk, high-leverage patch — don't try to patch every UI call site
individually. Since two dialogs already do their own `split("/")[0]` on this getter's
*result*, patching the getter fixes those dialogs too as a side effect (a single-segment
array after the getter's own split just yields the same string back).

Note: episode/season titles and plot/cast/genre text were not checked for the same pattern
last time — worth a quick check on a new pass if the user reports untranslated episode
names specifically.

**Gotcha — this app has multiple parallel, independent response models with their own
duplicate `title` field, not just one shared `Item` class.** The "Watch History" screen
(`watch/kino/history/HistoryActivity.smali`, backed by the `v1/history?perpage=10` endpoint)
does **not** reuse the main `Item` model at all — it deserializes into a completely separate
lightweight DTO chain (2.0 build: `Lya/a;` → `List<Lya/c;>` → `Lya/d;`, the last of which has
its own `@SerializedName("title")` field and its own simple, unpatched getter). Patching the
main `Item` model's title getter does **nothing** for this screen, since it's a different
class entirely — found by searching, not by assuming a fix in one place covers everywhere:

```python
# find every class with a SerializedName("title") field across the whole tree
import re, os
pattern = re.compile(
    r'\.field private (?:final )?(\w+):Ljava/lang/String;\s*\n'
    r'(?:\s*\.annotation.*\n)*?\s*\.annotation runtime Lcom/google/gson/annotations/SerializedName;\s*\n'
    r'\s*value = "title"', re.MULTILINE)
```
Grep each hit's class for a getter that's actually *called* somewhere (some hits — like a
sibling `"media"` object in the same history response — turned out to have a `title` field
with **no getter at all**, meaning it's dead/unused by Gson-populated-but-never-read
convention, same as the unused fields found in §5's original Item-model audit; skip those).
For each hit with a real, consumed getter, apply the identical split-and-prefer-original
patch shown above. **Don't assume one `Item`-model fix covers the whole app — recheck this
for every new build**, since which screens use the shared model vs. their own lightweight
DTO is an app-architecture detail that could change between versions.

---

## §6. Track selection preferences (audio + subtitles) — two files

§6a/§6b live in one class — the app's subclass of ExoPlayer's `DefaultTrackSelector`
(2.0 build: `bb/d.smali`, method `k` = automatic audio selection at playback start, method
`l` = automatic text/subtitle selection at playback start). §6c lives in a **different**
class — `TrackSelectionView.smali`, the manual track-picker dialog opened via the in-player
settings gear — which controls how tracks are *ordered when listed for the user to choose
from by hand*, a separate concern from which track auto-plays. Don't conflate the two: a
title can have its default audio auto-selected correctly by §6a while its manual picker
dialog still lists tracks in raw manifest order, and vice versa.

### §6a. Default audio track should prefer English-labeled tracks

**Goal:** when a video has multiple audio tracks, default playback to whichever track's
displayed name indicates English, instead of whatever the server happens to list first
(often a Russian dub).

**Gotcha — don't assume a label punctuation convention without seeing real data.** The
first version of this patch (and of §6c's dialog-ordering patch) matched the literal
substring `"(EN"`, assuming labels looked like `"Track Name (EN)"`. Real observed data for
at least one title's *subtitle* tracks was actually plain `"ENG #03"`, `"RUS #01"`,
`"FRE #02"` — a 3-letter ISO-639-2-style code plus an index, no parentheses at all — so the
`"(EN"` check silently never matched, and those tracks fell through to a *pre-existing*,
unrelated broad-language check elsewhere in the same method that happens to also test for
lowercase `"eng"`/`"rus"`/`"fre"` — which lumps English in with every other recognized
language at the same priority tier, producing no visible reordering. Fixed by matching the
bare substring `"EN"` (case-insensitive, no punctuation assumed) instead, which matches both
`"ENG #03"`-style and `"(EN)"`/`"(ENG)"`-style labels. **Verify actual label text (e.g. via a
screenshot of the track picker dialog on a real title) before hardcoding a punctuation
assumption** — different titles/content sources on the same server may use different
label conventions, and a narrower match silently fails closed (falls through to whatever
the pre-existing fallback logic does) rather than erroring, so it's easy to ship a patch
that "does nothing" without any build or runtime error to flag it.

**How selection actually works (verified by tracing real code, not guessed):** the app
subclasses ExoPlayer's `DefaultTrackSelector` and fully overrides audio-track selection
(no `invoke-super` calls in the override — confirmed by grep). Priority as found in the 2.0
build (class `bb/d.smali`, method `k(Lc2/d0;[[ILr2/c$c;Z)Landroid/util/Pair;`, the
`selectAudioTrack`-equivalent):

1. **Per-movie "resume last track" memory** — reads
   `SharedPreferences["movie_tracks_<movieId>"]["audio"]` (a persisted `Format.id` string,
   populated by `PlayerActivity.smali`'s player-setup code around the point it constructs
   `Lbb/d;`); if a candidate's `Format.id` exactly equals it, that candidate wins
   unconditionally (with a numeric-suffix tie-break for multi-quality renditions sharing an
   id prefix like `"audio0"`/`"audio1"`).
2. **Otherwise, stock ExoPlayer scoring** (an `AudioTrackScore`-equivalent comparator) — the
   app never configures a "preferred audio language" on it (confirmed dead/always-neutral by
   checking every call site that builds the `Parameters`/`ParametersBuilder`-equivalent
   object), so the only real language signal left is a weak device-system-locale tie-break;
   beyond that, ties go to whichever track the server listed first. There is **no
   `"rus"`/`"eng"` string comparison anywhere in the selection path**, and **no use of
   `Format.label`** (the human-readable track-name text) either — that's exactly the
   gap this patch fills.

**Rediscovery steps for a new build** (class/method names WILL change — R8 remaps them):
1. Find the `Format`-equivalent class: a large flat-field class (id, label, language,
   selectionFlags, bitrate, codecs, width, height, ...) — 2.0 build: `Lc1/r;`, field
   `p`=id, `q`=label, `P`=language. Reconfirm field letters each build; don't assume they
   stay the same even if the class itself is stable.
2. Find the `DefaultTrackSelector`-equivalent class and the app's subclass of it: look for a
   class whose `.super` chain leads to a `MappingTrackSelector`-shaped base, with two large
   overridden methods matching the *shapes* `(MappedTrackInfo-like, int[][], Parameters-like,
   boolean) -> Pair` (audio) and `(..., ..., ..., String) -> Pair` (text/subtitles) — 2.0
   build: `bb/d.smali` methods `k` and `l`.
3. In the audio method, find the double loop over renderers/track-groups that builds a score
   object per candidate `Format` and tracks a running "best" (renderer index, track index)
   pair — that's the fallback scorer (2.0: lines ~244–501 inside `k`).
4. Find the persisted-choice shortcut: an exact `String.equals()` of a candidate's id field
   against one of the class's own instance fields (2.0: field `h`, populated from
   `SharedPreferences` by `PlayerActivity`).
5. **Patch point:** inside that same double loop, right where each candidate `Format` is
   confirmed supported/within-constraints, add a check on `Format.label`
   (`.toUpperCase().contains("EN")`, case-insensitive, no punctuation assumed — see the
   gotcha above), and
   remember the *first* match's (renderer index, track index) in two new registers plus a
   "found" boolean, all initialized once before the loop starts. Then in the method's final
   resolution step (where it currently decides "persisted-choice pair, else
   fallback-scorer pair"), insert the new priority in between: if no persisted-choice match
   was found AND an EN-matching track was found, use that instead of the fallback scorer's
   pick. This keeps the persisted per-movie override untouched and degrades to identical
   original behavior when no English-labeled track exists. Full worked smali diff for the
   2.0 build is in git history for `smali_classes2/bb/d.smali` if a similar shape recurs.

**Smali register-format gotcha — applies to *any* future smali edit in this repo:**
Dalvik instruction encodings restrict which registers are usable depending on the
instruction's format, and `apktool b` will only catch this at build time (as an "Invalid
register" error), not while you're editing:
- `const/4`, `move` (12x format), `iget-object`/`iput-object` (22c format), and the short
  form of `invoke-virtual`/`invoke-static`/etc. (35c format) are **all restricted to
  registers v0–v15**, regardless of how high a method's `.locals` count goes.
- To load a constant into a register ≥16, use `const/16` (or `const/32`) instead of
  `const/4`.
- To copy a value into or out of a register ≥16, use `move/from16 vDEST, vSRC` (dest ≤255,
  src ≤65535) instead of plain `move`.
- `iget-object`/`iput-object` and the short `invoke-*` forms **cannot target registers ≥16
  at all** — if you need to read a field from, or call a method on, a value living in a high
  register, first `move/from16` it into a spare low register (v0–v15), operate there, then
  `move/from16` the result back if it needs to persist.
- `if-eqz`/`if-nez`/etc. (21t format) use an 8-bit register field, so they work fine with
  registers up to v255 directly — no special handling needed for branch tests.
- When you need a register to carry state across many loop iterations in a large existing
  method, first check whether an existing LOW register is provably dead at your insertion
  point (i.e., the original code overwrites it again shortly after without reading it first)
  — reusing one avoids all of the above entirely. Only reach for v16+ persistent registers
  when no low register is safely free, and apply the format rules above meticulously.
- A register merging different *types* at a branch-target label from different incoming
  paths is fine for the bytecode verifier, as long as nothing reads it before it's
  unconditionally overwritten — this pattern is already common in R8-obfuscated output.

**Caveat:** as of the 2.0 build this was only verified to assemble and rebuild cleanly
(`apktool b` succeeded) — it was **not runtime-tested on a physical device/emulator** (no
adb/device access in that session). Test actual playback on a real device for a title with
multiple audio tracks before trusting this blindly on a future build; if something crashes
specifically when a video starts playing, suspect this patch first and re-check the
resolution logic in step 5.

### §6b. Subtitle default selection is buggy — picks a "random" track, or disables
subtitles despite some being available

**Symptom:** on some titles a subtitle track auto-selects that isn't the first one and
seems arbitrary; on others, no subtitle is selected by default even though the title has
usable subtitle tracks.

**Root cause (found by reading `bb/d.smali` method `l`, the `selectTextTrack`-equivalent
override, right next to `k`):** for each candidate subtitle track it computes a "priority
pick" eligibility flag that's `true` only when the track's `FORCED` selection-flag bit (or
`"FORCED"` in its label) is set **and** its label literally starts with `"RUS"` — or,
separately, when the track's `Format.id` exactly matches a remembered per-movie choice
persisted in `SharedPreferences["movie_tracks_<movieId>"]["cc"]` from a previous manual
pick. The method *also* runs the normal ExoPlayer scoring comparator across all subtitle
tracks and builds a perfectly valid "best scored" fallback candidate — but in the final
resolution, that fallback candidate is computed and then **discarded**: whenever there's no
"priority pick," the method forces its renderer-index register back to `-1` right before
the return-value check, so it always returns `null` (no subtitle selected) in that case,
regardless of whether the fallback scorer found something reasonable. This looks like
unintentional dead code, not a deliberate design.

This explains both symptoms: the "priority pick" (forced + label starts with `"RUS"`) exists
on some titles at some track position and not others, depending entirely on how that
title's manifest labels its tracks — hence "random." And on any title where no track
happens to satisfy that narrow rule, and there's no remembered per-movie choice yet, the
good fallback candidate gets thrown away and subtitles end up off, even though some other
subtitle track was actually scored and available.

**Rediscovery steps for a new build:** find method `l` (or whatever it's renamed to) the
same way as `k` in §6a — it's the sibling method in the same class taking
`(MappedTrackInfo-like, int[][], Parameters-like, String) -> Pair` (the trailing `String` is
`selectedAudioLanguage`, distinguishing it from `k`'s `boolean` trailing param). Inside the
per-candidate loop, find:
- a boolean built from `Format.selectionFlags & ~Parameters.disabledTextTrackSelectionFlags`
  masked against `0x2` (the `FORCED` bit), OR the label uppercased and checked for
  `"FORCED"`, OR the label checked for `.startsWith("RUS")`
- a separate boolean built from `Format.id.equals(<persisted-"cc"-field>)` (that field lives
  on the same class as the persisted-audio-id field from §6a, populated from
  `SharedPreferences[...]["cc"]`)
- these two booleans OR together to decide whether to commit a "priority pick"; find where
  that decision is made (a small if-chain right before the pick is committed to two
  registers) and where, further down, the method's final resolution discards the
  separately-computed fallback score candidate by resetting the "priority renderer index" to
  `-1` unconditionally before the null-check that decides the return value.

**Patch applied for this project's preference ("always off unless picked manually"):**
Removed the forced+`"RUS"`-label boolean from the priority-pick decision entirely, keeping
only the persisted-per-movie-choice match. Net effect: a remembered manual subtitle
selection for a given movie is still honored and reapplied on rewatch, but nothing ever
auto-selects on a fresh title — the existing (buggy-but-now-convenient) fallback-discarding
behavior takes over and returns `null`, which is exactly "off by default." This was a
2-line net change (collapse two branch conditions into one `if-eqz <priority-boolean>, <skip
label>`), not a rewrite — don't try to "fix" the discarded-fallback bug itself, since for
this project's chosen preference the discard is the desired outcome. If a future preference
change wants the fallback candidate actually used instead of null, that's a **different**
patch (stop resetting the renderer-index register to `-1` in the no-priority-pick case, and
use the fallback registers instead) — ask before assuming which behavior is wanted, this was
an explicit choice, not the only reasonable default.

**Caveat:** same as §6a — build-verified only (`apktool b` succeeded), not runtime-tested on
a device.

### §6c. Manual track-picker dialog ordering (audio: "Оригинал"→"Original" pinned first,
then EN-matching; subtitles: EN-matching first)

This is about the dialog the user opens manually via the in-player settings gear to choose
a track by hand — **not** the automatic-selection-at-playback-start logic in §6a/§6b. Lives
in `smali_classes2/watch/kino/player/TrackSelectionView.smali` (2.0 build), a single class
shared by both the audio dialog and the subtitle dialog (same `TrackSelectionView` instance,
invoked twice with a different renderer index).

**Structure found (2.0 build):**
- `e()V` builds the row list for whichever renderer is currently selected. It branches on
  track type: the **subtitle/TEXT branch already collects candidates into an
  `ArrayList<TrackSelectionView$b>`** (a 3-field DTO: `a`=groupIndex, `b`=trackIndex,
  `c`=Format) and sorts it via `ArrayList.sort(Comparator)` before adding rows — the
  **audio branch did not**, it added `CheckedTextView` rows directly to the parent
  `ViewGroup` one at a time in raw `Format[]` (manifest) order, with no intermediate list.
- Per-row view creation/text-setting is a separate shared method, `a(IILc1/r;Z)V`, called
  by both branches — a single patch point that affects both dialogs' displayed text.
- The subtitle sort already existed for an unrelated feature (preferred language codes
  tied together: en/de/uk/ru all lumped into one priority tier, plus an exact
  remembered-track-id tier above that) via a comparator class (2.0: `Lbb/j;`) delegating to
  a static priority function (2.0: `TrackSelectionView.c(Lc1/r;Ljava/lang/String;)I`,
  returning 0/1/2 — lower sorts first).

**Patches applied:**
1. **Subtitle ordering** — inserted a new highest-priority-after-remembered-choice tier
   into the existing `c()` priority function: right after the exact-id-match check (which
   still returns 0 and stays absolute top), added a check for `Format.label` (field `q`)
   containing the substring `"EN"` (case-insensitive via `.toUpperCase()`, no punctuation
   assumed — see the §6a gotcha), returning `1` immediately if
   matched. Bumped the pre-existing broad-language tier's return value from `1`→`2` and the
   "no match" default from `2`→`3` (the old "no match" value was coincidentally reusing a
   leftover register value from an unrelated `String.split(regex, limit)` call earlier in
   the method — replaced that coincidental reuse with an explicit `const/4 v3, 0x3` so it's
   not fragile to unrelated edits elsewhere in the method). Net effect: remembered choice
   (0) → EN-matching (1) → any of the existing broad-language matches (2) → everything
   else (3).
2. **Audio ordering** — the audio branch had no sortable intermediate structure, so it was
   restructured to mirror the subtitle branch's proven shape exactly: collect
   `(groupIndex, trackIndex, Format)` into an `ArrayList<TrackSelectionView$b>` (reusing the
   existing DTO class) instead of calling `a()` immediately, preserving the audio branch's
   own pre-existing eligibility filter unchanged (a mime-type check via a `Lw2/m;->h`-style
   helper combined with an id-prefix match against a persisted "preferred quality variant"
   string — this is a *different*, unrelated feature for deduping multi-quality renditions
   of the same conceptual track; don't remove it when restructuring), then sort with a new
   comparator (2.0: created fresh as `Lbb/m;`, since `bb/j` was subtitle-specific and single
   free letters `a`-`l` in that package were all taken — check what's free before naming) that
   returns priority `0` for `Format.label` containing `"ОРИГИНАЛ"` (uppercased Cyrillic for
   "Original"), `1` for the bare substring `"EN"` (see the §6a gotcha — no punctuation
   assumed), `2` otherwise. Then iterate the sorted list calling `a()`,
   recomputing each row's "checked" (highlighted) state as `trackIndex == 0` — matching
   the exact convention the subtitle branch already uses post-sort, not the original
   in-group-scan-order convention.
   - **Gotcha:** the app has a `bridge synthetic` helper
     (`Landroidx/appcompat/app/d;->s(Ljava/util/ArrayList;Lbb/j;)V`) the subtitle branch
     calls instead of `ArrayList.sort()` directly — but R8 specialized that bridge's second
     parameter type to the one concrete comparator class it was called with at the time
     (`Lbb/j;`), so it **cannot** accept a different comparator class. Don't reuse it for a
     new comparator — call `ArrayList.sort(Ljava/util/Comparator;)V` directly instead (the
     bridge is proven to just forward to that anyway; inspect any such
     `bridge synthetic` helper's body before assuming it's generic).
3. **Display text rewrite** — in the shared `a(IILc1/r;Z)V` row-builder, right after the
   track-name-provider produces the display string and before `TextView.setText(...)` is
   called: do a **substring** replace of `"Оригинал"` → `"Original"`
   (`String.replace(CharSequence, CharSequence)`, which is a no-op if absent — no separate
   contains-check needed), not a whole-string overwrite. This matters because real labels
   append extra info after the word, e.g. `"Оригинал (EN)"` must become `"Original (EN)"`,
   not just `"Original"` (an earlier version of this patch used `.contains()` +
   `.toUpperCase()` to decide whether to replace the *entire* string with the literal
   `"Original"`, which silently dropped that trailing `(EN)`/`(KOR)`/etc. — don't repeat
   that mistake). Applied unconditionally for both audio and subtitle rows (no track-type
   check threaded through `a()`) since subtitle labels are extremely unlikely to ever
   contain "Оригинал" in practice, and it's harmless even if one did. Only matches the
   exact capitalization `"Оригинал"` as literally observed in server data — if a future
   build's labels vary in case (e.g. `"ОРИГИНАЛ"` all-caps), add additional literal
   `.replace()` calls for each observed variant rather than reaching for
   Unicode-case-insensitive regex in smali (fragile to hand-write correctly, `(?i)` alone
   does NOT case-fold non-ASCII/Cyrillic in Java regex — would need `(?iu)` and is easy to
   get subtly wrong).

**Rediscovery steps for a new build:** find `TrackSelectionView`-equivalent class (or
whatever the manual in-player track dialog's backing class is renamed to) the same way as
described in the class's own structure above — look for a `LinearLayout`/`ViewGroup`
subclass with a method matching the shape "iterate `MappedTrackInfo`'s renderers → for the
current renderer's `TrackGroup[]`/`Format[]`, build one row per format, add to `this`" and
a shared per-row builder method taking `(groupIndex, trackIndex, Format, checked) -> void`.
Check whether the *subtitle* branch still has its own pre-existing sort infrastructure to
extend (as in 2.0) — if a future version's obfuscation/refactor already unifies both
branches through the same sorted-list mechanism, patching may be much simpler (skip the
audio-branch restructuring, just adjust one shared comparator instead of writing a second
one). Don't assume the exact class names (`Lbb/j;`, `TrackSelectionView$b`) still exist or
that free single-letter class names in whatever package hosts the comparator are available
without checking first.

**Caveat:** build-verified only (`apktool b` succeeded), not runtime-tested on a device —
this was the largest structural rewrite of the four track-selection patches (full loop
restructuring, not a small in-place edit), so it's the most likely of the three to have a
subtle bug if the app crashes specifically when opening the audio track picker dialog.

---

## §7. Rebuild, align, sign, verify

```bash
apktool b work-decompiled -o out.apk

BT=~/Library/Android/sdk/build-tools/<version>
"$BT/zipalign" -f -p 4 out.apk out-aligned.apk
"$BT/apksigner" sign --ks ~/.android/debug.keystore --ks-pass pass:android \
    --ks-key-alias androiddebugkey --key-pass pass:android \
    --out out-signed.apk out-aligned.apk
"$BT/apksigner" verify out-signed.apk
```

`apksigner verify` printing many `WARNING: META-INF/....version not protected by
signature` lines is normal and harmless (library version-marker files, not executable
code) — only worry about actual errors or a non-zero exit code.

**Note:** since we don't have the original developer's signing key, this build cannot be
installed as an *upgrade* over the original app — only side-by-side (§4), or by
uninstalling the original first.

---

## §8. Verification checklist before calling it done

1. `grep -rlP '[\x{0400}-\x{04FF}]' res | grep -v '^res/values-'` → empty
2. `grep -rlP '\\u04[0-9a-fA-F]{2}' smali smali_classes2` (**no path exclusions**) → only
   genuine library hits remain (inspect each one's decoded content, don't just trust the
   path)
3. Re-run the §3 discovery steps and confirm the anti-tamper scheduling method is a no-op
4. `grep -o 'android:authorities="[^"]*"' AndroidManifest.xml` — confirm every authority
   uses the new package suffix, and cross-check against any matching literals in smali /
   `searchable.xml`
5. Confirm the §5 title-splitting patch is present on the `Item` model's title getter, AND
   re-run §5's "find every `SerializedName(\"title\")` field" search to catch any other
   independent response models (e.g. the Watch History screen's separate DTO chain) that
   need the same patch applied separately
6. Confirm the §6a English-label audio preference patch is present in the track-selector
   override's audio-selection method (`k`), and that `apktool b` reported no "Invalid
   register" errors (a sign the register-format gotcha in §6a was mishandled)
7. Confirm the §6b subtitle-default patch is present in the track-selector override's
   text-selection method (`l`) — the forced+`"RUS"`-label boolean should no longer
   influence the priority-pick decision, only the persisted-per-movie-choice match should
8. Confirm the §6c manual-dialog ordering patches are present in `TrackSelectionView`'s
   row-building method(s) — both audio and subtitle branches should sort candidates before
   adding rows (not just subtitle), and the shared row-builder should rewrite
   `"Оригинал"`-containing labels to `"Original"`
9. `apksigner verify` exits `0`

---

## §9. Refreshing `translation-memory.json` after a pass

Do this by diffing, not by re-typing from memory — it's exact and catches everything:

1. Decompile the **pristine** new original into a scratch directory (`apktool d NEW.apk -o
   /tmp/original-decompiled -f`), separate from your working/translated copy.
2. Walk matching files under `res/**/*.xml` and `smali*/**/*.smali` between the pristine
   copy and your finished translated copy. For files where line counts match (true for
   nearly everything except the structural patches in §3/§5/§6a/§6b/§6c, which intentionally add/remove
   lines), diff line-by-line, extract quoted string literals (`"([^"]*)"`-style) from each
   changed line pair, decode `\uXXXX` on the old side, and keep the pair only if the old
   (decoded) side contains Cyrillic.
3. Merge new pairs into `translation-memory.json` (flat map: Russian text → English text;
   keys should be the *decoded* Cyrillic text, matching the smali escape-decoding done in
   §2 — i.e. `\n`/`\"` stay as literal two-char escape sequences in both keys and values,
   only `\uXXXX` gets decoded).
4. Files with mismatched line counts are exactly the structural patches — verify those by
   hand against §3/§5/§6a/§6b/§6c rather than trying to diff them automatically.

On the *next* pass, apply `translation-memory.json` as exact-match replacements first
(covers the large majority, since UI copy rarely changes release to release), then use the
§2/§7 greps to find genuinely new/changed strings, translate only those, and repeat step 3
above to keep the memory file current.
