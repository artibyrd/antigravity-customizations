# GPU Inference, Long-Running Cells & Recovery Playbook

Operational patterns for running multi-minute GPU workloads, local open-weights LLM servers, and multi-tier hardware transitions inside Google Colab via `colab-mcp`.

---

## 1. Long-Running Cells & the `run_code_cell` RPC Timeout

`colab-mcp`'s `run_code_cell` tool enforces an MCP RPC deadline (~3 minutes). A cell that exceeds this window returns `context deadline exceeded` **even though the notebook cell continues executing on the Colab backend**.

- **Never re-run immediately on RPC timeout:** Re-submitting queues a duplicate execution behind the active cell or corrupts shared files.
- **Monitor non-destructively:** Call `get_cells(cellIndexStart=N, cellIndexEnd=N, includeOutputs=true)` paired with a one-shot timer (`schedule(DurationSeconds=...)` — never a tight polling loop or shell `sleep`) until the cell's `execution_count` becomes non-null and final output appears.
- **Stream progress and checkpoint per unit:** Print short `flush=True` progress lines (`[3/20] ...`) so `get_cells` reveals live forward motion, and write durable per-item or per-model JSON/Parquet checkpoints to `/content` after every unit of work so a disconnect or interrupt never loses prior progress.

---

## 2. Stuck `async` / Blocking-I/O Cell Recovery

Notebook cells blocked inside `asyncio`/`httpx` or native C++/CUDA calls frequently ignore the Colab UI **Stop (■)** button.

1. **Interrupt cleanly without losing `/content`:** Ask the user to click **Runtime → Interrupt execution** (or **Runtime → Restart session** if Python remains wedged). **Never** click *Disconnect and delete runtime* while unexported checkpoints still sit in `/content`.
2. **Restart background daemons after `SIGINT`:** Interrupting execution sends `SIGINT` to the process group and commonly terminates background servers launched from notebook cells (e.g., `ollama serve` or `vllm serve`), causing `ConnectionRefusedError` on subsequent cells. Always probe the server health endpoint and restart the daemon before resuming work.

---

## 3. Checkpoint-Before-Switch & Compact Stdout Export

Clicking **Runtime → Change runtime type** (for example, stepping from T4 → L4 → A100) provisions a brand-new VM and **wipes `/content`**.

- **Export before switching tiers:** Persist every completed checkpoint off the VM *before* asking the user to switch runtime types.
- **Large artifacts:** Sync weights, datasets, or media via Cloud Storage, Google Drive, or git.
- **Compact structured artifacts (<250 KB JSON/CSV/metrics):** When Drive or cloud storage is not mounted, emit a delimited `gzip` + `base64` payload plus its `sha256` hex digest to cell stdout, decode it locally, and verify the local `sha256` matches before discarding the VM.

---

## 4. VRAM Fit, Layer-Spill Detection & Inference Server Hygiene

Open-weights LLM benchmarks and batch inference fail silently or slow down 4–5× when weights spill into host RAM or concurrent requests pile up behind a single inference slot:

- **Verify `100% GPU` residency after loading:** Run `nvidia-smi` (and `ollama ps` or your server's memory endpoint) right after loading a model. Partial CPU offload ("layer spill") causes severe latency regressions — move oversized models up a GPU tier or select a tighter quantization (`Q3_K_M` vs. `Q4_K_M` when fitting a 70B model into 40 GB VRAM rather than 80 GB).
- **Tune server KV cache & attention:** For Ollama-backed batch runs, configure `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`, and an explicit `OLLAMA_CONTEXT_LENGTH` sized to the workload so long contexts do not trigger OOM or spill.
- **Match client concurrency to server parallelism:** Set `OLLAMA_NUM_PARALLEL` (e.g., `2`) and wrap your async client in a matching semaphore (`asyncio.Semaphore(2)`). Firing unconstrained `asyncio.gather` fan-outs behind `OLLAMA_NUM_PARALLEL=1` queues requests past default 60-second HTTP read timeouts.
- **Unload between models:** Explicitly unload the active model (`keep_alive: 0` or daemon restart) before pulling and loading the next model so stale weights do not fragment VRAM.

---

## 5. Colab Linux & Python Environment Traps

- **Missing OS utilities for vendor installers:** Default Colab Ubuntu images omit packages like `zstd` and `pciutils` required by installers such as `ollama.com/install.sh`. Run `apt-get update -qq && apt-get install -y -qq zstd pciutils` before executing shell installers.
- **Python version upper-bound conflicts:** Colab frequently ships a newer Python minor version than a repository's `pyproject.toml` pin (e.g., Colab Python 3.13 vs. `python < 3.13`), causing `pip install -e .` to fail. Install lightweight runtime dependencies directly via `pip install ...` and add the repo root with `sys.path.insert(0, "/content/<repo>")`.
- **Working directory & relative data paths:** Colab defaults to `cwd=/content`, not `/content/<repo>`. Call `os.chdir("/content/<repo>")` and assert that required relative asset/config directories loaded non-empty before launching GPU work.
- **Ungated weight fallback:** When `HF_TOKEN` is unavailable for gated Hugging Face repositories, prefer ungated public registries (such as Ollama's library) rather than hardcoding credentials or stalling the session.

---

## 6. Canonical Harnesses Over Hand-Rolled Notebook Scorers

- **Import production code directly:** Always import and execute the repository's canonical evaluation, parsing, scoring, and concurrency-limiting functions inside Colab cells. Hand-rolling "quick" inline loops invites subtle schema-key typos (e.g., reading the wrong ground-truth key and wasting GPU minutes on a `0.00` F1 run).
- **Pre-flight smoke assertions:** On the small CPU/T4 smoke slice, assert non-empty loaded configs, non-zero expected ground-truth labels, and zero transport/parse errors before asking the user to burst to L4 or A100.
