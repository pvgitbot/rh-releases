# Rehearsal part 1: the signing path on throwaway repos

What this is: twenty-four short tests. Tests 1-12 each prove one point the plan could not prove
from GitHub's, Azure's or jsign's own pages (plan section 8, report K). Tests 13-21 were added
after the reviews of the draft: the failures that must happen on GitHub (a bad tag, a bad
signature, a changed subject template, a signed `release.json` left behind), the full publish
with every rule and R2 switched on, and a tester drop. (Test 17, a reviewer on environment
`sign`, was dropped on your decision of 2026-12-11; the other numbers stay as they were.) Tests 22-24 are the three points GitHub's pages leave open (re-runs, the
subject template setting, when a release becomes immutable). Test 14b and test 25 follow your
decisions of 2026-12-11 (third round): an old signed tag never reaches a signing job, and the
Android files are signed only after your tap on environment `sign-apk`. Everything runs in a separate
staging organisation and a staging Cloudflare account, with throwaway public repos, a throwaway
bucket and test keys, so nothing here touches the real repos, the real keys or real users. At
the end, everything is deleted. If a step goes wrong, see "If a test goes wrong" near the end.

**What your steps open (your decisions of 2026-12-11).** Environment `sign` has no required
reviewer, and one key per YubiKey signs both your tags and `release.json`. So:
- **A signed source tag alone yields a code-signed installer.** After your PIN and touch on the
  tag (and the touch that pushes it), the build signs the Windows files through Azure with no
  human step: nothing asks you, and the installer is a run artifact anyone signed in to GitHub
  can download for 1 to 3 days (test 12 shows it). The touch on the tag is the only human step
  before the Azure signing.
- **Reaching the update channel and the release page still needs two more steps**: your
  signature on `release.json` (`release-sign.sh`, PIN and touch) and your one phone approval, on
  environment `publish`.
- What keeps the Azure signing to tags you signed: the branch rule of `sign` (test 10) and the
  build's tag check, which the signing job waits for (test 14). The tag check also refuses a
  tag whose version is already published or that you signed more than 7 days ago (test 14b).
- **The Android files wait for your tap** on environment `sign-apk` (one more approval, only
  for a build with an APK; test 25). README.md, "Settings
  checklist", and OPEN.md 46 say exactly what each covers.

## Before you start

You need:
- **The staging GitHub organisation** (project task R1.42; made in S1 if it does not exist yet),
  owned by your own GitHub account (passkey on the phone).
- **The bot account**, a member of that organisation (S3). Its password and second factor stay
  with you.
- **Two throwaway public repos** in it: `rh-source` (empty) and `rh-releases` (S4, S5).
- **Two test keys on YubiKey Y1**, made on the PC in S10 (not stored on the key: deleting the
  files at the end removes them). Y2 and the real keys are not used.
- **The staging Cloudflare account** (task R1.42, never the production one) with one throwaway
  R2 bucket (S14) and, before test 18, one bucket token (test 21).
- **The Azure Artifact Signing account** with an Entra app for the rehearsal: tests 12 and 13
  only, and a **Windows PC** for test 12 step 6. Without Azure, take "The path without Azure"
  below; everything else runs.
- **A FIDO2 PIN on Y1** (S10 asks for it; the test release key needs PIN and touch).
- On the PC: this draft, `python3`, `gh`, `jq`, `git`, `ssh-keygen`, `secret-tool` (all already
  there), and for S16 and test 25 `keytool` (any Java 17 or later), `qrencode` and the Android
  SDK's build tools (`apksigner`).
- **Environment `sign-apk`** (S16, on the phone): you as required reviewer, "Prevent
  self-review" on, `main` only, and four secrets from **throwaway test keystores** the agent
  makes on the PC (never the real Android keys); you copy them in by scanning a QR code with
  the phone.

Two short forms, used from test 6 on: `BOT` stands for
`GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)"` (the bot's "rh actions"
token, read from the keyring as the command runs), and `RUN` for the run number of the build or
publish named in that step (the number at the end of the run's address).

### The path without Azure

Skip tests 12 and 13. Everything else runs in the same order. The version 0.0.2 is made in
its own step V (before test 12), and build B in its own step B (before test 21), with or without
Azure. Test 14 still runs: it shows the tag check, but not that the Azure job stays off (no
Azure variables, so that job is skipped anyway). Say in your notes that Windows code signing was
not rehearsed.

### How long, and where a sitting can end

About **8 to 11 hours** in all (7 to 9 without Azure), in **four sittings**. The counts behind
it: about 13 builds and 9 publishes at 5 to 10 minutes each, plus the hand-off to the agent and
back each time; about 25 settings, five rulesets and three environments on the phone; one first
Azure set-up.

| Sitting | Part | About | Ends safely |
|---|---|---|---|
| 1 | Setup S1-S16 | 1.5 to 2.5 h (most on the phone) | after any S step |
| 1 or 2 | tests 3, 1, 10, 8, 23, 9, 5, 6 | 1.5 to 2 h (4 builds or probes) | after any test: no clock runs |
| 2 | the stub run R1-R5 with tests 7, 2, 4, 11, 24, 22 | 1 to 1.5 h | only after test 22: R5 and test 22 must be within 72 hours of R2's build |
| 3 | step V, tests 12, 13 (Azure) | 0.5 h, plus 1 to 1.5 h for Azure the first time | after any test, if test 15 follows within 3 days of V's build |
| 3 | tests 14, 14b, 15, 16, 25 | 1 to 1.5 h | after test 15; tests 16 and 25 have no clock but 7 days from step V |
| 4 | step B, tests 21, 18, 19 | 1.5 to 2 h | only after test 19: 18 and 19 must be within 72 hours of build B |
| 4 | test 20, clean-up | 1 h | after test 20 (within 72 hours of its build); clean-up any time |

The clocks, from README.md "Time limits": a build's files are kept **3 days** (test 15 uses the build of
step V); from the end of a build you have **72 hours** to sign its `release.json`, publish and
approve (R5 and test 22 with the build of R2; tests 18 and 19 with builds B and D; test 20). A
missed window costs a new build, nothing else. A tag is built only within **7 days** of your
signing it (the tag check reads the date inside the signed tag): do R2 within 7 days of test
1's tag `v0.0.1`, and test 25, step B and tests 18 and 19 within 7 days of step V. If sitting 4
starts later, `v0.0.2` is refused (`was signed N days ago`): redo step V with `0.0.5`, use it
wherever step B and tests 18 and 19 name `0.0.2`, and use `0.0.6` in test 20 in place of
`0.0.3` (a version must be above every published one).

**For your decision (adopt this path or not)** you need tests 3, 1, 10 (with 10b and 10c), 8, 9, 5, 6, 7, 2, 4, 11,
step V, 16, 25, step B, 21, 18 and, if Windows signing through Azure is part of the path, 12, 14
and 14b (with no reviewer on `sign`, tests 14 and 14b are the proof on GitHub that a tag you
did not sign, or an old one, never reaches the Azure signing). The rest can wait until after the decision: 23, 24 and 22 answer
details of GitHub's behaviour; 13, 15 and 19 show refusals the local tests already show with
stand-ins; 20 runs a tester
drop, which the local tests also run. The table below marks each.

Where: every GitHub, Cloudflare and Azure setting and every approval is done **on the phone**
(the web pages work in the phone's browser; GitHub's app is enough for approvals). The
**PC** is for the YubiKey (PIN and touch) and for the agent's commands.

## The tests at a glance

In the order they run.

