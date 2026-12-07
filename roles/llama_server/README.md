# llama_server

Runs a local LLM with llama.cpp's `llama-server` on the GPU through Vulkan, as a
systemd user service with an OpenAI-compatible API and a web UI on
`http://localhost:8080`. Default model is Qwen4-35B-A3B with image input
(vision projector) and speculative decoding through its built-in MTP head.

Replaces the former `ollama` role and removes what that one left behind.

## Example Playbook

```yaml
- name: Run the local LLM
  ansible.builtin.import_role:
    name: llama_server
  vars:
    llama_server_model:
      repo: unsloth/Qwen4-35B-A3B-GGUF
      file: UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf
      shards:
        - UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf
      mmproj: mmproj-F16.gguf
      alias: qwen4
```

## Notes

- **Why not ollama.** On the Radeon 890M (Strix Point) ollama 0.35 dropped the
  iGPU ("dropping integrated GPU") and ran everything on the CPU, behind a ROCm
  setup that only worked with `HSA_OVERRIDE_GFX_VERSION`. llama.cpp on Vulkan
  measured 563 t/s prompt processing and 22 t/s generation for Qwen3.6-35B-A3B,
  against 110 and 18 t/s on the CPU.
- **Vulkan, not ROCm.** On RDNA3.5 iGPUs Vulkan is at least as fast for
  generation and needs no gfx overrides. The only system package is the Mesa
  driver.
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
- **Images.** With `mmproj` set, the API takes `image_url` parts and opencode
  gets the model registered with image attachments. The server then treats
  its media marker (random per start, visible in `GET /props`) as an image
  slot: once that string lands in a conversation, for example because an
  agent ran `curl …/props`, every further request fails with "Failed to
  tokenize prompt". Start a new session or restart the service.
- **Split models.** Qwen4 quants come as two files: the weights and the
  per-layer n-gram table ("engram", 11.5 GB). List every file after the first
  under `shards`; they are stored flat next to it, where llama.cpp finds them.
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
