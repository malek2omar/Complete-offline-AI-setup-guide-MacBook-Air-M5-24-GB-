# Complete Offline AI Setup — MacBook Air M5 (24 GB)

Install a private local AI environment in mainland China using Ollama, ModelScope and Open WebUI. The setup includes American and Chinese reasoning models and local document retrieval (RAG).

**No Ollama account, cloud API, subscription, Homebrew, Docker or VPN is required for local operation.** Internet access is needed to download the software and model files initially. The steps use ModelScope and the Tsinghua Python package mirror; initial download availability depends on the network.

## Models and requirements

| Model | Developer / origin | Approx. GGUF size | Purpose | Local Ollama name |
| --- | --- | ---: | --- | --- |
| GPT-OSS-20B MXFP4 | OpenAI, USA | 12.1 GB | Primary reasoning | `gpt-oss-cn:20b` |
| Qwen3.8-27B Q4_K_M | Alibaba, China | 19.4 GB | Advanced English–Chinese reasoning | `qwen3.8-cn:27b` |
| Nanbeige4.3-3B Q8_0 | Nanbeige, China | 4.4 GB | Lightweight reasoning | `nanbeige-cn:3b` |
| Qwen3 Embedding 0.6B Q8_0 | Alibaba, China | 0.6 GB | Local document retrieval | `qwen3-embedding-cn:0.6b` |

- **Mac:** MacBook Air M5 with 24 GB unified memory.
- **Storage:** Allow about 90–120 GB free for the four downloads, Ollama's imported model files, Python dependencies and local data.
- **Start with GPT-OSS-20B.** Qwen3.8-27B is the larger optional model; 24 GB may be tight once macOS and context memory are included. Use one reasoning model at a time.
- The model sizes above are approximate download sizes, not total runtime memory. The `-cn` names are simply local aliases for models obtained through ModelScope.

## 1. Install Ollama

