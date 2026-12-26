# DIALDOS release notes

> DS-DOS: a DOS prompt on your BBS, for the Sysop and for callers you choose
>
> By Marc (Dialsoft), Richard Iglar, Frank LaPiana and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALDOS\DIALDOS.RLN.

## v6.1.1 (2026-12-26) A two-panel file manager

> Type DC: two folders side by side, tag files, and copy or move them with one key

**New: DC, the file manager**
- Two panels in the way of the Norton Commander, on any ANSI terminal. NC works
  as its name too.
- Tag files with SPACE, all of them with A, or by name with `+`. Then C copies
  and M moves them to the other side, D deletes, and G downloads them.
- Whole folders can be copied, moved and deleted as well.
- V shows a text file page by page. E edits it, R renames, N makes a folder,
  U uploads into the folder you see, and @ mails a file to somebody.
- F1 to F10 do what they did in the Norton Commander. H shows all keys.
- A long copy shows a bar, runs in small steps like all commands, and stops
  with ESC. No half file stays behind.
- Only what changes on the screen is sent, so it is quick on slow lines too.
- A page from another caller comes up in a window and doesn't spoil the screen.

**For the Sysop**
- DC gives nobody more than they had. It uses the same checks as the commands:
  a caller stays in the home folder, and keys the account does not allow are
  dark and say why.
- DELTREE's protection counts here too: the BBS folder, Windows and the root of
  a drive cannot be deleted or moved.
- Run Setup, or copy DIALDOS.MSG along with DIALDOS.DLL: this version needs its
  own texts. Setup keeps the texts you changed.

**Good to know**
- Hidden and system files are not shown in DC. DIR /A shows them.
- It was tested on real files, on a simulated BBS and on Windows Server. The
  file manager has not been on a live BBS yet.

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
- It was tested on a simulated BBS and on Windows Server.
