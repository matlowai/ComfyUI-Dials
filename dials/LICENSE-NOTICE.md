# License notice for the dial weight files in this folder

The MiniMax H3 `h3_*.safetensors` dial files in this folder and the `h3p_*.safetensors` probe vectors under `_probes/`
are Model Derivatives of MiniMax H3 (vectors computed from its text encoder, `condition_proj` and `token_refiner`
weights). **These MiniMax H3 files only** are subject to the MiniMax H3 Community License Agreement. A copy is in
`LICENSE-MiniMax-H3-Community.txt`; the required notice is in `NOTICE`. Use them only within the Agreement's Applicable
Territory and according to its Acceptable Use Policy.

Ideogram 4.6 dial files (`ig46_*.safetensors`) are prompt-pair vectors computed from Ideogram 4.6 Dev and Qwen3-VL-8B
(`llm_cond_proj` seam) and are not MiniMax H3 derivatives.

Everything else in the ComfyUI-Dials repository (node code, workflows, pair files, scripts, docs) is AGPL-3.0; see
`../LICENSE`.
