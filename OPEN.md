# Open points

Where the plan's sketch (sections 4 and 5) was wrong or had to change in this draft, and what is
not decided. "Proposal" is the draft's idea, not a decision. Sources: the plan, report K (GitHub
facts), the product repo's `docs/design/release-json.md` r7, and the code at main `898c510e`.
Item numbers stay as they are; points added after the review have the numbers 28 and up.

## A. Conflicts to settle before a real release

1. **Drop tag numbers.** `tools/release-verify-tag.py` (unchanged copy) reads `drop-X.Y.Z-eNN`
   with `e(0|[1-9]\d*)`: it refuses `e01`..`e09`, and requires NN to equal `release=` in
   `engine/UPSTREAM` (86 today). The design (section 1) wants NN as a drop counter 01..98, two
   digits. `make-release-json.py` follows the design; so a drop with NN under 10 fails the tag
   check, and NN must also equal the engine release. One of the two must change. **The
   rehearsal uses `drop-0.0.3-e12`** (no leading zero, equal to `release=12` in the rehearsal's
   `engine/UPSTREAM`), which both accept; the copied verifier is left as it is
   (`tests/test_pipeline.py` shows `e12` passing and `e01` refused).
2. **`v…-rcN`.** The verifier accepts `v0.3.0-rc1`; the design's version rule refuses it, and
   `make-release-json.py check-tag` refuses it first. Fine as is; noted because the two differ.
3. **Snapshot message.** `scripts/public-export.py:876` writes `snapshot of <12 hex>`; the plan
   wants the full 40. `make-release-json.py` refuses 12 (the short form could match two
   commits). The export script must write 40 before the first real release.
4. **The app's pins.** The Host pins `github_repo`, `page_url` and the download addresses to
   today's names (`release_manifest.rs`, `pinned_url`). The plan moves releases to
   `Pyrovisionstreamer/pyrovision-releases`; the app must accept the new names before a
   release made here can be installed. A rehearsal under a staging organisation writes staging
   names, which the app refuses: the rehearsal does not test the app, only the pipeline.
   Since the review (M6) the pipeline checks every address against the app's rules
   (`tools/releasejson.py` `check_pins`, from `pinned_url`, `page_url` and `pick_msi`): under the
   production namespace with the app's names, otherwise the same shape with this repo and
   `PKG_BASE`. So **a production build from `pyrovision-releases` fails closed today**, on
   purpose: the app's `GITHUB_PUBLIC_REPO` and its pkg paths must accept the new repo first,
   then `APP_PINS` is changed with it.
   **A fourth app edit (review 4, M2).** The plan's "three small edits" change `GITHUB_BASE`,
   `pinned_url` and `github_repo`. They miss `GITHUB_RELEASES_API`
   (`host/app/core/src/release_client.rs:37-38`, checked at main `898c510e`), which still reads
   the **source** repo's release list (`Pyrovisionstreamer/pyrovision/releases`). The Host's
   freeze check reads that list and notes "An update or a withdrawal may be hidden from this
   PC." after 2 days when it names a version above the newest update file the Host accepted.
   Here the release pages are made in the releases repo and the source repo gets only tags, so
   the list stays empty and the check can never fire: an update file held back by an origin
   would go unnoticed. The fix: point it at `pyrovision-releases` (and the testers channel's
   repo if it gets one). Once fixed, a publish that stopped after the release page and before
   the `updates` commit shows that note to every public Host after 2 days, until a later
   version is published (README.md "Time limits"); the bot can bring that about by cancelling
   the run at that point. That costs a used-up version, never a wrong install.
5. **`--kind any`.** The plan's sketch runs the verifier with `--kind any`; its own comment keeps
   `any` for tests. The build passes the kind read from the tag name.

Added after the review of the draft:

31. **Required reviewer on `sign`. DECIDED 2026-12-11: no reviewer** (you chose (b), against
   the recommendation below). No phone approval for the Windows signing (your taps are at
   `publish`, and at `sign-apk` for a release with an APK, item 47); the signing
   of the Windows files runs with no human step after your tag. What now keeps the Azure
   identity to tags you signed: item 46, and since your decision A of 2026-12-11 the tag check
   that refuses an old or published tag before any signing job starts. The Android keys:
   environment `sign-apk` with you as reviewer (item 47, DECIDED 2026-12-11), never `sign`.
   The reasoning as it stood:
   Recommended: you as required
   reviewer. Cost: one more phone tap per release. What it buys: the Azure identity, and later
   the Android keys, are never usable without your phone, even if the tag check had a bug or a
   tag were signed over code you did not read. Without it, a company-signed installer exists
   (as a run artifact anyone signed in can download, for 1 to 3 days) after the tag signature
   alone. The workflows work with or without it. (REHEARSAL.md test 17, which rehearsed the
   reviewer, is dropped; test 12 shows the setting chosen.) The Android keystores are secrets
   of `sign-apk` alone (item 47).
32. **A merged pull request into `updates` (review M4).** A workflow file that lands on
   `updates` could be started there by the bot ("Actions: write"), with the permissions it
   asks for. Closed by: the README rule (merge only into `main`), and the checks in publish and
   daily that `updates` holds only `v2/` and README. The setting that closes it fully is
   "Restrict updates" on `updates` with GitHub Actions as the only bypass; whether the bypass
   dialog offers the GitHub Actions app is not documented (REHEARSAL.md test 16). If not
   offered, the fallback is a deploy key with write access, kept as a secret of environment
   `publish`, as the only bypass: this **conflicts with plan 4.4 ("no deploy key")**. Your
   choice: the deploy key, or the rule and the checks alone. Whether "workflow execution
   protections" (GitHub, 2026-09) can limit who starts a workflow is a rehearsal check too
   (test 16 step 4); the changelog names actor and event rules, no branch rule.
33. **A signed `release.json` left unpublished (review M2; since review 4 the seq rule, item
   29).** Publish takes a release above the published one: a higher `seq` (by at most 1000), a
   later date, written at most 72 hours ago (`MAX_AGE_SECONDS`; the `files` and `release`
   artifacts are kept 3 days to match: change both together). Through publish, a signed but
   abandoned one dies when a higher seq is published or after 72 hours. Two builds of one tag,
   both signed, can no longer happen through `release-sign.sh`: the second one has the same seq
   and is refused (item 29).
