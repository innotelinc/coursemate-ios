# App Store listing — copy for App Store Connect

CourseMate's listing copy, in one place, so the file a release writes has something
to be compared against. Every field below is what `innotelinc/mintmark`'s
`coursemate/store.json` holds, and the two are kept identical by hand: App Store
Connect has no endpoint that creates an app record, and `asc-create-release.mjs`
writes its copy from the store file rather than from this page.

**This copy was written, not transcribed.** ZAPIT's listing came out of its own
document; CourseMate had none in either repository — this one carried `README.md`,
`web/landing/index.html` and `docs/release.md`, and `innotelinc/coursemate` only
`docs/stack.md`. The subtitle, keywords, promotional text and description below were
written from that material, in the app's voice, and have not been reviewed by anyone
who owns the product. Treat them as a draft to approve: change the copy here and in
`coursemate/store.json` together, or the next release writes wording nobody chose.

## Listing

| Field | Limit | Value |
| --- | --- | --- |
| Name | 30 | `CourseMate for iOS` |
| Subtitle | 30 | `Answers during any lecture` |
| Keywords | 100 | `study,lecture,notes,transcript,answers,quiz,course,college,exam,replaykit,live,activity` |
| Support URL | — | `https://coursemate.innotel.tech/` |
| Marketing URL | — | `https://coursemate.innotel.tech/` (optional) |
| Privacy Policy URL | — | `<the owner's to supply — see below>` |
| Version | — | `1.0` |
| Bundle ID | — | `us.innotel.coursemate` |
| Copyright | — | `<year and rights holder, e.g. 2026 Innotel>` |

Keywords are a comma-separated list **with no space anywhere in it**. App Store
Connect refuses a spaced list outright, and it keeps single terms, so `study notes`
is not a keyword it stores — `study` and `notes` are. Split the phrase rather than
closing the gap (`studynotes` matches nothing). This is the one field that has
already gone wrong once in this estate, in ZAPIT's listing.

The privacy policy URL is not optional and is not written here: CourseMate sends
screen frames and lecture audio to the CourseMate server it is pointed at, and keeps
a session id and a server token on the device, so the honest answers on the App
Privacy page need a decision about that data — "nothing is collected" would not be
one. Write the policy, then its URL here.

The name is `CourseMate for iOS` because plain `CourseMate` is **not available**:
it is already used on the App Store by a different developer, and the release job's
attempt to set it came back `409
ENTITY_ERROR.ATTRIBUTE.INVALID.DUPLICATE.DIFFERENT_ACCOUNT`. The suffix is the name
the app already uses for itself on its landing page and in its README, and Apple
takes it: the release job applied it on 2026-12-01 and the record that read
`COURSEMATE Buddy` now reads `CourseMate for iOS`. It is recorded in
`innotelinc/mintmark`'s `coursemate/store.json` too, and applied from there to the
app information's `en-US` name, which is where App Store Connect keeps the listing
name. A trademark claim with Apple is the
only route to the shorter name.

### Promotional text (161) — 161 characters

```text
One broadcast and CourseMate keeps reading whatever course is open: a quiz answer in the Dynamic Island, a note, or an essay in your voice, as the lecture plays.
```

### Description (4000) — 1848 characters

```text
CourseMate is the capture half of CourseMate: it reads whatever course you have open — a web LMS in Safari, a native course app, a recorded lecture — and hands you the answer while the screen stays in front of you.

iOS does not let one app read another app's screen. A broadcast extension is the one route it does allow: start it once, from CourseMate or from Control Centre, and it keeps receiving frames and audio while you use anything else.

WHAT IT DOES

• Watches the screen — one frame every 2.5 seconds, and only when the picture actually changed, so a static slide costs one look rather than one a second.
• Listens to the lecture — audio downmixed to mono and sent every twelve seconds or so, so a question that is only read aloud is answered too.
• Answers where you already are — a card in CourseMate, and a Live Activity in the Dynamic Island or on the Lock Screen, tappable through to that exact answer.
• Notes and essays — the same screen that produces a quiz answer produces a note or a drafted essay in your own voice.
• Grade anything — mark an answer right or wrong from the phone; a correction becomes a lesson, so the next similar screen is answered with it.
• Review afterwards — past sessions with their decisions grouped into answers, notes and other, plus what the agent has learned for that course and how accurate it has been.

YOUR SERVER, YOUR MATERIAL

Frames and audio go to the CourseMate server you point the app at, over the token you give it. No account is created in the app, there is no advertising identifier and no cross-app tracking, and the endpoint is yours to set — a machine on your own network is enough.

REQUIREMENTS

iOS 17 or later, a CourseMate server reachable from the phone, and a broadcast that is started before the course begins. Broadcasts do not work in the simulator; they need a device.
```

## Still owner-only

Not copy, and deliberately not invented here: the **price** (free is still a price
and must be set), **content rights**, the **age rating** questionnaire, the
**App Privacy** answers and **privacy policy** above, the **App Review contact** and
notes, **screenshots** from a real build, and **signing**. See `docs/release.md` for
the credentials, and `innotelinc/mintmark`'s `docs/app-store-registration.md` for
where each app in the estate stands.

## Keeping this page and the store file in step

There is no generated block here and no script that rewrites it: this page and
`coursemate/store.json` are compared by reading them. The limits are enforced by
`innotelinc/mintmark`'s `tests/store-files.test.mjs`, which parses every store file
and holds the copy to App Store Connect's character limits, and a plan of the release
job says what would be created without writing anything:

```sh
gh workflow run asc-create-release.yml -R innotelinc/mintmark --ref main \
  -f store=coursemate/store.json -f dry_run=true
```
