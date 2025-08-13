# Autonomous RPG Simulation – Continuum Architecture

This repository implements a **continuous world simulation** with strict separation of
**orchestration**, **domain logic**, and **state persistence**.

The goal is **deterministic reproducibility** and **long-term continuity** using a single authoritative state file: `inout.yaml`.

---

## 📜 Design Principles

1. **Single Source of Truth**  
   - All mutable simulation state is stored in `inout.yaml`.
   - This file is updated **atomically** at the end of each simulated day.
   - Optional read-only exports for analysis (`results_day_00042.yaml`) do **not** feed back into the sim.

2. **Strict Role Separation**
   - **`main.py`** (orchestrator): owns the simulation loop, RNG streams, persistence.
   - **`npcday.py`** (domain logic): pure functions that take state snapshots and return **deltas**.
   - **Operator registry**: maps `operator_id` → callable, to decouple behavior from state.

3. **Deterministic RNG**
   - Global + per-entity RNG streams stored in `inout.yaml` (`seed`, `counter`).
   - No reseeding or hidden randomness inside domain logic.
   - RNG position is persisted so the simulation can resume exactly.

4. **Pure Domain Logic**
   - `npcday.py` contains **pure functions**:
     ```python
     def tick_npc(npc_state, env, ops, rng):
         # no file I/O, no RNG seeding
         return delta_dict, events_list
     ```
   - Given the same inputs, the function produces the same outputs.

5. **Operator IDs Instead of Code in State**
   - Behavior-changing functions are identified by `operator_id` (e.g., `emotion.mix.v1`) + parameters.
   - Actual code is resolved at runtime via the **operator registry**.

---

## 📂 File Structure

