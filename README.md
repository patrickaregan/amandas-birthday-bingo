# Amanda's Birthday Bingo — v1 prototype
1. Firebase > Firestore > Rules: paste firestore.rules and Publish. Do not use test mode.
2. Upload all files to the root of your GitHub repository. Settings > Pages > Deploy from a branch > main / (root).
3. Open the published site with ?host=1, sign in with your existing host account, initialize lobby and enter/save the private answer key.
4. Open the plain URL on separate phones or browser profiles. Join, start, submit, close, judge and finalize. Host and player sessions must use separate browser profiles on the same device.
5. Photos stay in IndexedDB; if storage fails, use normal camera and show judge. Verify consent. Keep originals where possible. No remote photo viewing.
6. Practice before the party. To reset, manually delete ALL documents in players (including entries and judgments subcollections), slots, game/results and game/state in Firebase console; retain game/key if desired. Clear site data on test phones. Never delete the entire database. Deleting parent docs alone does not delete subcollections.
7. Host can refresh player list manually. Only configured UID is host. Public repository contains questions and card layouts, not answers. Rules deny unlisted paths. Player entries are untrusted; judges verify evidence. Anonymous registration is open to anyone with URL during lobby; share privately. No invitation code yet.
8. This prototype is not live-tested against Firebase or mobile devices. Test rules with separate accounts, timer, camera, storage and full judging before event. Do not use for real prizes until verified.
