# 01 · KORE (K1) — the gate · native, in-kernel

**Kanto I. The small, verifiable thing at the OS↔hardware seam. Native C, zero-dependency, in the signed vmlinuz. Answers "whether may this cross?" — never "what."**

Constraint reminder: the gate's hot path is native boolean logic (`Korum ∧ Kustoms → Kommand`). The 3B Kynase model rides Kourt in **userspace**, consulted off-roll in gray zones — a model never lives in kernel space.

---

### K1a — `warrant.c` : the warrant engine `[exists, partial]`
Implement `Korum ∧ Kustoms → Kommand` as native boolean. LSM hooks on iommufd — at minimum `IOAS_MAP`, `DEVICE_ATTACH`.
- The Kustoms carries a **shape** contoured to interface behavior (not just an ID match).
- Warrant is **per-interface** and **bound to a continuous connection** (disconnect → warrant lapses; reconnect → new Kase).
- Warrant is **paired to device ID**; any ID change voids it.
- **Acceptance:** a gated verb with warrant present passes at full speed (no per-crossing re-exam); with warrant absent, a Kase is Kalled and the crossing waits (EACCES to caller, read as *wait*, never a denial). A changed ID is treated as warrantless.

### K1b — the docket : Kourtney's ledger `[exists, partial]`
Append-only, hash-chained, inside Kourtney (in-kernel). Ships seeded with **one row: xHCI**. Fields include expiry + revocation (D2). 
- **Persistence = installed:** live/copytoram → RAM, resets to the xHCI seed each boot; installed → persists.
- **Acceptance:** every verdict Kommits a row; the seed is exactly one row; on live media the docket resets on reboot; revoke + expiry mutate rows correctly.

### K1c — Kradle : the census at wake `[new]`
In-kernel, at init: enumerate PCI/USB **before** the kernel re-enumerates; read boot-HID descriptors; match the boot warrant set (K1d); seed the docket; list everything else on the Korum (present, not bound). Immutable — written prior to delivery.
- **Also owns the startup sequence (D5):** Kore → Kage → Kosmos is karved. Kradle stands up Kore; only a standing Kore admits the Forge; only a standing Forge births Kosmos. A failed Kanto holds the sequence (no panic, no "no"). **This is the no-systemd enforcement.**
- **Acceptance:** at boot the census runs before kernel re-enum; docket shows xHCI + boot HID; out-of-order Kanto start is impossible; a stalled Kanto halts progression without crashing.

### K1d — boot warrant set + class warrant `[new]`
A baked class warrant: any BIOS-proven HID on xHCI crosses with a **lexikon of one room** — answering Kynase. Signed at bake, never assumed.
- **Acceptance:** a cold machine with only kb/mouse reaches the tty1 Q&A using only baked boot warrants; the boot HID can do nothing but answer Kynase until warranted.

### K1e — boot Q&A on tty1 `[new]`
The kernel virtual console (earliest, universal, zero-dep). The **first question to Konsent is voiced by Kynder** carrying Kynase's Korum: **"is this yours? who are you?"** (Kynase never talks to Konsent directly — see the ring, W-file / 00-DOCTRINE). 
- The shibboleth: any answer is accepted **as long as it contains "Konsent"** — an acceptance of the role, not a password. 
- On acceptance, the **first warrant** issues to that ms/kb (Konsent's own hands).
- **Acceptance:** first boot presents the Q&A on tty1; an answer containing "Konsent" issues the ms/kb warrant; an answer lacking it does not (re-ask; never "deny").

### K1f — Kynase examiner (3B, userspace) `[new]`
Rides Kourt in userspace. **ID + konfirmation:** the device presents identity and demonstrates behavior; Kynase produces the Korum (what it is + how it does what it does) and **forwards it to Kynder**. Gray-zone/uncertain → **escalate to Konsent** (via the ring: Kynase→Kynder→Konsent), never to more gate compute. Must be intelligent (why it's a model).
- **Acceptance:** a keyboard yields a keyboard-shaped Korum; a GPU yields a DMA/pipe Korum; an ambiguous device escalates rather than guessing; Kynase issues nothing itself (it examines + forwards).

### K1g — bake Kourtney + Kradle into linux-ff `[blocker-dependent]`
PKGBUILD → ISO → Ventoy. Closes the "git ≠ ISO" gap. **Blocked by K2g** (build script).
- **Acceptance:** the rebaked ISO boots on the z890, runs Kradle census, presents the tty1 Q&A, warrants the ms/kb, and a second unwarranted USB HID waits.

---
**Kernel characteristics (K1 overall):** linux-ff optimized for **IOMMU operations** — plumbing for HW and the Pipes. Immutable at runtime; modify = re-bake (no kexec — see W-file).