34. **The bot's token and the OIDC subject template (review M3).** GitHub names no permission for
   changing a repo's subject template; the bot's "Actions: write" token may be able to. What
   holds anyway: GitHub puts `environment:sign` into the subject only for a job that passed
   `sign`'s rules, and writes a ":" inside a value as `%3A`, so a subject ending in
   `:environment:sign` cannot be made by another job. A changed template either gives the
   same text (`repo` + `context` does: harmless) or another subject, which Azure (it trusts the
   exact default subject only) refuses: signing fails closed. The
   claims job prints FIT TO COPY only for the default template; the daily check fails when the
   template is not the default. REHEARSAL.md test 13 shows both. Not used: Entra's "flexible"
   federated credentials (a pattern instead of one subject): not needed while the subject is
   exact.

Added after the third review:

40. **Your PC, one key for two uses (review 3, M2). One key: DECIDED 2026-12-11; agents on the
    PC with the key: your decision, open.**
    What is fixed: `release-cut.sh` no longer trusts the snapshot repo that agents create
    (README.md "What your PC trusts"). The review showed three ways in: a `pushInsteadOf` rule
    sent the push elsewhere while the remote check passed; the repo's `gpg.ssh.program` ran with
    the key file and also answered the tag check; a `pre-push` hook ran. The script now signs,
    checks and pushes from a new bare repo in a temporary folder, with a git config it writes
    itself (no system or global config, no hooks, `/usr/bin/ssh-keygen`, protocols file and ssh
    only, the push address in full, `--atomic`, `ssh -F none`), and verifies the tag directly
    with `ssh-keygen -Y verify -n git` before the push. Tests with a hostile repo, a hostile
    global and XDG git config and `GIT_CONFIG_*` in the environment: no redirect, no program,
    no hook (`test_cut_trusts_nothing_in_the_snapshot_repo`). `release-sign.sh` uses no git; it
    now runs `/usr/bin/ssh-keygen` and signs only in the two release namespaces (tested).
    Left in the snapshot repo: the fetch runs `git upload-pack` there, and it reads that repo's
    config. The setting that would run a program, `uploadpack.packObjectsHook`, is honoured by
    git only from system, global or command-line config, never from the repo's own (git's
    documentation; checked on git 2.56.1: from the global config it ran, from the repo's own it
    did not; the hostile test sets it too). Proposal, if you want no git program at all in a
    repo agents wrote: export the commit with `git bundle` as another user, or fetch over ssh.
    Your own `~/.gitconfig` and `~/.ssh/config` are ignored: they are yours, but a program
    running as you could edit them, and ignoring them costs nothing.
    What stays: **a program running as your user** (an agent session under your account) can
    change the scripts, `PATH` or your shell files, or ask the key for a signature whenever it
    likes, and no script can tell. The only real answer is outside this repo: agents run as
    another user or in a sandbox that cannot write this checkout, `~/.ssh`, `~/.config/pyrovision`
    or your shell files. **Your decision (open)**: whether agents on the PC that holds the
    YubiKey get that separation before the first real release. It weighs more since 2026-12-11:
    with no reviewer on `sign`, a program that gets one PIN and touch onto a tag (and one touch
    for the push) gets a company-signed installer, with no phone step in between.
    **One key, two uses: DECIDED 2026-12-11, one release key per YubiKey for both**, kept apart
    by the signature namespace (the recommendation below). The reasoning: each YubiKey's
    release key signs tags (namespace `git`) and
    `release.json` (namespace `pyrovision-release`); the checks ask for the namespace, so a tag
    signature never passes as a `release.json` one, and these scripts never make a signature in
    the other namespace. A second key per YubiKey (one for tags, one for `release.json`, each
    listed in `allowed_signers` for one namespace only) would cost: one more `ssh-keygen -t
    ed25519-sk` per YubiKey at the key sitting, two more lines in `allowed_signers`, two more
    fingerprints on paper, and the scripts' key variables split in two. It buys nothing against
    a program running as you (both key files sit in `~/.ssh`, and the PIN and touch are the
    same), and little otherwise (the namespaces already separate the two uses). Recommended: one
    key, as now; take two if you want the allowed_signers file itself to say which key may sign
    what.
41. **The re-run of `release-cut.sh` signs again.** The signed tag lives only in the run's
    temporary folder; nothing is written to the snapshot repo (that is what makes the repo's
    config harmless). So a push that failed, or a Ctrl-C at `touch the key again: pushing`,
    costs one more PIN and touch on the next run. A tag the remote already holds makes the
    atomic push fail, and main is not moved; `git ls-remote` tells whether a tag was pushed
    (REHEARSAL.md, "If a test goes wrong"). The script cannot know what an earlier run pushed,
    so its last line speaks for the run itself: `this run signed nothing and pushed nothing`,
    `the key did not sign; nothing was signed or pushed` (since review 4, L1),
    `this run signed a tag but pushed nothing; ...` or `the push failed; ...`.
49. **The Host source archive has two names (open; found 2026-12-11 reading the product repo,
    nothing changed there).** The product repo's tag build archives the Host source as
    `pyrovision-X.Y.Z-source.tar.gz` (`scripts/public-export.py archive`, `.gitea/workflows/release.yml`
    lines 94-97, on its main). This draft's
    `release.json` plans `pyrovision-source-X.Y.Z.tar.gz` as its one `source-bundle`
    (`make-release-json.py`, the file table). Publish puts on the release page exactly the
    files `release.json` names (`tools/github-release.sh`, `tools/check-files.py`), nothing
    more. The Windows setup's "Get source" opens the engine's GPL Corresponding Source on the
    release page of its build (the product repo's `docs/release.md`, "Windows GPL source
    bundle"), so the sharper gap is the engine source bundle named last below; the Host source
    archive must also come in through `release.json` under one agreed name, or the page has
    none. The same holds for the Host licence file
    (product repo: `pyrovision-host-X.Y.Z-LICENSE.txt`; here: `Pyrovision-Host-LICENSE.txt`)
    and the engine source bundle (`pyrovision-engine-<engine version>-source.tar.zst`), which
    has no kind in the file table here. Decide one name for each and change the other side.

## B. Changes to the sketch, made here

6. **Draft, then publish.** The sketch made the release with its files in one call. With
   immutable releases, a half-uploaded published release can never be fixed. Here the release
   is a draft until every file reads back with the right name, size and digest (design section 6).
7. **Publish order**: a check that R2's channel file is older than this release (writes
   nothing), R2 files, release page, branch `updates`, R2 update files, R2 archive copy. The
   design (4.4 "Upload order") asks for the files first, then the manifest on both origins,
   then the archive; this keeps that. Branch `updates` comes before R2's copy since review 3
   (M3): with the opposite order an abandoned publish could leave R2 a step ahead, and every
   later version then stopped at R2 after its immutable page was out (shown with the
   stand-ins). Each step compares with what is already there; a re-run after a partial publish
   changes nothing already done (tested).
