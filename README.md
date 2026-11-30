# Orchid mail program

A small program that runs on your own computer. It lets your Claude read your Google mail, and later write replies as drafts, so the work happens on your computer and your Google sign-in stays there too.

**It never sends.** It asks Google for permission to read mail, write drafts, read your calendar and read your Drive, and nothing more. If Google hands it a sign-in that could send, change or delete anything, it throws that sign-in away. Every request to Google goes through one check that refuses anything except reading and renewing the sign-in. You read each draft and press Send yourself in Gmail.

**Getting it.** Your Claude downloads one file, checks it against the published checksum, and runs `orchid-mail install`. That registers it with Claude Code for you, in every folder. Then start a new conversation and say "Start Orchid". A Google page opens: pick your account and click Allow (if Google says the app is not verified, click Advanced, then continue).

**Where your sign-in is kept.** In `.orchid/mail/accounts/<your address>/token.json` in your home folder (on Windows, your user folder). Only you can read it. It is never printed or shown to the assistant.

**What is kept where.**
- The program: `.orchid/mail/bin/` in your home folder.
- Its entry in Claude Code: the `orchid-mail` line in Claude Code's own settings (`.claude.json` in your home folder).

**Removing it.**
1. Run `orchid-mail uninstall` (or ask your Claude to). This removes only its entry from Claude Code.
2. Delete the `.orchid/mail` folder in your home folder. This removes the program and your kept sign-in.
3. To also take back Google's permission, open https://myaccount.google.com/permissions and remove Orchid.

For builders: `npm run build` makes `dist/` (one file for Node, single programs for Mac and Windows, `SHA256SUMS`); `npm test` runs its own tests.
