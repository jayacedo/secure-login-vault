# Focused backup and recovery review

Reviewed on 2026-11-29 against source 1.0.82. The latest local installer remains
1.0.81; the Settings cooldown fix from 1.0.82 is not packaged yet.

Only source and freshly generated synthetic fixtures were used. No real vault,
notes, backup, browser profile or OS clipboard was accessed. No runtime change
was needed for the scenarios checked in this phase.

## Results

- Backup verification rejects incorrect passwords, damaged encryption and
  structurally incompatible databases. It uses a temporary encrypted snapshot
  and isolated store; the original synthetic vault remained unchanged.
- Verification cancellation, timeout and concurrency checks passed. Temporary
  verification copies were removed after completion, cancellation and timeout.
- Bounded reads reject oversized, changing and malformed backup inputs before
  replacement. Wrong-password and cancelled operations preserve the current vault.
- A failed first restore rolls back partial files. Interrupted restore recovery
  restores a matching auth/database pair.
- Added an existing-vault regression: failure writing auth after writing the new
  database restores both original files, remains locked, and the old vault can
  subsequently unlock with its original password and contents.
- Added a pre-commit cancellation regression: locking while preparing rollback
  copies cancels replacement and preserves both original files.
- Notes, deleted notes and edit-history backup compatibility passed with
  generated records. Automatic backup retention affects owned automatic files;
  failures and corrupt snapshots preserve previously valid backups.

## Tests run

All passed:

- `node scripts/backup-verification-test.js`
- `node scripts/local-hardening-test.js` (including the two added regressions)
- `node scripts/import-hardening-test.js`
- `node scripts/notes-test.js`
- `node scripts/automatic-backups-test.js`

The tests use mocked failures and deterministic cancellation points, not physical
power cuts or disk failure. These results do not certify an actual user backup,
every possible interruption, or the absence of security flaws. Dependency review
and installed-app manual testing are separate work. No new installer was built
for this test/documentation-only phase.