8. **The tag of the release page** points at `updates` as it was **before** this release's
   commit (the release is made before the update files are committed). Proposal: keep; the tag
   carries nothing the app reads.
9. **No build attestations** (dropped from the sketch): they need `attestations: write` and
   `id-token: write` in the build, and nothing reads them yet.
10. **OIDC claims job** added (test 8 needs the subject before Azure exists); it runs only while
    `PV_SHOW_OIDC_CLAIMS` is `1`.
11. **Variables with production defaults** (`SOURCE_REPO`, `PKG_BASE`, `RELEASE_NAMESPACE`,
    `RELEASE_TARGET`, R2): the same files run on the rehearsal repos. An admin can change a
    variable without a pull request; the namespace is the risky one. Proposal: after the
    rehearsal, write the production values as constants in the files. `PV_STUB_PAYLOAD` is off
    unless set to `1`, and a stub under the production namespace is refused by the build, the
    writer, the checker, `release-sign.sh` and publish (review H2); the stub's notes start with
    "PYROVISION STUB PAYLOAD", so the mark is inside the bytes you sign. Not only an admin: the
    bot's token may change the OIDC subject template too (item 34).
12. **`tools/github-release.sh`** is new (the release step had to be testable). It lists at most
    100 releases when it looks for a draft; past that it would make a second draft.
13. **deb and rpm** are public-channel only: a drop's version needs `~`, not allowed in a file name
    here. **AppImage** is not a kind in the design; not listed.
14. **`root_version`** is the highest `root/N.json` on `updates`, or 1 with a warning when there
    is none. The root files are not made by this pipeline.
15. **`revoked`** is carried forward from the last release of the channel; nothing here adds to it.

## C. Not proven by the local tests (the rehearsal or a real run must show them)

16. actionlint and shellcheck are not installed on the PC that wrote this: the workflows passed a
    YAML parse (a small reader of their own, the same result as PyYAML where it is installed), `bash -n` on every `run:` block and a rules test (`tests/test_workflows.py`); the
    scripts passed `bash -n` and the end-to-end tests.
17. Points GitHub's pages leave open, now rehearsal checks, each with its own test (review 2):
    whether re-running an approved publish asks for approval again, and whether a build re-run
    can overwrite or add artifacts (test 22; publish checks every byte against your signature
    either way); whether the run's read-only token can read the subject template setting
    (test 23); how soon a published release counts as immutable (test 24;
    `tools/github-release.sh` waits up to 60 seconds, then fails, and a repeat of the same
    publish only waits again). Also the format of a run's `path` field (test 11 step 6;
    `.github/workflows/build.yml@refs/heads/main` assumed, the plain path accepted).
18. `jsign --storetype TRUSTEDSIGNING --storepass env:AZ_TOKEN` (the `env:` form) and the Azure
    token audience `https://codesigning.azure.net`: from jsign's docs, not run.
19. The stub MSI made with `wixl` (apt `msitools`): not run here; if it fails the job writes a
    text stand-in with a warning, and test 12 cannot run.
20. The runner's Python (3.12 on ubuntu-24.04): the tests pass on 3.12 and 3.14 here.
21. Reading the R2 copy back is done through the S3 API, not the public address the app uses.
22. **No program made by the build runs on GitHub (review M1).** The plan had publish run the
    build's `pv-release-verify` (the design's check M16, the Host's own reader). A program the
    build made could write the summary you read, or annotations on it, and the publish job
    holds the write rights; a job of its own with no permissions still writes on the same run
    page, and cannot download another run's files. So publish runs only this repo's tools
    (`check-files.py`, `summary.py`), and M16 runs on your PC: `release-sign.sh` with
    `PV_RELEASE_VERIFY` set to a `pv-release-verify` you built. Proposal: make that variable
    required once the Host's build makes the program.
23. `persist-credentials: true` only on publish's `updates` checkout (the push needs it).
24. The archive copy is on R2 only; with R2 unset (a rehearsal) the publish skips all R2 steps
    with a warning.
25. `allowed_signers` on `updates` (for the app) is not written by this pipeline; the release page
    attaches the main branch's copy.
28. Not tested here: the runner's file modes; whether the built-in token with `actions: read`
    can read the subject template (`gh api .../oidc/customization/sub`; if not, the claims job
    and daily fail closed: REHEARSAL.md test 23).
29. **Recovery after a half publish (review L3; changed in review 3, M3).** The next `seq` is
    read from `updates` only, and since review 3 R2's channel file is written after `updates`,
    so R2 is never ahead. Run with the stand-ins for every write step
    (`test_half_publish_never_blocks_the_next_version`): stopped before or at the commit on
    `updates`, the same publish finishes within 72 hours; after that the version is used up
    once anything of it is on R2 or its page is out (write-once), and the next version publishes
    normally. Stopped after that commit, the same publish finishes at any age while the build's
    files are kept (3 days); else the next version repairs R2's channel file and only the half
    version's archive copy stays missing. Before the first write, publish compares R2's channel
    file with the new release and stops on a conflict (`test_publish_stops_before_its_first_write_when_r2_is_ahead`).
    Not shown on a real bucket. A used-up version's draft or published page stays; the next
    release takes the next number (as for a wrong tag).
    Since review 4 (M1), a publish that stopped after the `updates` commit is finished at any
    age with `publish.yml` input `finish_r2` (no build files, the same phone tap; the daily
    check names it; `test_finish_r2_after_a_publish_that_stopped_after_its_commit`).
    **The seq rule (review 4, part A; replaces the old "same seq twice" point).** The design asks
    for never two signatures under one seq (release-json.md 4.4, "Next seq"). Review 4 showed it
    happens more often than this item said: any second build of the same tag inside 72 hours,
    or a next version after a signed release that never reached `updates`, gets the same seq.
    Now: `release-sign.sh` keeps a log (`~/.local/state/pyrovision/signed.log`, `PV_SIGN_LOG`),
    writes the line before the key is touched, and refuses a second, different file for a seq
    in it, naming the `seq_after` to build with; `build.yml` takes `seq_after`; publish accepts a
    gap of up to 1000, so a signed, unpublished seq is skipped for good
    (`test_abandoned_signed_release_is_not_publishable`, `tests/test_release_json.py` test_next).
    What is left, said plainly:
    - **A lost log, or a second PC.** The rule lives in one file on one PC. Lost, the script
      says `no sign log at ... yet` and refuses nothing; signing on two PCs gives two logs that
      do not see each other. Then two signed files can share a seq again. Your part: one signing
      PC, its log kept with your backups, and after a loss a build with `seq_after` well above
      what you may have signed (README.md "The seq rule").
    - **A signed file that was never published** stays valid for the app until a higher seq is
      published (the 72 hours bind publish, not the app). A Host below that seq can be handed it
      by whoever controls an origin, and it is a release you signed and built, not foreign code.
      Publish soon after you sign.
    - **Two files under one seq anyway** (a lost log): a Host that sees both from the two
      origins stops with "two manifests" until a higher seq is published.
    - **A program running as you** can edit or delete the log (item 40).
    Closing it fully means a seq log the owner's PC does not hold alone (the sign box of the
    later plan, design R2.38). **Your decision** (table F): accept the rule above for now.
