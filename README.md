# Run Qwen 3.6 35B A3B Coding on Kaggle

Ollama-only Kaggle notebook adapted from [DevZoneX Strata Kaggle](https://github.com/iAmAjayTeli/devzonex-strata-kaggle). Strata, routing, and second-backend logic are removed.

- Model: `qwen3.6:35b-a3b-coding` (editable)
- Context: 65,536 tokens (64K)
- Vision: requested ON; notebook warns if model metadata does not advertise image support
- Backend: Ollama only
- API verification: after model download and server startup
- API/access information: separate final notebook cell

## Import notebook into Kaggle

Click the Kaggle import button:

[![Import Notebook to Kaggle](https://img.shields.io/badge/Import%20Notebook-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/kernels/welcome?src=https://raw.githubusercontent.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb)

Or open the notebook directly: [Run_Qwen_Ollama_Kaggle.ipynb](https://github.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/blob/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb).

### Copy Kaggle import link

GitHub shows a **Copy** control on the code block below. Tap it to copy the complete import URL.

```text
https://www.kaggle.com/kernels/welcome?src=https://raw.githubusercontent.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb
```

### GitHub import link (manual import)

If the Kaggle button does not open the notebook, import it from GitHub inside Kaggle:

1. Open Kaggle Notebooks.
2. Choose **File → Open/Upload Notebook → GitHub** (menu wording may vary).
3. Paste this GitHub notebook URL:

```text
https://github.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/blob/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb
```

[Open notebook source on GitHub](https://github.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/blob/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb).

## Before running

1. In Kaggle, enable Internet and choose a GPU accelerator.
2. Open the imported notebook and run cells from top to bottom.
3. For a remote named Cloudflare Tunnel, add Kaggle Secret `CLOUDFLARE_TUNNEL_TOKEN`.
4. Configure Cloudflare Access for the tunnel hostname before connecting a remote client.

## Important security and compatibility notes

Ollama's local API does **not** issue or validate API keys by default. A Cloudflare Quick Tunnel alone is public and unauthenticated. This project does not generate a fake key or expose a raw public Quick Tunnel. Use a named Cloudflare Tunnel protected by a Cloudflare Access policy; store its tunnel token only in Kaggle Secrets. The last cell displays connection information and explains the API-key limitation without printing secrets.

The requested model tag must exist in the Ollama registry. If `ollama pull` cannot find it, verify the exact tag and edit `MODEL`. Vision only works if the chosen model supports image input. A 35B-class model at 64K context may exceed Kaggle memory; the preflight reports resources but cannot guarantee fit or speed.

## Notebook layout

1. User configuration
2. Install Ollama and cloudflared
3. Hardware preflight and model download
4. Start Ollama and optional named tunnel
5. Verify API and write OpenCode config
6. Final API/access information (separate last code cell)

Model weights are not included. Follow the model publisher's license and terms.
