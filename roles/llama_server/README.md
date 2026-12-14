# llama_server

Runs a local LLM with llama.cpp's `llama-server` on the GPU through Vulkan, as a
systemd user service with an OpenAI-compatible API and a web UI on
`http://localhost:8080`. Default model is Qwen4-35B-A3B in ISTA-DASLab's
GSQ-RCO IQ3_XXS quantization, with image input
(vision projector) and speculative decoding through its built-in MTP head.

Replaces the former `ollama` role and removes what that one left behind.

## Example Playbook

```yaml
- name: Run the local LLM
  ansible.builtin.import_role:
    name: llama_server
  vars:
    llama_server_model:
      repo: ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
      file: Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf
      shards:
        - ngram/Qwen4-35B-A3B-ngram-Q8_0.gguf
      mmproj: mmproj-Qwen4-35B-A3B-BF16.gguf
      alias: qwen4
```

## Notes

- **Why not ollama.** On the Radeon 890M (Strix Point) ollama 0.35 dropped the
  iGPU ("dropping integrated GPU") and ran everything on the CPU, behind a ROCm
  setup that only worked with `HSA_OVERRIDE_GFX_VERSION`. llama.cpp on Vulkan
  measured 563 t/s prompt processing and 22 t/s generation for Qwen3.6-35B-A3B,
  against 110 and 18 t/s on the CPU.
- **Vulkan, not ROCm.** Measured on the 890M with b12994 and the production
  args, Vulkan against the official ROCm 10.0 build (gfx1150 runs without
  overrides): ROCm reads prompts ~15 % faster (327 vs 284 t/s at 10k tokens)
  and generates free text at the same speed (26.4 vs 25.9 t/s), but code edits
  drop to 62 instead of 76 t/s with MTP and ngram-mod. ROCm also needs
  rocBLAS, hipBLAS and rocSOLVER (~1.2 GB); Vulkan needs only the Mesa driver.
- **Not the NPU.** FastFlowLM 1.0.16 runs Qwen4-35B-A3B on the XDNA2 NPU.
  Against llama.cpp on Vulkan, through the same chat API at temp 1.0: prompts
  431 vs 258 t/s, free text 13.6 vs 23.0 t/s, code edits 13.9 (41.6 with its
  DFlash2 draft) vs 48.4 t/s. DFlash2 does not help free text at temp 1.0
  (~15 % of drafts accepted). FLM also pins ~22 GB, so it cannot run next to
  llama-server, and the two engines' KV caches are not interchangeable, which
  rules out NPU prefill plus GPU decode.
- **The release is pinned.** llama.cpp renames flags between builds
  (`--no-mmap` became `--load-mode none`), and an unknown flag is a hard start
  failure. Bump `llama_server_release` and check `llama-server --help` against
  `llama_server_args` in one go.
- **Speculative decoding is MTP.** `--spec-type draft-mtp` needs a GGUF that
  still carries the MTP head (`<arch>.nextn_predict_layers` in the metadata) —
  Unsloth's Qwen4 quants all do; for Qwen3.6 only the `-MTP-GGUF` repos did.
  Without one llama-server fails to start; for such a model drop both
  `--spec-*` lines from `llama_server_args`.
  Measured on the 890M with Qwen4-35B-A3B UD-Q4_K_XL: 20–23 t/s generation
  and ~300 t/s prompt processing at 16k context (Qwen3.6 without MTP: 18 and
  270 t/s); llama-server peaked at 22.4 GB.
- **Quantization.** On the 890M, ISTA-DASLab's GSQ-RCO IQ3_XXS (14 GB on the
  GPU) generates free text at 22 t/s against 16–17 t/s for Unsloth's
  UD-Q4_K_XL (24.7 GB); code edits run at the same speed, prompt processing
  is ~8 % slower (288 vs 313 t/s), and the GTT drops from 32 to 22 GB.
  DASLab reports 100 % of the BF16 model on its five benchmarks; that is
  their measurement, not ours.
- **ngram-mod drafts next to MTP.** It proposes tokens from text already in
  the context, which code edits and tool calls mostly repeat. A code edit
  measured 44–61 instead of 29–30 t/s with MTP alone; free text stays at
  16–19 t/s, so it costs nothing there. `--spec-ngram-mod-n-match 32` beat the
  default 24 by drafting less often with more of it accepted.
- **Images.** With `mmproj` set, the API takes `image_url` parts and opencode
  gets the model registered with image attachments. The server then treats
  its media marker (random per start, visible in `GET /props`) as an image
  slot: once that string lands in a conversation, for example because an
  agent ran `curl …/props`, every further request fails with "Failed to
  tokenize prompt". Start a new session or restart the service.
- **Split models.** Qwen4 quants come as two files: the weights and the
  per-layer n-gram table ("engram"). List every file after the first under
  `shards`; they are stored flat next to it and passed with `--shard`, so a
  shard may have any name (ISTA-DASLab ships one table for all builds).
  `-ot per_layer_token_embd=CPU` plus `--lazy-mode on` keep the engram off the
  GPU and read it from the SSD on demand; lazy mode needs `--load-mode mmap`.
- **iGPU memory is the GTT limit**, half the RAM by default (~31 GB with
  64 GB). Model plus KV cache have to fit into that.
- **The downloads are big.** The Qwen4 model is 36 GB in two files; `get_url`
  fetches each file only when it is missing, so check free disk space before
  changing the model. The old model's directory under `~/.local/share/models/`
  is not removed automatically.
- **The ollama removal is one-way** (`llama_server_remove_ollama`): service,
  packages with their ROCm dependencies, `/var/lib/ollama` and `~/.ollama`.