30. **Low findings.** Fixed: L1/L2 (`release-cut.sh` and `release-sign.sh` have no production
    defaults and fail when a variable is unset; the history check is skipped only with
    `PV_CHECK_HISTORY=skip`), L4, L5, L7, L8, L10 (README, REHEARSAL), L11. Left as they are: L6 the bot can switch `daily.yml` off and delete logs
    (README says so: the daily check is no control against the bot); L9 the release page
    attaches `allowed_signers` from the same page, which proves nothing alone (the page notes
    say so). The review's M5 (tests that must fail on GitHub, a full publish with every rule
    on, a drop) is REHEARSAL.md tests 13-20.
35. **Review 2, mediums (all fixed).**
    M-a: `release-cut.sh` now runs every check that can fail before the key
    (`make-release-json.py check-snapshot`: the verifier's own VERSION and `engine/UPSTREAM`
    rules, the snapshot subject, the notes, the signing key in `allowed_signers`; the remote;
    the history check); a check after the signature leaves no tag (since review 3 the tag
    lives only in the run's temporary folder, item 41). REHEARSAL.md
    test 20 makes the 0.0.3 snapshot first, and "If a test goes wrong" says how to remove a
    wrong tag (local; pushed, rehearsal only) and the production rule (never moved or deleted).
    M-b: tests 18 and 19 use builds B and C (since review 4: B, C refused at signing, and D), both made within the 72 hours they need; test
    19's message is the one `check-files.py` prints. Every message REHEARSAL.md quotes is
    checked by `tests/test_pipeline.py` test_rehearsal_quotes against what the tools and the
    workflow steps print (GitHub's, Cloudflare's and ssh's own words are a short named list).
    M-c: retention 7 days for the signing job's inputs (since 2026-12-11 nothing waits there;
    kept, item 37), 1 day for the code-signed files, 3
    days for `files` and `release` (README.md "Time limits").
    M-d: everything the two local scripts print from a commit, tag, file name, URL or
    `release.json` goes through `tools/safe-text.py` (control and non-ASCII characters shown
    as `<U+XXXX>`, long lines cut); the snapshot repo must have the remote `github` equal to
    `PV_SOURCE_REMOTE`, and its head must be a snapshot commit of that version.
    M-e: R2 is rehearsed (REHEARSAL.md S14 and tests 21, 18) in the staging Cloudflare account
    (task R1.42), and tested here with the stand-in (`test_r2_paths_and_daily_r2_check`).
36. **Review 2, lows.**
    L1 fixed: a `.` or `..` path segment is refused in `page_url` (in `validate()` too: a
    departure from the first round's "no new rules in validate()", because the Host's URL
    parser resolves them and the writer never writes one) and in every file URL. Compared with
    the Rust code path by path (release_manifest.rs, update_check.rs `checked_url`):
    | Path | Host (Rust) | Here | Here vs Host |
    |---|---|---|---|
    | `page_url` | https, no user or port, host `github.com` (lowercased), no space, control or `\`, at most 2048; after resolving `.`/`..`, the path starts `/<owner>/` | https, host exactly `github.com`, owner then at least one more segment, no empty, `.` or `..` segment, no query, fragment or `%` | stricter |
    | file URL, R2 | the same parse, and the parsed text equal to the input (normal form), no query or fragment; segments `releases/<version>/<name>` or `source/<name>` | the same segments; no user, port, query, fragment, `%`, `.` or `..` | equal or stricter |
    | file URL, GitHub (public only) | segments `<owner>/<repo>/releases/download/<valid name>/<name>` | the same, with the same name rule | equal |
    | `targets.github_repo` | `pyrovision` or `pyrovision-testers` | the pins' list (the same two in production) | equal |
    L2 fixed: the workflows' jobs run from the YAML in the tests (`tests/wfrun.py`: every `run:`
    block, `env:` value and `if:`; only checkout, the artifact actions, azure/login and the
    stub MSI step, which needs sudo, are stood in for). The text-only checks were removed; two
    checks that read the files' settings stay (`test_workflows.py`). Not runnable here:
    GitHub's own rules (environments, approvals, rulesets, tokens): the rehearsal.
    L3 fixed: the sign log is written right after signing, before the check (since review 4: before the key is touched, item 29); one line just
    above the PIN prompt recaps channel, version, seq, namespace, stub and the hash.
    L4 left, said here: release tags made with `RELEASE_TARGET=main` (test 4's fallback) keep
    the workflow files of that commit, and GitHub can start a workflow at a tag. Harmless: both
    environments take only `main`, and build and publish refuse any other ref in their first
    step.
    L5 fixed: test 24 (above, 17). L6 fixed: REHEARSAL.md test 6 step 4 tries both writes
    through the API. L7: item 26.
    Correction (review 3, L6): "in `validate()` too" holds for a literal `.` or `..` segment
    only. `validate()` lets `%2e%2e`, `//`, an upper-case host and a trailing-dot host through;
    `check_pins` refuses each of them and is equal to or stricter than the Host, and publish
    always runs it. Harmless; the docstring now says so.
37. **Waiting limits not found in GitHub's pages.** No page names how long a job may wait for a
    required reviewer (the 30 days on the pages are the wait timer's maximum, another setting).
    Since 2026-12-11 only publish waits (no reviewer on `sign`), and its 72 hours come first. (It
    said: if GitHub ends a waiting job sooner than the 7 days the inputs are kept, the build fails
    and nothing is published; build again.) The signing job's inputs are still kept 7 days:
    nothing in them is code-signed, so the longer time costs nothing. The retention of artifacts is from GitHub's
    `retention-days` setting; a repository or organisation maximum below it would shorten it.
38. **R2 points the stand-in cannot show** (REHEARSAL.md tests 21 and 18): what reading a
    missing object returns with a token limited to one bucket (`r2-upload.sh` treats only
    NoSuchKey or 404 as "missing" and stops on anything else, for example AccessDenied); that
    the `aws` command is on the runner image; what the bucket's public address answers for a
    missing root file (daily wants 404).
39. **Review 3, the rest.**
    M1 fixed: REHEARSAL.md has "The path without Azure" and a set-up step V (0.0.2 snapshot,
    tag, build A) before test 12; test 17 said what build B is without Azure (since 2026-12-11 build B is its own step B). M4 fixed: test 22
    step 2 names the red run (`0.0.1 is not above 0.0.1, published on public`) and what it
    proves. L3 fixed: the recovery asks the remote (`git ls-remote`); the push is `--atomic`.
    L4 fixed: `tests/wfrun.py` gives a job only the needs it declares, orders jobs from
    `needs:` and stops on an unknown name or a cycle; `!` binds tighter than `==` (the order of
    GitHub's operator table; its page states no precedence in words) and values of two types
    compare as numbers (GitHub's expressions page). The review's two `needs` mutations now fail
    the suite. Whether GitHub refuses a workflow whose `needs` names no job was not found on
    GitHub's pages; the runner refuses it either way. L5 fixed: quotes in the numbered steps that
    read as a message (words, a colon) are checked too. L7 fixed (GitHub's concurrency docs: the
    default `queue: single` keeps one waiting run; a third start cancels the waiting one; `queue:
    max` would keep up to 100): publish.yml's comment and README.md say so. Not switched on:
    one publish at a time is the intent anyway. L8 fixed: "Before you start" lists python3, the
    Windows PC, the FIDO2 PIN, and defines `BOT` and `RUN`; test 2 step 1 says an empty ENV_ID
    proves nothing. L9 fixed: test 21 says the daily run is red until test 18. L10: item 26.
    Unconfirmed, left for the rehearsal: whether the organisation's "require approval" of
    fine-grained tokens, switched on after S8, leaves the S8 tokens pending (REHEARSAL.md S8
    says where to approve); whether GitHub's web pages can delete a tag at all (test 11 step 3
    says to report it; an API `DELETE git/refs/tags/v0.0.1` with a token that may write
    contents would settle it, and no token of the rehearsal holds that right outside a run);
    whether GitHub ends a job that waits for a reviewer before 7 days (37; moot for `sign` since
    2026-12-11).
    Time: REHEARSAL.md now estimates 8 to 11 hours (7 to 9 without Azure) in four sittings,
    from counts (about 13 builds, 8 publishes, 25 settings; since review 4, 14 and 9; since
    2026-12-11, 13 builds: test 17's rejected build is gone), says where each sitting can end,
    and marks the tests needed for the decision to adopt the path.

Added after the fourth review:

42. **Your PC, the environment (review 4, L4).** Both local scripts start with `bash -p` and
    run again under `env -i` with a fixed list (README.md "What your PC trusts"); Python runs
    with `-I`. Tested: `BASH_ENV`, `ENV`, a `PYTHONPATH` with a `sitecustomize`, `GIT_*` and a
    `PATH` with look-alike programs reach nothing (`test_cut_and_sign_run_in_a_clean_environment`).
    Left: started as `bash local/release-cut.sh` instead of by path, bash reads `BASH_ENV` once
    before the script (bash's own rule); the scripts then use `/usr/bin/python3` whatever
    Python the shell had (the suite runs the scripts on that Python only). ssh-keygen gets no
    `SSH_*` variable, so the YubiKey is reached through ssh-keygen's built-in FIDO support: the
    rehearsal (tests 3 and R4) is the first run with the real key.
43. **The tagger in public tags (review 4, L2). DECIDED 2026-12-11: `Pyrovision`
    `<release@pyrovision.app>`.** `release-cut.sh` no longer takes the snapshot repo's user
    name and e-mail: `PV_TAG_NAME` and `PV_TAG_EMAIL` are required (it still refuses to run
    when either is unset, and holds no default), limited to a plain name and a `release@`,
    `noreply@` or `no-reply@` address (`release@` added for this decision), shown before the
    PIN, and the tag date is in UTC. A personal name that is plain letters still passes the name
    rule: the script cannot tell a company name from a person's. Your part: set them once, in
    the shell profile of the signing PC, to these two values. **Before the first public tag,
    `release@pyrovision.app` must exist or forward somewhere you read**: it is in every tag for
    good, and people may write to it.
44. **Rehearsal checks added in review 4.** (a) Does "Re-run all jobs" of an approved publish
    ask for approval again? Test 22 step 1 already asks; the answer matters most for
    `finish_r2` and the publish job, which write: if no approval is asked, anyone who can
    re-run (the bot, "Actions: write") repeats a write you approved once. Every write step
    first checks what is there, so a repeat changes nothing; report it either way. Only the
    re-run of a normal publish is rehearsed (test 22 step 1); a re-run of a `finish_r2` run
    goes through the same environment `publish` and is assumed to behave the same. (b) Does
    `sig_b64` show in the public run logs (the run's inputs, the `run-name`)? The repos are
    public, so yes is likely. It does not matter for a release that is published (the
    signature goes on the page anyway); for one that is rejected or abandoned, it hands
    anyone the signature over a `release.json` they can also download (the `release`
    artifact is public for 3 days): the case of item 29, a release you signed that was never
    published, served by whoever controls an origin. REHEARSAL.md test 22 step 3 opens a publish run as a
    signed-out visitor and looks for the base64 line. Proposal if it shows: none needed beyond
    item 29; a rejected release should be followed by a higher seq soon.
45. **Left from review 5, the last review of this draft (none of it stops the rehearsal; fix
    before a real release).** The sequences behind each point are in the reviewer's notes,
    kept outside this repo with the other review notes.
    - **Medium: the advice after a refused signature leads nowhere. FIXED (round 5).** It
      advised `seq_after` = the highest seq in the sign log, not the refused one, and nothing
      was asked between the "SIGNING" line and the log write. Now it advises the refused seq
      (or, when the seqs right above it are in the log too, the first number whose next seq is
      free, so one build is enough), and it asks `[y/N]` (default no) on the terminal after the
      "SIGNING" line, before the log line. Tests: the reviewer's sequence
      (`test_sign_advice_names_the_refused_seq`) and `test_sign_asks_before_the_log_line`.
    - **The hardware key in the stripped environment is unproven.** Read from the OpenSSH
      sources it works from a real terminal: with `DISPLAY` and `WAYLAND_DISPLAY` removed, the
      PIN is asked on the terminal. Without a terminal (an agent's shell, a launcher) the PIN
      is read from the script's input, which is `release.json`: the signing fails and it may
      cost one PIN try on the key (unconfirmed). REHEARSAL.md set-up step S10 now has a probe
      to run first. **FIXED (round 5):** `release-sign.sh` refuses to start unless it can open
      `/dev/tty`, before anything is written, and reads its question's answer there. It has
      closing lines: the key did not sign (no `.sig`; the log line stays; sign the same file
      again, or build with `seq_after` for another), and the signature does not verify (a
      signature was made). No switch skips the terminal: the tests run the script in a
      pseudo-terminal made the controlling terminal of a new session
      (`test_sign_refuses_without_a_terminal`, `test_sign_closing_line_when_the_key_fails`).
      Still unproven: the real key in the stripped environment (the S10 probe).
    - **`finish_r2`:** (a) someone who can push to branch `updates` (not the bot's token) could
      get a signed but abandoned file finished on R2; README "Time limits" should tell you to
      compare the 12 characters shown in the approval with the release you mean. (b) The
      summary you approve is not tied to the hash that the job then copies, and the checks
      that run after the approval have no test. (c) The daily check says "behind" also for a
      failed download and for a missing `.sig`. (d) A missing archive copy on R2 stays green.
    - **Tests:** four of the reviewer's five deliberate breakages in `finish_r2` and the sign
      log were not caught by the suite. **The two sign-log ones are caught since round 5** (log
      written after the touch; the same file refused after a failed touch), by
      `test_sign_closing_line_when_the_key_fails`. The two in `finish_r2` (b) are still open.
    - **Text: FIXED (round 5)**: test 18's opening line no longer says test 19 publishes B.

Added in round 5 (your decisions of 2026-12-11):

46. **What keeps the Azure signing to tags you signed, with no reviewer on `sign`.** Before,
    your tap on `sign` was a second guard; now these alone hold:
    - The environment's branch rule (`main` only): only a run on `main` gets into `sign`, so
      only `main`'s workflow files run with the Azure identity, and they change only through a
      pull request you merge (no bypass). REHEARSAL.md test 10 (a run off `main`, on GitHub).
      **A run at a tag ref** of this repo runs that tag's own copy of `build.yml`, not
      `main`'s: the release tags point at `updates`, which holds no workflow, unless
      `RELEASE_TARGET=main` (OPEN 36, L4), and then the tag holds an older reviewed copy with
      its own checks. The rule is matched against the run's `GITHUB_REF` (GitHub's environments
      page), so a branch rule `main` should not match `refs/tags/...`; that page does not name
      the case, and it is **not tested** (neither on GitHub nor here: the local test runs
      `main`'s file with a tag ref only).
    - In `main`'s `build.yml`: the job "Windows files signed through Azure" runs only when
      `github.ref` is `refs/heads/main` and the tag check (job "tag signature", no secrets)
      succeeded: tag signature against `allowed_signers` on `main` as it is now, tag on the
      source repo's `main`, version above every published channel, tag signed at most 7 days
      ago (decision A of 2026-12-11, item 48 (a)). Its `if:` starts with `!cancelled()`, so
      `needs:` alone would not gate it: the `verify-tag` success in the `if:` is the gate, and
      it must be kept when the real build jobs replace the stub (a static test,
      `test_every_signing_job_waits_for_the_tag_gate`, checks it for every job of `sign` and
      `sign-apk`). REHEARSAL.md test 14; locally
      `test_no_azure_signing_without_a_signed_tag_on_main` (an unsigned tag, a run off `main`
      and a run at a tag ref, with the Azure variables set: the job stays skipped).
    - **Re-runs.** GitHub's re-run page: a re-run keeps the original run's `GITHUB_SHA` and
      `GITHUB_REF`, is possible up to 30 days after the run, and uses the privileges of the
      actor who started it; it does not say which copy of the workflow file runs, nor whether
      environment rules apply again. It also says that "Re-run failed jobs" and a re-run of one
      job re-run that job and the jobs that depend on it, and that the jobs left out keep their
      outputs from the earlier attempt; `github.run_attempt` starts at 1 and grows with each
      re-run (docs.github.com, "Re-running workflows and jobs" and "Contexts reference", read
      2026-12-11). So the tag check runs again only in "Re-run all jobs" (or when the tag check
      itself failed, for "Re-run failed jobs"); a re-run of one job, or of a failed signing job,
      would carry its old success. **FIXED 2026-12-11 (review 7 M1):** the tag check writes
      its attempt (`attempt` output), and the stub/build job, `sign-windows`, `sign-apk` and
      "release.json" run only when it equals their own `github.run_attempt`. Outcomes: "Re-run
      all jobs" re-reads branch `updates` and `main`'s `allowed_signers`, so it passes only
      while the release is unpublished and the tag is at most 7 days old (REHEARSAL.md test 22
      step 2); "Re-run failed jobs" after a failed tag check is the same; "Re-run failed jobs"
      after a failed build or signing job, and `gh run rerun --job` on any job but the tag
      check, skip every job after the tag check (sign nothing; use "Re-run all jobs", itself
      unconfirmed: whether a second upload of the same artifact names in one run works is not
      in GitHub's docs, REHEARSAL.md test 22 step 5 checks it). Local
      tests `test_the_gate_counts_only_in_its_own_attempt` and
      `test_a_re_run_of_some_jobs_signs_nothing_on_the_old_tag_check`. That a re-run job sees
      the new attempt while the kept output holds the old one is read from the docs, not
      seen: REHEARSAL.md test 22 steps 2a and 4 check it on GitHub. Whether "Re-run failed
      jobs" counts cancelled jobs is not stated; with the attempt check it does not matter
      for signing. Re-runs of runs made before this check existed (or before any later fix)
      still run the old run's checks: delete the build runs of the last 30 days after such a
      change.
    - **Superseded by decision A of 2026-12-11:** the bot's token could start a build of any
      tag you ever signed. Now only a tag above the published version and signed in the last
      7 days gets past the tag check (REHEARSAL.md test 14b). Within that window, the bot can
      still build a tag you just signed again (each build signs again and uses Azure quota).
    - The job "OIDC claims" (test 8) also runs in `sign` with no tag check, by design, while
      `PV_SHOW_OIDC_CLAIMS` is `1`; it only prints the claims. Delete that variable after test 8
      (README.md says so); with no reviewer, nothing else stops a bot-started run of it. It and
      the probe `sign-apk-probe` (tests 10, 10c, 25) are the two jobs of a signing environment
      that do not wait for the tag check: test 10 needs to see the environment itself refuse a
      run off `main`. Neither signs anything; `sign-apk-probe` still needs your tap.
47. **The Android keys. DECIDED 2026-12-11: (a), environment `sign-apk` with you as
    reviewer.** No signed APK exists without your tap. Built: job `sign-apk` ("Android files
    signed (waits for your approval)") in environment `sign-apk` (you as required reviewer,
    prevent self-review, `main` only; the Play upload key and the app key are its secrets
    and nowhere else: `APK_APP_KEYSTORE`, `APK_APP_PASSWORD`, `APK_UPLOAD_KEYSTORE`,
    `APK_UPLOAD_PASSWORD`). It runs after the tag check, only on `main`, only when the build
    carries an APK, and only while the repository variable `PV_SIGN_APK` is `1` (as the Azure
    variables, so that a stub round needs no tap); the signed APK's SHA-256 enters
    `release.json` as every other file's. Outside a stub round an unsigned APK stops the
    build. While the job waits for your tap, the 1-day `win-signed` artifact runs out: with
    the Windows files signed, tap within a day (README.md, "Time limits"); without them the
    unsigned APK is kept 7 days. The tag check is not repeated after your tap: a key retired
    or a version published while the job waits does not stop this run's APK signing (publish
    still checks your signature on `release.json` against `main`'s list as it is then). A
    re-run of `sign-apk` alone (or of failed jobs after it failed) skips it, since the tag
    check did not run in that attempt (item 46, "Re-runs"); whether GitHub asks for your tap
    again in a "Re-run all jobs" after you approved once is unconfirmed (review 7 L4; test 22
    step 1 asks it for `publish`, step 5 for `sign-apk`). REHEARSAL.md S16 and test 25, locally
    `test_sign_apk_runs_after_the_gate_on_main_only` (a stand-in apksigner) and
    `test_apk_signing_with_the_real_sdk` (the SDK's tools and a throwaway key, where this PC
    has them). Not tested anywhere: the `.aab` branch (jarsigner, the upload key; the stub
    makes no `.aab`), and the real build's APK. The options were: (a) a separate environment `sign-apk` with you as reviewer (one more tap, only
    for releases with an APK); (b) in `sign`, as with Azure (a signed APK after the tag alone);
    (c) sign the APK in publish, after your approval (the signed bytes then differ from those
    the build hashed: `release.json` would have to be written after that).

## D. Fallbacks the plan does not name (proposals, for REHEARSAL.md)

- Test 3 fails (tag signing with the sk key): a separate touch-only key for tags, the PIN key for
  `release.json` only. That would reopen decision 3 (one key for both, item 40).
- Test 10 fails (environment branch rule): stop before Azure. With no reviewer on `sign`
  (item 31), the branch rule is what keeps the Azure identity to `main`'s reviewed files; the
  in-file `github.ref == 'refs/heads/main'` checks protect only within a file that is already
  reviewed. Set no Azure variable and no secret in `sign` until it is solved (a reviewer on
  `sign` would be the fallback); report it to the owner.
- Test 9 fails (fork pull requests): "require approval for all outside collaborators", or Actions
  off for pull requests in the org settings.
- Test 6 fails (token can push): a ruleset on `updates` that only the built-in token's app may
  push to, if GitHub offers it; else the Actions token is only made on the day of a release.
- Test 7 fails (download another run with the built-in token): `gh run download` with the same
  token; else a read-only fine-grained token as a secret of `publish`.
- Test 2 fails (prevent self-review): turn it off; you stay the only reviewer and the bot's tokens
  have no Deployments right.
- Test 11 fails (immutable releases not available): `daily.yml` already fails on any change of a
  page's files.
- Test 12 fails (jsign with Azure): Microsoft's signtool with the Artifact Signing client on a
  `windows-2025` runner.
- Test 23 fails (the run's token cannot read the subject template setting): give the claims
  job and daily the right GitHub names for it, if one exists; else the agent reads it each day
  with the bot's token, and the claims job's verdict is checked by hand before the Azure entry.
- Test 24 fails (never immutable within 60 seconds): a longer wait (`PV_IMMUTABLE_WAIT`), and
  daily already fails on a page that is not immutable.
- Tests 21/18 fail on reading a missing object (AccessDenied with a one-bucket token): a token
  for all buckets of the staging account, or a read that lists the key first; never treat
  AccessDenied as "missing".

## E. Draft repo

26. The first commits in this local draft carry the git identity configured in its
    `.git/config` (a personal name and e-mail); the commits from the second fix round on carry
    a neutral one (`Pyrovision draft <draft@invalid>`, set for each commit, the config left as
    it is). Every commit before the third fix round also carries this PC's time zone (`-0500`)
    in its dates; from that round on they are in UTC. Re-author them all (or start a fresh
    history) with the public identity and UTC dates before anything is pushed. Every commit message also carries a link to the agent session that
    made it: it goes public with the repo unless removed.
    The simplest way, on the PC, when you start the rehearsal (it makes a new folder with one
    commit and leaves this one as it is):
    ```
    mkdir ~/Work/pyrovision-releases && cd ~/Work/pyrovision-releases
    git -C ~/Work/pyrovision-releases-draft archive HEAD | tar -x
    git init -b main
    git add -A
    TZ=UTC git -c user.name='<public name>' -c user.email='<public address>' commit -m 'Release tools and workflows'
    ```
27. `tools/release-verify-tag.py` is a copy; when the source changes, copy it again and update the
    commit noted in README.md and in the first tools commit.

48. **Left from review 6, the review after your decisions of 2026-12-11 (no reviewer on
    `sign`, one key). None of it stops the rehearsal; (a) and (c) are for before a real
    release, (b) is a rehearsal test to run before the first sitting.**
    - **(a) FIXED 2026-12-11 (decision A). Medium: any tag you ever signed can be built and
      code-signed again.** The tag check
      accepts every tag that carries a good signature. The check "this version is above the
      published one" runs later, after the Windows signing. So whoever holds the bot's token
      can start a build of an old signed tag and get a freshly company-signed installer of an
      old version (with its old bugs). It cannot reach the update channel or the release page.
      Fix: move the version check, and a limit on the tag's age, into the tag check, before
      anything is signed. Done: `make-release-json.py check-fresh` in the job "tag signature".
      "Newer" is checked against branch `updates` as it is when the job runs: the tag's
      versionCode must be above every published channel's, so a re-run of a build whose
      release did not reach `updates` passes, and an old or published version does not (a
      publish that stopped halfway is finished from the build's artifacts or `updates`, never
      by a new build). The age: the tagger date inside the signed tag object, at most 7 days
      old and at most 10 minutes ahead of the runner's clock. There is no override: the only
      input you sign before the signing jobs is the tag itself (`release.json` is signed after
      the build, a variable is unsigned), so an override would need a new signature, which
      costs the same as cutting the next version. Tests `test_an_old_signed_tag_never_reaches_a_signing_job`,
      `test_a_tag_signed_more_than_seven_days_ago_is_not_built`; REHEARSAL.md test 14b.
    - **(b) Medium: a tag that carries its own workflow file.** The releases repo does not
      limit who creates tags, and the bot account can push. A run started on a tag uses the
      tag's own copy of `build.yml`, where the in-file checks can be edited away; only the
      rule on environment `sign` (limited to `main`) then stands in the way. Whether that rule
      tells a tag named `main` from the branch is unproven: REHEARSAL.md test 10c finds out.
      Set no Azure variable until it passes. If GitHub lets you limit tag creation without
      breaking the publish job's release tag (test 4), do that as well.
    - **(c) CONFIRMED and FIXED 2026-12-11. Medium: a retired key kept working in re-runs.**
      From the files: `actions/checkout` with no `ref` checks out `GITHUB_SHA`, and the tag
      check read `allowed_signers` from that checkout; GitHub's re-run page says a re-run
      keeps the original run's `GITHUB_SHA`. So the list was the one at the run's commit,
      whichever copy of the workflow file runs. The same held for publish ("Re-run failed
      jobs" after job check passed re-runs job publish alone). Now `tools/main-signers.sh`
      fetches `main` as it is now, refuses unless the run's commit is on it (an ancestor of
      its head), and reads `allowed_signers` from there: in the tag check, in publish's check
      and publish jobs (and the copy on the release page), and in both finish-R2 jobs. Test
      `test_a_retired_key_stops_at_once_in_re_runs` (build, publish, a commit off `main`).
      Review 7 M1 found the fix held for the build only in "Re-run all jobs": a re-run of
      single jobs kept the tag check's old success, so a retired key's tag could still be
      built and code-signed; fixed by the attempt check in item 46, "Re-runs";
      the finish-R2 jobs have no test of their own. Left: re-runs of runs made before this
      fix run the old checks (delete the build and publish runs of the last 30 days after you
      retire a key); the run's own `tools/` code is still read at its commit; `daily.yml`
      reads its checkout (a schedule runs `main`'s head; a re-run of it writes nothing).
    - **Low:** the Ctrl-C message of `release-sign.sh` can say that no signature was written
      when one was; the seq advice ignores the published seq (it can take two builds, only
      when the sign log has a gap); the tagger rule accepts `release@` at any domain. Fixed
      2026-12-11: README's first table names what the bot can redo, and test 22 step 2 says
      what a re-run does.
    - **(d) Left from review 7 (2026-12-11), unconfirmed, nothing changed for them.**
      L1: `sign-apk` has "prevent self-review"; if you start or re-run a build with an APK
      yourself, GitHub may count you as its initiator and refuse your own tap (the docs say
      "users who initiate a deployment"; whether a re-runner counts is not stated). Until test
      2 or 25 shows it, let the bot start and re-run builds with an APK. L4: whether a re-run
      asks again for approval of `sign-apk` (or `publish`) after one tap is not stated in
      GitHub's docs; test 22 step 1 asks it for `publish`, step 5 for `sign-apk`. The attempt check of item 46 keeps
      a partial re-run of `sign-apk` from signing either way. Also from review 7 (wording
      only, done): `tools/main-signers.sh` runs in publish jobs that hold the R2 secrets too
      (it sends no token), and it writes `main`'s list over the publish checkout's
      `allowed_signers` (a trap only if a later step ever commits from that checkout).

## F. Your open decisions at a glance

Each: what it is, the options, what each costs, the draft's recommendation. Rows marked
DECIDED stay for the record, with the date and what you chose.

| Item | What | Options | Cost | Recommendation |
|---|---|---|---|---|
| 1 | drop tag numbers: the verifier wants `eNN` = the engine release, the design a counter 01..98 | (a) change the design to the engine release; (b) change the verifier | (a) a doc edit, drops named by engine release; (b) a code change in the product repo and a new copy here | (a): the verifier is the tested code, and changing it means a new copy here |
| 4 | the app's four pins (including `GITHUB_RELEASES_API`, M2) | (a) change them in the app release before the first release from here; (b) keep releasing from the old place | (a) one Host release first, users must take it; (b) none of this pipeline is used | (a) |
| 29 | the seq rule's residual (lost log, two PCs, an unpublished signed file) | (a) accept, one signing PC, log in backups; (b) a seq log outside your PC (the sign box) | (a) the residual above; (b) the sign box's build-out | (a) now, (b) with the sign box |
| 31 | a required reviewer on environment `sign` | (a) you as reviewer; (b) none | (a) one more tap per release; (b) a company-signed installer exists after your tag signature alone | (a). **DECIDED 2026-12-11: (b), none** (item 46 says what holds instead; since decision A the tag check also refuses an old or published tag) |
| 32 | "restrict updates" on `updates` if GitHub Actions is not offered as a bypass | (a) a deploy key in `publish` as the bypass; (b) the README rule and the checks alone | (a) breaks plan 4.4 ("no deploy key"), one more key to hold; (b) a merged pull request into `updates` stays possible, caught by the checks | (b), unless test 16 shows the bypass is offered |
| 40 | agents on the PC with the YubiKey | (a) agents as another user or sandboxed before the first real release; (b) as now | (a) a set-up session, agents lose write to this checkout and `~/.ssh`; (b) any agent session can use the key while you touch it, and since item 31's decision one diverted tag touch gives a company-signed installer | (a); open |
| 40 | one release key per YubiKey, or two (tags, `release.json`) | (a) one; (b) two | (a) none; (b) one more key per YubiKey, two `allowed_signers` lines, split variables | (a). **DECIDED 2026-12-11: (a), one key**, kept apart by the namespace |
| 43 | the tagger in public tags | a project name and a role address | the address is public for good | **DECIDED 2026-12-11: `Pyrovision <release@pyrovision.app>`**; the address must exist or forward before the first public tag |
| 47 | the Android keys, with no reviewer on `sign` | (a) environment `sign-apk` with you as reviewer; (b) in `sign`; (c) sign in publish | (a) one more tap for releases with an APK; (b) a signed APK after the tag alone; (c) `release.json` written after publish signs | (a). **DECIDED 2026-12-11: (a)**, `sign-apk` with you as reviewer (item 47) |
| 49 | one name for the Host source archive | (a) the product repo's `pyrovision-X.Y.Z-source.tar.gz`; (b) this draft's `pyrovision-source-X.Y.Z.tar.gz` | (a) a change in `make-release-json.py` here; (b) a change in the product repo's `release.yml` and its docs | (a): the product repo's name is already in its docs and release tests; open |
| 22 | `PV_RELEASE_VERIFY` (the Host's own reader) required in `release-sign.sh` | (a) required once the Host build makes it; (b) optional | (a) one program to build per release; (b) the design's check M16 can be skipped | (a) |

Tasks, not decisions: item 43 (`release@pyrovision.app` exists or forwards before the first
public tag), item 3 (the export script writes 40 hex), item 26 (re-author this
history before a push).
