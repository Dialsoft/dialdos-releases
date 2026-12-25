# DIALDOS release notes

> DS-DOS: a DOS prompt on your BBS, for the Sysop and for callers you choose
>
> By Marc (Dialsoft), Richard Iglar, Frank LaPiana and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALDOS\DIALDOS.RLN.

## v6.0.1 (2026-12-25) DS-DOS is back, for MBBS v10

> The DOS shell of 1996, written new for The Major BBS v10

**For everybody at the prompt**
- Nearly 50 commands: DIR, TREE, FIND, COPY, XCOPY, MOVE, REN, DEL, DELTREE,
  ATTRIB, TYPE, GREP, CHKDSK, DISKINFO, MEM and the rest, with long file names.
- Arrow keys: up and down bring back earlier commands, also on your next visit.
  TAB finishes a file name. Ctrl-C stops anything.
- `| more` and `| grep text` behind any command, `> nul` to keep it quiet.
- Colors for folders and for 20 kinds of files.
- Batch files, with GOTO, IF EXIST, PAUSE and %1 to %9.
- GET and PUT with all protocols of the BBS, one file or many.
- EDIT opens text files in the BBS's own editor.
- New: MAIL sends a file to somebody, attached to a message.
- Help for every command: `help copy`, or `copy /?`.

**For the Sysop**
- Give a caller a DS-DOS account with EDITUSER: a home folder, a password if
  you like, and a YES or NO for each of 18 commands. All on one screen.
- An account cannot get out of its home folder, unless you allow it.
- CONFIG and COLORS change everything while the BBS runs, at once.
- Changes, uploads and downloads go to the Audit Trail and to DIALDOS.LOG.
- Copies and uploads stop before the disk is full.

**Fixed since 4.0**
- In 4.0 a caller could leave the home folder with GET and `..`. All names now
  go through one check, which also knows links, devices and short names.
- 4.0 came with a standard Sysop password and kept passwords readable. There is
  no standard password any more, and passwords are stored scrambled (hashed).
- 4.0 sent the name, address and phone numbers of the BBS to its maker by email.
  This version sends nothing to anybody.
- Long commands ran in one go and held up all callers. Now they run in small
  steps, also over thousands of files.
- A failed copy, upload or edit can't harm the file that was there before.
- No activation and no trial period: it is free.

**Good to know**
- Accounts of 4.0 are not taken over: make them again with EDITUSER.
- It was tested on a simulated BBS and on Windows Server, not yet on a real
  board.