1. Download [Ollama for macOS](https://ollama.com/download/mac).
2. Install and open the app. Allow installation of its command-line tool if prompted.
3. **Do not sign in to Ollama or enable cloud models.**
4. Open Terminal and run:

```bash
ollama --version
launchctl setenv OLLAMA_NO_CLOUD 1
launchctl setenv OLLAMA_HOST "127.0.0.1:11434"
launchctl setenv OLLAMA_NUM_PARALLEL 1
launchctl setenv OLLAMA_CONTEXT_LENGTH 16384
```

Quit Ollama from the macOS menu bar, then reopen it:

```bash
open -a Ollama
```

Check that the local server is running:

```bash
curl http://127.0.0.1:11434/api/tags
```

On a fresh installation, the expected response is `{"models":[]}`. Do not run `ollama serve` while the macOS app is already running; the app starts the local server automatically.

### Ollama settings

Open **Ollama → Settings** and confirm:

| Setting | Required value |
| --- | --- |
| Ollama account | Not connected |
| Cloud | Off (forced off by `OLLAMA_NO_CLOUD`) |
| Auto-download updates | Off |
| Expose Ollama to the network | Off |
| Model location | Default local folder (`~/.ollama/models`) |
| Context length | **16K (16,384 tokens)** |

The 16K setting provides room for the 7,208-token request that previously exceeded the 4,096-token context limit in the Ollama chat interface. System instructions and conversation history count toward this limit, even when the visible message is short. If the error persists, confirm the slider is at 16K and reapply the context command above, quit Ollama, reopen it and start a new chat.

## 2. Install Python 3.12

1. Download the official [Python 3.12.10 macOS universal2 installer](https://www.python.org/downloads/release/python-31210/) and open the downloaded `.pkg` file. This is the last official prebuilt installer in the 3.12 series; newer 3.12 security releases are source-only.
2. Complete installation and reopen Terminal. If Python 3.13 is already installed, keep it; Python 3.12 can coexist with it.

Verify the version and native Apple Silicon architecture:

```bash
python3.12 --version
python3.12 -c 'import platform; print(platform.machine())'
```

Expected: Python 3.12.x and `arm64`. If Python 3.12 is unavailable, verify that the 3.12 installer was actually installed before continuing. Open WebUI recommends Python 3.12.

## 3. Install ModelScope

Install the downloader in its own isolated Python environment using the Tsinghua PyPI mirror:

```bash
mkdir -p "$HOME/.local-ai/gguf" "$HOME/.local-ai/data"
python3.12 -m venv "$HOME/.local-ai/download-venv"
"$HOME/.local-ai/download-venv/bin/python" -m pip install \
  --index-url https://pypi.tuna.tsinghua.edu.cn/simple modelscope
```

Verify the downloader:

```bash
D="$HOME/.local-ai/download-venv/bin/modelscope"
"$D" download --help
```

## 4. Download models from ModelScope

Run the following four commands in the same Terminal, one at a time. Wait until each download finishes before proceeding. The files are obtained from public ModelScope repositories; no Ollama login is involved. If you open a new Terminal, run the `D=...` line again.

### 4.1. GPT-OSS-20B — American reasoning model

[ModelScope repository: bartowski/openai_gpt-oss-20b-GGUF](https://www.modelscope.cn/models/bartowski/openai_gpt-oss-20b-GGUF)

```bash
"$D" download --model bartowski/openai_gpt-oss-20b-GGUF \
  --local_dir "$HOME/.local-ai/gguf/gpt-oss" \
  --include 'openai_gpt-oss-20b-MXFP4.gguf'
```

### 4.2. Qwen3 Embedding 0.6B — Chinese multilingual embedding model

[ModelScope repository: bullerwins/Qwen3-Embedding-0.6B-GGUF](https://www.modelscope.cn/models/bullerwins/Qwen3-Embedding-0.6B-GGUF)

```bash
"$D" download --model bullerwins/Qwen3-Embedding-0.6B-GGUF \
  --local_dir "$HOME/.local-ai/gguf/embedding" \
  --include 'Qwen3-Embedding-0.6B-Q8_0.gguf'
```

### 4.3. Nanbeige4.3-3B — Chinese lightweight reasoning model

[ModelScope repository: nanbeige/Nanbeige4.3-3B-GGUF](https://www.modelscope.cn/models/nanbeige/Nanbeige4.3-3B-GGUF)

```bash
"$D" download --model nanbeige/Nanbeige4.3-3B-GGUF \
  --local_dir "$HOME/.local-ai/gguf/nanbeige" \
  --include 'Nanbeige4.3-3B-Q8_0.gguf'
```

### 4.4. Qwen3.8-27B — Chinese advanced reasoning model

[ModelScope repository: ggml-org/Qwen3.8-27B-GGUF](https://www.modelscope.cn/models/ggml-org/Qwen3.8-27B-GGUF)

```bash
"$D" download --model ggml-org/Qwen3.8-27B-GGUF \
  --local_dir "$HOME/.local-ai/gguf/qwen3.8" \
  --include 'Qwen3.8-27B-Q4_K_M.gguf'
```

### 4.5. Verify downloaded files

```bash
find "$HOME/.local-ai/gguf" -name '*.gguf' -type f -exec ls -lh {} \;
```

Confirm all selected files are present and have approximately these sizes in macOS Terminal:

| Filename | Approx. displayed size |
| --- | ---: |
| `openai_gpt-oss-20b-MXFP4.gguf` | 11–12G |
| `Qwen3-Embedding-0.6B-Q8_0.gguf` | 610M |
| `Nanbeige4.3-3B-Q8_0.gguf` | 4.1G |
| `Qwen3.8-27B-Q4_K_M.gguf` | 18G |

**Do not proceed with a missing file.** A ModelScope message saying "No files to download" does not prove a successful download. Recheck the exact filename and download output. If a trusted checksum is provided by the repository for the exact downloaded revision, compare it before importing.

## 5. Import models into Ollama

Keep Ollama running. Execute each block separately and wait for `success` before continuing. These are local imports; there is no model registry pull and no custom shell function.

### 5.1. Import GPT-OSS-20B

```bash
cd "$HOME/.local-ai/gguf/gpt-oss" &&
printf 'FROM ./openai_gpt-oss-20b-MXFP4.gguf\n' > Modelfile &&
ollama create gpt-oss-cn:20b -f Modelfile
```

### 5.2. Import Qwen3 Embedding

```bash
cd "$HOME/.local-ai/gguf/embedding" &&
printf 'FROM ./Qwen3-Embedding-0.6B-Q8_0.gguf\n' > Modelfile &&
ollama create qwen3-embedding-cn:0.6b -f Modelfile
```

### 5.3. Import Nanbeige4.3-3B

```bash
cd "$HOME/.local-ai/gguf/nanbeige" &&
printf 'FROM ./Nanbeige4.3-3B-Q8_0.gguf\n' > Modelfile &&
ollama create nanbeige-cn:3b -f Modelfile
```

### 5.4. Import Qwen3.8-27B

```bash
cd "$HOME/.local-ai/gguf/qwen3.8" &&
printf 'FROM ./Qwen3.8-27B-Q4_K_M.gguf\n' > Modelfile &&
ollama create qwen3.8-cn:27b -f Modelfile
```

### 5.5. Verify the imported models

```bash
ollama list
```

The list should contain the four local tags from the models table, or only the selected models if Qwen3.8 was skipped.

Keep the source GGUF files until the imports and offline tests succeed. GGUF import support depends on the Ollama version, model architecture and chat template. If any import fails, stop and resolve that error rather than proceeding as if the model was installed.

## 6. Test local models

Run each chat model separately. After receiving an answer, type `/bye` to leave the chat, then execute its stop command to free memory before testing the next model.

### GPT-OSS-20B

```bash
ollama run gpt-oss-cn:20b
```

Ask: `Explain inherent risk versus residual risk using a fictional bank.`

After typing `/bye`:

```bash
ollama stop gpt-oss-cn:20b
```

### Nanbeige4.3-3B

```bash
ollama run nanbeige-cn:3b
```

Ask a reasoning question. Type `/bye`, then run:

```bash
ollama stop nanbeige-cn:3b
```

### Qwen3.8-27B

If installed:

```bash
ollama run qwen3.8-cn:27b
```

Ask: `请用中文和英文解释第三方安全风险评估。`

Type `/bye`, then run:

```bash
ollama stop qwen3.8-cn:27b
```

The larger Qwen model may run slowly or use swap at 16K. Check Activity Monitor → Memory; if memory pressure becomes high, stop it. A shorter context (8K, or 4K for short Terminal chats) reduces memory use, provided the input and response fit. Otherwise use GPT-OSS or Nanbeige. Restore 16K for GPT-OSS when using the chat interface. Check that each chat model provides coherent responses with the correct conversation formatting. GPT-OSS requires Harmony formatting; an imported GGUF is not guaranteed to have the same chat template or features as a registry package.

### Qwen3 Embedding

Verify that the local embedding model produces a vector:

```bash
curl -fsS http://127.0.0.1:11434/api/embed \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen3-embedding-cn:0.6b","input":"Local embedding test"}' \
  | python3.12 -c 'import json,sys; print(len(json.load(sys.stdin)["embeddings"][0]))'
```

A positive number indicates the model returned an embedding vector. Resolve any errors before configuring document retrieval.

## 7. Install Open WebUI

Create a separate Python environment for the private browser-based AI interface:

```bash
python3.12 -m venv "$HOME/.local-ai/venv"
"$HOME/.local-ai/venv/bin/python" -m pip install \
  --index-url https://pypi.tuna.tsinghua.edu.cn/simple open-webui
"$HOME/.local-ai/venv/bin/python" -m pip check
```

Wait until Python finishes installing all dependencies.

## 8. Start Open WebUI in local-only mode

Ensure Ollama is running and the Qwen3 Embedding test succeeded. Run:

```bash
DATA_DIR="$HOME/.local-ai/data" \
OLLAMA_BASE_URL=http://127.0.0.1:11434 \
ENABLE_OPENAI_API=false \
ENABLE_WEB_SEARCH=false \
EMBEDDING_ENGINE=ollama \
EMBEDDING_MODEL=qwen3-embedding-cn:0.6b \
EMBEDDING_OLLAMA_BASE_URL=http://127.0.0.1:11434 \
OFFLINE_MODE=true \
HF_HUB_OFFLINE=1 \
"$HOME/.local-ai/venv/bin/open-webui" \
serve --host 127.0.0.1 --port 8080
```

Keep the Terminal open and visit **[http://127.0.0.1:8080](http://127.0.0.1:8080)**.

1. Create a local administrator account if prompted. This account is stored in your local Open WebUI database; it is not an Ollama or online account.
2. Open **Admin Panel → Settings → Connections** and set the following:

   | Connection / setting | Required value |
   | --- | --- |
   | `https://api.openai.com/v1` (OpenAI-Compatible / Chat Completions) | **Off** |
   | `http://127.0.0.1:11434` (Ollama) | **On** |
   | Advanced → OpenAI-Compatible | **Off** |
   | Advanced → Ollama | **On** |

   Do not enable external Chat Completions connections or enter an OpenAI API key. Leave the local Ollama connection enabled so that Open WebUI can still chat with the installed models.

3. Select `gpt-oss-cn:20b` and test a new conversation. The other installed chat models should also be available.

## 9. Configure local RAG

RAG (Retrieval-Augmented Generation) allows your AI to answer questions using local documents, without training or uploading those documents to a cloud model.

In Open WebUI, open **Admin Panel → Settings → Documents** and verify these settings.

| Setting | Value |
| --- | --- |
| Embedding engine | Ollama |
| Embedding model | `qwen3-embedding-cn:0.6b` |
| Embedding URL | `http://127.0.0.1:11434` |
| Document extraction | Default local extractor |
| Embedding batch size | 1 |
| Chunk size | 800 |
| Chunk overlap | 100 |
| Retrieved chunks (Top K) | 5 |
| Hybrid search / reranking | Disabled |

Save changes if necessary. UI labels may vary; saved settings can override environment defaults. Keep external OCR, web search, cloud embeddings and external document-processing services disabled.

Open **Workspace → Knowledge**, create a knowledge base, upload an authorised text document or a text-based PDF, and attach the knowledge base to a chat. Use the selected reasoning model to ask questions about the document.

For initial testing, create a file containing the harmless fictional statement below:

```bash
printf 'Project Cedar is a fictional test project. Its reporting deadline is 09:15 on the third Monday.\n' > "$HOME/Desktop/project-cedar-test.txt"
```

Upload it to a new test knowledge base. Ask: **What is Project Cedar's reporting deadline? Cite the source.** Verify that the correct answer comes from the uploaded document.

## 10. Verify the entire setup works offline

After software and model downloads are complete:

1. Turn off Wi-Fi and disconnect Ethernet, any VPN and other internet connections.
2. Stop Open WebUI (Control + C), quit Ollama, and reopen Ollama. Restart Open WebUI using Step 8.
3. Open [http://127.0.0.1:8080](http://127.0.0.1:8080).
4. Create a new chat with each installed reasoning model. Use one model at a time.
5. Upload and index a new fictional test document, then ask a question about it.
6. In another Terminal, verify that both services are listening on loopback:

```bash
lsof -nP -iTCP:11434 -sTCP:LISTEN
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Both services should listen only on local addresses, not on wildcard addresses such as `*:8080`.

**Installation is complete only when local chat, embeddings and new document indexing work while disconnected.** Application offline settings alone are not a network security boundary. Keep actual network access disabled for sensitive offline work, and upload only documents you are authorised to process.

## Daily use

- Start Ollama from Applications. After restarting macOS, reapply the four `launchctl setenv` commands in Step 1 if needed, then restart Ollama.
- Start Open WebUI with the command in Step 8 and open the local browser address.
- Stop Open WebUI with Control + C. Quit Ollama when finished.
- Chats and the local knowledge database are stored in `~/.local-ai/data`; Ollama models are stored in `~/.ollama/models`. Protect and back up these directories.

## References

- [Ollama — macOS installation and local configuration](https://docs.ollama.com/macos) · [FAQ](https://docs.ollama.com/faq) · [Context length](https://docs.ollama.com/context-length) · [GGUF import](https://docs.ollama.com/import)
- [ModelScope CLI](https://www.modelscope.ai/docs/sdk/cli)
- [Tsinghua PyPI mirror](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)
- [Open WebUI — Quick Start](https://docs.openwebui.com/getting-started/quick-start/) · [Environment settings](https://docs.openwebui.com/reference/env-configuration/) · [Offline mode](https://docs.openwebui.com/tutorials/maintenance/offline-mode/)

**Guide status (25 December 2026):** All four downloads and Ollama imports were confirmed on the target Mac, and the Ollama and Open WebUI settings shown above were observed. Successful local chat with each model, embedding generation and the disconnected RAG test still need to be confirmed.