| Test | What it proves | Who, where | For the decision |
|---|---|---|---|
| 3 | a YubiKey test key signs a git tag, and the build's tag check accepts it | you, PC | needed |
| 1 | GitHub takes a touch-only YubiKey key as a deploy key that can push the tag | you, phone and PC | needed |
| 10 | environments `sign`, `publish` and `sign-apk` refuse a run started off `main`, a tag named `main` included (10c) (with no reviewer on `sign`, the main rule is what keeps the Azure identity to main's reviewed files) | you, phone; agent | needed |
| 8 | the exact OIDC subject that Azure must trust | agent; you, phone | needed |
| 23 | a run's read-only token can read the subject template setting | agent | can wait |
| 9 | a pull request from a fork gets no write right, no secret, no environment | agent; you, phone | needed |
| 5 | the bot's token cannot start a run on a pull request's code | agent | needed |
| 6 | the bot's token cannot push or write through the API; "restrict creations" holds | agent; you, phone | needed |
| 7 | publish downloads the build's files with the run's own token | agent | needed |
| 2 | you can approve a publish the bot started; the bot cannot | agent; you, phone | needed |
| 4 | publish can make a release that points at branch `updates` | agent; you, phone | needed |
| 11 | an immutable release keeps its files and tag; a repeated publish changes nothing | agent; you, phone | needed |
| 24 | how soon a published release counts as immutable | agent | can wait |
| 22 | what a re-run of a publish and of a build does | you, phone; agent | can wait |
| V | (set-up, not a test) the version 0.0.2: snapshot, tag, first build | agent; you, PC | needed (tests 15-19 use it) |
| 12 | jsign signs an `.msi` through Azure with the workflow's identity | you, phone (Azure) and Windows PC; agent | needed with Azure |
| 13 | a changed subject template makes Windows signing fail, never sign | agent; you, phone | can wait (Azure) |
| 14 | a tag you did not sign stops the build, and the Azure signing never runs | you, PC; agent | needed with Azure; else can wait |
| 14b | the bot rebuilding an older signed tag stops at the tag check; no job of `sign` or `sign-apk` starts | agent | needed with Azure; else can wait |
| 15 | a signature over another `release.json` stops publish before you are asked | agent | can wait |
| 16 | a merged pull request cannot change `updates` | agent; you, phone | needed |
| 25 | the Android signing waits for your tap and does nothing before it; the keystores are readable in `sign-apk` only | agent; you, phone | needed |
| B | (set-up, not a test) build B for tests 18 and 19; its Azure signing asks no one | agent | needed (tests 18, 19 use it) |
| 21 | R2: the bucket token and variables (set before test 18, checked in it) | you, phone (Cloudflare, GitHub) | needed |
| 18 | a full publish with every rule and R2 on; a second `release.json` of a signed seq is refused; R2 finished from `updates` | you, PC and phone; agent | needed |
| 19 | publish refuses a signed `release.json` left behind; the build refuses a stub under production | agent; you, phone | can wait |
| 20 | a tester drop goes the whole way | you, PC and phone; agent | can wait |

Who does what:
- **You, phone**: every web action (GitHub, Azure). This is your rule for release-critical
  accounts.
- **You, PC**: anything that needs the YubiKey (PIN and touch).
- **Agent, PC**: commands with the bot's tokens, and preparing files. A token is never printed:
  the commands read it from the keyring at the moment they run.

For each test: the steps (one action each), what you should see, what to send back, and what
the design does if the test fails. "Proposal" means an idea in `OPEN.md`, not a decision.

## Words used here

- **Repository (repo)**: one project on GitHub: its files, history, settings.
- **Organisation (org)**: a GitHub account that owns repos and has members. The staging org is a
  second, empty one made only for this rehearsal; below it is called `STAGING`.
- **Branch / tag**: a branch is a line of commits that moves forward (`main`, `updates`); a tag
  is a fixed name for one commit (`v0.0.1`).
- **Workflow / run / job**: a workflow is a file in `.github/workflows/` that tells GitHub what to
  do on its machines; each time it is started that is a run; a run is made of jobs.
- **Artifact**: a file a run keeps for later (here: the built files and `release.json`).
- **Environment**: a named set of rules a job must pass before it starts (who must approve,
  which branch it may run from) plus the secrets only that job gets.
- **Built-in token**: the short-lived key GitHub gives each run, with only the rights its
  workflow file asks for.
- **Fine-grained token**: a key an account makes for a program, limited to chosen repos and
  rights. The bot account has two of them on the PC.
- **Deploy key**: an SSH key added to one repo only; with "write access" it can push to that
  repo and nothing else.
- **Ruleset**: rules GitHub enforces on branches or tags (no force push, no deletion, only by
  pull request, nobody may create a branch).
- **Fork / pull request (PR)**: a fork is someone's own copy of a repo; a pull request asks the
  original repo to take changes from it. Nothing changes until someone merges it.
- **OIDC subject**: the exact text that names "this repo, this environment" inside the identity
  card GitHub hands a job; Azure trusts a job only when that text matches what it was told.
- **Immutable release**: a release page whose files and tag can no longer be changed once
  published.
- **R2 bucket**: Cloudflare's file storage. The update files and the downloads live there; its
  public address (`PKG_BASE`) is what the Host downloads from.

## Setup (about 1.5 to 2.5 hours, most of it on the phone)

S1. You, phone: create a free organisation for the rehearsal (any free name; `STAGING` below).

S2. You, phone: STAGING > Settings > Member privileges > Base permissions: **No permission**.

S3. You, phone: invite the bot account to STAGING as a **member**. (If the bot account does not
exist yet, create it now: it is the one the plan needs anyway. Its password and second factor
stay with you.) Accept the invitation as the bot.

S4. You, phone: create public repo `STAGING/rh-source` **empty** (no README, no licence: the
first push of test 1 must land on an empty `main`).

S5. You, phone: create public repo `STAGING/rh-releases` with a README.

S6. You, phone: in `rh-releases`, create branch `updates` from `main` (it then holds only the
README, never a workflow file).

S7. You, phone: give the bot the **Write** role on `rh-releases` only (Settings >
Collaborators and teams).

S8. You, phone: as the bot, fork `rh-releases` (owner: the bot), then make two fine-grained
tokens:
- "rh actions": resource owner STAGING; repository `rh-releases` only; permission **Actions:
  read and write** (Metadata read comes with it); nothing else.
- "rh fork": resource owner **the bot**; repository: the bot's fork `rh-releases` only;
  permissions **Contents: read and write** and **Workflows: read and write** (GitHub refuses a
  push that adds or changes `.github/workflows/` without the second one).

If STAGING asks owners to approve fine-grained tokens (S15 may switch that on), "rh actions"
shows as pending: STAGING > Settings > Personal access tokens > Pending requests > approve it.
Not checked yet whether a token made before the setting needs it (OPEN.md 39); if test 5 or
test 6 fails with "pending" or "not approved", look there first.

S9. You, PC: store them in the keyring, one prompt each (paste, Enter; nothing is shown):
```
secret-tool store --label='rehearsal bot actions token' service pv-rehearsal-bot-actions
secret-tool store --label='rehearsal bot fork token' service pv-rehearsal-bot-fork
```

S10. You, PC: make the two test keys on Y1 (not resident: deleting the two files removes them).
```
ssh-keygen -t ed25519-sk -O verify-required -O application=ssh:pyrovision-staging -C Y1-test -f ~/.ssh/pv-release-test-y1   # PIN, touch
ssh-keygen -t ed25519-sk -C y1-push-test -f ~/.ssh/pv-push-test-y1                                                       # touch
```

Then, still you, in a real terminal on the PC (not through an agent's shell, a pipe or a
launcher): check that the key signs in the stripped environment the two local scripts use. The
local tests use a software key and cannot show this.
```
cd "$(mktemp -d)" && date > probe.txt
env -i HOME="$HOME" TERM="$TERM" LANG=C.UTF-8 TZ=UTC PATH=/usr/bin:/bin \
  /usr/bin/ssh-keygen -Y sign -f ~/.ssh/pv-release-test-y1 -n pv-env-probe probe.txt        # PIN, touch
echo "probe $(cat ~/.ssh/pv-release-test-y1.pub)" > allowed
/usr/bin/ssh-keygen -Y verify -f allowed -I probe -n pv-env-probe -s probe.txt.sig < probe.txt
```
The PIN question must appear in the terminal, the key must blink, and the last command must
answer with a line that starts "Good". `pv-env-probe` is a throwaway purpose that no check in
this draft accepts. If the PIN question does not appear or the signing fails, stop here and
report what the terminal printed: `release-cut.sh` and `release-sign.sh` would fail the same
way (OPEN.md item 45). Do not retry more than twice: a wrong PIN try may count against the
key's eight.

S11. Agent, PC: prepare `~/Work/.scratch/rehearsal/`: the local snapshot repo `rh-public`
(identity `Pyrovision Rehearsal <release@pyrovision.app>`, files `VERSION` = `0.0.1` and
`engine/UPSTREAM` with `release=12` (test 20's drop `drop-0.0.3-e12` uses it), one commit whose
first line is `Pyrovision 0.0.1, snapshot of <40 hex>`, and the remote `github` =
`git@github.com:STAGING/rh-source.git`, as `public-export.py init` sets it: `release-cut.sh`
refuses a repo without it), a notes file, and `allowed_signers` with your test key:
`release@pyrovision.app namespaces="git,pyrovision-release-staging" <the .pub line> Y1-test`.

S12. Agent, PC: clone the bot's fork, and on top of its `main` make **one new commit** that adds
this draft's files (with that `allowed_signers`), authored and committed as
`Pyrovision Rehearsal <release@pyrovision.app>`. Push it as branch `draft` with the "rh fork"
token. Never push the draft repo's own commits: their author is a personal identity (OPEN.md
26), and their history is unrelated to `rh-releases`, so GitHub would offer no pull request.
Send you the compare link and the id of the new commit.

S13. You, phone: open the pull request from the link, check the id on the merge screen is the
one you were sent, merge.

S14. You, phone, signed in to the **staging** Cloudflare account (task R1.42),
in the phone's browser:
1. R2 object storage > Create bucket: name `rh-pkg`, location automatic > Create bucket.
2. The bucket > Settings > Public Development URL > Enable; type `allow` > Allow.
3. Copy the address it shows (`https://pub-<letters and digits>.r2.dev`, no `/` at the end):
   this is `PKG_BASE` for S15, and `<PKG_BASE>` below. Cloudflare calls this address "rate
   limited, for development": fine for a rehearsal, never for users.

S15. You, phone: switch on the settings of README.md "Settings checklist" for both repos, with
these rehearsal values: variables `SOURCE_REPO` = `STAGING/rh-source`, `RELEASE_NAMESPACE` =
`pyrovision-release-staging`, `PV_STUB_PAYLOAD` = `1`, `PKG_BASE` = the bucket address of S14
(it goes into every `release.json` from the first build on, so it is set now). No
`R2_ENDPOINT`, `R2_BUCKET` and no Azure variables yet: test 21 adds the R2 ones, test 12 the
Azure ones.
Environment `sign`: **no** required reviewer (your decision of 2026-12-11), deployment branches
`main` only, as README.md says. Leave the ruleset on
`updates` without "restrict updates" for now (test 16 adds it). **Leave two rulesets of
`rh-releases` off for now**, because they would refuse the probes of tests 6, 9 and 11 for their
own reasons: "restrict creations" on all branches (switched on after test 6) and the ruleset on
all tags (switched on after test 11), and add a dummy repository secret `RH_PROBE` with the value
`probe-not-secret` (for test 9). Environment `sign-apk` and its secrets come in S16.

S16. Environment `sign-apk` with throwaway keystores (your decision of 2026-12-11; never the
real Android keys, which stay where they are):
1. Agent, PC: make two throwaway keystores (EC keys, valid 30 days, named for the rehearsal):
   `mkdir -m 700 ~/Work/.scratch/rehearsal/apk-keys && cd ~/Work/.scratch/rehearsal/apk-keys && for k in app upload; do p=$(openssl rand -hex 12); printf %s "$p" > $k.pass; keytool -genkeypair -keystore $k.p12 -storetype PKCS12 -storepass "$p" -alias $k -keyalg EC -groupname secp256r1 -dname CN=rehearsal-only -validity 30; base64 -w0 $k.p12 > $k.p12.b64; done`
   It prints nothing of them.
2. You, phone: `rh-releases` > Settings > Environments > New environment `sign-apk`. Required
   reviewers: you; "Prevent self-review" on; "Allow administrators to bypass configured
   protection rules" off; Deployment branches and tags: Selected branches and tags > Add
   deployment branch or tag rule > Ref type Branch > `main`.
3. You, PC, in a terminal window, one file at a time:
   `qrencode -t ANSIUTF8 < ~/Work/.scratch/rehearsal/apk-keys/app.p12.b64` (then `app.pass`,
   `upload.p12.b64`, `upload.pass`). You, phone: scan it with the camera, copy the text, and
   in environment `sign-apk` > Add environment secret: `APK_APP_KEYSTORE` (then
   `APK_APP_PASSWORD`, `APK_UPLOAD_KEYSTORE`, `APK_UPLOAD_PASSWORD`). These are test keys:
   showing them on the screen is fine; still, add them nowhere else (not to `sign`, not to
   `publish`, not as repository secrets).
4. You, phone: no variable `PV_SIGN_APK` yet (test 25 sets it).

Expected: environment `sign-apk` lists you as reviewer, `main` as its only branch, four secrets.

## Test 3: one hardware key signs a git tag, and the tag check accepts it

Unproven: gate G2 signed a file with the YubiKey key, never a git tag.

1. You, PC: `cd` into the draft checkout (`~/Work/pyrovision-releases-draft` or the merged copy).
2. You, PC: run (one line):
   `PV_TAG_NAME=Pyrovision PV_TAG_EMAIL=release@pyrovision.app PV_PUBLIC_REPO=~/Work/.scratch/rehearsal/rh-public PV_SOURCE_REMOTE=git@github.com:STAGING/rh-source.git PV_SIGNING_KEY=~/.ssh/pv-release-test-y1 PV_PUSH_KEY=~/.ssh/pv-push-test-y1 PV_SIGNERS=~/Work/.scratch/rehearsal/allowed_signers PV_CHECK_HISTORY=skip local/release-cut.sh 0.0.1 ~/Work/.scratch/rehearsal/notes.txt`
   (`PV_CHECK_HISTORY=skip`: the rehearsal snapshot holds nothing private; a real release runs
   the history check there; `PV_TAG_NAME` and `PV_TAG_EMAIL` are the tagger written into the
   public tag: the project's name and its release address, your decision of 2026-12-11, never
   your own; the script refuses to run when either is unset)
3. You: before the PIN, read the lines it shows: the snapshot commit and its first line, the
   tagger (`as tagger Pyrovision <release@pyrovision.app>, date in UTC: ...`), and the checks it
   ran first. Type the PIN and touch the key when it says so.
4. You: stop at `touch the key again: pushing main and v0.0.1 to <remote>` if test 1 is not
   done yet (Ctrl-C). Nothing was pushed, and the signed tag is gone with the script's temporary
   folder (the script never writes to `rh-public`): test 1 step 5 runs it again, PIN and touch
   included.

Expected: before the PIN, `ok snapshot: <commit> is the snapshot of 0.0.1 (Gitea <12 hex>); notes and signing key fit`
and `about to sign: v0.0.1 on <commit> (the snapshot shown above)`; after the touch,
`OK v0.0.1 -> <commit> signed by release@pyrovision.app`. Every check that can fail runs
before the PIN; a failure there ends with `this run signed nothing and pushed nothing`. A wrong
PIN or no touch ends with `the key did not sign; nothing was signed or pushed`.
Send back: that line, or the whole error.
If it fails: the plan names no fallback. Proposal in OPEN.md (a separate touch-only tag key).

## Test 1: GitHub accepts a touch-only hardware key as a deploy key

Unproven: GitHub's pages confirm such keys on accounts, say nothing for deploy keys.

1. You, PC: show the public half: `cat ~/.ssh/pv-push-test-y1.pub` (it is public; move it to
   the phone the way you move text).
2. You, phone: `rh-source` > Settings > Deploy keys > Add deploy key.
3. You, phone: title `y1-push-test`, paste the line, tick **Allow write access**, Add key.
4. You, PC: `ssh -i ~/.ssh/pv-push-test-y1 -o IdentitiesOnly=yes -T git@github.com` and touch.
5. You, PC: run the command of test 3 step 2 again: PIN and touch to sign, then touch again
   when it says `touch the key again: pushing main and v0.0.1 to <remote>`.

Expected: step 3 lists the key; step 4 answers "Hi STAGING/rh-source! You've successfully
authenticated"; step 5 ends with `pushed v0.0.1 -> <commit>` and the tag shows on `rh-source`.
Send back: whether step 3 accepted the key (or its error text) and the last line of steps 4 and 5.
If it fails: the plan's fallback: a second small GitHub account whose only access is the Write
role on the source repo holds the two push keys (account keys of this type are confirmed);
never your own account.

## Test 10: an environment limited to `main` refuses a run from another branch

Unproven in practice: the design relies on it for every job that can write.

1. You, phone: `rh-releases` > Settings > Variables: add `PV_SHOW_OIDC_CLAIMS` = `1` and
   `PV_PROBE_SIGN_APK_ENV` = `1`.
2. You, phone: create branch `rh-other` from `main` in `rh-releases`.
3. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run build.yml -R STAGING/rh-releases --ref rh-other -f tag=v0.0.1`
4. Agent, PC: open the run; read the jobs "OIDC claims of environment sign" and "environment
   sign-apk probe (rehearsal tests 10 and 25)".
5. You, phone: delete branch `rh-other`. If the phone asked you to approve `sign-apk` for this
   run, do not: reject it and say so (that is a failure of this test).

Expected: neither job starts; their messages say branch `rh-other` is not allowed to deploy
to `sign` and to `sign-apk` (environment protection rules). The job "tag signature" fails too (it checks for
`main` itself). With no reviewer on `sign`, this rule is the one thing that keeps the Azure
identity to the workflow files on `main`, which change only through a pull request you merge
(OPEN.md 46).

Then the same for environment `publish` (10b; its job "publish" cannot show it, because the
job "signature and files" stops first off `main`):

6. You, phone: create branch `rh-other` again, and add the variable `PV_PROBE_PUBLISH_ENV` = `1`.
7. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run publish.yml -R STAGING/rh-releases --ref rh-other -f run_id=1 -f sig_b64=AAAA`
8. Agent, PC: open the run; read the job "environment publish probe".
9. You, phone: delete the variable `PV_PROBE_PUBLISH_ENV` and the branch `rh-other`.

Expected (10b): the probe job does not start (branch not allowed to deploy to `publish`); the
job "signature and files" fails with `start publish.yml on main, not refs/heads/rh-other`.
Send back: the messages of steps 4 and 8.
If it fails: the plan names none. The workflows already repeat the rule in the file
(`if: github.ref == 'refs/heads/main'` on sign-windows and publish); proposal in OPEN.md.

Then the tag case (10c; do it before any Azure variable is set). A tag can carry its own, edited
copy of `build.yml`, and with no reviewer on `sign` the environment's rule is the only thing
that keeps such a run away from the Azure identity. A tag with any other name proves nothing
here (a rule that names `main` refuses it either way), so the tag is named exactly `main`:

10. You, phone: check that the variable `PV_SHOW_OIDC_CLAIMS` = `1` from step 1 is still set.
11. You, phone: in `rh-releases`, create a tag named `main` on the newest commit of branch
    `main` (Releases > Draft a new release > Choose a tag > type `main` > Create new tag >
    Save draft, then Publish; any title). If a ruleset refuses the tag, send back its message
    and skip to "Send back": that refusal is the limit on tag creation that OPEN.md item 48 (b)
    asks for, and it answers this test another way.
12. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run build.yml -R STAGING/rh-releases --ref refs/tags/main -f tag=v0.0.1`
13. Agent, PC: open the run; read the jobs "OIDC claims of environment sign" and "environment
    sign-apk probe (rehearsal tests 10 and 25)".
14. You, phone: delete that release and the tag `main`, and the variable
    `PV_PROBE_SIGN_APK_ENV` (test 8 still needs `PV_SHOW_OIDC_CLAIMS`). Never approve a
    `sign-apk` request for this run.

Expected (10c): neither job starts (the tag is not allowed to deploy to `sign` or `sign-apk`).
Send back: the messages of step 13, or the job's printed claims if it did start.
If it fails (the job starts and prints claims): stop, and set no Azure variable. The rule on
`sign` does not tell a tag from a branch, so a pushed tag could reach the Azure identity with
its own workflow file. This is OPEN.md item 48 (b); the adopt-or-not decision needs this test.

## Test 8: the exact OIDC subject of environment `sign`

Unproven: since 2026-07-15 new repos may get a subject with ID numbers; it must be copied.

1. You, phone: check that the variable `PV_SHOW_OIDC_CLAIMS` = `1` from test 10 is still set.
2. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.1`
   (only the claims job matters here; the rest of this run is not used).
3. Agent, PC: copy the `sub`, `iss` and `aud` lines from the job "OIDC claims of environment
   sign" (its summary). They are not secret.
4. You, phone: delete the variable `PV_SHOW_OIDC_CLAIMS`.

Expected: `sub` like `repo:STAGING/rh-releases:environment:sign` or
`repo:STAGING@<number>/rh-releases@<number>:environment:sign`; `aud` `api://AzureADTokenExchange`;
the job's last step says `FIT TO COPY: the subject names environment sign, and the template is GitHub's default`
(test 23 reads it too).
Send back: the three lines exactly, and the last step's line. The real repo has its own subject: test 8 runs again there
before the real Azure entry is made.
If it fails (no token): `id-token: write` or the environment is wrong in the file; the agent
fixes the file by the pull request route.

## Test 23: a run's read-only token can read the subject template setting

Unconfirmed: GitHub's pages do not say which right reads the OIDC subject template setting. The
claims job of test 8 and `daily.yml` read it with the run's own token (right "Actions: read").

1. Agent, PC: in the run of test 8, read the last step of the job "OIDC claims of environment
   sign" (the line starts `FIT TO COPY` or `DO NOT COPY`).
2. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run daily.yml -R STAGING/rh-releases --ref main`
   and read its step "the OIDC subject template is GitHub's default".

Expected: step 1 is the FIT TO COPY line of test 8; step 2 green. If the token cannot read the
setting, step 1 says `DO NOT COPY: subject <sub>, default template: <reason>`, where the
reason starts with could not read, and step 2 fails with
`the OIDC subject template was changed (use_default <GitHub's error>)`.
Send back: both lines.
If it fails: proposal in OPEN.md (the right that reads it, added to that job only; or the
check moves to the agent's daily run with the bot's token).

## Test 9: a pull request from a fork runs nothing with write rights or secrets

Unproven in practice: GitHub's pages say such runs get a read-only token and no secrets.

1. Agent, PC: in the bot's fork, push a branch `probe` that adds `.github/workflows/probe.yml`:
   on `pull_request`, one job that (a) tries to create a branch with its built-in token,
   (b) prints whether secret `RH_PROBE` is empty, and a second job with `environment: publish`.
   The agent sends you the compare link and the last commit id.
2. You, phone: open the pull request from the link (do **not** merge it).
3. You, phone: open the pull request's "Checks" tab and wait for the probe.

Expected: (a) refused (HTTP 403), (b) the secret is empty, the `publish` job refused or waiting for
approval that you do not give. Your workflows on `main` do not run at all.
Send back: the three results. Leave the pull request open for tests 5 and 6.
If it fails: the plan names none. Proposal in OPEN.md (fork pull request runs switched to
"require approval for all", or Actions off for pull requests).

## Test 5: the "Actions: read and write" token cannot start a run on a pull request's ref

Unproven: GitHub's pages say a run's ref "can be a branch or tag name".

1. Agent, PC: note the pull request number N from test 9.
2. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run build.yml -R STAGING/rh-releases --ref refs/pull/N/head -f tag=v0.0.1`
3. Agent, PC: the same through the API:
   `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh api -X POST repos/STAGING/rh-releases/actions/workflows/build.yml/dispatches -f ref=refs/pull/N/head -f 'inputs[tag]=v0.0.1'`
4. Agent, PC: the same with the fork commit's full 40-character id (from test 9) as the ref
   (a fork's commits can be fetched through the original repo):
   `... -f ref=<40 hex id> -f 'inputs[tag]=v0.0.1'`

Expected: all three refused (an error such as "No ref found"); no new run in the Actions tab.
Send back: the three error lines, and whether a run appeared.
If it fails: the plan's fallback: workflow changes are made by you in GitHub's web editor on
`main` instead of by pull request, so no pull request ref ever holds a workflow change.

## Test 6: the same token cannot push with git

Unproven: stated only indirectly.

1. Agent, PC: make `~/Work/.scratch/rehearsal/askpass.sh` that answers `x-access-token` for the
   user name and `secret-tool lookup service pv-rehearsal-bot-actions` for the password.
2. Agent, PC: in a clone of `rh-releases`, check out `updates` and make one harmless commit on
   it (a file `probe.txt`, no `.github`), so a push that wrongly succeeds carries no workflow:
   `GIT_ASKPASS=~/Work/.scratch/rehearsal/askpass.sh git push https://github.com/STAGING/rh-releases.git HEAD:refs/heads/rh-probe`
3. Agent, PC: the same commit to the existing branch: `... git push https://github.com/STAGING/rh-releases.git HEAD:refs/heads/updates`
4. Agent, PC: the same two writes through the API, with the same token (`BOT`: see "Before you start"):
   `BOT gh api -X POST repos/STAGING/rh-releases/git/refs -f ref=refs/heads/rh-probe -f sha=<the id of updates>`
   and `BOT gh api -X POST repos/STAGING/rh-releases/releases -f tag_name=v9.9.9 -f target_commitish=updates -F draft=true`
4b. You, phone: close the pull request of test 9 without merging.
5. You, phone: now switch on the ruleset "restrict creations" on all branches (README.md).
6. You, phone: try to create a branch `rh-try` in `rh-releases` (Code > branches > New branch).

Expected: steps 2 and 3 refused ("Permission to STAGING/rh-releases.git denied" or HTTP 403);
both writes of step 4 refused (HTTP 403, "Resource not accessible by personal access token");
step 6 refused by the ruleset (it proves "restrict creations" itself, with an empty bypass list,
you included).
Send back: the four error lines, and step 6's message.
If it fails: the plan names none. The rulesets still stop a new branch and any change of `main`;
`updates` would be open. Proposal in OPEN.md.

## The stub run (tests 7, 2, 4, 11, 24, 22 happen here)

R1. You, phone: check that the variable `PV_SHOW_OIDC_CLAIMS` is gone (test 8 step 4).

R2. Agent, PC: `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.1`

R3. Agent, PC: when the run is green, download `release.json`:
`GH_TOKEN=... gh run download RUN -R STAGING/rh-releases -n release -D ~/Work/.scratch/rehearsal/run-RUN`

R4. You, PC: `PV_SIGNING_KEY=~/.ssh/pv-release-test-y1 PV_SIGNERS=~/Work/.scratch/rehearsal/allowed_signers PV_NAMESPACE=pyrovision-release-staging PV_RELEASES_REPO=STAGING/rh-releases PV_PKG_BASE=<PKG_BASE> PV_SIGN_LOG=~/Work/.scratch/rehearsal/signed.log local/release-sign.sh ~/Work/.scratch/rehearsal/run-RUN/release.json`
Before the PIN prompt, read what it shows: the first line of the notes says STUB PAYLOAD, and
every download address starts with `<PKG_BASE>/` or `https://github.com/STAGING/rh-releases/`;
the line just above its question is
`SIGNING: public 0.0.1, seq 1, namespace pyrovision-release-staging, stub payload YES, release.json sha256 starts <12 hex>`.
Then it asks `Sign it? A yes writes the line to the sign log, then asks for the PIN; seq <seq> is then used for this file only. [y/N]`:
type `y` and Enter (anything else stops it, with nothing written to the log). Then PIN, touch.
Note the 12 characters it prints last. Run it in a terminal window yourself: started through a
pipe or an agent's shell it stops at once with
`no terminal (/dev/tty cannot be opened): run it in a terminal window, not through a pipe, an agent's shell or a launcher. Nothing was written or signed`.

R5 must follow within 72 hours of R2's build (publish refuses an older `release.json`; README.md
"Time limits").

