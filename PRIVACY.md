# Sigillion privacy note

25 December 2026. Steddy Nova SRL, Brasov, Romania (trade register J2025042808005, CUI 51973580). Contact:
info@sigillion.com.

In short: Sigillion runs on your computer and sends nothing to us or to anyone. No account, no telemetry and no update
check. Personal use needs no licence, except for the features section 3 names.

## 1. What Sigillion keeps, and where

- Your Claude Code sessions: what you typed, what Claude answered, the tools it ran and what they returned, and its
  subagents, from the moment you install it; and, when you install it, the history Claude Code still holds (its last
  30 days).
- Your Cursor chats, when you install it in Cursor: what you typed, what the agent answered and thought, the tools it
  ran and what they returned, the files it changed (as they were before and after each edit) and the long outputs it
  saved to files. Sigillion reads them from Cursor's own database and folder and never changes them. What Cursor's
  database holds of a chat is kept as it is there, an image in the chat too, once the secrets are replaced. An image
  or a PDF among the saved outputs is kept as a pointer to its hash. When you install it, it also brings in every chat
  Cursor still holds. Cursor's terminal logs are not kept.
- Secrets (API keys, tokens, passwords, private keys) are replaced by a placeholder before anything is stored. The
  rules find secrets by their known shapes: a secret in a shape they don't know is kept as it is.
- Images and PDFs Claude looked at are not stored: only their size, type, path and a hash.
- Where: in the folder ~/.sigillion on your computer (SIGILLION_HOME and SIGILLION_STORE choose another): the sealed
  store, a search index beside it, logs (which name files, counts and reasons, never the text of a session), and a
  receipt for each answer recall and expand gave (none is kept for an answer that names an encrypted conversation).
- Not encrypted unless you turn encryption on (from version 0.1.5, on Windows and Linux, with a licence). Without it,
  whoever can read your user account's files can read the store, as they can read the transcripts Claude Code itself
  keeps. The new folders Sigillion makes for its store are open to you alone (on Windows, to the computer's
  administrators and the system too). A folder that was already there keeps its permissions.
- When you turn encryption on:
  - Encryption covers what was said and done in your conversations. The names of sessions, the paths of your project
    folders and the paths of some files stay readable in the folder where Sigillion keeps its memory. If a name or a
    folder is confidential itself, such as a client's, keep that folder off shared drives and cloud sync.
  - Conversations saved before you turn encryption on stay as they were: only new ones are encrypted.
  - If several computers share one Sigillion folder, update every one of them before you turn encryption on: a
    computer still on an earlier version keeps saving unencrypted.
  - The key stays with you: a copy on your computer, 24 recovery words you write down and a recovery file in a folder
    you choose. We never receive any of them. If you lose all three, nobody can open what was encrypted, not even us.
  - On Windows, the copy on your computer is protected by your Windows account. On Linux it is a file only your
    account can read, in ~/.sigillion/keys: a backup of your home folder carries it.
  - It protects a copy of the store taken without the key. It does not protect against a program already running as
    you on your computer.
- To delete everything: `sigillion uninstall`, then delete the folder ~/.sigillion (and the folder SIGILLION_STORE
  names, if you set it). If you made them, delete your recovery file and the anchor files too: they are outside that
  folder. An anchor file holds the store's folder, times and hashes, never the text of a session; the one that
  `sigillion anchor --setup` makes needs an administrator to delete it. There is nothing to ask us.

## 2. What reaches your agent's model

- Sigillion gives Claude a short brief when a session starts and after a compaction; the turns Claude recalls when it
  asks; and, when Claude is about to write a script an earlier session already wrote, a note naming that script (its
  name, when it was written, its first line and where it is). These become part of your Claude Code conversation,
  which Claude Code sends to Anthropic as it does the rest of the conversation, under Anthropic's terms and your
  Claude Code settings. Sigillion itself connects to nothing outside your computer.
- In Cursor, the brief and the recalled turns become part of your Cursor chat, which Cursor sends to the models it
  uses, under Cursor's terms and your Cursor settings.

## 3. Licences

- Recording, the brief, search, recall, checking and export need no licence, for personal, non-commercial use. No trial
  is counted. Encryption, signing, anchors, `sigillion prove` and a third agent tool need a licence.
- A founder licence names its holder (a name and an e-mail address) and is checked on your computer, offline. We keep
  a record of each licence we issue (its holder, plan and dates) to issue it, to answer you about it and to count the
  500 founder licences; the legal basis is our agreement with you (GDPR Article 6(1)(b)). We keep it for as long as
  the licence can be used. Anything else is deleted when you ask. Deleting it never stops your licence working. We
  never sell or share it.

## 4. When you join the waitlist or write to us

- You can join through a GitHub issue on Sigillion-AI/sigillion (public: GitHub shows your username and what you
  write), a form run by Typeform or a form run by Google (Google Forms), each under its own terms, or an e-mail to
  info@sigillion.com. We use your name, e-mail address and GitHub username only to tell you about the release and to
  send your licence, and delete them when you ask. The legal basis is your request to join (GDPR Article 6(1)(b),
  steps you asked for before an agreement). We keep them until your founder licence is sent, then only the licence's
  record (section 3). We delete them when you ask.
- Founder licences are sent privately, to the e-mail address you gave us. If you joined through a GitHub issue, we
  ask you for an address first: a licence is never posted in an issue. When licences are delivered through a service
  of ours, this note will name it and say what it receives.

## 5. Counts you share

- `sigillion status --actions` prints counts, sizes and a date, never the text of a session. They reach us only if you
  paste them somewhere.

## 6. Your rights

- Under the GDPR you may ask to see, correct or delete what we hold about you (a licence record, a place on the
  waitlist), and object to how we use it: write to info@sigillion.com. You may also complain to the Romanian data
  protection authority (ANSPDCP, www.dataprotection.ro) or to the authority where you live.
