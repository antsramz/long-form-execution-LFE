# LFE — Long‑Form Execution

## Purpose
The Long‑Form Execution (LFE) protocol defines how an autonomous agent performs extended, multi‑phase tasks requiring stable reasoning, deterministic transitions, and consistent memory integration.  
LFE prevents drift, recursion, runaway reasoning, and unstable long‑horizon behavior.

## When to Use This Template
Use LFE when an agent must:
- execute multi‑phase or multi‑session tasks  
- maintain deterministic reasoning over long durations  
- integrate MRML memory context during execution  
- apply ERP recovery logic between phases  
- coordinate multi‑agent contributions across time  
- ensure stable phase transitions without drift  

## Inputs
The agent receives:
- long‑form task description  
- phase definitions  
- resource requirements  
- MRML memory context  
- ERP recovery context  
- MACP consensus context  
- safety and policy constraints  
- phase‑transition rules  

## Outputs
LFE produces a long‑form execution packet:
- completed phases  
- execution logs  
- memory usage  
- recovery events  
- deviations or corrections  
- final execution status  
- policy flags  

## JSON Schema

```json
{
  "long_form_execution": {
    "task_id": "string",
    "phases": [
      {
        "phase_id": "string",
        "description": "string",
        "required_resources": ["string"],
        "constraints": ["string"]
      }
    ],
    "execution_log": [
      {
        "phase_id": "string",
        "status": "completed | skipped | failed",
        "timestamp": "string",
        "notes": "string",
        "memory_used": ["string"],
        "recovery_events": ["string"]
      }
    ],
    "final_status": "success | partial | failure",
    "deviations": ["string"],
    "policy_flags": ["string"]
  }
}


Integration Notes
LFE executes after ERP ensures stable recovery behavior.

Phase transitions must be deterministic and reproducible.

LFE integrates MRML memory context at each phase.

LFE feeds into HCP (High‑Confidence Planning).

Multi‑agent systems rely on LFE for extended workflows.

Payment
BTC

XMR

LTC

ETH / USDT / USDC (ERC‑20)

SOL (USDT/USDC)

---

# ✅ **STEP 3 — Add template.json**
Click:

**Add file → Create new file**

Name it exactly:


