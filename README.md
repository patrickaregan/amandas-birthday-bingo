# v1.2 leaderboard upgrade

Replace index.html, app.js and style.css in the existing repository. No Firestore rule changes or reset required. Host-only live provisional rankings and verified rankings during judging; final standings for all players are saved atomically with finalization. Existing finalized v1.1 games show only the original top three; full standings require a newly finalized game. Exact live ties share rank; final ties use the existing random draw. No player IDs or evidence are published.

Test with two or more players: complete a line, confirm live rank changes, end game, approve/reject and confirm verified ranking changes, finalize and verify every player appears on both host and player screens. Refresh and confirm final order stays fixed.

---
# Amanda’s Birthday Bingo v1.1 — development build

Upgrade: back up the existing repository and Firestore data if needed. Stop gameplay. Publish firestore.rules in Firebase, then replace the eight files at the root of the existing GitHub repository. Wait for Pages deployment and reload both browsers. No new Firebase project is needed. Reset Game removes practice players, entries, judgments and results, preserving the answer key. Reset is not atomic across players; if interrupted, repeat it while in maintenance. Do not reset real party data.

New: per-player and global pending-only bulk approval, editable decisions, undo, filters, live player listeners, status colors, timer extension, reopen lobby (clears judgments), late registration, player removal in lobby/judging, answer-key clearing, JPEG compression and local readback, photo sharing, separate persistent errors and timer. Practice mode labels results but uses the same database; reset before party mode. No secure recovery or access code implemented: anonymous identities remain browser-specific. Photos stay local; Chrome fix requires real iPhone testing. Existing legacy photos can be read until reset. Share/save depends on browser support.

Test: reset practice data; register two browsers; verify late join on/off; submit initials, external claim, selected photo and camera photo; reload and inspect photo; complete intersecting lines; end game; approve all for one player, reject one, downgrade selfie with initials, undo, verify score and scroll; approve all globally, confirm existing decisions unchanged; finalize and inspect player results; reset and confirm answer key preserved. Test security rules with unauthorized user and expired timer. Use Safari fallback if Chrome fails. Do not use for party until tested.
