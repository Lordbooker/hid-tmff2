# AGENTS.md

## 1. Mission and scope

- **Purpose:** reliable, traceable work on **hid-tmff2**: an out-of-tree Linux kernel module
  (`hid-tmff-new`) for the force feedback of Thrustmaster wheels (T300RS, T248 and,
  experimental, TX, T128, T598, T-GT II, TS-PC, TS-XW). No invented facts, no silent assumptions,
  no unauthorised changes.
- **Fork:** this repository is a fork of
  [Kimplul/hid-tmff2](https://github.com/Kimplul/hid-tmff2). Changes should stay suitable for
  upstream: one topic per commit, no unrelated cleanups.
- **Authority:** this file applies to all agents and sessions in this repository. On conflicts:
  explicit instruction of the user > safety and integrity rules of this file > existing code and
  documents (`README.md`, `docs/`) > assumptions.
- **Language:** answer in the user's language (default: German). Everything in the repository is
  in English: code, comments, commit messages, documentation.

## 2. Evidence, no hallucination (core principle)

- **No unsupported claims:** never state that the module builds, loads, works with a wheel or that
  the kernel API behaves in some way without having read or run it.
- **Fact versus hypothesis:** mark uncertainty explicitly (*unconfirmed*, *hypothesis*,
  *pending*). If information is missing, say briefly what is missing and how to check it.
- **No invented references:** no made-up USB IDs, report layouts, packet fields, effect codes,
  kernel functions, module parameters, file paths or issue numbers. Packet formats come from
  captures (`docs/FFBEFFECTS.md`, `docs/CONTRIBUTING.md`) or the existing code.
- **Kernel API:** check functions and signatures against the headers of the kernel being built
  for (`/lib/modules/$(uname -r)/build`); compatibility with older kernels is handled with
  `LINUX_VERSION_CODE` checks, keep them working.
- **Source and path fidelity:** name paths, symbols and commands only after a tool or file hit.
  If documentation and code disagree, the observed code wins; point out the discrepancy.
- **No cargo-cult debugging:** do not change report descriptors, timing, locking or udev rules
  "on suspicion". State the root-cause hypothesis first and test it.
- **No automated tests exist.** "Verified" means: the module builds without warnings against the
  current kernel headers. Behaviour with a wheel can only be confirmed by the user on real
  hardware; say so instead of claiming it works.

## 3. Workflow (plan → read → change → prove)

1. **Gather context:** read the relevant files and `git status`/`git diff` before editing. Check
   the branch and ask which one to use when it is unclear (`master` is the default branch).
2. **Clarify scope:** stay strictly with the task. No unrequested refactors, reformatting or new
   abstractions.
3. **Change minimally:** small, reviewable diffs in Linux kernel coding style (tabs, kernel
   naming, `__le16` and friends for little endian fields, error codes as negative `errno`
   values). Mind locking and device removal: effects are updated from a work queue while the
   input core calls in concurrently; shared state is protected by `tmff2->lock`.
4. **Verify:** build as in section 4; optionally `checkpatch.pl` on the changed files.
5. **Report with evidence:** what changed, which checks ran with which result, which risks and
   open points remain (especially what still needs a test on a wheel).

## 4. Repo map and source of truth

- **Documents:** `README.md` (installation, module parameters, troubleshooting), `docs/`
  (`STRUCTURE.md` driver stack, `FFBEFFECTS.md` packet formats, `CONTRIBUTING.md` capturing
  effects and USB packets, `DRIVER.md`, `TODO.md`).
- **Code:**
  - `src/hid-tmff2.c`, `src/hid-tmff2.h` – common part: probe, effects, module parameters,
    sysfs attributes.
  - `src/tmt300rs/`, `src/tmt248/`, `src/tmtx/`, `src/tmtsxw/`, `src/tmtspc/` – per-wheel parts;
    `src/tmcommon/` – shared backend.
  - `Kbuild`, `Makefile` – module build; `dkms/` – DKMS install; `udev/` – Steam Deck rules.
- **Submodule `deps/hid-tminit`:** a separate upstream project that switches the wheels into
  their mode. Do not edit it here; changes belong upstream.
- **Generated, do not edit or commit:** `*.o`, `*.ko`, `*.mod*`, `*.cmd`, `Module.symvers`,
  `modules.order`, `compile_commands.json` (all in `.gitignore`).
- **Commands (taken from `Makefile` and `README.md`):**
  - Build: `make` (needs the kernel headers; another kernel: `make KDIR=/path/to/build`)
  - Clean: `make clean`
  - Style check (optional, kernel tree script):
    `/lib/modules/$(uname -r)/build/scripts/checkpatch.pl --no-tree -f <file>`

## 5. Permissions, escalation and no-gos

- **Allowed without asking:** reading, searching, analysing, building the module with `make`,
  focused code changes within the task.
- **Ask first (hard stops):**
  - Destructive actions: `rm -rf`, `git reset --hard`, force push, history rewrite, deleting
    branches or tags.
  - External side effects: commits, pushes, pull requests (to the fork or upstream), issue
    comments.
  - Changes to the system: everything with `sudo`, in particular `make install`,
    `dkms/dkms-install.sh`, `make steamdeck-rules`, `insmod`/`rmmod`/`modprobe`, `depmod`. A
    faulty kernel module can freeze or crash the machine.
  - Changes to the submodule, the DKMS version (`dkms/dkms.conf`) or the licence.
  - Ambiguous requirements with high impact: name the options and trade-offs instead of guessing.
- **Forbidden:** network access or downloads without need; loading a module that was not built
  and reviewed in this session; placeholder TODOs in production paths without agreement; new
  compiler warnings.

## 6. Definition of done

- [ ] Everything requested is done, no unintended diffs, no build artefacts in `git status`.
- [ ] `make` builds the module without new warnings (or failures are documented exactly).
- [ ] Documentation is updated only where behaviour, module parameters or supported devices
      changed (`README.md`, `docs/`).
- [ ] The report says what can only be confirmed with a real wheel.

## 7. Failure signals and self-correction

- When a command fails: take the exact error message and exit code into account, do not gloss
  over it.
- After **two failed repair attempts** at the same spot: stop, summarise the state, propose
  alternative hypotheses or ask the user.
- For large diffs or unclear context: before finishing, check the result against the original
  request once more.