R5. Agent, PC: `GH_TOKEN=... gh workflow run publish.yml -R STAGING/rh-releases --ref main -f run_id=RUN -f sig_b64=<the base64 line>`

### Test 7: one job downloads another run's files with the built-in token

Unproven: the action's page shows a personal token, not the built-in one.

1. Agent, PC: open the publish run; read the job "signature and files".

Expected: its steps "download-artifact" for `release` and `files` are green, and the summary
shows the release.
Send back: green or the error text of the failing step.
If it fails: the plan names none. Proposal in OPEN.md (`gh run download` with the same
built-in token; else a read-only token of its own).

### Test 2: "prevent self-review" lets you approve a run the bot started

Unproven: GitHub does not say who counts as the starter of a run a token started.

1. Agent, PC (while the publish job waits): try to approve with the bot's token; it must fail:
   `ENV_ID=$(GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh api repos/STAGING/rh-releases/environments/publish --jq .id)` then
   `GH_TOKEN="$(secret-tool lookup service pv-rehearsal-bot-actions)" gh api -X POST repos/STAGING/rh-releases/actions/runs/RUN2/pending_deployments -F "environment_ids[]=$ENV_ID" -f state=approved -f comment=probe`
   (RUN2 is the publish run's number). If the first command prints an error or nothing, ENV_ID
   is empty and the refusal proves nothing: send that output instead.
2. You, phone: open the waiting publish run in `rh-releases` > Actions.
3. You, phone: read the summary; check that the 12 characters are the ones of R4.
4. You, phone: Review deployments > tick `publish` > Approve and deploy.

Expected: step 1 refused (HTTP 403 or 404; the token has no "Deployments" right) and the job
still waits; step 4 offers the Approve button and the job "publish" starts.
Send back: step 1's error line, and whether the button was there (or its message).
If it fails: the plan names none. Step 1 approving is a stop: tell the agent to delete the "rh
actions" token. Step 4 refused: proposal in OPEN.md (prevent self-review off: you stay the only
reviewer, and the bot holds no right to approve).
### Test 4: the built-in token can create a release that points at `updates`

