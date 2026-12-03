# Run Qwen 3.6 35B A3B Coding on Kaggle

Ollama-only Kaggle notebook adapted from [DevZoneX Strata Kaggle](https://github.com/iAmAjayTeli/devzonex-strata-kaggle). Strata, routing, and second-backend logic are removed.

- Model: `qwen3.6:35b-a3b-coding` (editable)
- Context: 65,536 tokens (64K)
- Vision: requested ON; notebook warns if model metadata does not advertise image support
- Backend: Ollama only
- API verification: after model download and server startup
- API/access information: separate final notebook cell

## Run

1. Open [the notebook](notebooks/Run_Qwen_Ollama_Kaggle.ipynb).
2. In Kaggle, enable Internet and choose a GPU accelerator.
3. Run cells in order. The notebook has six compact code cells.
4. For a remote named Cloudflare Tunnel, add Kaggle Secret `CLOUDFLARE_TUNNEL_TOKEN`. Configure Cloudflare Access for the tunnel hostname before connecting a remote client.

[![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/kernels/welcome?src=https://github.com/rupenkashyap99-sys/Run-qwen3.6-35b-a3b-coding-kaggle/blob/main/notebooks/Run_Qwen_Ollama_Kaggle.ipynb)

## Important security and compatibility notes

Ollama's local API does **not** issue or validate API keys by default. A Cloudflare Quick Tunnel alone is public and unauthenticated. This project does not generate a fake key or expose a raw public Quick Tunnel. Use a named Cloudflare Tunnel protected by a Cloudflare Access policy; store its tunnel token only in Kaggle Secrets. The last cell displays connection information and explains the API-key limitation without printing secrets.

The requested model tag must exist in the Ollama registry. If `ollama pull` cannot find it, verify the exact tag and edit `MODEL`. Vision only works if the chosen model supports image input. A 35B-class model at 64K context may exceed Kaggle memory; the preflight reports resources but cannot guarantee fit or speed.

## Notebook layout

1. Configuration
2. Install Ollama and cloudflared
3. Hardware preflight and model download
4. Start Ollama and optional named tunnel
5. Verify API and write OpenCode config
6. Final API/access information (separate cell)

Model weights are not included. Follow the model publisher's license and terms.
