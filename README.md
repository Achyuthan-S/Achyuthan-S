<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/term-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/term-light.svg">
  <img alt="Terminal session: Achyuthan Sivasankar, research assistant at NYU, 43 PRs merged upstream, plus 1 co-authored" src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/term-dark.svg" width="100%">
</picture>

<div align="center">
  <sub><b>CONTRIBUTES TO &nbsp;·&nbsp; FRONTIER LLM TRAINING &amp; INFERENCE</b></sub>
  <br/><br/>
  <a href="https://github.com/vllm-project"><img src="https://github.com/vllm-project.png?size=160" width="60" height="60" alt="vLLM" /></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/NVIDIA"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/nvidia-logo.svg" width="60" height="60" alt="NVIDIA" /></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/deepspeedai"><img src="https://github.com/deepspeedai.png?size=160" width="60" height="60" alt="DeepSpeed" /></a>
</div>

---

## `$ cat about.md`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/neofetch-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/neofetch-light.svg">
  <img alt="neofetch: Choromanska Lab NYU, 43 PRs merged upstream plus 1 co-authored, 2 preprints" src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/neofetch-dark.svg" width="100%">
</picture>

Open to **research internships, PhD positions, and ML-systems / research-engineering roles** in efficient training, sparse MoE, and world models.

---

## `$ git log --merged --upstream`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/upstream-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/upstream-light.svg">
  <img alt="git log: recent merged upstream PRs and merges per organisation" src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/upstream-dark.svg" width="100%">
</picture>

<div align="center">
  <img src="https://img.shields.io/badge/PRs_MERGED-43_%2B_1_co--authored-3FB950?style=for-the-badge&labelColor=0D1117" height="30" alt="43 PRs merged, plus 1 co-authored" />
  &nbsp;
  <img src="https://img.shields.io/badge/UPSTREAM_ORGS-4-58A6FF?style=for-the-badge&labelColor=0D1117" height="30" alt="4 upstream orgs" />
  &nbsp;
  <img src="https://img.shields.io/badge/PREPRINTS-2-D29922?style=for-the-badge&labelColor=0D1117" height="30" alt="2 preprints" />
</div>

<br/>

<img src="https://img.shields.io/badge/SUBSYSTEMS-161B22?style=for-the-badge&labelColor=6B7A90" height="24" alt="SUBSYSTEMS" />
<sub>The stack top to bottom, derived from the files each PR changed. Every merge counted once.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-light.svg">
  <img alt="The LLM stack top to bottom, with the organisations each layer landed in" src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-dark.svg" width="100%">
</picture>

<br/>

<img src="https://img.shields.io/badge/FEATURED-161B22?style=for-the-badge&labelColor=3FB950" height="28" alt="FEATURED" />

<sub>Four that show the range: a subsystem designed, a measured speedup at scale, layouts that used to be unconvertible, and a silent corruption caught.</sub>

<table>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8385"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><b>Introduced an affine IR</b> for tensor-parallel shard geometry — executable offsets and strides with a specification document. Landed deliberately inert: its tests had to reproduce the existing conversion arithmetic before anything depended on it. It is now a shared subsystem: eighteen merged PRs by <a href="https://github.com/jinyouzhi">@jinyouzhi</a> and <a href="https://github.com/0z5a">@0z5a</a> extend it, and the traffic runs both ways &mdash; #9145 below prices plans through the <code>schedule_transfers</code> API @0z5a added in #9027, and #9052 builds on #9010, #9070 and #9093.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8385"><img src="https://img.shields.io/badge/merged-%238385-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8385" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/6973"><strong>NVIDIA/Megatron-LM</strong></a><br/>
      <sub><b>Overlaps the MFSDP v2 DP-outer gradient reduction on its own CUDA stream</b> (opt-in). NVIDIA measured ~2% (591.5 → 602.8 TFLOPS/GPU) on DeepSeek-V4-Flash across 128 GB200s; the gain depends on configuration. Five approvals including Jared Casper; finalised with <a href="https://github.com/wujingyue">@wujingyue</a>. Series: <a href="https://github.com/NVIDIA/Megatron-LM/pull/5743">#5743</a> → <a href="https://github.com/NVIDIA/Megatron-LM/pull/5972">#5972</a> → #6973.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/6973"><img src="https://img.shields.io/badge/merged-%236973-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #6973" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8575"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><b>Made three refused layouts convertible</b> — GPTBigCode and Yuan shared-QK now describe themselves through segment lists and block selections, geometry that a single partition dimension cannot express.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8575"><img src="https://img.shields.io/badge/merged-%238575-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8575" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/vllm-project/vllm/pull/49226"><strong>vllm-project/vllm</strong></a><br/>
      <sub><b>Four lines, one silent corruption.</b> Disables cross-layer KV blocks under per-token-head quantization, where <code>OffloadingConnector</code> was corrupting the KV cache.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/vllm-project"><img src="https://img.shields.io/badge/vLLM-21262d?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAIAAAAlC%2BaJAAAEVklEQVR4nOyaW3PbRBTH17Iu9kqW5CQOmUlru6EJl%2BFSCJdCn%2FkQvFJguAyfiufCA%2FDCAzwwAwzMpEwhtpNML%2BFiuylJ42BbvkgrRvaguHZWe1YWkTvj31vko939R9rd%2Fzkr0XVd9DgjxD2AaZkLiJu5gLiZC%2FifIYQRIJ7TQPj5p4O%2B3iZYcd962hVF6jhnUUDPRt9UyFe%2FulYfvf1stddbfGwE2AR9t%2BsN%2Fdjy%2FkwmyGqmgzEOuGVWBBCCfrhDvrzlPmieXizobU1NB984EwJ%2B%2BcO9sUVqjfHrl8x28L8%2FfgHlGvpsy7l7ePavRaONcTa4hdgE7B%2BiG1tOqUYN0KT%2BkkpSqVRwOzEIqDfQF7ecn%2B6iYB%2Bf1y1VVZmtnauAh230%2BU3y4x2XAHKQgtFWVY0ZRhdgt4nT5R0iEpKCpNN%2B%2FHaHfH8bmj9d9J7AE8wwqoDe0c2Tnz8BdnaK%2BqR29VPai1uqQkdvKr1cJhmwf%2FlQvZC8fE3Mvgjsz8fu243GxHI4oNlF9yirzSQFg72ADgkyc3jjQ2iHAHbqLF82Qj5jRSBAXnpNXHgZ3mswlTr0%2FUkg96LBcBA%2BDDuNL78L7JXJ7n1o5BLuLmhiMpmEBDMEyLmrovEctGc6zQ766xgaXARPAFBCgzc%2BgPZMp1znCF7zdgD2FjaELUBefnP6h1CpO8BISSCrejedZphQH1BKiZ%2F6GNgcDfgEWNUsDacEAZrrguLk3OtiNvxy9LCFJq0yjbwBskA%2BUKF4%2FTq80THKXDuAzjEBOATIuTdCbMxDyjXoDqAknVXdYVroUTjKKnjjI3jwKNtVaOTAwEEX0CEcAuSlV8WFV7haR8hb%2Fk860OC8zrEDDOErbOH197jiB%2B8PxwQo6FAL5MMnwHsI2Stct%2ByALRCW7BXdlWWZq33u0iKXOyIu2juABhf4358wAryNGbwc%2FXnkpQFA1gBFlEnCFHfhy1GFYwdwizwWyCeMgMFMeAkSWbkPnQC5dNdURUgOOUbI8jpef58Z4xC0B7ZAeYN7%2FRkSUoDnjszng2P2D5HVhzaYz%2FBZIJ%2FwBxxp1kPYrkIngMCTQ07cGxZl%2BZpoBuUJJbAFWtE6pqbALfQoUx0xBSxHnT66%2FQDaDqQKTWMqAV7GvLB55k97BwhSPxyyZrTCTYAIDvnw5XfOvA7fAVKivZKxuSz0KNMK8PIE84XJ67tgC3Qh01FxOpFIhBtABMeskxmz1UP7R9DbeVOwMSIQMMgTHsmYK3WOCVCAnQPQiOage6yK%2BlsVWkRRpX4ICz1KNALkxU3RPLWoJXgOCS7i0ojsU4P0f8na381HjkqDyfOnYGNEJkDx8oQrXDWsQRl0ZgT4M%2BHesQKMN5ReThckSZqm0ygFDJajzd9PoGXNotGG10BpRHxKKV66fuHAdmxQHvnMYpN5js0kEflnl61Wy7IsYHA2mwUeZNCIXsA5M%2BtfbDGZC4ibuYC4mQuIm38DAAD%2F%2F%2B19NjEX7JQMAAAAAElFTkSuQmCC&labelColor=21262d" alt="vLLM" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/vllm-project/vllm/pull/49226"><img src="https://img.shields.io/badge/merged-%2349226-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #49226" height="28" /></a>
    </td>
  </tr>