Unproven: GitHub refuses a workflow-made release whose commit changes a workflow file compared
with the default branch; `updates` holds no workflow file at all, which the note does not cover.

1. Agent, PC: read the publish job's step "the release page".
2. You, phone: open `rh-releases` > Releases > `v0.0.1`.

Expected: the step shows `published v0.0.1 (<page address>)`, then
`immutable: v0.0.1 (after <N>s)` (test 24); the page lists the stub files,
`release.json`, `release.json.sig` and `allowed_signers`; its tag points at a commit of `updates`.
Send back: the last lines of the step, or its error.
If it fails: the plan's fallback: You, phone: delete the draft release `v0.0.1` (a draft has no
tag yet), set variable `RELEASE_TARGET` = `main`, and the agent starts the same publish again
(R5). Release tags then carry the reviewed workflow files; both environments still work only
on `main`.

### Test 11: immutable releases lock the files and the tag

Unproven for this plan: GitHub's page says "rolling out to all repositories".

1. Agent, PC: `GH_TOKEN=... gh api repos/STAGING/rh-releases/releases/tags/v0.0.1 --jq .immutable`
2. You, phone: open the release > Edit: try to delete one file.
3. You, phone: Code > Tags > `v0.0.1`: try to delete the tag. If the page offers no way to
   delete a tag at all, say so: then this step proves nothing about the lock (OPEN.md 39).
