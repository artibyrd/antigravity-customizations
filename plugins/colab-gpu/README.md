# Colab GPU

An Antigravity skill plugin for intelligently offloading GPU-heavy workloads to **Google Colab** via [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp)—enforcing clear local-vs-cloud boundaries, Compute Unit cost hygiene, clean artifact export, and programmatic runtime teardown.

---

## The "Hidden Perk": Cloud GPUs in Your Gemini Plan

Many Gemini subscribers don't realize their **Google AI Pro** or **Google AI Ultra** subscription already includes monthly **Colab Compute Units (CCUs)**—giving on-demand access to cloud GPUs (**T4, L4, A100, H100**) and **TPUs** inside Google Colab without setting up cloud VMs, billing accounts, SSH tunnels, or ngrok proxies:

- **Google AI Pro:** Includes monthly Colab Compute Units well suited for T4/L4 bursts, smaller open-weights models, and iterative ML experiments.
- **Google AI Ultra:** Includes a much larger monthly CCU pool plus **uninterrupted background execution**, comfortable for A100/H100 runs and long batch jobs.

Pairing Google's official [`colab-mcp`](https://github.com/googlecolab/colab-mcp) server with Antigravity turns Colab into an **agent-driven offline GPU workshop**: Antigravity can create, edit, and run notebook cells directly on cloud accelerators while you keep your local workstation clean.

---

## General Use Cases (and What Stays Local)

| Great Fit for Colab GPU (`colab-mcp`) | Better Kept Local |
| :--- | :--- |
| **Model training & fine-tuning:** PyTorch/TensorFlow training, LoRA fine-tuning, and quantization/export sweeps. | **Unit, integration & CI test suites:** Faster and deterministic on local CPU. |
| **Large-scale data & embeddings:** Batch embeddings, vector indexing/clustering, and heavy numerical notebooks. | **Persistent servers & databases:** Colab VMs are ephemeral; APIs, web apps, and daemons belong on dedicated hosts. |
| **Open-weights LLM batch jobs & evals:** Running open-weights models (e.g., via `vLLM` or Ollama) for bulk extraction, classification, or benchmarks without per-token API spend. | **Interactive UI / real-time visual checks:** Colab is headless; live browser and desktop UX testing belongs on your local dev server. |
| **Media, audio & headless 3D rendering:** Diffusion/image pipelines, batch audio/video processing, or headless GPU rendering. | **Routine repo edits & refactors:** Colab does not mount your local git directory directly. |
| **Parallel simulations:** Vectorized Monte Carlo runs, reinforcement learning, or hyperparameter search. | **Production secrets & deploys:** Keep production credentials and release tooling out of ephemeral notebooks. |

---

## One-Time Setup: Wiring Up `colab-mcp`

This plugin intentionally ships as a **pure skill plugin** (no bundled `mcp_config.json`) so users who enable all plugins without `uvx` never hit startup errors or duplicate global MCP configs.

> **Tip — Let Antigravity assist:** You don't have to wire this up by hand. You can ask Antigravity to walk through Steps 1–5 with you—installing `uv`/`uvx`, pre-warming `colab-mcp`, adding the entry to `~/.gemini/config/mcp_config.json`, and running the smoke test after you reload.

### 1. Install `uv` / `uvx` (Python >= 3.13 recommended)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
*(Or install via `pip install uv` / your system package manager.)*

### 2. Pre-Warm the Package Cache
Run this once so Antigravity's first launch doesn't time out cloning and building dependencies:
```bash
uvx git+https://github.com/googlecolab/colab-mcp --help
```

### 3. Register `colab-mcp` in `~/.gemini/config/mcp_config.json`
Add the `colab-mcp` block under `"mcpServers"` (use the full path to `uvx`, e.g., `$HOME/.local/bin/uvx` resolved to your machine's path, if `~/.local/bin` is not on your IDE's non-login `PATH`):

```json
{
  "mcpServers": {
    "colab-mcp": {
      "command": "uvx",
      "args": [
        "git+https://github.com/googlecolab/colab-mcp"
      ]
    }
  }
}
```

### 4. Reload Antigravity
Restart Antigravity (or refresh MCP servers) so `open_colab_browser_connection` appears in your active MCP tool list.

### 5. Smoke-Test the Setup
Ask Antigravity: *"Pair with Google Colab, probe the attached runtime, and run a smoke test."* Verify four things end-to-end:
1. **Browser pairing:** Antigravity warns you before opening the **60-second pairing window**, and clicking **Connect** in your signed-in Colab tab succeeds.
2. **Dynamic tool unlock:** Notebook tools (`add_code_cell`, `run_code_cell`, `get_cells`, `update_cell`, `delete_cell`, `move_cell`, `add_text_cell`) register automatically via `notifications/tools/list_changed`.
3. **Cell execution:** A 1-cell probe prints your Colab Python version, CPU count, and PyTorch/CUDA/`nvidia-smi` status (defaulting safely to CPU until you switch runtimes).
4. **Clean teardown:** Running `from google.colab import runtime; runtime.unassign()` disconnects and deletes the smoke-test VM cleanly.

---

## Workflow Highlights

- **Prototype Small → Burst Big:** Debug scripts and small data slices on CPU or T4 first; only switch **Runtime → Change runtime type** to L4/A100/H100 once the pipeline runs cleanly end-to-end.
- **Built-In Cost Safety:** `colab-mcp` does not expose a runtime-switcher RPC, so the agent can never silently spin up a high-tier GPU without your explicit click.
- **Programmatic Cleanup (`runtime.unassign()`):** After confirming outputs are safely exported off the ephemeral VM, the skill closes the session by running `from google.colab import runtime; runtime.unassign()` inside a cleanup cell—immediately deleting the backend VM so Compute Units stop burning (with **Runtime → Manage sessions** as the dropped-connection fallback).

---

## Included Files

- [`skills/colab-gpu/SKILL.md`](./skills/colab-gpu/SKILL.md) — Fit gate, 60-second pairing protocol, runtime probe, CCU cost hygiene, ephemeral-VM export & secrets rules, and the 3-step `runtime.unassign()` teardown gate.
- [`skills/colab-gpu/references/gpu-inference-and-long-runs.md`](./skills/colab-gpu/references/gpu-inference-and-long-runs.md) — Playbook for `run_code_cell` `3m0s` RPC timeouts, stuck `async` cell recovery, checkpoint-before-switch exports, VRAM/layer-spill & Ollama/vLLM tuning, Colab Linux/Python traps, and canonical harness usage.

## Example Prompts

- *"Run this model training or batch-inference job on Colab GPU using `colab-gpu`."*
- *"Pair with Google Colab, probe the attached runtime, and run a quick smoke test."*
- *"Confirm our Colab outputs are exported and tear down the active runtime cleanly."*

## Origin & Attribution

- **Provenance:** `Original` — Authored natively for Google Antigravity around [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp) and Google AI plan Colab Compute Units.