</table>

<br/>

<img src="https://img.shields.io/badge/EVERY_MERGE-161B22?style=for-the-badge&labelColor=6B7A90" height="24" alt="EVERY MERGE" />

<sub>All forty-four, newest first within each organisation: forty-three authored, plus one co-authored fix.</sub>

<img src="https://img.shields.io/badge/NVIDIA-76B900" height="26" alt="NVIDIA" /> &nbsp;<sub><b>10 merged</b></sub>

<table>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/10156"><strong>NVIDIA/Megatron-LM</strong></a><br/>
      <sub>Lets Transformer Engine write fused weight gradients straight into the MFSDP v2 reduce-scatter buffer, removing a copy per microbatch.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/10156"><img src="https://img.shields.io/badge/merged-%2310156-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #10156" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/6973"><strong>NVIDIA/Megatron-LM</strong></a><br/>
      <sub>Overlaps the MFSDP v2 DP-outer gradient reduction on its own CUDA stream (opt-in). NVIDIA measured ~2% (591.5 &rarr; 602.8 TFLOPS/GPU) on DeepSeek-V4-Flash across 128 GB200s; the gain depends on configuration. Five approvals including Jared Casper; finalised with <a href="https://github.com/wujingyue">@wujingyue</a>.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/6973"><img src="https://img.shields.io/badge/merged-%236973-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #6973" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/5972"><strong>NVIDIA/Megatron-LM</strong></a><br/>
      <sub>Supports HFSDP deferred DP-outer gradient reduction in experimental Megatron-FSDP</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/5972"><img src="https://img.shields.io/badge/merged-%235972-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #5972" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/5743"><strong>NVIDIA/Megatron-LM</strong></a><br/>
      <sub>Supports HSDP deferred DP-outer gradient reduction in experimental Megatron-FSDP</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA/Megatron-LM/pull/5743"><img src="https://img.shields.io/badge/merged-%235743-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #5743" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2998"><strong>NVIDIA-NeMo/Automodel</strong></a><br/>
      <sub>Collapses every guard into one per-class <code>TieSupport</code> (BOTH / TIED_ONLY / UNTIED_ONLY) + a <code>from_pretrained</code> flip check</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2998"><img src="https://img.shields.io/badge/merged-%232998-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #2998" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2896"><strong>NVIDIA-NeMo/Automodel</strong></a><br/>
      <sub>Completes the guards for the remaining #2512 model families</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2896"><img src="https://img.shields.io/badge/merged-%232896-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #2896" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Megatron-Bridge/pull/4601"><strong>NVIDIA-NeMo/Megatron-Bridge</strong></a><br/>
      <sub>Makes the finetuning batch sampler epoch-aware, so checkpoint resume stops replaying the wrong data</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Megatron-Bridge/pull/4601"><img src="https://img.shields.io/badge/merged-%234601-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #4601" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2805"><strong>NVIDIA-NeMo/Automodel</strong></a><br/>
      <sub>Rejects <code>tie_word_embeddings=True</code> on separate-head families instead of silently mis-loading</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2805"><img src="https://img.shields.io/badge/merged-%232805-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #2805" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2732"><strong>NVIDIA-NeMo/Automodel</strong></a><br/>
      <sub>Resolves <code>tie_word_embeddings</code> top-level-first, matching HF tying semantics</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2732"><img src="https://img.shields.io/badge/merged-%232732-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #2732" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2601"><strong>NVIDIA-NeMo/Automodel</strong></a><br/>
      <sub>Re-ties <code>lm_head</code> to the active <code>embed_tokens</code> on the Gemma4 MoE path (backported to <code>r0.5.0</code> by the release bot as #2709)</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/NVIDIA"><img src="https://img.shields.io/badge/NVIDIA-21262d?style=flat-square&logo=nvidia&logoColor=76B900&labelColor=21262d" alt="NVIDIA" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/NVIDIA-NeMo/Automodel/pull/2601"><img src="https://img.shields.io/badge/merged-%232601-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #2601" height="28" /></a>
    </td>
  </tr>
</table>

<img src="https://img.shields.io/badge/VLLM-38BDF8" height="26" alt="vLLM" /> &nbsp;<sub><b>4 merged</b></sub>

<table>
  <tr>
    <td>
      <a href="https://github.com/vllm-project/vllm/pull/49226"><strong>vllm-project/vllm</strong></a><br/>
      <sub>Disables cross-layer KV blocks under per-token-head quant — stops <code>OffloadingConnector</code> corrupting the KV cache</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/vllm-project"><img src="https://img.shields.io/badge/vLLM-21262d?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAIAAAAlC%2BaJAAAEVklEQVR4nOyaW3PbRBTH17Iu9kqW5CQOmUlru6EJl%2BFSCJdCn%2FkQvFJguAyfiufCA%2FDCAzwwAwzMpEwhtpNML%2BFiuylJ42BbvkgrRvaguHZWe1YWkTvj31vko939R9rd%2Fzkr0XVd9DgjxD2AaZkLiJu5gLiZC%2FifIYQRIJ7TQPj5p4O%2B3iZYcd962hVF6jhnUUDPRt9UyFe%2FulYfvf1stddbfGwE2AR9t%2BsN%2Fdjy%2FkwmyGqmgzEOuGVWBBCCfrhDvrzlPmieXizobU1NB984EwJ%2B%2BcO9sUVqjfHrl8x28L8%2FfgHlGvpsy7l7ePavRaONcTa4hdgE7B%2BiG1tOqUYN0KT%2BkkpSqVRwOzEIqDfQF7ecn%2B6iYB%2Bf1y1VVZmtnauAh230%2BU3y4x2XAHKQgtFWVY0ZRhdgt4nT5R0iEpKCpNN%2B%2FHaHfH8bmj9d9J7AE8wwqoDe0c2Tnz8BdnaK%2BqR29VPai1uqQkdvKr1cJhmwf%2FlQvZC8fE3Mvgjsz8fu243GxHI4oNlF9yirzSQFg72ADgkyc3jjQ2iHAHbqLF82Qj5jRSBAXnpNXHgZ3mswlTr0%2FUkg96LBcBA%2BDDuNL78L7JXJ7n1o5BLuLmhiMpmEBDMEyLmrovEctGc6zQ766xgaXARPAFBCgzc%2BgPZMp1znCF7zdgD2FjaELUBefnP6h1CpO8BISSCrejedZphQH1BKiZ%2F6GNgcDfgEWNUsDacEAZrrguLk3OtiNvxy9LCFJq0yjbwBskA%2BUKF4%2FTq80THKXDuAzjEBOATIuTdCbMxDyjXoDqAknVXdYVroUTjKKnjjI3jwKNtVaOTAwEEX0CEcAuSlV8WFV7haR8hb%2Fk860OC8zrEDDOErbOH197jiB%2B8PxwQo6FAL5MMnwHsI2Stct%2ByALRCW7BXdlWWZq33u0iKXOyIu2juABhf4358wAryNGbwc%2FXnkpQFA1gBFlEnCFHfhy1GFYwdwizwWyCeMgMFMeAkSWbkPnQC5dNdURUgOOUbI8jpef58Z4xC0B7ZAeYN7%2FRkSUoDnjszng2P2D5HVhzaYz%2FBZIJ%2FwBxxp1kPYrkIngMCTQ07cGxZl%2BZpoBuUJJbAFWtE6pqbALfQoUx0xBSxHnT66%2FQDaDqQKTWMqAV7GvLB55k97BwhSPxyyZrTCTYAIDvnw5XfOvA7fAVKivZKxuSz0KNMK8PIE84XJ67tgC3Qh01FxOpFIhBtABMeskxmz1UP7R9DbeVOwMSIQMMgTHsmYK3WOCVCAnQPQiOage6yK%2BlsVWkRRpX4ICz1KNALkxU3RPLWoJXgOCS7i0ojsU4P0f8na381HjkqDyfOnYGNEJkDx8oQrXDWsQRl0ZgT4M%2BHesQKMN5ReThckSZqm0ygFDJajzd9PoGXNotGG10BpRHxKKV66fuHAdmxQHvnMYpN5js0kEflnl61Wy7IsYHA2mwUeZNCIXsA5M%2BtfbDGZC4ibuYC4mQuIm38DAAD%2F%2F%2B19NjEX7JQMAAAAAElFTkSuQmCC&labelColor=21262d" alt="vLLM" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/vllm-project/vllm/pull/49226"><img src="https://img.shields.io/badge/merged-%2349226-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #49226" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/vllm-project/vllm/pull/47379"><strong>vllm-project/vllm</strong></a><br/>
      <sub>Recovers the raw tail when the GPT-OSS Harmony parser ends non-terminal (Responses API) &mdash; <b>co-authored</b>, PR opened by <a href="https://github.com/yzong-rh">@yzong-rh</a></sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/vllm-project"><img src="https://img.shields.io/badge/vLLM-21262d?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAIAAAAlC%2BaJAAAEVklEQVR4nOyaW3PbRBTH17Iu9kqW5CQOmUlru6EJl%2BFSCJdCn%2FkQvFJguAyfiufCA%2FDCAzwwAwzMpEwhtpNML%2BFiuylJ42BbvkgrRvaguHZWe1YWkTvj31vko939R9rd%2Fzkr0XVd9DgjxD2AaZkLiJu5gLiZC%2FifIYQRIJ7TQPj5p4O%2B3iZYcd962hVF6jhnUUDPRt9UyFe%2FulYfvf1stddbfGwE2AR9t%2BsN%2Fdjy%2FkwmyGqmgzEOuGVWBBCCfrhDvrzlPmieXizobU1NB984EwJ%2B%2BcO9sUVqjfHrl8x28L8%2FfgHlGvpsy7l7ePavRaONcTa4hdgE7B%2BiG1tOqUYN0KT%2BkkpSqVRwOzEIqDfQF7ecn%2B6iYB%2Bf1y1VVZmtnauAh230%2BU3y4x2XAHKQgtFWVY0ZRhdgt4nT5R0iEpKCpNN%2B%2FHaHfH8bmj9d9J7AE8wwqoDe0c2Tnz8BdnaK%2BqR29VPai1uqQkdvKr1cJhmwf%2FlQvZC8fE3Mvgjsz8fu243GxHI4oNlF9yirzSQFg72ADgkyc3jjQ2iHAHbqLF82Qj5jRSBAXnpNXHgZ3mswlTr0%2FUkg96LBcBA%2BDDuNL78L7JXJ7n1o5BLuLmhiMpmEBDMEyLmrovEctGc6zQ766xgaXARPAFBCgzc%2BgPZMp1znCF7zdgD2FjaELUBefnP6h1CpO8BISSCrejedZphQH1BKiZ%2F6GNgcDfgEWNUsDacEAZrrguLk3OtiNvxy9LCFJq0yjbwBskA%2BUKF4%2FTq80THKXDuAzjEBOATIuTdCbMxDyjXoDqAknVXdYVroUTjKKnjjI3jwKNtVaOTAwEEX0CEcAuSlV8WFV7haR8hb%2Fk860OC8zrEDDOErbOH197jiB%2B8PxwQo6FAL5MMnwHsI2Stct%2ByALRCW7BXdlWWZq33u0iKXOyIu2juABhf4358wAryNGbwc%2FXnkpQFA1gBFlEnCFHfhy1GFYwdwizwWyCeMgMFMeAkSWbkPnQC5dNdURUgOOUbI8jpef58Z4xC0B7ZAeYN7%2FRkSUoDnjszng2P2D5HVhzaYz%2FBZIJ%2FwBxxp1kPYrkIngMCTQ07cGxZl%2BZpoBuUJJbAFWtE6pqbALfQoUx0xBSxHnT66%2FQDaDqQKTWMqAV7GvLB55k97BwhSPxyyZrTCTYAIDvnw5XfOvA7fAVKivZKxuSz0KNMK8PIE84XJ67tgC3Qh01FxOpFIhBtABMeskxmz1UP7R9DbeVOwMSIQMMgTHsmYK3WOCVCAnQPQiOage6yK%2BlsVWkRRpX4ICz1KNALkxU3RPLWoJXgOCS7i0ojsU4P0f8na381HjkqDyfOnYGNEJkDx8oQrXDWsQRl0ZgT4M%2BHesQKMN5ReThckSZqm0ygFDJajzd9PoGXNotGG10BpRHxKKV66fuHAdmxQHvnMYpN5js0kEflnl61Wy7IsYHA2mwUeZNCIXsA5M%2BtfbDGZC4ibuYC4mQuIm38DAAD%2F%2F%2B19NjEX7JQMAAAAAElFTkSuQmCC&labelColor=21262d" alt="vLLM" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/vllm-project/vllm/pull/47379"><img src="https://img.shields.io/badge/merged-%2347379-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #47379" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/vllm-project/vllm/pull/47062"><strong>vllm-project/vllm</strong></a><br/>
      <sub>Returns raw output instead of dropping it when Harmony parsing ends in a non-terminal state</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/vllm-project"><img src="https://img.shields.io/badge/vLLM-21262d?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAIAAAAlC%2BaJAAAEVklEQVR4nOyaW3PbRBTH17Iu9kqW5CQOmUlru6EJl%2BFSCJdCn%2FkQvFJguAyfiufCA%2FDCAzwwAwzMpEwhtpNML%2BFiuylJ42BbvkgrRvaguHZWe1YWkTvj31vko939R9rd%2Fzkr0XVd9DgjxD2AaZkLiJu5gLiZC%2FifIYQRIJ7TQPj5p4O%2B3iZYcd962hVF6jhnUUDPRt9UyFe%2FulYfvf1stddbfGwE2AR9t%2BsN%2Fdjy%2FkwmyGqmgzEOuGVWBBCCfrhDvrzlPmieXizobU1NB984EwJ%2B%2BcO9sUVqjfHrl8x28L8%2FfgHlGvpsy7l7ePavRaONcTa4hdgE7B%2BiG1tOqUYN0KT%2BkkpSqVRwOzEIqDfQF7ecn%2B6iYB%2Bf1y1VVZmtnauAh230%2BU3y4x2XAHKQgtFWVY0ZRhdgt4nT5R0iEpKCpNN%2B%2FHaHfH8bmj9d9J7AE8wwqoDe0c2Tnz8BdnaK%2BqR29VPai1uqQkdvKr1cJhmwf%2FlQvZC8fE3Mvgjsz8fu243GxHI4oNlF9yirzSQFg72ADgkyc3jjQ2iHAHbqLF82Qj5jRSBAXnpNXHgZ3mswlTr0%2FUkg96LBcBA%2BDDuNL78L7JXJ7n1o5BLuLmhiMpmEBDMEyLmrovEctGc6zQ766xgaXARPAFBCgzc%2BgPZMp1znCF7zdgD2FjaELUBefnP6h1CpO8BISSCrejedZphQH1BKiZ%2F6GNgcDfgEWNUsDacEAZrrguLk3OtiNvxy9LCFJq0yjbwBskA%2BUKF4%2FTq80THKXDuAzjEBOATIuTdCbMxDyjXoDqAknVXdYVroUTjKKnjjI3jwKNtVaOTAwEEX0CEcAuSlV8WFV7haR8hb%2Fk860OC8zrEDDOErbOH197jiB%2B8PxwQo6FAL5MMnwHsI2Stct%2ByALRCW7BXdlWWZq33u0iKXOyIu2juABhf4358wAryNGbwc%2FXnkpQFA1gBFlEnCFHfhy1GFYwdwizwWyCeMgMFMeAkSWbkPnQC5dNdURUgOOUbI8jpef58Z4xC0B7ZAeYN7%2FRkSUoDnjszng2P2D5HVhzaYz%2FBZIJ%2FwBxxp1kPYrkIngMCTQ07cGxZl%2BZpoBuUJJbAFWtE6pqbALfQoUx0xBSxHnT66%2FQDaDqQKTWMqAV7GvLB55k97BwhSPxyyZrTCTYAIDvnw5XfOvA7fAVKivZKxuSz0KNMK8PIE84XJ67tgC3Qh01FxOpFIhBtABMeskxmz1UP7R9DbeVOwMSIQMMgTHsmYK3WOCVCAnQPQiOage6yK%2BlsVWkRRpX4ICz1KNALkxU3RPLWoJXgOCS7i0ojsU4P0f8na381HjkqDyfOnYGNEJkDx8oQrXDWsQRl0ZgT4M%2BHesQKMN5ReThckSZqm0ygFDJajzd9PoGXNotGG10BpRHxKKV66fuHAdmxQHvnMYpN5js0kEflnl61Wy7IsYHA2mwUeZNCIXsA5M%2BtfbDGZC4ibuYC4mQuIm38DAAD%2F%2F%2B19NjEX7JQMAAAAAElFTkSuQmCC&labelColor=21262d" alt="vLLM" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/vllm-project/vllm/pull/47062"><img src="https://img.shields.io/badge/merged-%2347062-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #47062" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/vllm-project/vllm/pull/44795"><strong>vllm-project/vllm</strong></a><br/>
      <sub>Fixes the nightly Docker <code>ImportError: AnthropicOutputConfig</code></sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/vllm-project"><img src="https://img.shields.io/badge/vLLM-21262d?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAIAAAAlC%2BaJAAAEVklEQVR4nOyaW3PbRBTH17Iu9kqW5CQOmUlru6EJl%2BFSCJdCn%2FkQvFJguAyfiufCA%2FDCAzwwAwzMpEwhtpNML%2BFiuylJ42BbvkgrRvaguHZWe1YWkTvj31vko939R9rd%2Fzkr0XVd9DgjxD2AaZkLiJu5gLiZC%2FifIYQRIJ7TQPj5p4O%2B3iZYcd962hVF6jhnUUDPRt9UyFe%2FulYfvf1stddbfGwE2AR9t%2BsN%2Fdjy%2FkwmyGqmgzEOuGVWBBCCfrhDvrzlPmieXizobU1NB984EwJ%2B%2BcO9sUVqjfHrl8x28L8%2FfgHlGvpsy7l7ePavRaONcTa4hdgE7B%2BiG1tOqUYN0KT%2BkkpSqVRwOzEIqDfQF7ecn%2B6iYB%2Bf1y1VVZmtnauAh230%2BU3y4x2XAHKQgtFWVY0ZRhdgt4nT5R0iEpKCpNN%2B%2FHaHfH8bmj9d9J7AE8wwqoDe0c2Tnz8BdnaK%2BqR29VPai1uqQkdvKr1cJhmwf%2FlQvZC8fE3Mvgjsz8fu243GxHI4oNlF9yirzSQFg72ADgkyc3jjQ2iHAHbqLF82Qj5jRSBAXnpNXHgZ3mswlTr0%2FUkg96LBcBA%2BDDuNL78L7JXJ7n1o5BLuLmhiMpmEBDMEyLmrovEctGc6zQ766xgaXARPAFBCgzc%2BgPZMp1znCF7zdgD2FjaELUBefnP6h1CpO8BISSCrejedZphQH1BKiZ%2F6GNgcDfgEWNUsDacEAZrrguLk3OtiNvxy9LCFJq0yjbwBskA%2BUKF4%2FTq80THKXDuAzjEBOATIuTdCbMxDyjXoDqAknVXdYVroUTjKKnjjI3jwKNtVaOTAwEEX0CEcAuSlV8WFV7haR8hb%2Fk860OC8zrEDDOErbOH197jiB%2B8PxwQo6FAL5MMnwHsI2Stct%2ByALRCW7BXdlWWZq33u0iKXOyIu2juABhf4358wAryNGbwc%2FXnkpQFA1gBFlEnCFHfhy1GFYwdwizwWyCeMgMFMeAkSWbkPnQC5dNdURUgOOUbI8jpef58Z4xC0B7ZAeYN7%2FRkSUoDnjszng2P2D5HVhzaYz%2FBZIJ%2FwBxxp1kPYrkIngMCTQ07cGxZl%2BZpoBuUJJbAFWtE6pqbALfQoUx0xBSxHnT66%2FQDaDqQKTWMqAV7GvLB55k97BwhSPxyyZrTCTYAIDvnw5XfOvA7fAVKivZKxuSz0KNMK8PIE84XJ67tgC3Qh01FxOpFIhBtABMeskxmz1UP7R9DbeVOwMSIQMMgTHsmYK3WOCVCAnQPQiOage6yK%2BlsVWkRRpX4ICz1KNALkxU3RPLWoJXgOCS7i0ojsU4P0f8na381HjkqDyfOnYGNEJkDx8oQrXDWsQRl0ZgT4M%2BHesQKMN5ReThckSZqm0ygFDJajzd9PoGXNotGG10BpRHxKKV66fuHAdmxQHvnMYpN5js0kEflnl61Wy7IsYHA2mwUeZNCIXsA5M%2BtfbDGZC4ibuYC4mQuIm38DAAD%2F%2F%2B19NjEX7JQMAAAAAElFTkSuQmCC&labelColor=21262d" alt="vLLM" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/vllm-project/vllm/pull/44795"><img src="https://img.shields.io/badge/merged-%2344795-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #44795" height="28" /></a>
    </td>
  </tr>
</table>

<img src="https://img.shields.io/badge/DEEPSPEED-C084FC" height="26" alt="DeepSpeed" /> &nbsp;<sub><b>30 merged</b></sub>

<table>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9446"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>plan_relay_transfers(pairs, node_of_process, ...)</code> turns a target map into relay shards that between them hold each element once per node, fills them from the source, then copies them to every rank of the node that needs them &mdash; two ordinary <code>plan_transfers</code> plans, so each is exact and so are the two together. A relay shard is a band of its holder&rsquo;s own final shard, as @LiRunGuo formulated it in #9074, so there is no relay buffer, and a parameter that no node needs twice goes directly. One <code>prepare</code> agrees both calls over every process and one check covers both, so a process that cannot make its part refuses before anything moves, rather than leaving the targets holding half the new weights. The second call runs over a group of its own node, because a group spanning nodes makes NCCL give every peer fewer point-to-point channels. The two-stage design is @000z5a&rsquo;s, from section 5 of #9026.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9446"><img src="https://img.shields.io/badge/merged-%239446-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9446" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9431"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>An <code>affine_transfer</code> block in the engine&rsquo;s config, read by <code>weight_sync</code>: <code>staging_bytes_per_peer</code> caps what a rank may stage per peer in each direction at one time, <code>verify</code> compares a digest of every copied region where it was read and where it was written and raises on every rank naming the parameters, and <code>calibration_file</code> takes a saved <code>calibrate_links</code> result so a block several ranks hold is read over the links that finish soonest (#9330). Ranks without an engine have no DeepSpeed config, so they receive the settings when the sync is planned, and a calibration file that cannot be used is refused on every rank, not only on those that read it. There is no <code>enabled</code> key, since the caller starts each sync, and <code>weight_sync</code> now takes keywords only &mdash; both as @delock suggested. The block proposed in #9239.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9431"><img src="https://img.shields.io/badge/merged-%239431-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9431" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9458"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>ZenFlow keeps 2-D parameters transposed: under ZeRO-1/2 in the flat buffer of the fp32 master copy, under ZeRO-3 in the partitions themselves. The affine storage maps didn&rsquo;t know this and described such a parameter as if it were not transposed, without an error, so <code>weight_sync</code> from a ZenFlow trainer delivered square weights transposed and refused any other 2-D shape with a message that never mentioned ZenFlow. The maps and shards now raise <code>NotImplementedError</code> for a ZenFlow engine &mdash; the optimizer storage under every stage, the parameters under ZeRO-3 &mdash; and <code>weight_sync</code> refuses on every rank with that reason. Under ZeRO-1/2 only a rank that holds part of a parameter can tell ZenFlow is on, so it reports its refusal in the all-gather that already exchanges the ranges instead of raising alone while its peers wait. Found through #9450.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9458"><img src="https://img.shields.io/badge/merged-%239458-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9458" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9203"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>PartitionedParameterCoordinator.restart_trace()</code> drops the recorded trace, if there is one, so that the coming steps record a new one. It issues no collective, so the caller decides once for all ranks and every rank calls it, and it does nothing when the trace is already invalid &mdash; the two things <code>Zero3Repartition</code> relies on when a rank that has just joined the group has no trace while the others keep a complete one, and would otherwise wait alone in <code>reset_step()</code>&rsquo;s comparison. It replaces a guarded call to the coordinator&rsquo;s private <code>_invalidate_trace()</code> there and in <code>_register_deepspeed_module</code>. <code>reset_step()</code> is unchanged, so the step gains no collective. The trace-state half that #9176 left out, asked for by @LiRunGuo on #9098.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9203"><img src="https://img.shields.io/badge/merged-%239203-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9203" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9407"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>expert_optimizer_storage_affine_maps()</code> returns one affine map per expert weight, keyed by global rank, for where ZeRO keeps the fp32 master copy and optimizer states of AutoEP experts, so a training engine can be either end of a transfer. Under ZeRO-1/2 only the owner of a range knows it, so the call is collective &mdash; ranges over the EDP group, then maps across the EP ranks &mdash; and a rank that has to refuse sends its refusal with the exchange, so its peers raise instead of waiting. The second follow-up listed in #8941.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9407"><img src="https://img.shields.io/badge/merged-%239407-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9407" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9406"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>estimate_seconds</code> priced every move as a plain <code>execute_transfers</code>, though the same move can run as a prepared <code>run()</code>, with <code>fused_copies</code>, or either of those through a <code>TransferWindow</code>; on two nodes with A100s the plain call took 1.04 to 22 times as long as the fastest way. <code>TransferStage</code> now records how a stage runs so <code>cheapest</code> can compare the ways, and a stage needing a constant the model lacks is refused rather than priced as free. Refs #9026.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9406"><img src="https://img.shields.io/badge/merged-%239406-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9406" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9304"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>weight_sync(engine, target_layouts, replicas)</code> keeps an inference copy of a ZeRO model&rsquo;s weights current with one call per sync, shard to shard, on #9118&rsquo;s prepared transfers. The first call prepares the batch and later calls only move data; the trainer&rsquo;s shards are resolved again at every call, so a shard that moved since &mdash; as ZeRO-3&rsquo;s <code>reload_states()</code> re-points every partition &mdash; is still found. Builds on @LiRunGuo&rsquo;s #9045; the first call proposed in #9239.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9304"><img src="https://img.shields.io/badge/merged-%239304-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9304" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9395"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Three points @Robertboy18 found while formalising the affine IR in Lean: resuming a rescaled parameter also needs its weight decay rescaled, the coupled one by the scale squared and the decoupled one by its absolute value; folding in N dimensions and grouping by source rank are only what a composer starting from element runs needs; and &sect;6.2&rsquo;s example left rows 40 to 47 uncovered. <code>ParamAffineMap.extract</code> now refuses a tensor without the parameter&rsquo;s element count, where it used to read the wrong elements of a longer one. Fixes #9360.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9395"><img src="https://img.shields.io/badge/merged-%239395-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9395" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9394"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>ZenFlow selects its rows over all ranks in ZeRO-3, so the number a rank holds can change with each selection, while the selective optimizer&rsquo;s moments kept the shape of the first one &mdash; training on two or more ranks then crashed at the next step (#9372). <code>update_selected_channels</code> now sizes a parameter&rsquo;s moments for its new rows, and reallocates the offloaded ones when their size changes.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9394"><img src="https://img.shields.io/badge/merged-%239394-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9394" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9367"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>_dist_run</code> re-raised pytest&rsquo;s <code>Failed</code> unchanged, and since that is a <code>BaseException</code> a <code>multiprocessing.pool</code> worker hands it back to no one &mdash; <code>_close_pool</code> then waited on the unfinished task forever, past <code>DS_UNITTEST_TIMEOUT</code> (#9366). Any such non-<code>Exception</code> now raises as an <code>AssertionError</code> carrying its original type and message, so the test fails at once.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9367"><img src="https://img.shields.io/badge/merged-%239367-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9367" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9393"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>ZenFlow&rsquo;s ZeRO-3 selective step collected only the parameters holding a <code>selected_grad</code> but wrote them back by their position in the whole group, so every frozen or unused parameter shifted the later ones by one &mdash; a weight could take the next parameter&rsquo;s values, or the step raised (#9371). The step now takes the parameters with a selected gradient once per group, and collects, updates and writes back only those.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9393"><img src="https://img.shields.io/badge/merged-%239393-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9393" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9176"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Numbers an engine&rsquo;s own ZeRO-3 parameters and modules so the rank-agreement checks compare positions instead of process-wide ids. Fixes the false mismatch (#9098) when one rank built ZeRO-3 parameters earlier &mdash; a trainer on some ranks, a rollout or reference model on others.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9176"><img src="https://img.shields.io/badge/merged-%239176-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9176" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9365"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Adds <code>zero3_gathered_copy_affine_map</code> and <code>zero3_gathered_copy_shard</code> so an affine transfer can read a persistent ZeRO-3 parameter from the copy already gathered on every rank, instead of calling <code>empty_partition_cache()</code> and re-reading partitions from peers.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9365"><img src="https://img.shields.io/badge/merged-%239365-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9365" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9326"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>FP16_UnfusedOptimizer</code> reported tensor-parallel rank 0&rsquo;s gradient norm alone, so clipping used a norm up to 20% too small at TP=4. Now every rank&rsquo;s shards and the replicated parameters are counted once.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9326"><img src="https://img.shields.io/badge/merged-%239326-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9326" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9339"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><code>defragment</code> allocates ZeRO-3&rsquo;s flat 16-bit buffer on the accelerator when <code>available_memory()</code> covers it, the check ZeRO-1/2 already use, and falls back to the host path if the allocation fails.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9339"><img src="https://img.shields.io/badge/merged-%239339-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9339" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9330"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>A <code>least_time</code> replica policy for <code>plan_transfers</code>: each region goes to the holder after which the links it touches finish soonest, and the cheapest plan is kept. First part of RFC #9026, on top of #8936 and #9145.</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9330"><img src="https://img.shields.io/badge/merged-%239330-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9330" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9145"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub><b>Prices a transfer plan before running it.</b> Plans that move identical data differ by several times, and the planner's default ran up to 76% slower than the best candidate. A cost model fitted from eight calibration transfers chooses within 1.4% of the fastest on 4&times; A100 and 4&times; H200, where that default gave up to 56.7% regret &mdash; and the candidates' measured times were kept out of view until the fit was done</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9145"><img src="https://img.shields.io/badge/merged-%239145-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9145" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9052"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Describes a parameter that several layouts hold at once as <b>one affine map</b> &mdash; the planner used to refuse these, so cross-layout weight sync fell back to a planner of its own. Cutting each piece at every layout's block edges keeps the arithmetic near-linear: <a href="https://github.com/jinyouzhi">@jinyouzhi</a> measured the first version growing with the square of the partition count, and 1,000 ZeRO-3 partitions went 48.0 s &rarr; 0.18 s</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9052"><img src="https://img.shields.io/badge/merged-%239052-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9052" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9069"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Resumes a ZeRO-3 checkpoint saved without TP inside an AutoTP run &mdash; <code>ds_to_universal</code> writes that one path as a bare tensor, and the loader took the AutoTP shard only when the file held a dict, so it partitioned the whole weight and the load died on a size mismatch. Qwen3-0.6B across DP4 &rarr; TP2&times;DP2 &rarr; DP4: all 930 tensors restore bit for bit, and checkpoints converted earlier keep loading</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/9069"><img src="https://img.shields.io/badge/merged-%239069-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #9069" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8975"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Makes universal-checkpoint conversion fail closed &mdash; a map could leave elements unwritten and <code>rebuild</code> returned whatever <code>torch.empty</code> left there. Fuzzing corrupted maps, 671 of 2,334 converted silently wrong on master and none do now; reviewed on NVIDIA L20 and Intel Arc Pro B70</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8975"><img src="https://img.shields.io/badge/merged-%238975-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8975" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8928"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Sums GPTBigCode's shared key/value gradient across tensor-parallel ranks &mdash; multi-query AutoTP training silently trained a different model from the first step; reported with a repro, then fixed and regression-tested</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8928"><img src="https://img.shields.io/badge/merged-%238928-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8928" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8922"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Checks where column-split pieces write in a shard &mdash; overlapping or out-of-bounds destinations could pass every check before, and could leave shard columns holding uninitialised memory</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8922"><img src="https://img.shields.io/badge/merged-%238922-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8922" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8857"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Keeps Yuan's o_proj bias whole on every rank — fixes a crash present since June 2024 and removes the last parameter universal-checkpoint conversion refused unconditionally</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8857"><img src="https://img.shields.io/badge/merged-%238857-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8857" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8706"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Describes the CodeGen fused-QKV layout as a block selection — the last layout whose geometry had no description, so conversion stops refusing it</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8706"><img src="https://img.shields.io/badge/merged-%238706-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8706" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8622"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Restore now takes its shard from the map the layer published — the same piece list conversion uses, run in the opposite direction, so the two sides can no longer describe one layout in two ways</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8622"><img src="https://img.shields.io/badge/merged-%238622-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8622" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8575"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Describes the GPTBigCode and Yuan shared-QK layouts so universal-checkpoint conversion stops refusing them — segment lists and block selections for layouts a single partition dimension cannot express</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8575"><img src="https://img.shields.io/badge/merged-%238575-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8575" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8519"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Emits affine maps from AutoTP layers, so conversion reads the map on the path a real job takes — covers contiguous splits, replicated parameters and uneven vocabulary heads across TP degrees</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8519"><img src="https://img.shields.io/badge/merged-%238519-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8519" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8477"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Carries the affine scale on the replicated map rather than the split — no in-tree layout scales a split, so the split constructors drop the argument</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8477"><img src="https://img.shields.io/badge/merged-%238477-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8477" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8385"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Introduces an affine IR for tensor-parallel shard geometry — executable offsets and strides with a specification document, landed inert so its tests had to reproduce the existing conversion arithmetic first</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8385"><img src="https://img.shields.io/badge/merged-%238385-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8385" height="28" /></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8078"><strong>deepspeedai/DeepSpeed</strong></a><br/>
      <sub>Avoids CUDA context init during import-time op checks — makes <code>import deepspeed</code> fork-safe</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/deepspeedai"><img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/deepspeedai-badge.svg" alt="DeepSpeed" height="28" /></a>
    </td>
    <td align="right" width="150">
      <a href="https://github.com/deepspeedai/DeepSpeed/pull/8078"><img src="https://img.shields.io/badge/merged-%238078-8957E5?style=flat-square&labelColor=21262d&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik01LjQ1IDUuMTU0QTQuMjUgNC4yNSAwIDAgMCA5LjI1IDcuNWgxLjM3OGEyLjI1MSAyLjI1MSAwIDEgMSAwIDEuNUg5LjI1QTUuNzM2IDUuNzM2IDAgMCAxIDUgNy45djMuMTU0YS4yNS4yNSAwIDAgMS0uNDI3LjE3N0wyLjI1NCA5LjQyN2EuMjUuMjUgMCAwIDEgMC0uMzU0bDIuMzE5LTIuMzJhLjI1LjI1IDAgMCAxIC40MjcuMTc3Wm0tLjcwNyAxLjQ0MmEyLjc1IDIuNzUgMCAwIDEgMC0zLjc5Mkw3LjI4MyAxLjA4YS4yNS4yNSAwIDAgMSAuNDI3LjE3N1Y0Ljc1QTQuMjUgNC4yNSAwIDAgMSAxMS43NSA5aDEuMzc4YTIuMjUxIDIuMjUxIDAgMSAwIDAtMS41SDExLjc1QTUuNzM2IDUuNzM2IDAgMCAwIDcuOSA1SDUuNzQzWk0zLjU2IDcuMjVhLjI1LjI1IDAgMCAwLS40MjctLjE3N0wuODE0IDkuMzIzYS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMTkgMi4zMmEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3VjcuMjVaTTYuNSAxMC43NWEuMjUuMjUgMCAwIDAtLjQyNy0uMTc3bC0yLjMyIDIuMzE5YS4yNS4yNSAwIDAgMCAwIC4zNTRsMi4zMiAyLjMxOWEuMjUuMjUgMCAwIDAgLjQyNy0uMTc3di00LjQ4NloiLz48L3N2Zz4=" alt="merged #8078" height="28" /></a>
    </td>
  </tr>
</table>


---

## `$ cat preprints.bib`

**Learned Structure Shows Up Earlier in the Task's Own Basis: A Synchronisation Precursor in Grokking** &nbsp;·&nbsp; sole author
<br><sub>Holds activations and the metric fixed and varies only the readout basis: structure appears first in the task's own discrete-log basis in <b>60/60</b> transformers on modular multiplication across three primes. Extends to six finite groups via irreps. v3 corrects v1's causal claims and a metric artefact, and reports the negatives — memorisation precedes grokking in <b>179/179</b> runs, and synchronisation predicts it only weakly (ρ = 0.18).</sub>
<br><a href="https://arxiv.org/abs/2606.12966"><img src="https://img.shields.io/badge/arXiv-2606.12966-B31B1B?style=flat-square&logo=arxiv&logoColor=white&labelColor=21262d" height="24" alt="arXiv:2606.12966" /></a>

**Does Depth Survive Composition, and Can a Router Use It? Adaptive Compute in Latent World Models**
<br><sub>Pre-registered fixed-depth study — a 12-block early-exit predictor across nine DeepMind Control tasks × 8 seeds. Depth improved 10-step rollouts on six tasks, but on three a shallower exit beat the full stack on every seed. On cheetah the inversion traces to training, not the dynamics: supervising exits only at the first rollout step reversed it (<b>0.87 → 1.15</b>). A hindsight oracle beat the best fixed-depth mix by <b>10–37%</b> at equal compute, yet no trained router beat a fixed schedule.</sub>
<br><a href="https://arxiv.org/abs/2607.10203"><img src="https://img.shields.io/badge/arXiv-2607.10203-B31B1B?style=flat-square&logo=arxiv&logoColor=white&labelColor=21262d" height="24" alt="arXiv:2607.10203" /></a>

---

## `$ tail -f ~/blog`

**Research**
- **[We found the moment grokking actually begins](https://blog-blogachyuthan.vercel.app/blog/we-found-the-moment-grokking-actually-begins)** — the grokking preprint in plain English; see the paper for the corrected v3 claims.
- **[When depth helps, hurts, or doesn't matter](https://blog-blogachyuthan.vercel.app/blog/when-more-compute-doesnt-help-adaptive-compute-latent-world-models)** — a taxonomy of adaptive compute in latent world models.

**From the trenches**
- **[When resuming training made my model learn the wrong data](https://blog-blogachyuthan.vercel.app/blog/when-resume-training-learns-wrong-data-megatron-bridge)** — the epoch-aware sampler bug behind Megatron-Bridge #4601.
- **[When Docker cache lies](https://blog-blogachyuthan.vercel.app/blog/when-docker-cache-lies-vllm)** — the BuildKit quirk behind a vLLM nightly build failure.

<sub>More at <b>[blog-blogachyuthan.vercel.app](https://blog-blogachyuthan.vercel.app)</b></sub>

---

## `$ cat ~/.now`

**Building**
- **AD-LiST-JEPA** — spatiotemporal JEPA world model for autonomous driving; predicts future BEV LiDAR embeddings without labels or contrastive pairs
- **KAN-Multi** — routing layer that selects among 6 function bases with zero supervision; **+6.8% over MLP** on CIFAR-100
- **MoE-Bench** — open diagnostic toolkit for expert collapse & routing entropy in sparse MoE LLMs (OLMoE, JetMoE, Qwen)

**Focus** &nbsp;·&nbsp; Self-supervised learning · Sparse MoE architectures · Neural routing · World models · LiDAR perception

**Stack**
<br/>
<img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=3776AB&labelColor=21262d" height="26" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-21262d?style=flat-square&logo=pytorch&logoColor=EE4C2C&labelColor=21262d" height="26" alt="PyTorch" />
<img src="https://img.shields.io/badge/C%2B%2B-21262d?style=flat-square&logo=cplusplus&logoColor=00599C&labelColor=21262d" height="26" alt="C%2B%2B" />
<img src="https://img.shields.io/badge/Go-21262d?style=flat-square&logo=go&logoColor=00ADD8&labelColor=21262d" height="26" alt="Go" />
<img src="https://img.shields.io/badge/HuggingFace-21262d?style=flat-square&logo=huggingface&logoColor=FFD21E&labelColor=21262d" height="26" alt="HuggingFace" />
<img src="https://img.shields.io/badge/Docker-21262d?style=flat-square&logo=docker&logoColor=2496ED&labelColor=21262d" height="26" alt="Docker" />
<img src="https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=009688&labelColor=21262d" height="26" alt="FastAPI" />
<img src="https://img.shields.io/badge/AWS-21262d?style=flat-square&labelColor=21262d" height="26" alt="AWS" />

---

## `$ open portfolio`

<div align="center">
  <a href="https://achyuthan-s.github.io" target="_blank">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/portfolio_snap.jpeg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/portfolio_snap_light.jpeg">
      <img src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/portfolio_snap.jpeg" width="820" alt="Portfolio preview" />
    </picture>
  </a>
  <br/><br/>
  <a href="https://achyuthan-s.github.io" target="_blank"><strong>→ achyuthan-s.github.io</strong></a>
</div>

---

## `$ ./connect`

📫 [as21154@nyu.edu](mailto:as21154@nyu.edu) &nbsp;·&nbsp; [achyuthan.sivasankar@gmail.com](mailto:achyuthan.sivasankar@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/achyuthan-sivasankar-b0814b221) &nbsp;·&nbsp; [Portfolio](https://achyuthan-s.github.io) &nbsp;·&nbsp; [Blog](https://blog-blogachyuthan.vercel.app)