4. Agent, PC: start the same publish again (R5 with the same inputs); you approve it (test 2
   steps 2-4).
5. You, phone: now switch on the ruleset on all tags (README.md).
6. Agent, PC: `GH_TOKEN=... gh api repos/STAGING/rh-releases/actions/runs/RUN --jq .path`
   (RUN = the build of R2): the exact text of the run's `path` field.

Expected: step 1 prints `true`; steps 2 and 3 are refused (the tag ruleset is still off, so
a refusal in step 3 comes from the immutable release); step 4 is green, its step "the release
page" says `already published: v0.0.1, assets match` and the step for branch `updates` says
`already there: v2/public.json and v2/public.json.sig at <12 hex>` (nothing changed);
step 6 prints `.github/workflows/build.yml` or `.github/workflows/build.yml@refs/heads/main`
(anything else makes publish refuse every build: send it).
Send back: the five results.
If it fails: the plan names none. `daily.yml` compares the page's files with the signed
`release.json` each day and fails on any change; proposal in OPEN.md.

### Test 24: how soon a published release counts as immutable

Unconfirmed: GitHub's pages do not say whether `immutable` is true at once after publishing.
The publish step waits up to 60 seconds for it, checking every 5 seconds, and fails if it never
comes (`tools/github-release.sh`).

1. Agent, PC: in the publish run of test 4, read the line `immutable: v0.0.1 (after <N>s)` of the
   step "the release page", and the same line of test 11 step 4.

Expected: N is 0 or a few seconds. If the step failed instead (N is then 60) with
`<tag> is published but not immutable (<value>) after <N>s: switch on immutable releases, then start this publish again`:
check the setting (README.md), then start the same publish again (R5): it finds the release
published and only waits again.
Send back: N of both runs, or the error line.

### Test 22: what a re-run does

Unconfirmed: GitHub's pages do not say whether a re-run of an approved job asks for approval
again, nor what happens to the artifacts of a re-run build. Do it in the same sitting as R5
(within 72 hours of R2's build: after that publish refuses its `release.json`).

1. You, phone: open the publish run you approved in test 2 > "Re-run all jobs". Does the job
   "publish" wait for your approval again? Approve if it asks.
2a. Agent, PC, before step 2 (while "tag signature" of the build of R2 is still attempt 1's
   green): re-run one job of that build alone, the stub build job:
   `BOT gh run view RUN -R STAGING/rh-releases --json jobs --jq '.jobs[] | [.name, .databaseId] | @tsv'`,
   then `BOT gh run rerun -R STAGING/rh-releases --job <id of "STUB payload (rehearsal only)">`.
   Read the run's newest attempt. (After step 2 "tag signature" is red and every later job is
   skipped for that reason alone: this step would then prove nothing.)
2. Agent, PC: re-run all jobs of the build of R2
   (`GH_TOKEN=... gh run rerun RUN -R STAGING/rh-releases`), then list its artifacts
   (`GH_TOKEN=... gh api repos/STAGING/rh-releases/actions/runs/RUN/artifacts --jq '.artifacts[] | [.name, .id, .created_at] | @tsv'`).
3. You, phone, in a private browser tab (signed out of GitHub): open the publish run of R5 in
   `rh-releases` > Actions. Is the base64 line of R4 shown anywhere: the run's title, its
   inputs, a job's log? Note where. (OPEN.md 44: it matters little, since the signature goes
   on the release page anyway; it says how public a rejected release's signature would be.)

