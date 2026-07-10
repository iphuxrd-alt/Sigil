# 02 · KAGE (K2) — the Forge · RAM · the models

**Kanto II. The "shipped" Kage — a shell/membrane that loads into RAM. Kompilyna (program), Kompi (server), Kynder (mind). Answers "who/what has access to who/what?" Nothing pasted from the internet is called sovereign; everything is forged here first.**

Constraint reminder: **the system requirement = the minimum to run a 7B** (Kynder). If you can run the Forge, you can be sovereign.

---

### K2g — restore `build-flux-live.sh` on the buildplant `[blocker — do first]`
The bake script is missing. **Nothing can be re-baked until this is restored.** It gates K1g and all ISO work.
- **Acceptance:** a single command on the buildplant produces a witnessed ISO (SHA256SUMS) from the forge-local repo.

### K2a — the Forge shell `[new]`
Filesystem: **squashfs** (read-only, witnessed) + **tmpfs OverlayFS** (ephemeral mutation). Running kode: **bwrap** (unprivileged, user-namespaced) — the caging Kraft wants. **No systemd** in the sandbox.
- **Acceptance:** the Forge mounts RO+overlay, runs a payload under bwrap, and leaves no persistent state on live media.

### K2b — Kompi : the forge server (Kynder 7B) `[new]`
Vendored + witnessed tensor math (read, baked, SHA'd, compiled **static**) — never a runtime dependency. Kompi kodes; integrates cleared payloads (profile-final, package, initramfs). "Works in repo" is not law — **the Forge must ship**.
- **Acceptance:** Kynder-7B runs from a static, witnessed engine; can draft a Kraft driver + Kustoms wrapper and hand it to the bake.

### K2c — Korum-Kustoms admission in kode `[new]`
Implement the flow: receive Kynase's Korum → Kynder writes the **Kustoms wrapper** (the koded driver) IAW findings, with Konsent's input → emit the Kommand. Approve-only; a Korum without Kustoms **waits on the list** (situational priority, D1). **The wrapper is the runtime enforcer** — the device acts through it, never around it; confines a device to its warranted behavior class (a keyboard can only do keyboard things).
- **Acceptance:** clean payload → Kommand; malformed → returned to Kynder; unapproved → waits (never denied); the emitted wrapper cannot be bypassed at runtime.

### K2d — Kraft / Klear / AiO + the Kit dialect `[new]`
- **Kraft** = native driver, caged in the Kage. **Klear** = membrane/highway: contains Kraft, pairs it to its app across the wall (paired, never pasted); pipes the dataplane; extends over the NIC for distributed Kyne (W2).
- **AiO** = witnessed package (`.kred`/`.kard`) per Kage class. **Kit** = one closed ABI dialect per wall (e.g. Kit-V for NVIDIA usermode).
- **Acceptance:** a GPU ships as one AiO (Kraft+Klear+manifest), provenance intact; the dataplane crosses only through Klear.

### K2e — Kage identity into warrants `[new]`
Replace pid-as-identity (`kourt_subject()`) with real Kage identity carried into warrants.
- **Acceptance:** a warrant names a Kage identity, not a pid; identity survives across the crossing.

### K2f — koder-mini gguf bake `[new]`
Finish the model bake → `/usr/lib/forge/`. Models are **kustom** — not off-the-shelf, not hot-swappable (they carry required kustomization; see M-file).
- **Acceptance:** Kynder-7B and Kynase-3B ggufs bake reproducibly into the image.
