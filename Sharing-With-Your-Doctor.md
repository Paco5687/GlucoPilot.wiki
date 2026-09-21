# Sharing With Your Doctor

Two features make GlucoPilot useful at appointments: **read-only provider logins**
and the **Visit Report**.

## Provider logins

Under **Settings → Provider logins**, generate a single-use **invite link** and
email it to your clinician. They open it, choose their own username and
password, and set three security questions (that's how they reset a forgotten
password — no email round-trips involved). Invites expire, are stored only as
hashes, and can be revoked before use; up to **4** provider accounts can exist
at once. Failed logins and resets are rate-limited with a lockout.

A provider signs in at the normal `/login` URL and:

- **Can**: view every page, generate/print the Visit Report, chat with the
  Companion in **their own** threads (never yours), leave attributed review
  annotations, and write **care-team notes** — protocols, routines,
  prescription instructions — that you and the Companion can see.
- **Cannot**: change your data, settings, or connections, trigger syncs, or
  read your Companion threads and memory.

Enforcement is at the server, not just the UI — provider sessions are refused
write access with a 403 outside those explicitly provider-writable surfaces.
Remove a login anytime to revoke access.

## The Visit Report

The **Visit Report** page compiles a printable clinical summary over a chosen
window (30 / 90 / 180 days):

- **Clinical picture** — diagnosed conditions, current medications & supplements,
  and allergies (entered once in Settings).
- **Glucose** — average, GMI, time-in-range breakdown, and an AGP (ambulatory
  glucose profile) of a typical day.
- **Insulin** — daily totals, bolus/basal split, carbs.
- **Cycle × glucose** — per-phase time-in-range and average glucose.
- **Sleep / recovery** — Oura and Fitbit averages.
- **Labs** — latest values with reference ranges, flags, and trends.
- **Symptoms** — what you've logged in the symptom journal (frequency and severity).
- **Care-team notes** — pinned protocols and prescription instructions, attributed to their author.
- **"Quarter in review"** — an AI narrative that ties it together as
  observations to discuss, framed as non-diagnostic.

Click **Print / Save PDF** to hand a clean printout to the care team (the app
chrome is hidden in print).

> The report is an observational summary of self-tracked data to support the
> clinical conversation — not a diagnosis or treatment recommendation. GMI is a
> CGM-derived estimate, not a lab A1c.