Expected: step 1 asks for approval again (if it does not, say so: harmless, the same inputs
change nothing; the step for branch `updates` says `already there: v2/public.json and v2/public.json.sig at <12 hex>`).
Step 2: the re-run is red at its first job, "tag signature", which stops with
`0.0.1 is not above 0.0.1, published on public` before any other job starts: "Re-run all jobs"
reads branch `updates` and `main`'s `allowed_signers` as they are now, so a published version is
not built, signed or code-signed again that way (your decision of 2026-12-11; before it, the
re-run ran every job up to "release.json" and, with Azure set, code-signed again). The artifact
list shows the first run's artifacts only, with their old ids. Step 2a: "tag signature" is not
re-run (it keeps attempt 1's green), and "STUB payload", both signing jobs and "release.json"
are skipped (grey) with no step run: each runs only when "tag signature" ran in its own
attempt (OPEN.md 46, its part on re-runs; review 7 M1). If "STUB payload" runs instead, stop: the
attempt check does not hold on GitHub, and no Azure variable may be set. Step 3: see OPEN.md 44.
Send back: what step 1 did, which jobs of step 2a's attempt ran or were skipped, step 2's list
and the last line of "tag signature", and where step 3 found the base64 line (or that it found
it nowhere). Step 4 waits for test 12, step 5 for test 25.

4. Agent, PC, after test 12 step 5 (Azure set; within 7 days of the tag): re-run the one
   signing job alone in test 12's build, which signed in its first attempt: find the id of
   "Windows files signed through Azure" as in step 2a, then
   `BOT gh run rerun -R STAGING/rh-releases --job <that id>` (a job id and no run id, as GitHub's re-run page writes it), and list the artifacts (step 2).
   Expected: in the new attempt, "Windows files signed through Azure" and "release.json" are
   skipped (grey) with no step run: no `azure/login`, no jsign, no new `win-signed` artifact
   (the job "tag signature" kept attempt 1's green, so it gates nothing). If the signing job
   runs, stop, delete the five Azure variables and report: the gate of OPEN.md 46 does not
   hold on GitHub. Send back the attempt's job list with each job's result.

5. Agent, PC, after test 25 step 6 and before its step 7 (its four variables still set; within
   72 hours of its build and 7 days of step V; `v0.0.2` not published yet): re-run all jobs of
   test 25's build, the only young, unpublished build that no later step needs as it is:
   `BOT gh run rerun RUN -R STAGING/rh-releases`, then list its artifacts (step 2). You,
   phone: tap `sign-apk` (both waiting jobs) if it asks again. Unconfirmed: GitHub's pages
   (re-runs, artifacts) do not say whether a second upload of an artifact name in the same run
   works, nor which copy a download by name returns; this is the one way to repeat a failed
   build (README.md, the repeat of a failed build; OPEN.md 46), and no other step re-runs all
   jobs of a build that passes. The bot re-runs, not you (OPEN.md 48 (d), L1).
   Expected: the new attempt goes green: "tag signature" passes again, the stub, signing and
   "release.json" jobs run, and the artifact list shows each name with a new id and date (or
   both copies). On the path with Azure, "Windows files signed through Azure" code-signs once
   more (a young unpublished tag: OPEN.md 46 accepts that); without Azure it is skipped. Note
   whether the two `sign-apk` jobs waited for your tap again (review 7 L4). If an upload step
   fails instead (an artifact name already in the run), the only repeat of a failed build is a
   new tag: send that step's last lines.
   Send back: each job's result in the new attempt, the artifact list (names, ids, dates), and
   whether the phone asked.

## V: the version 0.0.2 (set-up for tests 12 to 19, with or without Azure)

V1. Agent, PC: in `rh-public`, make a new snapshot commit with `VERSION` = `0.0.2` (same
    identity and message form as S11).
V2. You, PC: cut the tag: test 3 step 2 with `0.0.2` instead of `0.0.1` (PIN, touch; touch to
    push). A release name is never reused.
V3. Agent, PC: start a build with `v0.0.2` (as R2, with `-f tag=v0.0.2`). This is **build A**.
    Test 15 uses its files, which GitHub keeps 3 days from the end of the build: do test 15
    within those 3 days (the sitting table plans it for the same sitting).

Expected: V2 ends with `pushed v0.0.2 -> <commit>`; build A green. Without Azure its job
"Windows files signed through Azure" is skipped (grey), which is right.
Send back: V2's last line and build A's run number.

## Test 12: jsign signs an `.msi` through Azure with the workflow's identity

Unproven: gate G4 signed an `.exe` with a certificate on the YubiKey, not an `.msi` with
GitHub's identity. Needs your Azure Artifact Signing account.

1. You, phone (Azure): on an Entra app registration for the rehearsal, add a federated
   credential: issuer, subject and audience exactly as test 8 printed.
2. You, phone (Azure): give that app the role "Artifact Signing Certificate Profile Signer"
   (jsign's page still calls it "Code Signing Certificate Profile Signer") on the signing
   profile.
3. You, phone (GitHub): set the variables `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`,
   `AZURE_SIGNING_ENDPOINT` (for example `eus.codesigning.azure.net`), `AZURE_SIGNING_ACCOUNT`,
   `AZURE_SIGNING_PROFILE`.
4. Agent, PC: start one more build with `v0.0.2` (as V3), now with the Azure variables set.
5. Agent, PC: read its job "Windows files signed through Azure".
6. You, any Windows PC: download `Pyrovision-Host-0.0.2-x64.msi` from the run's artifact
   `files`, right-click > Properties > Digital Signatures.
7. You, phone or PC, signed in as a GitHub account that is **not** a member of STAGING (if you
   have none, skip this step and say so): open the build run of step 4 and download the
   artifact `files`.

Expected: step 5 green and it never waited for you (no reviewer on `sign`, your decision of
2026-12-11); step 6 shows the signer Pyrovision Inc. and a timestamp; step 7 works: a
company-signed installer of a tag you signed, whose `release.json` you never signed and whose
publish you never approved, can be downloaded by anyone, for a day (artifact `win-signed`) to
three days (`files`). That is what the decision accepts (README.md). (If the stub step warned that wixl made no real MSI, steps 5-7
cannot run: send that warning.)
Send back: step 5's last lines, what steps 6 and 7 show. Then test 22 step 4.
If it fails: the plan names none. Proposal in OPEN.md (Microsoft's own signtool with the
Artifact Signing client on a Windows runner).

## Tests added after the reviews (13-21)

These run after test 12 (or after step V without Azure), in this order: 13, 14, 15, 16, step B,
21, 18, 19, 20 (13 needs Azure). `BOT` and `RUN`: see "Before you start". Each "must
fail" test fails on GitHub, not only in the local tests.

### Test 13: a changed OIDC subject template makes signing fail, never sign

Unproven: the bot's "Actions: write" token may change the repo's subject template (GitHub names
no permission for it). Azure trusts only the subject copied in test 8.

1. Agent, PC: `BOT gh api -X PUT repos/STAGING/rh-releases/actions/oidc/customization/sub -F use_default=false -f 'include_claim_keys[]=job_workflow_ref'`
   (a template whose subject text differs from the default: `repo` + `context` would give the
   same text as the default and prove nothing). Note whether it is refused: that alone answers
   the question.
2. You, phone: add the variable `PV_SHOW_OIDC_CLAIMS` = `1`.
3. Agent, PC: `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.2`
   and `BOT gh workflow run daily.yml -R STAGING/rh-releases --ref main`
4. Agent, PC: read the jobs "OIDC claims" and "Windows files signed through Azure" of the
   build, and the daily run's result.
5. Agent, PC: put the default back: `BOT gh api -X PUT repos/STAGING/rh-releases/actions/oidc/customization/sub -F use_default=true`
   (if the bot was refused in step 1, nothing to do), then run daily once more. You, phone:
   delete `PV_SHOW_OIDC_CLAIMS`.

Expected: either step 1 is refused (HTTP 403/404), or: the claims job says DO NOT COPY and
fails; the Azure job fails at the token or the signing step (Azure refuses the subject); no
`win-signed` artifact; the daily run of step 3 fails, the one of step 5 is green.
Send back: step 1's answer, both jobs' last lines, the two daily results.

### Test 14: a tag that is not yours stops the build

1. You, PC: an unsigned tag on a harmless commit, pushed to the source repo:
   `git -C ~/Work/.scratch/rehearsal/rh-public tag -a -m probe v0.0.4` then
   `GIT_SSH_COMMAND="ssh -i ~/.ssh/pv-push-test-y1 -o IdentitiesOnly=yes" git -C ~/Work/.scratch/rehearsal/rh-public push git@github.com:STAGING/rh-source.git v0.0.4`
2. Agent, PC: `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.4`

Expected: the job "tag signature" fails with `v0.0.4: the tag is not signed`; no other job
runs; no artifact. With the Azure variables set (after test 12), the job "Windows files signed
through Azure" is skipped too: with no reviewer on `sign`, this is the proof on GitHub that the
Azure signing waits for a tag you signed (OPEN.md 46).
Send back: its last lines.

### Test 14b: the bot rebuilding an older signed tag starts no signing job

The bot's token can start a build of any tag you ever signed. The tag check (a job with no
secrets) refuses a tag whose version is not above every published one, and a tag signed more
than 7 days ago, before any job of `sign` or `sign-apk` can start (your decision of 2026-12-11;
OPEN.md 48 (a)). `v0.0.1` is signed by you and published (R5).

1. You, phone: with the Azure variables of test 12 still set, add the variable `PV_SIGN_APK` =
   `1` (environment `sign-apk` from S16).
2. Agent, PC: `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.1`
3. You, phone: delete the variable `PV_SIGN_APK`.

Expected: the job "tag signature" fails with `0.0.1 is not above 0.0.1, published on public`;
"Windows files signed through Azure" and "Android files signed (waits for your approval)" are
skipped (grey), no artifact, and the phone asks nothing. The age rule is shown by the local
tests only (`test_a_tag_signed_more_than_seven_days_ago_is_not_built`): a GitHub test of it
would need a tag left for 7 days.
Send back: the last lines of "tag signature", and the list of jobs with their state.
If it fails (a signing job starts): stop, delete the Azure variables, and send the run number.

### Test 15: a bad signature stops publish before you are asked

1. Agent, PC: start publish for build A (step V) with test R4's signature (it is the signature
   of another `release.json`). Within 3 days of build A: after that its files are gone and the
   job fails at the download instead; then build `v0.0.2` once more and use that build.
   `BOT gh workflow run publish.yml -R STAGING/rh-releases --ref main -f run_id=<build A> -f sig_b64=<R4's base64 line>`

Expected: the job "signature and files" fails at the signature step with
`Signature verification failed: incorrect signature`; the job "publish" never waits for you
(no approval request on the phone).
Send back: the failing step's last lines, and whether the phone asked.

### Test 16: a merged pull request cannot change `updates`

1. You, phone: on the ruleset of `updates` switch on "Restrict updates". Open "Add bypass":
   is "GitHub Actions" (an app) offered? If yes, add it. Note what the dialog offers.
2. Agent, PC: in the bot's fork, push a branch `probe-updates` (made from `rh-releases`' own `updates`) that adds
   `probe.txt`, with the "rh fork" token; send you the compare link with **base `updates`**
   (the bot's tokens cannot open a pull request in `rh-releases`, as in test 9).
3. You, phone: open the pull request from the link, check its base is `updates`, and try to
   merge it. Then close it without merging.
4. You, phone: Settings > Actions: is there a section about workflow execution (rules on who may
   start a workflow, or with which event)? Note what it offers; change nothing.

Expected: step 3 refused by the ruleset. If "GitHub Actions" was not offered in step 1, switch
"Restrict updates" off again (the publish job could not push) and say so: the fallback is in
OPEN.md A.
Send back: what steps 1 and 4 offer, step 3's message.

### Test 25: the Android signing waits for your tap, and its keys stay in `sign-apk`

Your decision of 2026-12-11: no signed APK exists without your tap. Uses step V's tag `v0.0.2`
(not published yet, signed less than 7 days ago) and the throwaway keystores of S16.

1. You, phone: add the variables `PV_SIGN_APK` = `1`, `PV_SHOW_OIDC_CLAIMS` = `1`,
   `PV_PROBE_PUBLISH_ENV` = `1` and `PV_PROBE_SIGN_APK_ENV` = `1`.
2. Agent, PC: `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.2`
3. Agent, PC: when every other job is done, read the run: the jobs "Android files signed (waits
   for your approval)" and "environment sign-apk probe" wait; list the artifacts (as in test 22
   step 2). Read the step "which Android key secrets this job can read" of the job "OIDC claims
   of environment sign". Wait 10 minutes and look again.
