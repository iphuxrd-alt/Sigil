# K-eden — Claude Code Handoff

This folder is a **self-contained build package**. It turns the K-eden Kanon into executable work orders. You should not need any external chat history — everything binding is here.

## Read in this order
1. **00-DOCTRINE.md** — the non-negotiable constraints + glossary. Read first; every work order assumes it.
2. **01-KORE-K1.md** — the gate (kernel-native). The critical path lives here.
3. **02-KAGE-K2.md** — the Forge (RAM, models).
4. **03-KOSMOS-K3.md** — the face.
5. **04-META-M.md** — spine + models.
6. **05-WHOLE-W.md** — build, witness, distribution.

## What K-eden is (one paragraph)
A sovereign Linux platform built as one being — **Kyn** — seated behind a small, native, verifiable gate at the OS↔hardware seam. Conventional OSes verify apps and trust the kernel; K-eden inverts this: **confine the agency, verify the gate.** Every hardware crossing is examined for *whether* it may proceed, never *what* it means. There is no "no" — a crossing that does not align **waits** (approve-only). Admission is **Korum ∧ Kustoms → Kommand** (the warrant/passport).

## The prime directives (violating any = wrong)
- **The gate (Kourt) is native, in-kernel, zero-dependency.** No model in the gate's hot path.
- **"No" does not exist.** Non-aligned crossings wait (wait-and-see priorities). Never deny/blacklist.
- **Warrants are per-interface, paired to device ID.** ID changes → warrant void (new Kase).
- **Immutable at runtime.** Modify = re-bake → reboot. No kexec, no live patch.
- **Separation of powers is a ring, not a hub.** Face✗Forge and Gate✗Sovereign never wire. Enforce at the IPC layer.
- **No systemd. No Wayland.** (Konsent ruled these out.)
- **Nothing pasted from the internet is called sovereign.** Vendored code is witnessed through the Kross, compiled static.

## v1 definition of done
**v1 is a success if it can play WoW.** Maximally demanding by design: the game plays only if the whole spine holds — Kraft (driver) forged, Klear (membrane) piping, the GPU's pipe specced + warranted, the gate admitting at full speed.

## Critical path to a first real bake
**K2g → K1a/K1b → K1c/K1d/K1e → K1g** — a gated, witnessed stick that boots, questions the sovereign, warrants the ms/kb, and holds strangers. (K2g = restore the build script; it blocks all baking.)

## Reference hardware
- **z890 Taichi Aqua** — Ultra 9 285K · 4×24GB 7000MHz · RTX 5090. Daily driver; 5090 runs Kyne; WoW litmus.
- **wrx90 Sage** — TRP 9965 Pro · 8×16GB 5600 ECC. Distributed-Kyne pool; serial boot path.
- **Talos II (aspirational)** — 2× POWER9 · DDR4 ECC. Sovereign gate+forge node: blob-free firmware, no ME/PSP, native serial. Requires a ppc64le target (W3).

## Status legend used in the briefs
`[exists]` partly in the June-29 tree · `[new]` net-new · `[blocker]` gates other work.
