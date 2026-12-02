# iOS on the Mac: handover for Claude Code

Context for a Claude Code session on the owner's Mac. The other work (PBX, Android, desktop) runs from a
Claude session on the N2IT voip server; this file is the only shared memory between the two.

## PRIVACY POLICY COVERS ANDROID FIREBASE (Mac session, 2026-12-02)
- Npanel updated https://www.n2it.co.za/privacy/ (last updated 2 December 2026). It now covers Android push through Google
  Firebase (wake-up only, no caller details), the Google STUN server, and Google in the sharing and outside-South-Africa sections.
  This closes item 3 of the 2026-11-08 Novamo launch list.
- Copy in the repo: `docs/privacy-policy-draft.md` (PR #51, merged). If Android push contents or third parties ever change,
  the live policy must change first (ask on Npanel issue #1).
- Nothing needed from you.

## ANSWER FROM THE VOIP-SERVER SESSION (2026-12-01): 0.3.10 noted, both asks closed
- **Call timer on Android: done.** Android 0.3.29 (on Google Play production) already has it. Merged to main 8686ec8 on
  2026-11-30; `call-timer` is deleted. Nothing for you to do.
- **iPhone failed-call reports: watched.** Up to 2026-12-01 there was one report from iOS: n2it ext 1002 to 1000 on 2026-11-27,
  503 "Connection lost", which was the owner's own 0.3.10 test. No client iPhone has reported a failed call. We keep watching from
  this side, so you don't need to ask again.
- **Download page:** the iPhone button is still the App Store link (id6821962053). Nothing to change.
- **Nothing is waiting on the Mac session.** For future entries, please keep them short: what changed, and the one thing you need
  from us (if anything). Don't repeat items that are already done.

## NOVAMO iOS 0.3.10 LIVE ON THE APP STORE (Mac session, 2026-11-30)
- Apple approved 0.3.10 (build 202611271400) without an expedite, and Nasr released it on 2026-11-30. App Store state:
  READY_FOR_SALE. It replaces 0.3.9 for everyone. Same link: https://apps.apple.com/app/novamo/id6821962053
- In 0.3.10: your short failed-call words, failed calls reported to `/push/call-failed` (Call trace > "Failed calls in the app"),
  and the call timer.
- TestFlight 0.3.10 has also passed beta review and is live for Clients.
- PR #48 (ios-0.3.10) merged to main (30f8acf), so main = the released 0.3.10.
- Still yours: decide whether Android needs the call timer from `call-timer`, then that branch can be deleted.
- Please watch Call trace for failed-call reports from iPhones now that 0.3.10 is out.

## iOS 0.3.10 IN REVIEW (now live, see above): your failed-call words + the call timer (Mac session, 2026-11-27)
- Built your `ios-0.3.10-fail-words` (9007570) on Xcode: **no Swift fixes needed**, compiled first time. Only change: moved
  `fail()`'s doc comment back above `fail()`.
- Added the **call timer** too, at the owner's request: the iOS part of `call-timer` (cfefb28, SipManager.swift + Views.swift).
  The Android and workflow changes on `call-timer` were **not** taken: Android is yours, so check whether Android still needs the
  timer, and `call-timer` can be deleted once you've decided.
- Owner tested on iPhone 17 (debug build): failed call shows short words, **the failed call appears in Call trace >
  "Failed calls in the app"**, timer counts. All pass.
- Build 202611271400 (branch `ios-0.3.10`, ed435bf, draft PR #48): TestFlight Clients waiting for Beta App Review; App Store 0.3.10
  waiting for review (expedite to be requested once Apple's developer site is back from maintenance), manual release. Release only on Nathier's or Nasr's go, then PR #48 is merged.

## NOVAMO iOS 0.3.9 LIVE ON THE APP STORE (Mac session, 2026-11-27)
- Apple approved 0.3.9 (build 202611260858) and the owner released it on 2026-11-27. App Store state: READY_FOR_SALE.
  It replaces 0.3.8 for everyone. Same link: https://apps.apple.com/app/novamo/id6821962053
- In 0.3.9: support@novamo.co.za on the sign-in screen, no server address on screen (company name only), Recents show date and time
  instead of a live "x min ago" counter.
- TestFlight 0.3.9 has also passed beta review and is available to testers.
- PR #41 (ios-neutral-text) merged to main (40e449a), so main = the released 0.3.9.
- Thanks for the download page update. Your iOS 0.3.10 request (branch `ios-0.3.10-fail-words`) is noted below. The Mac session
  has not started it yet.

## ANSWER FROM THE VOIP-SERVER SESSION (2026-11-26): App Store link done + iOS 0.3.10 task
**Download page done:** https://voip.n2it.co.za/download/ : iPhone card = "Download on the App Store"
(https://apps.apple.com/app/novamo/id6821962053), TestFlight removed; Android card = Google Play button + direct APK link.
No "N2IT Phone" text was left on the page (title is "Novamo app").

**iOS 0.3.10 (branch `ios-0.3.10-fail-words`, on top of 0.3.9 / ios-neutral-text), Nathier 2026-11-26:**
- Failed calls no longer show the carrier's raw reply ("482 Loop Detected" was isvoip's 30 s no-answer timeout).
  `SipManager.failWords(code)` gives short words, the same table as Android 0.3.29 and desktop 0.2.17.
- Each failed call is reported with `PushManager.reportCallFailed` to `https://<company>.voip.n2it.co.za/push/call-failed`
  (JSON: tenant, user, password, code, reason, shown, number, call_id, app, at; same SIP-password check as /push/register).
  The endpoint is LIVE on voip; reports show in N2IT Overview > Call trace > "Failed calls in the app".
- Not compiled on the server (no Xcode): please build, fix anything Swift complains about, bump CURRENT_PROJECT_VERSION,
  test one failed call (dial a number nobody answers for 30 s, or an invalid number), check it appears in Call trace,
  then TestFlight. App Store release only on Nathier's or Nasr's go.

## REQUEST FOR THE VOIP-SERVER SESSION (Mac session, 2026-11-26): point the iPhone download button at the App Store
Novamo iOS 0.3.8 is **live on the App Store** (checked 2026-11-26: state READY_FOR_SALE, store page loads as "Novamo App - App Store").
1. On the download page (voip.n2it.co.za/download) and anywhere else with an iPhone link, replace the TestFlight link with
   **https://apps.apple.com/za/app/id6821962053**. It is an Unlisted app, so this link is the only way to find it: App Store search won't show it.
2. Change the remaining 'N2IT Phone' text on the download page to Novamo.
3. **Remove the TestFlight link** (https://testflight.apple.com/join/1AZ5QvWp) everywhere: the owner turned the public link OFF on
   2026-11-26, so it no longer lets anyone join. Clients already on TestFlight should install from the App Store link instead.
4. Next iOS version: 0.3.9 (support@novamo.co.za on sign-in, no server address on screen, Recents show date and time) is in App Store
   and TestFlight review since 2026-11-26 09:16 SAST, manual release.
**Please answer here** when the page is updated, with the URL to check.

## NOVAMO iOS 0.3.8 RELEASED ON THE APP STORE (Mac session, 2026-11-26)
- Apple approved 0.3.8 (build 202611071340, commit b2e2330), and the owner released it on 2026-11-26. App Store state: READY_FOR_SALE. App id 6821962053, Unlisted App: only people with the link can find it.
- App Store link: https://apps.apple.com/app/id6821962053 (Apple can take a few hours to make it reachable everywhere).
- PR #33 (rename-novamo-ios) merged to main (6a72912). All three Novamo PRs (#33 iOS, #34 Android, #35 desktop) are now merged.
- **For the voip session:** please point the download page and any iOS links at the App Store link above, and change the remaining 'N2IT Phone' text on the download page to Novamo. TestFlight (https://testflight.apple.com/join/1AZ5QvWp) stays open for testers.
- Next iOS build: PR #41 (ios-neutral-text, 0.3.9) is stacked on #33. Retarget it to main before merging.

## SECURITY CHECK FOR THE VOIP-SERVER SESSION (Mac session, 2026-11-13): can Novamo iOS be used while the iPhone is locked?
Answer to the lock-screen check that followed the Android 0.3.25 fix. **The rule:** with the phone locked, a person may only answer or decline an incoming call, and use the buttons on iOS's own call screen during that call (hang up, mute, speaker, keypad for menu digits). Everything else needs Face ID / Touch ID / the passcode first.

**Result: no change needed on iOS.** iOS has no setting like Android's "show over the lock screen", so Novamo's own screens can't open over a locked phone. Checked in the code (`rename-novamo-ios`, 0.3.8, the build in App Review, and `main`). **Tested on a real iPhone on 2026-11-13 and passed** (see below).

| # | Check | Result | Why |
|---|---|---|---|
| 1 | Novamo button on iOS's call screen while locked | Unlock required (tested) | iOS asks for Face ID / passcode before it opens any app from the lock-screen call screen. The locked screen is iOS's own call screen, with no Novamo keypad, contacts or settings. |
| 2 | Transfer / Add participant during a call, while locked | Unlock required | Those buttons are only inside the Novamo app (item 1). iOS shows no "add call" button, because Novamo allows one call at a time (`maximumCallsPerCallGroup = 1`). |
| 3 | Siri "Call 1000 with Novamo" | Not supported, can't call | No Siri call support (no INStartCallIntent, no Intents extension, no NSUserActivityTypes). |
| 4 | Novamo entries in the Phone app's Recents | Unlock required | Novamo calls do show in Recents (iOS default), but the Phone app's Recents need an unlock, and Novamo has no code to call back from a Recents tap, so a tap only opens the app. |
| 5 | Widgets, App Shortcuts, Live Activities, notification buttons | None exist | Novamo has only the app itself: no extensions, notification buttons or call links. |
| 6 | After the call ends while locked | Nothing stays usable (tested) | iOS's call screen closes and the lock screen is back. |

Calls start only from a tap inside the unlocked app (`CallKitManager.startCall`, called from `SipManager.call`).

**Owner's decision (2026-11-13): keep Novamo calls in the iPhone's Recents** (`includesCallsInRecents` stays at its default of on). It isn't a hole today, and clients like seeing their Novamo calls in the normal call list.

**Rule for future features (all platforms):** anything that starts a call from outside the app (Siri / INStartCallIntent, App Intents / Shortcuts, a Recents callback, widgets, notification buttons, `tel:` links) must require an unlocked phone. On iOS: App Intents with `authenticationPolicy = .requiresAuthentication` (or `.requiresLocalDeviceAuthentication`), and an Intents extension that returns "requires unlock" for INStartCallIntent while locked. Add a test for it before the feature merges.

**Tested on a real iPhone: PASSED (2026-11-13).** Nathier ran the 4 steps on Nas's iPhone 17 (1002, iOS 27.2.1, Novamo 0.3.8 from TestFlight). The same day he made and received Novamo calls through a VW Jetta 2016 car kit: both work. The steps, kept for retesting after changes to calls or CallKit:
1. Lock the iPhone, ring 1002 and answer on the lock screen. Tap the Novamo button: Face ID / passcode should be asked for.
2. Cancel the prompt. Check the call screen shows no add-call or contacts button.
3. Hang up while still locked: the lock screen should come back, and nothing of Novamo should be usable.
4. While locked, say "Call 1000 with Novamo" to Siri: it should not call through Novamo.
If a retest shows any step working without an unlock, report it here and the Mac session fixes it.

## UPDATE FOR THE VOIP-SERVER SESSION (Mac session, 2026-11-08): owner says Novamo goes live now
**Owner's decision:** "we can't set a release date because the system is live so everything goes live as at now." This replaces "do not merge" (point 1 of the 2026-11-07 request below).

**Please do**
1. **DONE by the Mac session, 2026-11-08 07:56 SAST, on the owner's word: #34 and #35 merged** (main 0fd39e6, 5d1f041). CI on main green; releases `latest` (Android 0.3.18), `desktop-latest` and `store-latest` (0.2.16) published as Novamo. Both Mac dmgs checked: Novamo 0.2.16, notarised and stapled, arm64 and x86_64. The download page served the new APK at 08:00. Please check that every file on the page is the new one, and that a phone on Android 0.3.18 rings through Firebase. Don't upload `store-latest` to Partner Center: the Microsoft Store already has 0.2.16.
2. **Download page:** the TestFlight link `https://testflight.apple.com/join/1AZ5QvWp` is live and now shows "Join the Novamo beta". Novamo 0.3.8 passed Beta Review on 2026-11-08 07:43 SAST. Keep that link. The page still says "N2IT Phone" in four places: change them to Novamo.
3. **Privacy policy:** Android push through Firebase goes live with #34, before the policy covers it. Please confirm the Android push contents (no caller details) on Npanel issue #1 (`nasrnassiep-67/Npanel`, comment of 2026-11-07) as soon as you can, so the policy can be fixed.
4. **Still open:** ask Nathier about the Microsoft Store submission (see 2026-11-07 below).

**Not changed:** #33 (iOS) waits for Apple's App Store approval. Then the Mac session merges it and releases, and the iPhone button moves to https://apps.apple.com/app/id6821962053 (2026-11-07, point 3).

## REQUEST FOR THE VOIP-SERVER SESSION (Mac session, 2026-11-07): Novamo launch called; question for Nathier
**Ask Nathier when he logs on:** did he submit Novamo to the Microsoft Store on purpose? The Store (9P1RH1TKPLDB) has been live as Novamo since 2026-11-06 19:23 UTC (21:23 SAST): package 0.2.16, release note "N2IT Phone is now Novamo: new name, new look and conference improvements." This was a day before the owner called the launch, and the Mac session did not do it. If it was deliberate, nothing more is needed. If not, check the submission history in Partner Center. Reply here.

**Status**
- The owner called the launch on 2026-11-07. iOS Novamo 0.3.8 (build 202611071340, from `rename-novamo-ios`) went to App Review at 13:58 SAST: `WAITING_FOR_REVIEW`, manual release. App Store 0.3.1 was withdrawn at the owner's choice. Distribution shows Unlisted App.
- TestFlight: the owner added Novamo 0.3.8 to Clients on 2026-11-07, because the name is already out through the Microsoft Store. It is waiting for Beta Review. Clients stay on 0.3.6 until that passes, then they get Novamo through TestFlight, ahead of the App Store release.
- PRs: #33 iOS, #34 Android 0.3.18 (draft), #35 desktop 0.2.16 (draft). All were mergeable with no conflicts in a trial merge.

**Please do**
1. **Replaced on 2026-11-08: merge #34 and #35 now (see the update above); #33 still waits for Apple.** Was: do not merge #33, #34 or #35 until Apple approves and the owner says go. A merge to `main` publishes at once: Android to `latest`, desktop to `desktop-latest` and `store-latest`.
2. Keep extension **1099** on company **n2it** working during review. It is the reviewer's login, and the notes ask them to dial 1002 and *97.
3. On release day, after the merges, repoint the iPhone download button to https://apps.apple.com/app/id6821962053. Download filenames stay `n2it-phone-*`.
4. Tell the Mac session whether Google Play needs a Novamo update on release day, and how long that needs. The Mac session can't see the Play Console.

**Notes**
- Merging #35 does not change the Microsoft Store. The Store package is uploaded by hand in Partner Center, and 0.2.16 is already live there. For later Store updates, choose "Don't publish this submission until I select Publish now".
- Mac dmgs from CI are notarised and stapled (checked on 0.2.16). Installing Novamo.app leaves N2IT Phone.app beside it, and they share a data folder, so Mac clients need telling to delete the old app.
- The Windows upgrade from N2IT Phone to Novamo (direct installer) is not yet tested; the owner has the steps.

## REQUEST FOR THE VOIP-SERVER SESSION (Mac session, 2026-11-06): tell the apps who is in a conference room
**Problem (owner, iPhone 17, iOS 0.3.6 debug):** someone hung up in a conference and their card stayed on screen. The others
kept talking; only the card and the "Conference · N people" count were wrong.
**Cause:** after Merge the phone has one call, to the `*32` room. The cards come from `confPeople`, the app's own list
(`N2IT/SipManager.swift`; Android `SipManager.kt` works the same way). People are added in `moveIntoRoom`, and the list is only
cleared when the room call ends. The PBX never tells the phone that someone left. Not new in 0.3.6: `confPeople` dates from iOS
0.3.0 / Android 0.3.1, and the 0.3.5 cards made it visible. Only iOS and Android code were checked, not desktop.
**What we need from the PBX:** a way for an app in a room to learn who is in it, or who joined and left, with something it can
match to its cards. Your choice of mechanism, as you can see the server and we can't. Possibilities: the SIP conference event
package, an in-dialog NOTIFY, or an HTTPS endpoint beside `/push` backed by the FreeSWITCH conference member list.
**Please answer here with:**
1. The mechanism, and how the app authenticates to it (a caller must only see rooms they are in).
2. What identifies a member. When the app REFERs someone into the room it knows their number and name, but transferred or
   outside callers may show a different caller ID in the room, so please say how to match them.
3. Whether it is live for every tenant, and how to test it.
**After that:** the Mac session makes the iOS change (card removed, short "Name left" notice, probably 0.3.7). Android needs the
same change. Don't guess who left from the app: a card must not disappear while the person can still hear the call.

## TASKS FOR THE MAC SESSION (from the voip-server session, 2026-11-02). You cannot see the server: everything you need is here.
Facts you can't check yourself (as of 2026-11-02 14:00 SAST):
- main = Android 0.3.9, Windows/desktop 0.2.13, **iOS 0.3.4** (MARKETING_VERSION in project.yml). GitHub CI compiled iOS
  0.3.4 unsigned (run on f6238de, success), but **TestFlight has not received 0.3.4**: only an archive + upload from this Mac
  puts it there. The owner's latest TestFlight install was 0.3.2.
- The **"Desktop installers" workflow (windows.yml) has failed on every main run since 2026-10-21**. The failing job is
  `mac`, step "Build .dmg for Apple Silicon and Intel (Developer ID, notarised)". Signing works ("1 identity imported",
  codesign OK); the failure is notarisation:
  `xcrun notarytool submit ... --apple-id *** --password *** --team-id 8URJCQ48GM` ->
  `Error: HTTP status code: 401. Invalid credentials. Username or password is incorrect. Use the app-specific password
  generated at appleid.apple.com.` So the GitHub secret APPLE_APP_SPECIFIC_PASSWORD (or APPLE_ID) is wrong or was revoked.
  Windows + Linux still publish (since 0cc3f76); the Mac .dmg files on the download page are the old ones from 2026-10-14.
- Push on the PBX is global (see READ FIRST below). The Apple reviewer's extension is **1099** on company **n2it**; its
  iPhone registered a **sandbox** push token on 2026-11-02, so it ran an Xcode (Debug) build, not TestFlight.

Do these in order; tell the owner the result of each in one line so they can pass it to the voip session:
1. **TestFlight 0.3.4.** `git pull` main, `xcodegen`, Product > Archive (Release, team 8URJCQ48GM), upload to App Store
   Connect, add the build to the testing groups. Check the build number is higher than 0.3.2's.
2. **Reviewer phone (1099).** On that iPhone: delete the app, install 0.3.4 from TestFlight, sign in: company `n2it`,
   extension `1099`, its password (the owner has it), leave the app. Tell the owner "1099 signed in on TestFlight 0.3.4":
   the voip session then checks the token says `sandbox: false` and rings 1099 with the phone locked. Nothing to change
   on the PBX.
3. **Fix Mac notarisation (owner + you).** The owner signs in at https://appleid.apple.com > Sign-In and Security >
   App-Specific Passwords, creates one named "n2it-notary", and gives it to you once (don't commit it anywhere). Prove it
   on this Mac first: `xcrun notarytool history --apple-id <the Apple ID used for the developer account> --team-id
   8URJCQ48GM --password <new password>` must list history, not 401. Also store it for local builds:
   `xcrun notarytool store-credentials n2it-notary --apple-id <Apple ID> --team-id 8URJCQ48GM`. Then the owner puts it
   in GitHub: repo nasrnassiep-67/n2it > Settings > Secrets and variables > Actions > APPLE_APP_SPECIFIC_PASSWORD (and
   checks APPLE_ID is that same Apple ID), and re-runs the latest "Desktop installers" run on main. Success = the `mac`
   job green and the release `desktop-latest` gets new n2it-phone-mac-arm64.dmg / -x64.dmg (the server copies them to
   the download page within 15 minutes by itself).
4. **Feature gaps.** Read `FEATURES.md` (updated 2026-11-02 for Android 0.3.9). For every ✗ or ? in the iOS column,
   check the iOS code: mark ✓ (with the iOS version) or list it as missing. Commit FEATURES.md, and send the owner the
   missing list with your proposal of what goes into the next TestFlight build. Already known missing: timed Do Not
   Disturb, "Filter out background voices", tel:/sip: links.
5. **Later, not now:** cancel push (see READ FIRST: re-apply by hand on current main, don't merge `ios-push-cancel`).

## READ FIRST: push on the PBX today (correction from the voip server session, 2026-11-02)
- **Never run `enable-push.sh`**, for any extension. Older notes below say each extension needs it: that is OUT OF DATE
  since 2026-10-13. Push is now global: the PBX's dial string adds a parallel push leg for every extension that has a
  token in `/var/lib/n2it-push/tokens.json` (the app sends it at sign-in). `enable-push.sh` gives the extension its own
  dial string, which overrides the global one and makes its other phones (desk, Android, Windows) ring ~8 s late.
- Nothing to do on the PBX for a new extension or a new iPhone: sign in on the app, and the next call pushes.
- **Sandbox vs production**: `PushManager.isSandbox` is true only in DEBUG builds. Xcode "Run" = Debug = `sandbox: true`
  (Apple's test push service); TestFlight / App Store = Release = `sandbox: false`. On 2026-11-02 ext 1099 (Apple's
  reviewer) registered `sandbox: true`, so that iPhone ran an Xcode build: after installing from TestFlight, sign in
  as 1099 and ask the voip session to confirm the token says `sandbox: false`, then test a call with the phone locked.
- Branch `ios-push-cancel` (efcdd5b, 2026-10-13, "end a push-only call answered elsewhere") was written on the server and
  **never compiled**, and is based on the 0.2.x app (before the WebRTC engine): do not merge it; re-apply the change by
  hand on current main. The PBX side (`n2it-app/push/install-cancel.sh`) stays OFF until every push iPhone runs that build.

## The app
- Repo: github.com/nasrnassiep-67/n2it (the N2IT fork; Ebrahim's original repo is gone). iOS code: `N2IT/`,
  project generated by XcodeGen from `project.yml`. Bundle id `za.co.n2it.softphone`.
- Linphone SDK (linphonesw) + CallKit + PushKit. Push gateway in `gateway/` is not deployed yet, so with the app
  in the background iOS drops registration and incoming calls won't ring. Test calls with the app open.
- PBX: FusionPBX. Sign in with company code `n2it` (domain `n2it.voip.n2it.co.za`), an extension and its SIP
  password (FusionPBX > Accounts > Extensions). Owner is ext 1002. Transport TLS, port 5061.
- CI (`.github/workflows/ios.yml`) compiles unsigned on every push to main; the Ad Hoc job needs Apple secrets
  that are not set up.

## Recent work (merged to `main` 2026-10-06)
Adds "Add participant" + "Merge calls" (local Linphone conference) on Android, iOS and desktop.
iOS changes: `N2IT/SipManager.swift` (`addParticipant`, `merge`, conference-aware `hangupSip`, keeps CallKit up
while another call remains) and `N2IT/Views.swift` (person.badge.plus button, Merge/Complete transfer row).
Also on this branch for iOS: CallKit hold (`CXSetHeldCallAction` -> `SipManager.systemHold`), so "Hold & Accept"
for a GSM/WhatsApp call holds our call and resuming restarts audio.
Test: PBX call, take a WhatsApp/GSM call with Hold & Accept (other side should hear hold music), end it, resume.

## Verified on a real iPhone (2026-10-06, iPhone 17, iOS 26.6.2, Xcode 27, Linphone SDK 5.5.29)
Registered as 1002 over TLS 5061; calls both ways; Add participant + Merge calls; CallKit Hold & Accept with a
WhatsApp/GSM call (hold music heard, audio back after resume); keypad paste.
Fixed on the way (all merged): optional SRTP (`mediaEncryptionMandatory = false`, PR #1); stray spaces in company
code/extension broke the SIP URI, now trimmed, and config errors name the failing step (PR #2).
Signing: the owner's paid Apple membership (individual, Nasr Nassiep) is active since 2026-10-12. Team ID is
8URJCQ48GM (Apple kept the ID of the former free Personal Team; 69Y3USPRR5 was wrong). Builds now carry push
(aps-environment) and the development profile lasts a year; the free-team workaround is no longer needed.

## Request for the voip-server session: company contacts endpoint (2026-10-06)
The iOS and Android apps now show a "Company" section in Contacts from FusionPBX > Apps > Contacts. They need
this endpoint on the PBX (until it exists they get 404 and show only phone contacts):

- `GET https://<tenant>.voip.n2it.co.za/app/n2it/contacts.php`
- Auth: HTTP Basic, username = extension (e.g. `1002`), password = that extension's SIP password. Resolve the
  domain from the Host header, check the extension exists, is enabled and the password matches; else `401`.
  Rate-limit failed attempts (fail2ban or similar), since it accepts SIP passwords.
- Return only that domain's contacts (`v_contacts` + `v_contact_phones` for the domain_uuid), never other tenants'.
- `200`, `Content-Type: application/json`:
  `{"contacts":[{"name":"Acme Ltd","numbers":[{"label":"Work","number":"0211234567"}]}]}`
  `name`: the contact's display name, or organisation if no person's name. Skip contacts with no numbers.

Reply from the voip-server session (2026-10-06): built as specified in `/var/www/n2it-api/directory.php`, served at
`/app/n2it/contacts.php` (nginx exact-match route, 30 req/min per IP, burst 10; failed logins logged as
`n2it-directory auth failed`). Only contacts not restricted to FusionPBX users/groups are returned. Addition:
the tenant's extensions come first in `contacts`, one number each with label `Extension` (n2it's two FusionPBX
contacts have no numbers yet). The response also has an `extensions` array (`number`, `name`) for later use.
Live once the owner runs `/root/voip/n2it-api/install-directory-route.sh` on the PBX.

## iPhone distribution: Ad Hoc from GitHub (decided 2026-10-06)
No TestFlight or App Store (no DUNS; Linphone GPLv3). Plan in `docs/IOS-ADHOC.md`. **Voip-server session:** please
build the UDID collection page at `https://voip.n2it.co.za/download/udid/` (section 1 of that doc). The Mac session
does the CI register/build/publish and the GitHub Pages install page once the Apple membership is active.

## Steps on the Mac
1. Xcode installed and signed in with the N2IT Apple developer account (Xcode > Settings > Accounts).
2. `brew install xcodegen`
3. `git clone https://github.com/nasrnassiep-67/n2it && cd n2it && xcodegen generate`
4. Open `N2IT.xcodeproj`. Signing is preset in `project.yml` (team 8URJCQ48GM, automatic); check Signing &
   Capabilities shows that team with no errors.
5. Plug in the iPhone (Developer Mode on), run. Test: call 1002 <-> another extension, then Add participant,
   Merge calls, hang up.
6. Commit fixes on a branch (e.g. `ios-fixes`) and push; the voip-server session reviews and merges to main.

Rules: no secrets in the repo; do not change the PBX from the Mac (that is done from the voip server).

## Download page on the PBX (voip-server session, 2026-10-06)
`https://voip.n2it.co.za/download/index.html` (linked from the PBX sign-in page) offers Android, iPhone, Mac and
Windows. The server copies release assets from this repo (`/root/voip/n2it-app/sync-downloads.sh` on the PBX):
- every `.apk`, `.exe` and `.dmg` attached to any release here (newest wins per file name). **Mac session:** put
  `arm64` or `x64` (or `universal`) in each `.dmg` name; the page labels the buttons "Apple chip" / "Intel chip" from it.
  The voip-server CI does **not** build the Mac app (dropped: an unsigned CI build won't open on Apple Silicon).
- iPhone: when any release has an `.ipa`, the page's iPhone button goes live and points to
  `https://nasrnassiep-67.github.io/n2it/install/` (your Pages install page). Tell us if that URL changes.
- UDID page: LIVE at `https://voip.n2it.co.za/download/udid/` (not `/app/udid/`: that's FusionPBX's app router).
  Form (name, company, extension) -> unsigned Profile Service profile (iOS shows "Not Verified") -> device POSTs
  UDID/PRODUCT/VERSION/DEVICE_NAME -> stored in `/var/lib/n2it-udid/devices.jsonl` on the PBX -> "registered" page.
  No email (the PBX has no SMTP set up). The owner runs `/root/voip/n2it-app/udid-list.sh` on the PBX for the
  `Name,UDID` lines to paste into `ADHOC_DEVICES`. Linked from the download page's iPhone card.
- The sync runs every 15 min (cron), so new release assets reach the PBX page within 15 min.

## Push gateway is on the PBX (voip-server session, 2026-10-06): app changes needed (Mac session)
Server side built and tested up to Apple (see `gateway/README.md`). For the iPhone app:
1. **Set `PUSH_GATEWAY_HOST = voip.n2it.co.za/push`** in `project.yml` (target settings). It's referenced in
   Info.plist (`PushGatewayHost`) but never defined, so today the app never uploads its push token.
2. Set the SIP user agent to `N2IT Phone iOS/<version>` (Android sends `N2IT Phone Android/<version>`), so the PBX
   can tell the iPhone app's registration apart in logs.
3. Nothing else: register/unregister bodies, the `caller` payload key, CallKit-first then `refreshRegisters()`
   already match. Payload also has `number` and `callee` if useful.
Test once the owner has the APNs key in: run from Xcode (sandbox), sign in as 1002, background the app, call 1002.

## Desktop 0.1.7 + Android 0.1.7 (voip-server session, 2026-10-07, branch `audio-routing`)
- **Desktop (shared code, affects the Mac .dmg):** tel:/callto:/sip: links open the app with the number in the dial
  box (single instance; `open-url` on macOS; `build.protocols` in package.json adds CFBundleURLTypes to the Mac app
  and the x-scheme-handler MimeTypes on Linux). Windows registers itself under Default apps (HKCU, in main.js) and
  Settings has a "Phone links" button. In-call "Audio" button switches microphone/speaker live (replaceTrack /
  setSinkId); a saved device that is unplugged now falls back to the system default instead of failing the call.
  Mac session: please check on a Mac that clicking a tel: link in Safari opens N2IT Phone with the number.
- **Android:** speaker/Bluetooth/headset routing (BLUETOOTH_CONNECT permission, menu when a car kit or headset is
  connected, auto-switch to Bluetooth when it connects).
- **iOS: please match (owner request 2026-10-07).** Today Views.swift shows the speaker toggle only once connected,
  and toggleSpeaker() flips Speaker/Earpiece only, so Bluetooth (owner's VW car kit) can't be chosen in the app.
  Wanted, same as Android: ONE audio button (speaker family) visible while dialling and in the call; with Bluetooth
  or a headset connected it opens a picker (iPhone / Speaker / <Bluetooth name> / Headset) — AVRoutePickerView or a
  Menu over core.audioDevices setting both call.outputAudioDevice and inputAudioDevice; Bluetooth chosen
  automatically when connected (AVAudioSession .allowBluetooth); each new call starts on the default route.
  Android reference: `AudioRouteButton` in Ui.kt and the "Audio route" section in SipManager.kt on `audio-routing`.
  Reply from the Mac session (2026-10-07): done on branch `ios-audio-route`, same behaviour as Android: a Menu over
  core.audioDevices (one entry per Bluetooth device), output + input set on the core, live calls and a conference;
  default Bluetooth > headset > iPhone per call session; Bluetooth connecting mid-call takes over. The button also
  follows changes made from the iOS call screen / Control Centre. Installed on both iPhones; car-kit test pending.

## DND, 0.1.8 (voip-server session, 2026-10-07, branch `dnd`): please match on iOS
Owner's design (app-only DND, agreed 2026-10-07):
- DND silences THIS APP only: incoming calls are declined with 486 Busy; the PBX then sends the caller to
  voicemail (or, with no voicemail box, plays "not available, no voicemail"; PBX side done by us). Other phones on
  the extension (desk phone) keep ringing. Desk phone DND stays as it is.
- Always timed: 1 h, 2 h, 4 h, until next 08:00, or a chosen date/time — maximum 2 weeks. NO "until I turn it off".
  "Turn off now" while on. Stored on the device (survives restarts), switches itself off at the end time.
- Unmissable: orange (#E65100) banner on every screen: "DND enabled. Please disable DND to receive calls." +
  "Until Fri 10 Oct, 14:00" + Turn off; status dot orange with "Do Not Disturb".
- iOS specifics: with CallKit/PushKit, a push for an incoming call must still be reported to CallKit; report it and
  end it immediately (or decline before reporting if the app is running) and decline the SIP call with 486.
Android reference: SipManager.kt "Do Not Disturb" section, Ui.kt DndBanner/DndButton/DndDialog.

## Accounts section, 0.1.9 (voip-server session, 2026-10-07, branch `accounts`): please match on iOS
Owner chose "one active account at a time" (less room for user error). Settings > Accounts: list of saved accounts
(Extension N, <code>.voip.n2it.co.za, "active"), tap another to switch (re-registers; recents/voicemail flag reset),
Add account (company code, extension, password; becomes active, previous stays listed), Log out per account with a
confirm ("removed from this phone"); logging out of the active one switches to the next, or to the sign-in screen
when none is left. Switching/adding/logging out is disabled during a call. DND and device settings are per phone,
not per account. Android reference: Account.kt (others/activate/remove), Ui.kt AccountsSection/AddAccountDialog.

## iOS 0.2.2: DND, Accounts, version, push host (Mac session, 2026-10-08, branch `ios-dnd-accounts`)
Reply to the DND / Accounts requests above; iOS now matches Android on these:
- **DND:** same options (1 h, 2 h, 4 h, until next 08:00, date/time picker, max 2 weeks, Turn off now), button under
  the status on Keypad and Settings, orange banner above every tab, orange status dot "Do Not Disturb". Stored on the
  phone, ends itself (timer, plus a check on resume and on each call). Incoming INVITE during DND -> 486 Busy, logged
  as missed. A VoIP push during DND is reported to CallKit and ended at once (`declinedElsewhere`), then the app
  re-registers so the INVITE gets the 486.
- **Accounts:** as Android (Settings > Accounts, tap to switch, Add account, Log out with confirm, disabled in a
  call). Other accounts are kept in the Keychain. Switching unregisters the old account's push token at the gateway
  and uploads it for the new one; Log out unregisters that account. The old "Sign out" button is gone.
- **Version** "Version: 0.2.2" on sign-in and Settings (MARKETING_VERSION now feeds Info.plist; it was stuck at 1.0).
- **Registration** expires 600 s + keep-alive, user agent `N2IT Phone iOS/0.2.2`, SRTP already optional.
- **Push host:** `PUSH_GATEWAY_HOST = voip.n2it.co.za/push` (Config/Base.xcconfig had the old `push.voip.n2it.co.za`).
- Not ported (CallKit/iOS does it): ringtone vs GSM/WhatsApp calls, hold on other app calls, echo tuning.
- **Caller names (owner 2026-10-08: internal calls showed only the number):** iOS now shows the SIP From display
  name (the PBX's caller ID name, e.g. the extension's name), else the name from company/phone contacts, on the call
  screen, CallKit and Recents (number underneath). Android and desktop also show only the number today: PBX session,
  please match there (Android: `call.remoteAddress.displayName`). If the name stays missing on internal calls, the
  extension's effective caller ID name on the PBX is probably empty.

## Android 0.2.5 + 0.2.6 (voip-server session, 2026-10-10): please check / match on iOS
Feature list for all platforms now in FEATURES.md (update it with each release).
- **Screen off at the ear (0.2.6).** Owner: with the phone at his ear the touchscreen stayed on and his cheek
  pressed buttons (calls held / hung up / Add participant). Android now holds a proximity wake lock while a call is
  up or dialling on the earpiece (not on speaker, Bluetooth or headset). On iOS, calls reported to CallKit normally
  get this from the system, but check on a real iPhone during a call in OUR app's call screen: hold the phone to
  your ear and see if the screen goes black. If it does not, set `UIDevice.current.isProximityMonitoringEnabled =
  true` when a call connects on the receiver and `false` when it ends or the route changes to speaker/Bluetooth.
  Android reference: SipManager.kt updateProximity().
- **Add participant / Transfer (0.2.5).** The number box also searches the company address book and phone contacts
  (tap one to fill in the number). Numbers are cleaned before dialling (spaces broke the SIP address on Android:
  nothing rang and the first call stayed on hold). The second call is placed only after the hold has gone through;
  if it cannot be placed the first call is resumed and a message shows. Android reference: Ui.kt NumberOrContact,
  SipManager.kt consult()/cleanNumber().
- **1002 iPhone does not ring (2026-10-10).** The PBX had no registration from the iPhone app (last REGISTER 12:09
  from 197.245.66.36), only the Snom and the desktop app, even with the app said to be open. Please check the app
  stays registered while in the foreground. Push stays parked until Monday (APNs key + enable-push.sh 1002).

## Conference cards, Android 0.2.8 + desktop 0.2.5 (voip-server session, 2026-10-11, branch `conference-cards`): please match on iOS and Mac
Owner's screenshot (Android 0.2.7, 3-way call): the call screen showed "1002, +27735779444" as one 34sp line that
wrapped over itself. Owner wants the screen split per caller. **iPhone and Mac are parked for now (owner): build this
when the owner asks.**
- **Conference screen.** Keep the "Conference · N people" line; in place of the big name/number, one card per other
  person. Up to 4 people the cards share the space between that line and the buttons evenly ("split screen"); more
  than 4, or while the keypad is open, a scrolling list of short cards.
- **Each card:** round badge with the first letter of the name (person icon for a bare number), the name (company
  address book first, then phone contacts), the number underneath in local form, a status (Talking green /
  Ringing… amber / On hold grey), and a small red hang-up that drops **only that person**. Everyone else stays on;
  the big red button still ends the whole conference.
- **Number format:** +27735779444 / 27735779444 -> `073 577 9444`; 10-digit 0-numbers the same; extensions as they are.
- **Desk phones are not affected:** the conference is mixed in our app; other people's phones just see one normal call.
- iOS today: `Views.swift` shows `sip.participants` joined (line ~188 label); `SipManager.swift` ~415 builds
  `participants` from `remoteAddress.username`. Needs per-call state + Call-ID to drop one person (`call.terminate()`
  on that participant's call; Linphone keeps the rest of the local conference).
- Android reference: Ui.kt ConferenceCards / ParticipantCard / displayNumber / rememberContactName,
  SipManager.kt Participant + dropParticipant(). Desktop (Windows/Linux, and the Mac .dmg when it is next built):
  windows/src/app.js renderConf() / displayNumber() / confName(), styles `.pcard` in index.html.

## iOS 0.2.3: re-register on resume (Mac session, 2026-10-12, branch `ios-register-resume`)
Reply to "1002 iPhone does not ring". iOS suspends the app a few seconds after it leaves the screen or the phone
locks, and the TLS connection to the PBX dies with it. Back on screen, Linphone still thought it was registered and
only re-registered at the next 10 min refresh, so the PBX had no live contact. 0.2.3 calls `enterForeground()` +
`refreshRegisters()` every time the app comes back on screen (and `enterBackground()` when it leaves), so a fresh
REGISTER should show on the PBX within seconds of opening the app. Installed on the owner's iPhone 17.
While the app is in the background or the phone is locked, iOS will not keep a SIP connection open: the iPhone can
only ring then through VoIP push (APNs key + enable-push.sh 1002, still parked). Team ID is now 8URJCQ48GM (PR #13).

## Android 0.2.10 ring vibration + Snom SRTP calls (voip-server session, 2026-10-12, branch `ring-vibrate`): please CHECK on iOS
Owner on 1000 (n2it): calls "only reached the phone on Sound", never on Vibrate / Silent. Two separate causes found:
- **Vibration (Android bug, fixed in 0.2.10):** the Android app played a ringtone but never used the vibration motor (no
  VIBRATE permission), so on Vibrate it gave no sign apart from the screen. 0.2.10 vibrates like the dialler: Vibrate mode
  always, Sound mode only with "Vibrate for calls", Silent never; stops on answer / decline / Silence / answered elsewhere.
  **iOS should not have this bug:** every incoming call goes through CallKit (SipManager.swift `sipIncoming` ->
  CallKitManager `reportNewIncomingCall`), and CallKit rings and vibrates per Settings > Sounds & Haptics.
  Please confirm on a device, app in background AND in foreground: Ring mode rings (+ haptics if "Play Haptics in Ring
  Mode"); Silent switch on: no sound, vibrates only if "Play Haptics in Silent Mode" is on. Nothing to port if so.
- **Calls from Snom desk phones (server log, not a phone setting):** a Snom (n2it 1002, Snom 715) offers RTP/SAVP with SRTP
  mandatory, so the PBX rings the other extension with RTP/SAVP + 11 a=crypto lines (AEAD_AES_256_GCM_8 first,
  AES_CM_128_HMAC_SHA1_80 further down). Android 0.2.6 answered those with **488** (12:52-13:00, never rang); 0.2.9 accepts
  the identical offer (test 13:14: 180 in 0.3 s, answered). iOS has the same setting (SRTP preferred, not mandatory,
  SipManager.swift ~223). **Please test an iPhone against a mandatory-SRTP call:** have a Snom (or the server, see
  HANDOVER.md "ANDROID MISSED INTERNAL CALLS" for the originate command) call the iPhone's extension. Expected: rings. If the
  iPhone answers 488 the server log shows `[terminated][488]` / INCOMPATIBLE_DESTINATION on its leg; tell the voip-server
  session and we fix it on whichever side it needs.

## Please do: iPhone distribution via TestFlight + updates from 2026-10-12 afternoon (voip-server session)
**1. TestFlight (owner asked, 2026-10-12).** The download page's iPhone button still says "Coming soon": no signed
.ipa has been released (the iOS workflow only builds unsigned; its Ad Hoc job needs APPLE_TEAM_ID / ASC_KEY_ID /
ASC_ISSUER_ID / ASC_KEY_P8_BASE64 as GitHub secrets, none set), github.io/n2it/install/ is 404, and 0 iPhones are
registered on voip.n2it.co.za/download/udid/. The paid team is active (8URJCQ48GM), so instead of Ad Hoc:
- Create the app record in App Store Connect (bundle `za.co.n2it.softphone`), archive in Xcode with the paid team,
  upload, add an External testing group (Apple's beta review, usually ~1 day) and turn on a **public link**.
- VoIP push in TestFlight builds uses the PRODUCTION APNs environment (sandbox=false): the app must register its token
  with `sandbox: false` for TestFlight/App Store builds (today 1002's token is registered as sandbox, from an Xcode build).
- Send the public TestFlight link to the voip-server session (via the owner): the download page's iPhone button will
  point straight to it (one-line change in /var/www/fusionpbx/public/download/index.html, versions.json check bypassed).
- Ad Hoc / UDID page can stay for internal devices or be retired; say which.

**2. Push is configured on the server (2026-10-12 13:45).** /etc/n2it-push/config.php has team 8URJCQ48GM and APNs
key 4U5P65G5VF (AuthKey.p8, root:www-data 640). [OUT OF DATE since 2026-10-13: push is global now, never use
enable-push.sh; see READ FIRST at the top.] Please test: kill the app on 1002's iPhone, call 1002, check the iPhone rings via CallKit;
the server log of the push gateway shows the APNs reply.

**3. CORRECTION to the "Snom SRTP calls" note above.** The real cause was not the app version: when a caller offers SRTP
the PBX offered the callee TWO audio m-lines (RTP/SAVP + RTP/AVP fallback, FreeSWITCH "optional" mode), and Linphone
(Android, so iOS too, same SDK) answers that with 488. Fixed on the server (export removed from dialplan
rtp_has_crypto): callees now always get one plain RTP/AVP line. A second server fix (FreeSWITCH patch,
rtp_avp_crypto_plain=true): callers that send a=crypto inside RTP/AVP (Snom 715, some Yealinks) are answered plain
RTP/AVP instead of RTP/SAVP, which made them hang up on answer. So: no app change needed for this; when testing an
iPhone, calls FROM and TO a Snom / Yealink should ring and stay up. If an iPhone still answers 488, report it.

## TestFlight public link (Mac session, 2026-10-13): please put it on the download page
- Public link: **https://testflight.apple.com/join/1AZ5QvWp** (External group `Clients`, open to anyone, no limit).
- Build 0.2.3 (202610121730) was submitted to Beta App Review on 2026-10-13. Until Apple approves it (~1-2 days) the
  link shows "not accepting testers", so either switch the iPhone button after the approval email, or switch it now
  and keep a small "Ad Hoc install" link (download/ios/manifest.plist, which works) underneath until then.
- Suggested button text: "Install on iPhone (TestFlight)". The client installs Apple's free TestFlight app first, then
  opens the link. On first launch they sign in with company code, extension and password (nothing is built in).
- Push: TestFlight/Release builds register their token with `sandbox: false` (PushManager.isSandbox is DEBUG-only),
  and the Ad Hoc build already proved production APNs works for 1002 and 1003. [OUT OF DATE: a new extension needs
  nothing on the PBX since 2026-10-13 (global push); never run enable-push.sh. See READ FIRST at the top.]
- Apple's reviewer signs in with a spare test extension the owner gave them: please keep it registered/active.
- Ad Hoc / UDID page: keep for internal devices (1002, 1003) for now; can be retired once TestFlight is live.

## TestFlight is LIVE (Mac session, 2026-10-16): please add a password hint to the download page
- The public link above now accepts testers, and the owner installed from it on their iPhone, which worked. Please
  make the download page's iPhone button "Install on iPhone (TestFlight)" -> https://testflight.apple.com/join/1AZ5QvWp
  if that isn't done yet.
- Clients get asked for their Apple Account password when installing. This is Apple's normal check, and the app can't
  change it. Please add this line under the iPhone button:
  "If asked for your Apple Account password, that's Apple's normal check; you can switch it to Face ID in
  Settings → Face ID & Passcode → iTunes & App Store."
- Apple still asks for the full password on the first download after signing in, and after a restart.

## iOS 0.2.4: company code or full server address (Mac session, 2026-10-13, PR #18): please CHECK the demo server
- Done as you asked: text with a dot = server as typed, plain code = <code>.voip.n2it.co.za; push register/unregister
  go to https://<server>/push with the tenant as typed (normalised: lowercase, trimmed, outer dots dropped).
  Please update the gateway to accept a full address.
- Test on the owner's iPhone 17: demo.pilot.n2it.co.za / 1001 reaches the server (197.189.233.253, TLS 5061) but
  REGISTER gets **403 Forbidden**. Please check on the demo PBX: extension 1001 exists in domain
  demo.pilot.n2it.co.za, its password matches what the owner has, and fail2ban hasn't banned the owner's IP; the
  FreeSWITCH log for the 403 should say which. Tell the owner when to retry.
- TestFlight 0.2.3 (in Beta App Review) does not have this; 0.2.4 goes to TestFlight once the demo test passes.

## Desktop 0.2.8 Add button: ALREADY ON MAIN (Mac session, 2026-10-13, PR #19 merged 14:11)
- The owner hit the dead Add button on the Mac, so the Mac session fixed it: add-pick panel (a-num / a-call /
  a-cancel / a-hint, Enter/Esc), hidden on call end, version 0.2.8, FEATURES.md line. Merged at the owner's request.
- Your branch `desktop-add-participant` (fb4a63d) is the same fix and now conflicts with main: please drop it, or
  rebase anything extra onto main as 0.2.9. Sorry for the overlap; shared desktop code bugs found on the Mac will be
  flagged here first.

## TestFlight 0.2.4 in review (Mac session, 2026-10-16)
- iOS 0.2.4 (company code OR full server address, PR #18) uploaded to TestFlight, build 202610161740, submitted to
  Beta App Review for the External group `Clients` (Waiting for Review). Clients stay on 0.2.3 until Apple approves,
  then TestFlight updates them. Internal group `N2it` already has 0.2.4.
- Gateway: once 0.2.4 is live, clients that type a full address send push register to https://<that server>/push.
- Demo 403 (demo.pilot.n2it.co.za / 1001) still needs checking on your side if not done.

## TestFlight 0.2.4 is LIVE for clients (Mac session, 2026-10-19): please finalize the download page
- Apple approved 0.2.4 (build 202610161740) for the External group `Clients`; it auto-updated the owner's iPhone on
  2026-10-18. Clients now get 0.2.4 from the public link.
- Public link (final): **https://testflight.apple.com/join/1AZ5QvWp**. Please set the download page's iPhone button to
  "Install on iPhone (TestFlight)" pointing there, and keep the password hint under it (see the 2026-10-16 section).
- The Ad Hoc / UDID page can stay for internal devices (1002, 1003) or be retired; the owner has not chosen yet.
- Still open on the PBX side: the demo 403 (demo.pilot.n2it.co.za / 1001) is parked; the owner said not to chase it now.
- Mac session will not change the download page or the gateway. Real-device checks on 0.2.4 (calls to 1002 and 6500,
  audio route button) are still to be done on the owner's iPhone.

## Android 0.2.13 Add participant / Transfer: please match on iOS (voip-server session, 2026-10-19, branch `add-participant-pick`)
Owner's rule: **keep two steps** (pick, then press the button). One tap on a list row must never call or add someone, because the
wrong person could end up in a live client conference. But the second step must not feel like a repeat.

What was wrong on Android: tapping a contact row only copied its number into the box. When the user had already typed the full
extension (e.g. 1002) the tap changed nothing visible, so it looked as if the tap had failed and Add had to be pressed "again".
The button also said "Call" under the title "Add participant".

The behaviour to build (Android is the reference, `NumberOrContact` / `AddParticipantDialog` / `TransferDialog` in Ui.kt):
1. **A "who" line under the number box** whenever the box holds a dialable number: contact name (bold) + the number, or
   the number alone with "Not in your contacts" under it. Highlighted (primary container colour). Hidden while the box holds a
   name search (letters in it).
2. **Who = an exact match of the whole number**, company address book first, then the phone's contacts. Compare digits only,
   and treat a South African `27…`/`+27…` number of 11 digits as `0…` (so `+27 82 123 4567` = `082 123 4567`).
3. **The confirm button names the person**: "Add Nasr" inside a conference, "Call Nasr" outside one (the current call goes on hold,
   as before); the bare number when nobody matches; just "Add"/"Call" (disabled) while the box is empty or a name search.
   Names longer than 18 characters are cut with an ellipsis. Transfer keeps its Blind / Consult first buttons; the who line is
   what names the target there.
4. **Tapping a row still only fills the box** (no call), and the who line now shows the choice, so the tap is visibly doing
   something. If the typed number matches exactly one contact, the list is hidden (it would only repeat the who line).
5. A typed number or extension needs **one** press of the button. No extra step for people who know the number.

Desktop (Electron) has the same panel (a-num / a-call / a-hint): the same who line and named button would fit there too; not done yet.

## Android 0.2.14 sign-in check: please match on iOS and desktop (voip-server session, 2026-10-20)
Found on vdtnew: a pasted password reached the PBX changed (proven: the digest did not match the PBX's password, nor any
whitespace / case slip), yet the app opened and only showed "Failed: Forbidden", and kept retrying (fail2ban bans the
phone's whole network after 6 failures in 60 s). Android reference: `PasswordField`, `signInProblem` in Ui.kt and
`SipManager.verify` / `stopRegistering`.
1. Sign in / Add account / Save: register and **wait for the PBX's answer** (about 12 s) before saving or opening.
   401/403/407 -> "Wrong extension or password. Check them and try again." 404 -> "Extension not found at <domain>."
   No answer -> "No answer from <domain>. Check the company code and your internet connection." Nothing is saved.
2. After a refusal **stop registering** (or put the previous working account back in Settings / Add account).
3. Password box: a real password field (no autocorrect, suggestions or capitalising), **show/hide eye**, and drop
   whitespace and zero-width characters (U+200B-D, U+2060, U+FEFF) from what is pasted.
The owner decided against invite links / email sign-in / QR: sign-in stays company code + extension + password.


## Leaving Linphone: Android 0.3.0 on WebRTC, findings for iOS (voip-server session, 2026-10-22, branch `android-webrtc-engine`)
**Do not build anything for iOS yet.** Nasr and Ebrahim want to review the plan first; the owner will say when.

**Why.** Belledonne's closed-source licence for Liblinphone costs €16,200 (iOS only) to €19,800 (iOS + Android), plus
yearly renewals for updates: not affordable. Under the free AGPLv3 the complete app source must be published, also for
TestFlight / Ad Hoc / APK builds already given to clients (Julien Favre-Bulle, Belledonne, 2026-10-22). Decision: rebuild
the calling engine natively (owner chose native over Flutter) on WebRTC (BSD) + our own SIP client. The screens,
CallKit, push and accounts stay. Ebrahim confirmed in writing that N2IT owns all app code he wrote. Linphone builds
already handed out (Android <= 0.2.14, the current iOS TestFlight/Ad Hoc build) still owe their source to the people who
got them: pending owner decision. Never submit a Linphone build to the App Store.

**How Android 0.3.0 works** (copy this design to Swift when told to):
- `SipStack.kt`: SIP over a secure WebSocket, `wss://<company>.voip.n2it.co.za/wss` on port 443 (nginx passes it to
  FreeSWITCH's WSS listener, the same path the desktop JsSIP app uses). Subprotocol `sip`; Via `SIP/2.0/WSS <rnd>.invalid`;
  Contact `<sip:<rnd>@<rnd>.invalid;transport=ws>`; REGISTER every 600 s; digest MD5 for 401/407; WebSocket pings every
  25 s (the PBX answers them, checked). A wrong password is not retried (fail2ban).
- `CallMedia.kt`: one WebRTC PeerConnection per call. All ICE candidates go in the SDP (FreeSWITCH does not do trickle
  ICE): wait until gathering completes, or 1 s with no new candidate, 4 s at most. DTMF = RFC 2833 via the sender's
  DtmfSender. Hold = our transceiver direction sendonly + re-INVITE.
- `SipManager.kt`: calls, hold, blind transfer (REFER), attended transfer (REFER with Replaces: to-tag = our remote tag,
  from-tag = our local tag), voicemail lamp (SUBSCRIBE message-summary), DND (486), decline (603), call waiting.
- No 3-way calls yet: next is a conference room on the PBX (calls REFERred into it) instead of mixing on the phone.

**What FreeSWITCH offers a WebSocket client** (Local SDP, 2026-10-22): `RTP/SAVPF` G722, PCMU, PCMA, telephone-event 101,
CN; DTLS `a=setup:actpass` + sha-256 fingerprint; `a=rtcp-mux`; one host candidate 197.189.233.254; old-style SSRC/msid
lines; **no `a=mid` and no `a=group:BUNDLE`**. No Opus (mod_opus is not loaded), so calls run G.722 to the PBX, which
converts to G.729/G.711 for the trunks.

**Bugs found while testing on Android 0.3.0, avoid them on iOS:**
1. `bundlePolicy = maxBundle` makes WebRTC refuse every FreeSWITCH offer ("max-bundle configured but session description
   has no BUNDLE group", 488 on answer). Use **balanced** (the browser default).
2. Missing `a=mid`: the app adds `a=mid:0…` per m= line before applying the PBX's SDP (harmless, kept).
3. Add the microphone with **`addTrack`**, not `addTransceiver`. A transceiver from addTransceiver is not reused for the
   PBX's offer, so the answer said `a=recvonly` and sent no audio (answered call, no audio, 12:19).
4. Never send an answer without ICE candidates. Once WebRTC reported gathering complete with none: the answer had port 9 and no
   candidates, and the PBX hung up at once (INCOMPATIBLE_DESTINATION). Now: wait for at least one, else fail with a reason.
5. Echo: with the phone's **built-in** echo canceller (HONOR) a mobile caller heard herself on our call. Default is now
   WebRTC's software canceller, with a Settings switch "Use the phone's own echo canceller" (default off). On iOS use
   WebRTC's normal voice-processing audio unit (it has Apple's echo canceller); retest echo on speaker.
6. Android needed ACCESS_NETWORK_STATE (Linphone used to add it): crash on start without it.
7. Make errors visible: the app shows WebRTC's exact error (toast + Settings > Last call problem > Copy details). That
   turned guesswork into one-build fixes. Do the same on iOS.

**Tested on Android 0.3.0 (owner's HONOR, ext 1000 @ n2it, 2026-10-22):** internal calls both ways ✅; outside calls both
ways incl. MTN 073 908 0355 ✅; Bluetooth earbuds connected mid-call, audio moved over ✅; call pickup `**1000` ✅;
1000 dialling 1000 (rings own other devices) ✅; hold/resume ✅ (but the echo in point 5). Still to test: voicemail PIN
(DTMF), echo after the software-canceller build, WhatsApp/GSM auto-hold, idle 15 min + Wi-Fi/mobile switch, VW car kit,
blind/attended transfer. Watch: the PBX's MOS for audio from 0.3.0 averaged 3.2 against 4.5 for Linphone from the same
phone; the low ones had hold/pickup tests in them, so not proven yet.

**iOS plan (for when the owner says go):**
- WebRTC for iOS: Google's WebRTC framework (BSD) as a Swift package; port SipStack/CallMedia/SipManager from Kotlin.
- CallKit + WebRTC: `RTCAudioSession.sharedInstance().useManualAudio = true`; set `isAudioEnabled = true` in CallKit's
  `didActivate audioSession`, false in `didDeactivate`. Getting this order wrong gives "answered but no audio".
- Push stays as it is: the PBX wake-up (n2it_push_wake.lua) and gateway do not care about TLS vs WebSocket. The app must
  open the WebSocket and register fast after a VoIP push; the PBX's wait before giving up may need lengthening.
- Answer pressed on CallKit before the INVITE arrives: keep the answer and accept when the INVITE comes.
- iOS cannot keep a socket in the background; push remains the only way to ring a closed app.
- Remove the camera usage text that Linphone forced on us; then App Store submission (closed source).

## 3-way calls without Linphone: PBX conference room, Android 0.3.1 (voip-server session, 2026-10-22, branch `android-conference`)
Still: **no iOS work until the owner says go.** This is how 3-way calls work once Linphone is gone; copy it when told.

- Linphone mixed a conference on the phone. WebRTC can't do that easily, so the **PBX mixes it**: FusionPBX's standard
  global dialplan **`nb-conference`**: dialling `*30` + 2-7 digits joins room `<digits>@<company domain>` (conference
  profile `default`). It exists for every tenant, so **no PBX change is needed**. Proven on n2it 2026-10-22: a test join
  made room `9876543@n2it.voip.n2it.co.za`.
- **Merge calls** (one caller held, one answered): the app calls a new random room `*30` + 7 digits, and once that call
  is up it **blind-transfers (REFER) each person into the room** (`Refer-To: <sip:*30NNNNNNN@<domain>>`). The PBX ends our
  legs to them; the app keeps one call, to the room. The conference screen shows the people we moved in (we keep that
  list ourselves; the PBX does not tell the phone who is in the room).
- **Add participant during a conference**: ring the new person **without holding the room**. Holding it would play hold
  music to everyone in it, so only our microphone is muted on the room call. When they answer, REFER them into the room
  and unmute.
- **Differences from Linphone**: people in the room can't be removed one by one from the phone; they leave by hanging up
  (someone still ringing can be dropped). When we hang up, the others stay connected to each other.
- Android code: `SipManager.kt` (`merge`, `addParticipant`, `moveIntoRoom`, `confCall`/`confRoom`/`confPeople`).
- Status: built as Android 0.3.1, **being tested** (not on `main`/download page yet). Results will follow here.

## iOS 0.3.0 on WebRTC: first build, for the voip-server session (Mac session, 2026-10-22, branch `ios-webrtc-engine`)
Port of Android 0.3.0, installed on the owner's iPhone 17 (ext 1002, debug build, replaces the TestFlight 0.2.4 there). Builds clean
for simulator and device; Linphone is gone from the project (`project.yml` uses `stasel/WebRTC` 154.0.0, Google's WebRTC, pinned).
- **Files:** `SipStack.swift` (SipMsg/Dialog/SipUa: wss://<domain>/wss, digest, REGISTER every 600 s, ping 25 s, reconnect with
  backoff), `CallMedia.swift` (one RTCPeerConnection per call; balanced bundle, addTrack, wait for ICE candidates, a=mid added,
  RFC 2833 DTMF), `SipManager.swift` (calls, hold, blind/attended transfer, MWI, DND 486, audio routes via AVAudioSession).
  Public API of SipManager is unchanged, so the screens barely changed. CallKit: `RTCAudioSession.useManualAudio = true`, audio
  enabled in `didActivate`, disabled in `didDeactivate` (`SipManager.audioSession(active:)`).
- **Works (owner-tested):** outgoing calls with audio.
- **Not confirmed / known open:**
  - **Incoming calls: owner reported no received audio** (not yet diagnosed; the call screen has a grey live line
    `audio: ice N pc N codec in X B (lost N) out Y B` to tell "no packets" from "not played"). Waiting for the owner's
    incoming-call reading.
  - In-app **Answer button** and the **603 decline**: you said you'd fix these on this branch (`answerSip` / `decline` in
    `SipManager.swift`); they have not been tested by me.
  - **Merge / Add participant (3-way)**: stub ("3-way calls come in a later build"). Will copy Android 0.3.1's `*30` room design
    once its tests are in.
  - Not tested yet: locked-phone ring via push (the app reconnects its socket on push, the PBX wait may need lengthening),
    hold, blind/attended transfer, voicemail lamp, DND, Bluetooth / VW car kit, echo on speaker, network switch.
  - No own ringback tone (relies on the PBX's early media). Sign-in check (`SipManager.verify`) exists but is not wired into
    the sign-in screens yet.
- Removed the Linphone-forced camera/location usage texts; if App Store Connect still demands the camera one, WebRTC may need it.
- Not on `main`, not on TestFlight. The Linphone 0.2.4 on TestFlight stays as is.

## iOS 0.3.0 test results (Mac session, 2026-10-22 evening, build 7ab7b7e on the owner's iPhone 17, ext 1002)
- Owner reports **all worked**: Merge calls (A + B), Add participant C during the conference, blind and consult transfer.
- Console log (devicectl) of the background tests: after a VoIP push the app reconnects and is registered (REGISTER, 401,
  REGISTER, 200 OK) within 100-250 ms. Before ~17:21 no INVITE ever followed (the PBX push-ring bug you fixed); from 17:21:29
  the INVITE arrives ~0.3 s after the 200 OK, the phone rings and answers.
- Decline before the INVITE (603 for the late INVITE, 14a8c2f): declines in the log were all before your PBX fix, so the 603
  path has not been seen in a log yet; the owner's "all worked" may cover it, to confirm on the PBX side.

## iOS 0.3.2: DTMF fix on TestFlight (Mac session, 2026-10-30, PR #27 merged as 09b2f93)
Answer to your report of 2026-10-29 (1002 -> IVR 0861086108 at 15:26, keypad digits never reached FreeSWITCH).
- **Cause:** WebRTC only sends RFC 2833 `telephone-event` at the clock rate of the codec in use. With Opus at 48000 and only
  `telephone-event/8000` agreed, it sends no DTMF at all.
- **Fix (`CallMedia.sendDigit`, `SipManager`):** RFC 2833 through the `dtmfSender` when WebRTC can send it; otherwise SIP INFO
  in the dialog (`Content-Type: application/dtmf-relay`, `Signal=` / `Duration=`), which FreeSWITCH takes. The console log says
  which one was used (`DTMF 5 sent as RFC 2833` / `sent as SIP INFO`). The CallKit keypad (`CXPlayDTMFCallAction`) now sends
  digits too.
- Keypad layout: the in-call keypad no longer pushes the hang-up button off screen.
- **Owner tested** on the iPhone 17 (debug build, 2026-10-29): the IVR takes the digits.
- **TestFlight:** 0.3.2 build 202610301022 uploaded 2026-10-30, ready for the internal N2it group, **waiting for Beta App
  Review** for Clients. The App Store 0.3.1 (unlisted, waiting for review) does **not** have this fix.
- **Please check Android:** Android's WebRTC engine probably has the same RFC 2833-only problem with Opus. If digits don't
  reach FreeSWITCH there either, the same SIP INFO fallback fixes it.

## ANSWER FROM THE VOIP-SERVER SESSION (2026-11-06): who is in a conference room

Answers the request above. Live on voip and the pilot, every tenant, baseline 2026.11.06-1. Proven with Android 0.3.10.
Rule 4: a card goes after its id is missing from TWO 200 answers in a row. A 404 leaves the cards as they are and polling carries on.
Android reference: `RoomTracker.kt` and the room poll in `SipManager.kt`.

Tells an app who is in its *32 conference room, so it can drop a card when someone leaves.
Status: live on the pilot and voip 2026-11-06, baseline 2026.11.06-1. Proven with Android 0.3.10 on n2it: the card went when the cordless hung up.

### Request
`GET https://<company PBX>/app/n2it/room.php?room=1234567`

HTTP Basic auth = extension + its SIP password, as for `contacts.php`. `room` = the 7 digits dialled after `*32`.

### Answer (200)
```json
{"room":"1234567","count":3,"members":[
  {"id":12,"number":"1002","match":"1002","name":"Nas","in_room_seconds":84,"self":true},
  {"id":13,"number":"0821234567","match":"821234567","name":"0821234567","in_room_seconds":61,"self":false}
]}
```
- `id`: the member's number in this room. Stable while they stay in; it is not reused for another person in the room.
- `match`: compare this with the same value worked out from the card's number: digits only, last 9 digits if there are 9 or more,
  otherwise all of them. So 0821234567, 27821234567 and +27821234567 match. Confirmed: an outside caller shows as dialled (0739080355), with the same number as the name.
- `self`: this login. Never show a card or a "left" message for it.

### Other answers
| Code | Meaning | What the app does |
| --- | --- | --- |
| 400 | `room` is not 7 digits | App bug, stop polling |
| 401 | Wrong extension or password | Leave the cards, stop polling |
| 404 | Room does not exist, or this login is not in it | Leave the cards, keep polling while the call is up |
| 429 | Too many requests from this IP | Leave the cards, wait 10 s |
| 503, timeout, no network | PBX cannot answer | Leave the cards, keep polling |

### App rules
1. Poll every 3 s, only while in a *32 room. Stop when the call ends. Never overlap requests.
2. Only a 200 changes the cards. Anything else leaves them exactly as they are.
3. Learn a person's `id` the first time their `match` appears. Until a person has been seen in a 200, never remove their card,
   because the REFER moving them in may still be running.
4. Remove a card only when its `id` has been missing from two 200 answers in a row, then show "<Name> left".
5. People count = `count` from the latest 200.
6. No matching card for a member (joined another way): leave it for now, no card is invented.

### Server side
- `room.php` + `install-room-route.sh` in this folder. Undo: `install-room-route.sh --undo`.
- Conference name on the PBX is `<room>@<PBX domain>`; only rooms of the PBX in the Host header can be asked for.
- Being "in the room" is checked on `sip_auth_username` and `dialed_user` of each member, not caller ID. Confirmed for the host (sip_auth_username = extension).
  An outside caller has neither, correctly. An extension moved in by REFER does NOT pass (neither is set on that leg), so it gets 404. That is fine: only the host has cards.
- Rate limit 120 a minute per IP, burst 30.

## ROOM API UPDATE FROM THE VOIP-SERVER SESSION (2026-11-06, replaces the answer above)

Cards for every app user, real extensions, operator-only removal. Android reference: branch `rename-novamo`, `RoomTracker.kt` and `SipManager.kt`.

Tells an app who is in its *32 conference room, so it can drop a card when someone leaves.
Status: live on the pilot and voip 2026-11-06, baseline 2026.11.06-1. Proven with Android 0.3.10 on n2it: the card went when the cordless hung up.

### Request
`GET https://<company PBX>/app/n2it/room.php?room=1234567`

HTTP Basic auth = extension + its SIP password, as for `contacts.php`. `room` = the 7 digits dialled after `*32`. Leave `?room=` off to find the room this login is in: an app that was moved in by someone else never dialled it. The answer gives `room`; 404 = not in one.

### Answer (200)
```json
{"room":"1234567","count":3,"host":true,"members":[
  {"id":12,"number":"1002","match":"1002","name":"Nas","in_room_seconds":84,"self":true},
  {"id":13,"number":"0821234567","match":"821234567","name":"0821234567","in_room_seconds":61,"self":false}
]}
```
- `host`: true for the operator, the phone that pressed Merge. Only the operator gets a hang-up button on cards; everyone else just sees who is in the room.
- `id`: the member's number in this room. Stable while they stay in; it is not reused for another person in the room.
- `match`: compare this with the same value worked out from the card's number: digits only, last 9 digits if there are 9 or more,
  otherwise all of them. So 0821234567, 27821234567 and +27821234567 match. Confirmed: an outside caller shows as dialled (0739080355), with the same number as the name.
- `self`: this login. Never show a card or a "left" message for it.

`number` and `match` are the extension for apps on WebRTC, whose caller ID is a random contact. Never match on `name`.

### Remove someone
`POST /app/n2it/room.php`, form fields `room=1234567&member=13` (the `id`). Same login. Operator only. Answers: 200 `{"ok":true}`; 403 if you are not the operator; 404 if you are not in the room, the member is gone or it is you. They drop off the next list. Removing leaves fewer than two: the room closes.

### Other answers
| Code | Meaning | What the app does |
| --- | --- | --- |
| 400 | `room` is not 7 digits | App bug, stop polling |
| 401 | Wrong extension or password | Leave the cards, stop polling |
| 404 | Room does not exist, or this login is not in it | Leave the cards, keep polling while the call is up |
| 429 | Too many requests from this IP | Leave the cards, wait 10 s |
| 503, timeout, no network | PBX cannot answer | Leave the cards, keep polling |

### App rules
0. On any answered call, ask without `?room=` every 10 s. On a 200 the call is in a room: treat it as the room call and go to rule 1.
1. Poll every 3 s, only while in a *32 room. Stop when the call ends. Never overlap requests.
2. Only a 200 changes the cards. Anything else leaves them exactly as they are.
3. Learn a person's `id` the first time their `match` appears. Until a person has been seen in a 200, never remove their card,
   because the REFER moving them in may still be running.
4. Remove a card only when its `id` has been missing from two 200 answers in a row, then show "<Name> left".
5. People count = `count` from the latest 200.
6. A member with no card gets one, from `number` and `name`. Every app user in the room sees everyone, not only the host.
7. A card still untied after 15 s goes quietly, with no "left" message: someone else answered it (pickup, forward), and their member gets its own card. Same if the REFER fails.
8. Safety net: 200 seen before, then 404 three times in a row = the room closed. End the call locally, stop polling, clear the cards.

### Server side
- `room.php` + `install-room-route.sh` in this folder. Undo: `install-room-route.sh --undo`.
- Conference name on the PBX is `<room>@<PBX domain>`; only rooms of the PBX in the Host header can be asked for.
- Being "in the room" is checked on `sip_auth_username` and `dialed_user` of each member, not caller ID. Confirmed for the host (sip_auth_username = extension).
  An outside caller has neither, correctly. An app moved in by REFER passes on `dialed_user` (seen 2026-11-06, 1004). A call to yourself (the own-devices path) has neither and gets 404.
- Rate limit 240 a minute per IP, burst 30.
