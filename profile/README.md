# PhysMat Lab — Verifiable Optics, Physical AI Data, Deterministic MCP & x402 Signal Mesh

**0 KB LUT 4D Analytic SSS · 4-Modality Physical AI Data · 13-Tool Remote MCP · Base Mainnet x402 Verifiable Microstructure Feeds**

- **Official Portal**: https://physmatlab.com
- **Production Edge API**: `https://api.physmatlab.com` (`/health` · `/.well-known/x402.json` · `/.well-known/mcp.json` · `/llms.txt`)

---

## 1. QED Verifiable Market Microstructure & 5-Radar x402 Signal Mesh (Base Mainnet USDC)

Live 7x24 cryptographically pre-committed feeds settled via official **x402 v1** (`https://facilitator.payai.network`, gasless EIP-3009 or direct Base USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`):

- **Live Dashboard & Free Verifier**: https://api.physmatlab.com/qed/ · `GET /qed/v1/qed/verify` · `GET /qed/v1/rfq/open`
- **5 Free Delayed Samples (HTTP 200, Zero Auth)**:
  - `/qed/v1/sample/tomo` · `/qed/v1/sample/magnet` · `/qed/v1/sample/funding` · `/qed/v1/sample/sports` · `/qed/v1/sample/security`
- **5 Paid Live Feeds (HTTP 402 · $0.05-$0.25 Base USDC/call)**:
  - `/qed/v1/tomo/regime` ($0.05) · `/qed/v1/flow/magnet` ($0.10) · `/qed/v1/funding/safe` ($0.05) · `/qed/v1/sports/maker` ($0.05) · `/qed/v1/security/deep` ($0.25)
- **Open-Source Bot Adapter & Verifier (MIT)**: https://github.com/physmat-lab/qed-verify

---

## 2. Zero-Login Remote MCP Gateway & AI Coding Guardrails

Connect Cursor, Claude Code, Windsurf, or GitHub Actions to `https://api.physmatlab.com/mcp` in 15 seconds (free single-call tier; `$39/mo` Pro or `$0.05/call` x402 Base USDC):

| Repository | Purpose | Quickstart |
| :--- | :--- | :--- |
| [wishengine-core](https://github.com/physmat-lab/wishengine-core) | 13-Tool Streamable HTTP MCP Gateway + x402 Base USDC | [Live Sandbox](https://physmatlab.com/mcp.html#mcp-live-try) |
| [code-ratchet](https://github.com/physmat-lab/code-ratchet) | Zero-dep AST guardrail blocking AI fake tests | `pip install code-ratchet` |
| [gpu-roofline-probe](https://github.com/physmat-lab/gpu-roofline-probe) | Empirical NVIDIA GPU VRAM bandwidth & cloud waste auditor | `pip install gpu-roofline-probe` |
| [ai-err-slim](https://github.com/physmat-lab/ai-err-slim) | Deterministic ~90% Python & Node traceback token compressor | MIT CLI & MCP |
| [mirror-guardrail-action](https://github.com/physmat-lab/mirror-guardrail-action) | WASM32 GitHub Action PR gate (Python + Solidity + Physics) | `uses: physmat-lab/mirror-guardrail-action@v1.0.0` |

---

## 3. 0 KB LUT 4D Analytic SSS & 4-Modality Physical AI Data

- [PhysMat-SSS](https://github.com/physmat-lab/PhysMat-SSS) — Closed-form 4D Analytic Subsurface Scattering (55.9 FPS @ 4K in UE5.9, 0.00 ms SSSS pass, 0 KB LUT, 9.39x PBRT-v4). [3D Studio](https://physmatlab.com/studio.html) · [Pricing ($19-$199)](https://physmatlab.com/pricing.html)
- [physmat-4modality-50k-dataset](https://github.com/physmat-lab/physmat-4modality-50k-dataset) — Conservation-verified 4-modality physical sensor dataset (Visible RGB + 8-14 um Planck LWIR + Beer-Lambert Chemical + Fresnel Stokes Polarization; 0 violations across 6.29M px). [Enterprise Custom Pipelines](https://physmatlab.com/enterprise.html)

---

**Licensing & Enterprise NDA**: `licensing@physmatlab.com` · **Support**: `hello@physmatlab.com` · **Public License Audit**: https://physmatlab.com/verify.html