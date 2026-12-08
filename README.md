# 基准测试报告

最新：`v0.12.1`（2026-12-02） · [Xiaozhi](#xiaozhi) · [Realtime](#realtime) · [发布历史](#发布历史)

## Xiaozhi

`v0.12.1`（较 `v0.12.0`） · [xrobotd#3422](https://github.com/qbox/xrobotd/issues/3422) · [完整报告](https://e-bench.qiniu.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report)

| 指标 | 灵矽 WS | 小智官方 WS | 小智官方 MQTT |
| --- | ---: | ---: | ---: |
| 连接延迟 | 110 ms (+5ms) | 213 ms | 291 ms |
| 文本首音 | 964 ms (🔴 +293ms) | 677 ms | 1234 ms |
| 端到端首音 | 1479 ms (🔴 +168ms) | 896 ms | 1250 ms |
| ↳ TTFA | 865 ms (🔴 +132ms) | 327 ms | 680 ms |
| 打断延迟 | 453 ms (-7ms) | 538 ms | 460 ms |
| ↳ 打断成功率 | 100% (🟢 +33.3pp) | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 0% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 50% | 50% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 3 版）</summary>

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) |
| --- | ---: | ---: | ---: |
| 连接延迟 | 99 ms | 105 ms | 110 ms |
| 文本首音 | 869 ms | 671 ms | 964 ms |
| 端到端首音 | 1248 ms | 1311 ms | 1479 ms |
| ↳ TTFA | 658 ms | 733 ms | 865 ms |
| 打断延迟 | 456 ms | 460 ms | 453 ms |
| ↳ 打断成功率 | 100% | 66.7% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 0% | 0% | 0% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 60% | 50% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

</details>

### 版本趋势

![Xiaozhi · 端到端首音 趋势](charts/xiaozhi-e2e.svg)

## Realtime

`v0.12.1`（较 `v0.12.0`） · [xrobotd#3422](https://github.com/qbox/xrobotd/issues/3422) · [完整报告](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report)

| 指标 | 灵矽 WebRTC | 灵矽 WS | 豆包 WS | 千问 WebRTC | 千问 WS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 342 ms (+4ms) | 123 ms (-18ms) | 145 ms | 322 ms | 61 ms |
| TTFT | 308 ms (-33ms) | 292 ms (🟢 -297ms) | N/A | 210 ms | 206 ms |
| 端到端首音 | 2098 ms (+105ms) | 1507 ms (-89ms) | 1191 ms | 1287 ms | 896 ms |
| ↳ TTFA | 1261 ms (+107ms) | 800 ms (🟢 -91ms) | 429 ms | 443 ms | 367 ms |
| 打断延迟 | 167 ms (+3ms) | 96 ms (+2ms) | 1015 ms | 706 ms | 256 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 0% | 0% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 0% | 66.7% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 3 版）</summary>

#### 灵矽 WebRTC

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) |
| --- | ---: | ---: | ---: |
| 连接延迟 | 337 ms | 338 ms | 342 ms |
| TTFT | 252 ms | 341 ms | 308 ms |
| 端到端首音 | 2122 ms | 1993 ms | 2098 ms |
| ↳ TTFA | 1287 ms | 1154 ms | 1261 ms |
| 打断延迟 | 168 ms | 164 ms | 167 ms |
| ↳ 打断成功率 | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 16.7% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

#### 灵矽 WS

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) |
| --- | ---: | ---: | ---: |
| 连接延迟 | 133 ms | 141 ms | 123 ms |
| TTFT | 360 ms | 589 ms | 292 ms |
| 端到端首音 | 2529 ms | 1596 ms | 1507 ms |
| ↳ TTFA | 1823 ms | 891 ms | 800 ms |
| 打断延迟 | 96 ms | 94 ms | 96 ms |
| ↳ 打断成功率 | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

</details>

### 版本趋势

![Realtime · 端到端首音 趋势](charts/realtime-e2e.svg)

## 发布历史

| 版本 | 日期 | Xiaozhi 首音 | Realtime 首音 (WebRTC / WS) | 明细 |
| --- | --- | ---: | ---: | --- |
| `v0.12.1` ([#3422](https://github.com/qbox/xrobotd/issues/3422)) | 2026-12-02 | 1479 ms | 2098 / 1507 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) |
| `v0.12.0` ([#3404](https://github.com/qbox/xrobotd/issues/3404)) | 2026-12-02 | 1311 ms | 1993 / 1596 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| `v0.11.100` ([#3364](https://github.com/qbox/xrobotd/issues/3364)) | 2026-11-30 | 1248 ms | 2122 / 2529 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) |

---

<sub>🟢/🔴 表示较上版显著变化（延迟 ≥10% 且超阈值，比率 ≥5pp） · 环境：`production` · 共 `3` 个发布版本 · 更新于 `2026-12-09 00:06:05 UTC+8` · Raw JSON：[index](data/index.json) / [xiaozhi](data/xiaozhi.json) / [realtime](data/realtime.json)</sub>
