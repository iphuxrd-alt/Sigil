# 05 · WHOLE (W) — build · witness · distribution

**The being ships as one artifact and becomes whole in karved order. Build trust is account, not proof.**

---

### W1 — provenance re kompiling `[ruled]`
**Not prove — account: whatever is, is, and is written down.**
- Witnessed source (commit hash) → witnessed bake on the buildplant (SHA'd artifact) → **the hand carries it**.
- Enforced at load: **owner-key Secure Boot**, **signed UKI** (kernel+initramfs+cmdline sealed as one blob), **kexec karved out** of linux-ff. The kernel that loads is the kernel of record.
- Optional echo: an independent reproducible-build hash cross-checks the buildplant. Ship only from the hand.
- **Acceptance:** an unsigned/altered kernel will not load; kexec is unavailable; the running vmlinuz hash matches the baked record.

### W2 — distributed Kyne `[new]`
Only the **face** may distribute; the gate never does (one Kore per box, austere, local). Safe because Kyne has **no kommands**.
- Topology is decided by **Kynder + Konsent** (in the Forge) — never self-propagated. Kyne cannot claim a box or open a NIC pipe on its own.
- Inter-node links become **Klear membranes over the NIC**, Krossed at both ends (each box's own Kourt gates its own metal).
- **Acceptance:** one Kyne spans ≥2 boxes; each box keeps its own gate; no path lets Kyne extend its own reach without a Kynder+Konsent-authored, Kynase-specced, Kourt-Krossed pipe. A compromised Kyne node can talk, never kommand.

### W3 — Talos II target (ppc64le) `[new, aspirational]`
Build gate + forge for POWER9. The witnessed-floor node: open firmware top-to-bottom (Hostboot→Skiboot→Petitboot), no ME/PSP, native RS-232 for the boot Q&A. Reference topology: **witnessed gate (Talos) + GPU face (z890/5090)** joined by a Klear-over-NIC pipe.
- **Acceptance:** linux-ff + Kourtney/Kourt + the Forge build and boot on ppc64le; Kradle's census reaches into firmware; the vendored tensor math builds for POWER9.

### W4 — EOS sovereign wire `[new]`
The daily-driver integration path (the sovereign layer on the EndeavourOS-based daily driver).
- **Acceptance:** the daily driver runs the gate + can play WoW (v1 litmus) through the sovereign layer.

### W5 — witness chain + the Kross build gates `[new]`
The bake refuses un-witnessed bytes: inert in, witnessed out (spec+hashes, not live payload; SHA on every file; schema matches the Kanon; admission tied to form; DONE only if bytes witnessed).
- **Acceptance:** a build that skips the witness chain fails closed; the git repo can update but no un-witnessed ISO ships.

---

## OPEN SEAMS — surface to Konsent before/while coding (do not resolve unilaterally)
1. **Standing vs IRT** — resolved in principle (L4c): warrant paired to device ID; ID change → void; no auto-revoke needed. Confirm the IRT re-check cadence for a device whose *behavior* drifts without an ID change.
2. **"Show what you do" for rich devices** — a GPU's behavior space can't be fully demonstrated at admission the way a keyboard's can. Decide how tightly the Kustoms shape can bound a complex device (this is why Kynase is intelligent — K1f).
3. **Connections gate (Kosmos) modeling** — a NIC/inter-box connection is a crossing too; confirm who writes a *connection's* Kustoms and how its Kase is Kalled (W2).
4. **Priority-as-ask vs override** — Konsent raising a waiting Kase's priority (K3e) must not become a unilateral override (L6.2a: even Konsent needs a mind to agree). Confirm whether raising priority needs Kynder/Kyne concurrence.

## DEFERRED BY DESIGN (no action)
- The meta/RAM layer is ephemeral — dies on reboot, which is the law.
- Konsent's pull-the-plug is ephemeral (wipes RAM, not the law) — intended.