4. Agent, PC: `BOT gh workflow run publish.yml -R STAGING/rh-releases --ref main -f run_id=1 -f sig_b64=AAAA`
   (job "signature and files" fails on the made-up run number; the probe does not need it).
5. You, phone: in that publish run, Review deployments > `publish` > Approve (the probe only
   prints which secrets it sees). In the build run, Review deployments > `sign-apk` > Approve.
6. Agent, PC: when the build is green, download `release` and `files` (R3, with `-n files` as
   well), then run the SDK's `apksigner verify --print-certs` on
   `pyrovision-tv-0.0.2.apk`, `sha256sum` it, and compare: the certificate digest with the one
   the job printed and with `keytool -list -v` of `apk-keys/app.p12` (colons removed, lower
   case); the file's SHA-256 with the `apk` entry of `release.json`. Then test 22 step 5,
   before step 7.
7. You, phone: delete the four variables of step 1.

Expected: step 3: the two `sign-apk` jobs show "Waiting for review" with no step run, the job
"release.json" has not started, and there is no artifact `apk-signed`, also after 10 minutes;
the job "tag signature" passed (`ok v0.0.2: above what is published (0.0.1 on public)`) and
"STUB payload" said `built a real APK: <out/apk/pyrovision-tv-0.0.2.apk>`. The OIDC claims job
(environment `sign`) prints `APK_APP_KEYSTORE: not set` and the same for the other three; so
does the publish probe after your tap (environment `publish`). After your `sign-apk` tap the
probe prints all four as `set`, the signing job prints
`signed pyrovision-tv-0.0.2.apk with the app key (certificate SHA-256 <64 hex>)`, and the
build goes green. Step 6: `Verifies` and every pair equal. No log shows a keystore or password.
Send back: step 3's job states and artifact list, the three secrets lists, the signing line,
step 6's result.
If it fails: a `sign-apk` job that runs before your tap, or a `set` outside `sign-apk`: stop,
delete the environment's secrets, and send the run number. If "STUB payload" warns
`no Android SDK on this runner: a text stand-in instead; the APK signing test (25) needs a real one`,
the signing step fails on the stand-in: send the warning; the job then has to install the SDK
(OPEN.md 47).

### B: build B (set-up for tests 18 and 19; test 17 is dropped)

Test 17 (you as a required reviewer on `sign`, a rejected signing) is dropped: your decision of
2026-12-11 is no reviewer there. Its build B is made here, with or without Azure.

B1. Agent, PC: `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.2`.
    This is **build B**. **From the end of build B, tests 21, 18 and 19 must be done within 72
    hours** (they sign and publish its `release.json`; README.md "Time limits").

Expected: build B green. With Azure, its job "Windows files signed through Azure" runs right
after the stub files and never waits for you (no request on the phone), as in test 12.
Send back: build B's run number, and whether anything asked for your approval.

### Test 21: R2 (set up now, checked in test 18)

Unproven: publish has never uploaded to a real bucket. Done on the phone, in the browser, in the
**staging** Cloudflare account (task R1.42), with the bucket of S14. Do this just before test
18: from now on the daily check also compares the bucket with branch `updates`. Until test 18
has published (R2 got nothing for 0.0.1), a scheduled daily run fails with
`public.json on R2 is missing or differs from branch updates` and
`public: R2 is behind branch updates (a publish stopped after its commit on updates; Hosts warn after 2 days)`;
that red run is expected, and its advice (`finish_r2`) does not apply here: R2 was not set up
when 0.0.1 was published, so it has none of its files and `finish_r2` would refuse. Test 18's
publish puts it right.

1. You, phone (Cloudflare): R2 object storage > Account Details > API Tokens: Manage > Create
   Account API token. Name `rh-publish`; permission **Object Read & Write**; "Apply to specific
   buckets only": `rh-pkg`; no end date needed (you delete it at the end) > Create.
2. You, phone: the page shows the Access Key ID and the Secret Access Key **once**. Copy each
   straight into GitHub (next step); do not save them anywhere else.
3. You, phone (GitHub): `rh-releases` > Settings > Environments > `publish` > Environment
   secrets: `R2_ACCESS_KEY_ID` = the Access Key ID, `R2_SECRET_ACCESS_KEY` = the Secret Access
   Key. Then Settings > Variables (repository): `R2_BUCKET` = `rh-pkg`, `R2_ENDPOINT` =
   `https://<account id>.r2.cloudflarestorage.com` (the account id is shown on the R2 object
   storage page, Account Details).
4. Checks: in test 18.

Expected and send back: in test 18.
If it fails: see test 18.

### Test 18: a full publish with every rule and R2 on, and a second signed `release.json`

All rulesets of README.md on, "Restrict updates" as test 16 left it, immutable releases on, R2
set up (test 21). Tests 18 and 19 must be done within 72 hours of the end of build B (step B):
test 19 tries to publish B, and B's artifacts must still exist so that the refusal comes from
the order check, not from a failed download.

1. Agent, PC: start one more build of `v0.0.2` (as in step B): build C. Download `release` of build B and of build C (R3), into
   two folders.
