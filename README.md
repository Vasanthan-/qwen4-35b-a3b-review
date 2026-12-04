---
title: Qwen4-35B-A3B 8GB VRAM Review
emoji: 🚀
colorFrom: blue
colorTo: purple
sdk: static
pinned: false
---

# 8 GB VRAM Reality Check: Why Only 3 Local Models Survived End-to-End Testing

## Executive Summary
Running local LLMs on an **8 GB VRAM** desktop with a **LAN RAG server** (`Qdrant + bge-m3:latest + Desktop BM25` on `192.168.1.9`) reveals a sharp divide between **benchmark-only models** and **production survivors**.

Out of 9 models tested, **only 3 delivered end-to-end** across grounded coding, official docs, self-contained 2026 UI, and interactive visual demos:
1. **Qwen4-35B-A3B (`UD-Q3_K_XL`)** — `llama-b12973-bin-win-cuda-12.4-x64` (`--fit on -c 65536 -ctk q4_0 -ctv q4_0 --flash-attn on --moe-cache-mib 2048 --moe-cache-cpu-share 0`)
2. **Qwen3.5 4B** — Fast 4B daily driver (`83–109 tok/s`)
3. **Ornith 35B** — Reliable 35B backup (`35–44 tok/s`)

---

## 1. The Final 3 vs. The Field

| Model | Codebase RAG v2 | Official Docs | 5-Domain RAG | Real-Work Prod | Self-Contained UI | YouTube Demos | Creativity | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Qwen4-35B-A3B** | **1.00** | **1.00** | **1.00** | **1.00** | **1.00 (7/7)** | **1.00 (4/4)** | **0.67 (#1)** | **#1 Overall Survivor** |
| **Qwen3.5 4B** | **1.00** | **1.00** | `0.80` | `0.78` | `0.86` (6/7) | **1.00 (4/4)** | **0.67 (#1)** | **#1 Fast 4B Survivor** |
| **Ornith 35B** | `0.92` | **1.00** | `0.93` | **1.00** | **1.00 (7/7)** | **1.00 (4/4)** | `0.55` | **#2 Heavy Survivor** |
| **Dory 4B** | `0.92` | `0.89` | **1.00** | **1.00** | `0.29` (`0` chars) | `0.00` (`0/4`) | `0.44` | *Collapsed on UI/Visuals* |
| **Spark 4B** | **1.00** | **1.00** | **1.00** | `0.89` | `0.29` (`0` chars) | `0.00` (`0/4`) | `0.44` | *Collapsed on UI/Visuals* |
| **LFM3 1.7B** | `0.92` | `0.44` | `0.60` | `0.89` | — | — | `0.33` | *No-RAG utility only* |
| **Bonsai 2.5 27B** | `0.92` | — | — | — | — | — | — | *Retired (`11.0 tok/s`)* |
| **Flint** | `0.83` | — | — | — | — | — | `0.44` | *Retired* |

---

## 2. Why "100% Benchmark" Models Still Failed in the End
- **Spark 4B & Dory 4B:** Both scored **1.00** on structured 5-Domain Knowledge and Docs prompts, yet **both emitted `0` characters** on the self-contained 2026 UI (`0.29`) and all 4 YouTube Visual Demos (`0.00`, `0/4`). They burned their entire `8,192`-token budget inside `<think>` loops without producing final code.
- **LFM3 1.7B:** At `212 tok/s` without RAG it scored `0.93`, but adding multi-chunk RAG context diluted its small attention window (`0.60`), making it unsuitable for grounded engineering.
- **Bonsai 2.5 27B & Flint:** Too slow (`11.0 tok/s`) or too inaccurate (`0.83` RAG v2, `0.44` creativity) to justify keeping.

---

## 3. Real-World Lessons From Testing
1. **Static checks lie; browser & `node --check` catch real bugs:** Early canvas demos passed simple tag checks (`<canvas>` + `</html>`) while hiding `SyntaxError` and `IndexSizeError` bugs. Adding `node --check` + live browser verification caught them immediately.
2. **Offline `file://` HTML must be self-contained:** External CDNs (`cdn.tailwindcss.com`) failed to load in local `file://` views, turning dashboards into unstyled black-and-white text. Enforcing inline `<style>` CSS solved it.
3. **2-Round Vision works on 8 GB VRAM:** Passing a 1024×633 screenshot + generating 8K tokens in one shot timed out. Splitting into **Round 1 (Visual Spec Extraction)** + **Round 2 (HTML Generation)** let **Qwen4-35B-A3B Vision** hit **1.00 (7/7)** and **Ornith 35B Vision** hit **0.71 (5/7)**.

---

## 4. Final Ranking & Reality Check (From the YouTube Demos & Real-Work)
1. **#1 — Qwen4-35B-A3B (`41–49 tok/s`, True Production #1):** The **only** model that hit **1.00** on Codebase RAG v2, Official Docs, 5-Domain Knowledge, Real-Work Production, Self-Contained UI (`7/7`), Vision UI (`7/7`), and YouTube Demos (`4/4`, `20,533`-char `snow_globe.html`), while tying for `#1` in Creativity (`0.67`). Genuinely usable for complex multi-file coding, UI, and physics without babysitting.
2. **#2 — Ornith 35B (`35–44 tok/s`, Reliable Heavy Backup):** Hit **1.00** on Official Docs, Real-Work Production, Self-Contained UI (`7/7`), and YouTube Demos (`4/4`), plus `0.92–0.93` on RAG v2 / 5-Domain. Slower than Qwen4 (needed 2 rounds on Pelican & Snow Globe), but far more reliable on complex logic than any 4B model.
3. **#3 — Qwen3.5 4B (`83–109 tok/s`, Fast Daily Assistant — Not a 35B Replacement):** Even though it scored **1.00 (4/4)** on `node --check` YouTube Demos and **1.00** on RAG v2 / Official Docs, its **Real-Work Production (`0.78`)** and **5-Domain (`0.80`)** scores — plus the live browser `IndexSizeError` / `SyntaxError` bugs caught earlier — show that a 4B model still cuts corners on complex logic. Great for fast daily snippets and quick edits, not a replacement for **Qwen4-35B-A3B** on production work.

## 5. Verified Interactive Demos
- **Qwen4-35B-A3B:** [pelican_bicycle.svg](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen4_35b/pelican_bicycle.svg) • [bouncing_ball_hexagon.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen4_35b/bouncing_ball_hexagon.html) • [solar_system.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen4_35b/solar_system.html) • [snow_globe.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen4_35b/snow_globe.html) • [ui_qwen4_35b_vision.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/ui_qwen4_35b_vision.html)
- **Qwen3.5 4B:** [pelican_bicycle.svg](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen3.5_4b/pelican_bicycle.svg) • [bouncing_ball_hexagon.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen3.5_4b/bouncing_ball_hexagon.html) • [solar_system.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen3.5_4b/solar_system.html) • [snow_globe.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_qwen3.5_4b/snow_globe.html)
- **Ornith 35B:** [pelican_bicycle.svg](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_ornith35b/pelican_bicycle.svg) • [bouncing_ball_hexagon.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_ornith35b/bouncing_ball_hexagon.html) • [solar_system.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_ornith35b/solar_system.html) • [snow_globe.html](file:///C:/Users/Vasanthan/.gemini/antigravity/brain/7f1b0dc5-f03b-4d35-839b-abfe86a1ca0b/demos_ornith35b/snow_globe.html)
