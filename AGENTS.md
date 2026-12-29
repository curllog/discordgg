# Agent instructions

ClearPath is a Linux desktop GUI that sets up encrypted DNS (`dnscrypt-proxy`) and unblocks chosen domains (`zapret2`) on CachyOS and Arch.

**Read `SPEC.md` fully before writing any code.** It is the source of truth. If this file and `SPEC.md` disagree, follow `SPEC.md` and tell me.

## How to work

- Build one stage at a time, in the order in `SPEC.md` section 14.
- Start with stage 1 (read-only status and diagnosis).
- Before each stage, give me a short plan. After it, stop and wait for my approval.
- Keep changes small. Do not add features that are not in the spec.
- If something is unclear or the spec looks wrong, ask. Do not guess.
- Check the official docs for the pinned version before using a library or tool option.

## Never do this

- Never change DNS, systemd, NetworkManager, nftables, `/etc` or `/opt` on this machine. Test system changes only in a VM.
- Never run `sudo` here. If a command needs it, show it to me and explain why.
- Never run the GUI as root.
- Never add a helper method that runs any command it is given.
- Never put unchecked text into `/opt/zapret2/config`. Root runs that file as a script.
- Never use zapret 1 options or paths, except in the migration code.
- Never commit secrets, public IP addresses or personal logs.

## Code

- Rust for the core and helper, TypeScript for the UI.
- Put parsing, validation and config rendering in `crates/core`, with no system access, so it can be tested safely.
- No `unwrap()` or `expect()` in helper code. Return clear errors.
- TypeScript strict mode. No `any`.
- All text shown to users goes in translation files.

## Before you say a stage is done

Run these and fix every problem:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Also run the UI's type check, lint, tests and build. Add the exact commands here once the UI exists.

Then tell me:

1. What you built
2. Which tests you ran, and their results
3. What you did **not** test
4. Anything that differs from `SPEC.md`

Do not say something works if you have not tested it.