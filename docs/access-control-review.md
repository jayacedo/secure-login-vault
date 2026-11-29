# Focused access-control review

Reviewed on 2026-11-29. Source 1.0.82; local installer remains 1.0.81.
Only source, in-memory mocks and newly generated synthetic vaults were used.
No real accounts, notes, backups, browser profiles or OS clipboard were accessed.

## Confirmed and corrected

Unlock and plaintext-export password confirmation already used a shared,
persisted cooldown. Three Settings actions checked the current master password
without reserving an attempt: changing the master password, editing its hint,
and generating a recovery key. A caller with an unlocked session could make
repeated guesses through these actions without the cooldown.

All four reauthentication actions now use the same helper and persisted budget.
Failed attempts accumulate across actions; cooldown rejects before password
verification. Successful verification resets the budget. Derived verification
keys are cleared in a finally block. Existing operation/session checks remain.

The regression failed against the old implementation and passed with the fix.
It checks cross-action throttling, rejection before expensive verification,
successful reset and unchanged synthetic auth/database files after failed guesses.

## Verification

- `unlock-protection-test.js`: persistence across restart, delay growth/cap,
  queued requests, invalid/unwritable metadata, clock rollback, cancellation,
  and the new Settings cross-action regression.
- `hint-test.js`, `recovery-test.js`, `auth-smoke-test.js`: existing successful
  password, hint and recovery behavior with generated vaults.
- `export-protection-test.js`: shared cooldown and one-use, path/format/session
  bound export approval with expiry and cancellation.
- `ipc-guards-test.js`, `lock-manager-test.js`: trusted main-frame checks,
  file-dialog grants, external URL restrictions and lock timers.
- `sensitive-clipboard-test.js`: mocked expiry, replacement, lock and cancellation.
- `extension-navigation-test.js`: synthetic Chromium/Firefox document binding
  and navigation cancellation.
- `extension-getlogin-test.js`: isolated pipe with a mock vault; authentication,
  exact-site checks, locked rejection, rate limits and approval/recheck behavior.

## Limits

This is a focused review, not an independent audit or a claim that no other gaps
exist. No dependency-update audit, full backup/recovery review or installed-app
manual test was performed in this phase. Cooldown limits app-mediated guessing;
it does not prevent offline attacks or a local attacker modifying protection
metadata. The installer is still unsigned. Package separately after review.
