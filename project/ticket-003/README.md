# ticket-003: Add get.oqllm.com CNAME and verify Jetson Orin Bielik/Polish STT installer and runtime

- **ID**: ticket-003
- **Owner**: agent:coding-agent
- **Status**: IN_PROGRESS
- **Workflow state**: PUBLICATION

## Goal and scope

Complete get.oqllm.com custom domain and verified Jetson Orin installer, landing page, and loopback Bielik/STT runtime scripts.

SESSION_EXECUTION_AUTHORIZATION: validated native ticket PLF-38637; Willman request ddc3c562-64de-4e59-9b25-e8215677e225; protected publication only.

## Acceptance criteria

- [x] AC-01: AC-01: Configure the get.oqllm.com custom domain in docs/CNAME and ensure docs/index.html and docs/install.sh provide a valid single-command installer for SubLLM, Bielik, and streaming Polish STT on Jetson Orin Ubuntu 22.04 (JetPack 6).
- [x] AC-02: AC-02: Verify loopback Bielik chat proxy (docs/runtime/chat.py), WebSocket Polish streaming ASR server (docs/runtime/speech.py), and stdin PCM client (docs/runtime/listen.py) along with documented Whisper comparison scope.
- [ ] AC-03: AC-03: Pass shell syntax, Python compilation, and repository governance checks against acceptedBaseSha 2ae02c19ee19faa95bfbb736317b1595693ac6f9 within the frozen integration scope.

## Evidence

- AC-01 / AC-02 (focused): `docs/CNAME` now contains the single line `get.oqllm.com`; `bash -n docs/install.sh` exits 0; `python3 -m py_compile docs/runtime/chat.py docs/runtime/speech.py docs/runtime/listen.py` exits 0. Temporary `docs/runtime/__pycache__` was removed after the check.
- AC-01 (installer pins): `sha256sum` of `docs/runtime/chat.py`, `speech.py`, `listen.py` and `Modelfile` equals the hashes pinned in `docs/install.sh` (`d8bde45…e834`, `0121b63…3007`, `32a6147…70c0`, `18a1bd0…ed81`), so the published single command `f=$(mktemp) && curl -fsSL https://get.oqllm.com/install.sh -o "$f" && sudo bash "$f"` fetches the reviewed runtime.
- AC-02 (client path and Whisper scope): `docs/index.html` documents the `arecord … | listen.py` client path, the `ws://127.0.0.1:11438/v1/listen` PCM S16LE 16 kHz contract and SSH-tunnel access from another machine. The measurement block states the FLEURS subset (12 recordings, 108.36 s, 215 words), Nemotron INT8 88.9 s / 16.3% WER versus Faster-whisper small INT8 178.3 s / 15.3% WER on x86-64 two threads, and marks Jetson throughput/latency as a separate measurement.
- AC-03 (authoritative): not run in this model turn per runner instruction; the trusted runner executes `./project/governance-check.sh --base 2ae02c19ee19faa95bfbb736317b1595693ac6f9` once after the turn.
- Base binding: `acceptedBaseSha` remains `2ae02c19ee19faa95bfbb736317b1595693ac6f9`; no commit, branch, push or review action was taken.
