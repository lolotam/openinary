# Openinary handoff — 2026-12-21

This snapshot covers the work through [PR #5](https://github.com/lolotam/openinary/pull/5)
(`93fd5c3`). The original reports were a return to login after OTP verification
and upload errors in a client application. Both user journeys still need
end-to-end confirmation in the available record.

## Completed work and evidence

- [PR #3](https://github.com/lolotam/openinary/pull/3) hardened cache keys,
  client IP handling and authentication on sensitive routes. The proxy was
  also updated to pass the real client IP.
- [PR #4](https://github.com/lolotam/openinary/pull/4) added upload batching,
  transform limits, disk cache cleanup, bounded video retries and SQLite
  concurrency changes. Linux tests passed for core (186/186) and API (17/17).
  The deployment checks returned 200 for login and health. A 30 MB upload
  without credentials reached authentication and returned 401. The general
  25 MB request limit did not block that upload.
- The obsolete short-TTL cache rule was removed. Login and health responses
  showed `no-store` afterward. Media caching remains unverified.
- Two related backup jobs moved to separate local storage buckets. Both
  manual archives were readable. Restore and off-host recovery remain unverified.
- PR #5 recorded delivery rules in [AGENTS.md](AGENTS.md) and
  [CLAUDE.md](CLAUDE.md). See [ROADMAP.md](ROADMAP.md) for product features.

## Next session

1. **Confirm login.** Have the account owner complete OTP in a fresh browser
   session. Verify that the dashboard loads and survives a refresh. If login
   loops, record the redirect sequence and status codes without recording
   OTPs, cookies or tokens. Establish the cause before changing code.
2. **Confirm Postora uploads.** With approval, upload a non-sensitive test
   file through the client and verify the returned asset opens. Record size,
   response status and time. If only large uploads fail, compare the active
   per-file, batch and proxy limits before proposing a change.
3. **Check media caching.** Review the match expression of
   `Openinary - no cache` and compare repeated requests for a public image
   with login responses. Leave the rule unchanged pending owner approval.
4. **Decide on PR CI.** The November 18 and December 2 checks each found
   zero Actions runs. No timing or reliability comparison is possible.
   Recheck current workflows before proposing lint, type checks, tests and
   one Docker build in a dedicated Medium CI PR. This work is pending approval.
   If adopted, collect five comparable first-attempt successful code PRs,
   track gate duration, runner minutes, failures and retries, and separate
   main runs, reruns and differing runner or cache conditions.

## Operating constraints

Read the current project and owner instructions first. Obtain an Arabic
three-option tier decision before each new task. Report the cause before
editing. Authentication changes are Heavy. Merging to `main` triggers
production deployment. This handoff grants no approval for further releases,
server changes, secret access or lifting a HOLD.

## Suggested skills

- `ultracave` for concise Egyptian Arabic updates to the owner.
- `addyosmani-debugging-and-error-recovery` for reproducing either reported failure.
- `addyosmani-ci-cd-and-automation` for the CI proposal if approved.
