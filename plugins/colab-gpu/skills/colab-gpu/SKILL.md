---
name: colab-gpu
description: >-
  Offloads GPU-bound workloads—model training or fine-tuning, large-scale
  embeddings and clustering, batch open-weights LLM inference or evals,
  headless media/3D rendering, and parallel simulations—to Google Colab via
  colab-mcp. Enforces fit checks, 60-second browser pairing warnings, runtime
  probing, CPU/T4-first Compute Unit hygiene, ephemeral-VM artifact export,
  and programmatic runtime.unassign() teardown. Use when planning, setting up,
  running, or cleaning up a Google Colab GPU workload via colab-mcp.
---

# Colab GPU (`colab-mcp`)

Treats Google Colab (via [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp)) as an **on-demand offline GPU workshop**—maximizing throughput on your Google AI plan's Colab Compute Units (CCUs) while preventing idle GPU burn, lost ephemeral outputs, and leaked secrets.

---

## Procedure

### 1. Fit & Boundary Gate
Confirm the workload genuinely benefits from an ephemeral cloud GPU before opening a Colab session:

- **Offload to Colab GPU:** Model training, fine-tuning, and quantization; large-scale embeddings, clustering, and heavy numerical/data-science runs; batch open-weights LLM inference or benchmarks; headless GPU media/3D rendering; and parallel simulation or hyperparameter sweeps.
- **Keep local:** Unit/integration/CI tests, persistent servers or databases, routine repo edits, and interactive browser/UI testing.

If `colab-mcp` is missing from the active MCP server list, stop and offer to walk through (or assist with) the setup steps in [README.md](../../README.md) rather than improvising tunnels or workarounds.

### 2. Pairing & Runtime Probe
1. **Warn before pairing:** Calling `open_colab_browser_connection` opens a **60-second window** to click **Connect** in a signed-in Google Colab browser tab (missing the window cancels the proxy task until the MCP server restarts). Tell the user to have their browser ready before calling it.
2. **Confirm dynamic tools:** After `open_colab_browser_connection` returns `true`, verify the notebook cell tools (`add_code_cell`, `run_code_cell`, `get_cells`, `update_cell`, `delete_cell`) registered via `notifications/tools/list_changed`.
3. **Probe before installing:** Run a 1-cell probe inspecting Python version, CPU count, RAM, PyTorch/CUDA availability, and `nvidia-smi` (if present) before installing dependencies or downloading weights.

### 3. CCU Cost Hygiene (`Prototype Small → Burst Big`)
`colab-mcp` exposes notebook cell tools only—never a runtime-switch RPC—so the user stays in control of Compute Unit spend:

- **Debug on CPU or T4 first:** Validate data loading, schemas, small sample batches, and export paths on a low-burn CPU or T4 runtime before scaling up. Import and call the repository's canonical evaluation/scoring primitives directly (never hand-roll inline scorers) and assert non-empty configs and ground-truth labels on the smoke slice.
- **Request an explicit burst:** Once the pipeline runs cleanly end-to-end, ask the user to switch **Runtime → Change runtime type** in the paired Colab tab to the smallest GPU tier that fits VRAM/throughput needs (e.g., T4/L4 for moderate workloads; A100/H100 for large models or heavy batch jobs), then re-run the probe cell to confirm CUDA attachment.
- **Keep high-tier GPUs working, not idling:** Disconnect or avoid attaching high-tier GPUs during extended architecture discussions or code reviews.
- **Long-running cells, recovery & local inference servers:** Read [references/gpu-inference-and-long-runs.md](./references/gpu-inference-and-long-runs.md) before running multi-minute GPU jobs, Ollama/vLLM batches, or multi-tier GPU handoffs — it covers `run_code_cell`'s `3m0s` RPC timeout (`get_cells` + `schedule` monitoring), stuck `async` cell recovery (`Interrupt execution` + daemon restart), VRAM/layer-spill checks, and Colab Linux/Python gotchas.

### 4. Ephemeral VM, Artifact Export & Secrets Hygiene
- **Assume VM disk is volatile (especially on runtime switches):** Switching **Runtime → Change runtime type** wipes `/content`. Write per-unit checkpoints during long runs and export every completed artifact off the VM *before* switching tiers or disconnecting (via cloud storage, Google Drive, git, or `sha256`-verified `gzip+base64` stdout for compact JSON/metrics).
- **Export lightweight deterministic artifacts:** Pull compact, versionable outputs back into the local repository (exported model weights/ONNX, datasets, JSON/Parquet metrics, rendered assets) instead of treating notebook cell state as the source of truth.
- **Keep credentials out of cells:** Read API keys and service tokens via Colab Secrets (`from google.colab import userdata; userdata.get("KEY_NAME")`) or short-lived cloud auth (`google.colab.auth.authenticate_user()`). Redact secrets (`<REDACTED>`) in any output copied back into session artifacts.

### 5. Mandatory 3-Step Runtime Teardown Gate
Never leave a GPU runtime silently attached when a workload concludes:

1. **Verify persistence first:** Confirm every required output is durably saved outside the ephemeral VM (cloud storage, Drive, git, or local workspace) before terminating.
2. **Programmatic teardown cell:** With user confirmation (or as the final step of an explicitly approved batch run), execute a cleanup cell to terminate and delete the backend VM immediately:
   ```python
   from google.colab import runtime
   print("Outputs persisted — unassigning Colab runtime now...")
   runtime.unassign()
   ```
3. **Dropped-session fallback:** If the browser WebSocket disconnected or the Colab tab closed mid-run, explicitly direct the user to open **Runtime → Manage sessions** in Google Colab and terminate any orphaned GPU runtime.

---

## Validation
Before finishing a Colab GPU task, verify that:
- The workload passed the Step 1 fit gate (offline GPU/batch work, not a local CPU or interactive UI task).
- Runtime hardware was probed before heavy installs, and debugging ran on CPU/T4 before bursting to higher-tier GPUs.
- All outputs are persisted outside the ephemeral VM, with zero hardcoded secrets in notebook cells.
- The backend runtime was cleanly terminated via `runtime.unassign()` (or the user was explicitly directed to **Runtime → Manage sessions** if pairing dropped).
