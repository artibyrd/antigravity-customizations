# Colab GPU

An Antigravity skill plugin for intelligently offloading GPU-heavy workloads to **Google Colab** via [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp)—enforcing clear local-vs-cloud boundaries, Compute Unit cost hygiene, clean artifact export, and programmatic runtime teardown.

---

## The "Hidden Perk": Cloud GPUs in Your Gemini Plan

Many Gemini subscribers don't realize their **Google AI Pro** or **Google AI Ultra** subscription already includes monthly **Colab Compute Units (CCUs)**—giving on-demand access to cloud GPUs (**T4, L4, A100, H100**) and **TPUs** inside Google Colab without setting up cloud VMs, billing accounts, SSH tunnels, or ngrok proxies:

- **Google AI Pro:** Includes monthly Colab Compute Units well suited for T4/L4 bursts, smaller open-weights models (7B–14B), and Edge-AI training.
- **Google AI Ultra:** Includes a much larger monthly CCU pool plus **uninterrupted background execution**, comfortable for A100/H100 70B benchmarks and long batch jobs.

Pairing Google's official [`colab-mcp`](https://github.com/googlecolab/colab-mcp) server with Antigravity turns Colab into an **agent-driven offline GPU workshop**: Antigravity can create, edit, and run notebook cells directly on cloud accelerators while you keep your local workstation clean.

---

## Practical Use Cases (and What Stays Local)

| Great Fit for Colab GPU (`colab-mcp`) | Better Kept Local |
| :--- | :--- |
| **ML & Edge-AI training / quantization:** PyTorch or TensorFlow Lite for Microcontrollers (TFLM) INT8 training sweeps for embedded targets (ESP32, audio/thermal CNNs). | **Unit, integration & CI test suites:** Faster and deterministic on local CPU. |
| **Large-scale clustering & embeddings:** FAISS-GPU near-duplicate search or embedding indexing across tens/hundreds of thousands of files (especially datasets already in GCS). | **Persistent runtime servers:** Colab VMs are ephemeral; production APIs, bots, and databases belong on dedicated hosts. |
| **Open-weights LLM batch jobs & benchmarks:** Running Llama, Gemma, or Qwen via `vLLM`/Ollama on L4/A100 for evaluation tournaments or bulk noisy-text cleanup at zero per-token API spend. | **Interactive 60fps UI / game-feel testing:** Colab is headless; live browser/WebGL feel belongs on a local dev server. |
| **Headless 3D rendering & asset pipelines:** Open-weights 3D mesh prototyping, style-locked diffusion/ControlNet tilesets, or GPU Blender orthographic sprite baking. | **Routine repo edits & refactors:** Colab does not mount your local git directory directly. |
| **RL & Monte Carlo simulation sweeps:** Vectorized bot playtesting of procedural/parametric game seeds, difficulty curves, or economy models. | **Secret-heavy production ops:** Keep production credentials out of ephemeral notebooks. |

---

## One-Time Setup: Wiring Up `colab-mcp`

This plugin intentionally ships as a **pure skill plugin** (no bundled `mcp_config.json`) so users who enable all plugins without `uvx` never hit startup errors or duplicate global MCP configs. Wire up `colab-mcp` once globally:

### 1. Install `uv` / `uvx` (Python >= 3.13 recommended)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
*(Or install via `pip install uv` / your system package manager.)*

### 2. Pre-Warm the Package Cache
Run this once in your terminal so Antigravity's first launch doesn't time out cloning and building dependencies:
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

### 4. Reload Antigravity & Pair
Restart Antigravity (or refresh MCP servers) so `open_colab_browser_connection` appears. When you run a Colab task, the agent will warn you before opening the **60-second browser pairing window**—click **Connect** in the Google Colab tab to unlock all notebook tools dynamically (`add_code_cell`, `run_code_cell`, `get_cells`, `update_cell`, `delete_cell`, `move_cell`, `add_text_cell`).

---

## Workflow Highlights

- **Prototype Small → Burst Big:** Debug scripts and small data slices on CPU or T4 first; only switch **Runtime → Change runtime type** to L4/A100/H100 once the pipeline runs cleanly end-to-end.
- **Built-In Cost Safety:** `colab-mcp` does not expose a runtime-switcher RPC, so the agent can never silently spin up an A100/H100 without your explicit click.
- **Programmatic Cleanup (`runtime.unassign()`):** After confirming outputs are safely exported to GCS, Google Drive, or git, the skill closes the session by running `from google.colab import runtime; runtime.unassign()` inside a cleanup cell—immediately deleting the backend VM so Compute Units stop burning (with **Runtime → Manage sessions** as the dropped-connection fallback).

---

## Included Files

- [`skills/colab-gpu/SKILL.md`](./skills/colab-gpu/SKILL.md) — Fit gate, 60-second pairing protocol, runtime probe, CCU cost hygiene, ephemeral-VM export & secrets rules, and the 3-step `runtime.unassign()` teardown gate.

## Example Prompts

- *"Run this TFLM CNN training sweep on Colab GPU using `colab-gpu`."*
- *"Pair with Google Colab, probe the attached GPU, and benchmark this open-weights model."*
- *"Confirm our Colab outputs are saved to GCS and tear down the active runtime cleanly."*

## Origin & Attribution

- **Provenance:** `Original` — Authored natively for Google Antigravity around [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp) and Google AI plan Colab Compute Units.