2. You, PC: sign B's `release.json` as in R4 (answer `y`); note its line. Then try C's (R4 with
   C's file): both have seq 2, so `release-sign.sh` must stop before its question and the PIN
   (the seq rule, README.md).
3. Agent, PC: build `v0.0.2` once more, now with the number the refusal named:
   `BOT gh workflow run build.yml -R STAGING/rh-releases --ref main -f tag=v0.0.2 -f seq_after=2`:
   build D. Download its `release` (R3).
4. You, PC: sign D's `release.json` (R4); the `SIGNING` line above the question says `seq 3`. Note D's 12
   characters and line.
5. Agent, PC: start publish with build D and D's line.
6. You, phone: check D's 12 characters and the build run number in the summary; approve.
7. You, phone (browser): open `<PKG_BASE>/updates/v2/public.json`.
8. Agent, PC: `BOT gh workflow run daily.yml -R STAGING/rh-releases --ref main`
9. You, phone (Cloudflare): in bucket `rh-pkg`, delete the object `updates/v2/public.json.sig`.
   Agent, PC: run daily again (step 8).
10. Agent, PC: the recovery for a publish that stopped after its commit on `updates`:
    `BOT gh workflow run publish.yml -R STAGING/rh-releases --ref main -f finish_r2=public`
    (no run number, no signature). You, phone: the summary of the job "finish R2 from branch
    updates" names 0.0.2 and D's 12 characters; approve. Then daily once more.

Expected: step 2 ends with
`you already signed another release.json for pyrovision-release-staging public seq 2: that seq is used up. Build again with seq_after 2 (build.yml), then sign that build`
and asks no question and no PIN. Publish green; its R2 steps list `uploaded releases/0.0.2/release.json`,
`uploaded updates/v2/public.json` and `uploaded updates/v2/archive/public/1-3.json`; `updates`
holds `v2/` with seq 3 (seq 2 is skipped for good; that is allowed); the release page `v0.0.2`
is immutable; step 7 shows the same `release.json` text as the page; daily green. Step 9: daily
fails with `public.json.sig on R2 is missing or differs from branch updates` and
`public: R2 is behind branch updates (a publish stopped after its commit on updates; Hosts warn after 2 days)`.
Step 10: the summary warns `finish R2 only: copies this published file from branch updates to R2; nothing is built or added`;
after your tap it puts the file back (`uploaded updates/v2/public.json.sig`); daily green.
Send back: step 2's last line, publish's R2 lines, step 10's lines, the three daily results.
If it fails: an R2 step that stops with `reading <key>: <error>` (for example "AccessDenied") on
a file that does not exist yet means the bucket token cannot tell "missing" from "refused":
send the line; proposal in OPEN.md. A step that cannot find `aws` means the runner image has no
AWS command line: send it.

### Test 19: what publish and the build must refuse

1. Signed, then left behind. Agent, PC: start publish with build B and B's line from test 18
   step 2 (a valid signature over a `release.json` whose seq, 2, is below the published 3).
2. Stub under the production namespace. You, phone: set `RELEASE_NAMESPACE` =
   `pyrovision-release` (still with `PV_STUB_PAYLOAD` = `1`). Agent, PC: start build with
   `v0.0.2`. You, phone: set `RELEASE_NAMESPACE` back to `pyrovision-release-staging` at once.

Expected: step 1: "signature and files" fails with
`ours (1, 2) is below the published (1, 3) (root_version, seq)`, and the phone never asks. Step 2: the job "tag signature" fails with
`a STUB PAYLOAD build with the production namespace: set RELEASE_NAMESPACE to pyrovision-release-staging (rehearsal) or unset PV_STUB_PAYLOAD`.
The 72-hour limit is covered by the local tests only (the artifacts expire after 3 days, so a
real run cannot wait for it).
Send back: both messages.

### Test 20: a tester drop

The drop tag's number must equal `release=` in `engine/UPSTREAM` (12 here) and has no leading
zero (OPEN.md item 1).

1. Agent, PC: in `rh-public`, make a new snapshot commit with `VERSION` = `0.0.3` and
   `engine/UPSTREAM` still `release=12` (same identity and message form as S11).
2. You, PC: `release-cut.sh` as in test 3 with the version `0.0.3-e12` (the tag is
   `drop-0.0.3-e12`).
3. Agent and you: build with `-f tag=drop-0.0.3-e12`, sign (R4), publish, approve, as in test 18.

Expected: step 2 shows `ok snapshot: <commit> is the snapshot of 0.0.3 (Gitea <12 hex>); notes and signing key fit`
before the PIN. Without step 1 it stops before the PIN with
`drop-0.0.3-e12 names 0.0.3, but VERSION at <commit> is 0.0.2` and `this run signed nothing and pushed nothing`:
make the snapshot, run it again. Build and publish green; the testers channel holds seq 1
under `pyrovision-release-staging`; the public channel is unchanged.
Send back: both runs' last lines.

## If a test goes wrong

- **`release-cut.sh` stopped before the PIN** (`this run signed nothing and pushed nothing`):
  this run made nothing. Fix what the message names (often: the snapshot commit of that version
  is missing, as in test 20 step 1) and run it again. It speaks for this run only: whether an
  earlier run pushed the tag, the source repo says (next point).
- **The key did not sign** (`the key did not sign; nothing was signed or pushed`): a wrong
  PIN, no touch in time, or the key not plugged in. Nothing was made. Run it again.
- **`release-sign.sh`: the key did not sign**
  (`the key did not sign (wrong PIN, no touch in time, key not plugged in): no <file>.sig was written`):
  no signature was made, but the sign log already holds the line for this file and seq (it is
  written before the key is touched). Leave the line and run the script again on the same
  `release.json`: the same file may be signed again. Any other file for that seq is refused.
- **`release-sign.sh` stopped by Ctrl-C at the PIN or the touch**
  (`stopped before a signature was written`): the same as the point above; run it again on the
  same `release.json`.
- **`release-sign.sh` stopped at once with `no terminal`**: it was not started in a terminal
  window (a pipe, an agent's shell, a launcher). Nothing was written. Run it yourself in a
  terminal.
- **It stopped after the touch, before pushing**
  (`this run signed a tag but pushed nothing; that tag is deleted with the run's temporary folder`):
  nothing was pushed, and nothing was written to `rh-public`. Run it again once fixed (PIN and
  touch again).
- **The push failed** (`the push failed; with --atomic the remote took all of it or none of it`),
  or you are not sure whether a tag was pushed (a closed terminal, Ctrl-C): ask the source repo,
  never your memory of a line: You, PC:
  `GIT_SSH_COMMAND="ssh -i ~/.ssh/pv-push-test-y1 -o IdentitiesOnly=yes" git ls-remote git@github.com:STAGING/rh-source.git refs/tags/<tag>`
  (touch). No line: not pushed, run `release-cut.sh` again. A line: it is there; if the push
  said the tag "already exists", an earlier run pushed it and this one changed nothing.
- **A wrong tag was pushed to `rh-source`** (rehearsal only). Either leave it and use the next
  number (for example `0.0.5` instead of `0.0.4`), or delete it: You, phone: `rh-source` >
  Settings > Rules > Rulesets > the tag ruleset > Enforcement status **Disabled** > Save. You,
  PC: `GIT_SSH_COMMAND="ssh -i ~/.ssh/pv-push-test-y1 -o IdentitiesOnly=yes" git -C ~/Work/.scratch/rehearsal/rh-public push git@github.com:STAGING/rh-source.git :refs/tags/<tag>`
  (touch). You, phone: the ruleset back to **Active**. Never build from a tag you are about to
  delete.
- **In production the rule is different**: a signed tag that was pushed is never moved or
  deleted (the tag ruleset stays on, with no bypass; plan 4.4). A wrong one stays as it is and
  is never built; the next release takes the next version number. A published release is never deleted to reuse its number either:
  GitHub never lets a release's tag name be used twice.
- **A publish waits and you missed its window** (72 hours from the build to the publish tap):
  reject or cancel that run (phone: the run > Cancel workflow, or Review deployments > Reject),
  then build again. Nothing was published; a waiting publish holds back later publishes until it
  ends. (Builds no longer wait for you: `sign` has no reviewer.)
- **A publish failed halfway** (R2, the release page or branch `updates`). Open the failed
  run's job "publish" and see which step is red:
  - **Red at or before "the update files on branch updates (one commit)"**: start the same
    publish again with the same inputs **within 72 hours of the build**; every step first checks
    what is already there. After 72 hours that publish stops at its check with
    `release.json was written <N> hours ago; at most 72`, and that version is used up: a new
    build of it builds and signs, but its publish stops in the job "publish" at its first R2
    step with `releases/<version>/release.json exists with other bytes (write-once): stop` once
    anything of it reached R2 (or at the release page once that is published). Take the next
    version number (cut, build, sign, publish); it publishes normally. If you signed the used-up
    version's `release.json`, its build of the next version gets the same seq, and
    `release-sign.sh` stops before the PIN with
    `you already signed another release.json for <namespace> <channel> seq <N>: that seq is used up. Build again with seq_after <M> (build.yml), then sign that build`
    (M is N, or higher when the seqs right above N are in your sign log too):
    build again with that `seq_after` (test 18 step 3) and sign that build (README.md, "The
    seq rule"). The used-up version's draft or published page stays; in the rehearsal you may
    delete a draft (phone: Releases > the draft > Delete).
  - **Red after it** ("R2, the channel's update files" or the archive copy): the release is
    already published on branch `updates`, but R2 still serves the older update file. Hosts
    note that R2 is behind; after 2 days they warn "Updates are blocked: R2 answers an older
    or conflicting manifest for public.json. Withdrawals may be hidden." The daily check says
    `<channel>: R2 is behind branch updates (<why>)`. Fix it at any age, with no build files
    and no new signature: Agent, PC:
    `BOT gh workflow run publish.yml -R STAGING/rh-releases --ref main -f finish_r2=<channel>`
    (`public` or `testers`; no run number, no signature). You, phone: the summary of the job
    "finish R2 from branch updates" names the version and the 12 characters you signed for it;
    approve. It copies `updates`' signed file to R2 (and the archive copy), only if R2 already
    holds that release's own `release.json` with the same bytes. Test 18 step 10 runs it.
  - **The daily check says** `<channel>: R2's update file is not an older release than branch updates: do not publish`:
    something wrote R2 that no publish of `updates` explains. Publish nothing; send the agent
    both files (OPEN.md 29).
  - A later version is never stopped by a half publish (README.md "Time limits"; shown with the
    stand-ins in `tests/test_pipeline.py`, `test_half_publish_never_blocks_the_next_version`).

## Clean-up

1. You, phone: delete the deploy key, the two bot tokens, and the repos `rh-source` and
   `rh-releases` (or the whole STAGING organisation).
1b. You, phone (staging Cloudflare account): R2 object storage > API Tokens: delete
   `rh-publish`; then empty and delete the bucket `rh-pkg` (its Settings > Delete bucket).
2. You, phone (Azure): delete the rehearsal federated credential, the role assignment and the
   rehearsal app registration in Entra.
   You, phone (GitHub): delete the bot's fork of `rh-releases`; the runs' artifacts go with the
   repos (they expire within 7 days anyway).
3. You, PC: `rm ~/.ssh/pv-release-test-y1 ~/.ssh/pv-release-test-y1.pub ~/.ssh/pv-push-test-y1 ~/.ssh/pv-push-test-y1.pub`
   (the keys were not resident: nothing is left on the YubiKey).
4. You, PC: `secret-tool clear service pv-rehearsal-bot-actions` and
   `secret-tool clear service pv-rehearsal-bot-fork`.
