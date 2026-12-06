# Crusader — roadmap

Nothing below is built yet.

## Firebase

1. **Hosting**: this app's `dist/` on its own Firebase Hosting site, so the
   phone installs it from an https address.
2. **Sign-in and sync**: Google sign-in (optional); the documents move to
   Firestore under `users/{uid}/apps/crusader/user/…`, the same ones as
   today (profile, progress, body, ses_*). Implement `FirebaseDatabase` in
   `src/lib/db/firebase.ts`; nothing else should need to change except
   `db/index.ts` choosing it.
3. **Moving in**: on first sign-in, upload what is in this browser (it is
   already in the backup format).

## The motion code

`src/lib/motion/` is the original's animation engine, 3D figure, movement
specs, exercise library and descriptions: ~5,000 lines of hand-tuned
JavaScript, split into modules but otherwise kept as written (dead code
removed; nested ternaries left alone). The rest of the app sees it through
the `*.d.ts` descriptions. Porting it to TypeScript is a large refactor of
its own; worth doing only together with real changes to the animations,
one module at a time, checking each movement by eye before and after.

## Fixed during the port

- EMOM: after logging a set, "Rest until the next minute" never counted
  down or moved on by itself; it now does, at the top of the minute.
- The caption under an animation in the exercise sheet followed the
  animation on the Today screen behind it (a different exercise); each
  caption now follows its own animation.
- Every tap redrew the whole page, restarting every animation (and the 3D
  figure) from the beginning; now only what changed is redrawn.
- A profile change saved together with other progress could be undone by
  the database echoing the older profile back; the app now ignores its own
  saves coming back.
- Weekly calories were bucketed by subtracting 7 × 24 hours, so the week
  after the spring clock change could come out empty; weeks are now
  counted in calendar days.

## Changed during the port

- No sign-in: the data is in this browser instead of claude.ai's database.
  Profile → Data saves and restores a backup; "Delete all my data" asks
  for a second tap instead of a browser confirmation box.
- three.js (r128, the same version) is bundled with the app instead of
  loaded from a CDN, so 3D works offline.

## Light and dark mode

Not to be implemented until asked. Today the app is always dark. Design a
light version of the Spire look ("stone by day": pale limestone, the same
brass, the heavy deco forms kept), then add a switch — Match device / Light
/ Dark — saved per device in localStorage, on the Profile screen. The
colours are already tokens in `app.css`, so the light set goes beside the
dark one under `data-theme` / `prefers-color-scheme`. Check the 2D and 3D
figures and the muscle colours against the light background.

## Fitness tracker sync (to explore)

What it could add: calories from heart rate instead of the ±30% estimate;
boxing sessions logged by the watch, so the plan knows how hard a boxing
day really was; resting heart rate and sleep to suggest a lighter session
or a deload; finished workouts written back to the tracker's history.

The catch: on Android, tracker data is gathered in Health Connect, which
only native apps can read — a PWA in Chrome cannot. Ways in, simplest
first:

1. **Live heart rate over Bluetooth** (Web Bluetooth, works in Chrome on
   Android, no server): many chest straps and some watches broadcast the
   standard heart-rate service. The runner could show live heart rate and
   save it with the session. Only during a workout, nothing historical.
2. **The tracker maker's cloud API** (Fitbit, Garmin, Polar, Withings, Oura,
   Strava…): sign in with the tracker account (OAuth), read workouts, heart
   rate and sleep. Needs a small server for the secret keys and token
   refresh — Firebase Functions once Firebase is set up. Each maker is a
   separate integration; some (Garmin) need an approved developer account.
3. **Health Connect through a native wrapper**: package the PWA as an
   Android app (Capacitor or a Trusted Web Activity with a plugin) that
   reads and writes Health Connect, so one integration covers every
   tracker that syncs there. The most complete, but the app stops being a
   plain web app: an Android build to maintain.
4. **File import**: export a workout (.fit / .gpx / .tcx) from the tracker's
   app and open it here. Manual, but no accounts or server.

First step: decide which tracker, check what it shares (Bluetooth heart
rate? Health Connect? its own API?), then pick a route.

## Ideas, not decided

- Keep the screen awake during a workout (Wake Lock API).
- Spoken cues ("three, two, one, go") alongside the beep.
- Unit tests for `training.ts` (plan building, progression) — it is pure
  and seeded, so plans can be checked exactly.
- A Firebase-backed history shared with Tina (calories burned on a
  workout day).
