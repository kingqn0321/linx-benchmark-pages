# 基准测试报告

最新：`v0.12.0`（2026-12-02） · [Xiaozhi](#xiaozhi) · [Realtime](#realtime) · [发布历史](#发布历史)

## Xiaozhi

`v0.12.0`（较 `v0.11.100`） · [xrobotd#3404](https://github.com/qbox/xrobotd/issues/3404) · [完整报告](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report)

| 指标 | 灵矽 WS | 小智官方 WS | 小智官方 MQTT |
| --- | ---: | ---: | ---: |
| 连接延迟 | 105 ms (+6ms) | 211 ms | 326 ms |
| 文本首音 | 671 ms (🟢 -198ms) | 537 ms | 609 ms |
| 端到端首音 | 1311 ms (+63ms) | 1046 ms | 1013 ms |
| ↳ TTFA | 733 ms (🔴 +75ms) | 473 ms | 415 ms |
| 打断延迟 | 460 ms (+4ms) | 518 ms | 522 ms |
| ↳ 打断成功率 | 66.7% (🔴 -33.3pp) | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 0% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 50% (🟢 -10pp) | 50% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 2 版）</summary>

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) |
| --- | ---: | ---: |
| 连接延迟 | 99 ms | 105 ms |
| 文本首音 | 869 ms | 671 ms |
| 端到端首音 | 1248 ms | 1311 ms |
| ↳ TTFA | 658 ms | 733 ms |
| 打断延迟 | 456 ms | 460 ms |
| ↳ 打断成功率 | 100% | 66.7% |
| 停顿 · 抢话率 | 0% | 0% |
| 附和 · 误停止率 | 0% | 0% |
| 背景人声 · 误打断率 | 100% | 100% |
| ↳ 误回复率 | 60% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% |
| ↳ 误回复率 | 0% | 0% |

</details>

### 版本趋势

![Xiaozhi · 端到端首音 趋势](charts/xiaozhi-e2e.svg)

## Realtime

`v0.12.0`（较 `v0.11.100`） · [xrobotd#3404](https://github.com/qbox/xrobotd/issues/3404) · [完整报告](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report)

| 指标 | 灵矽 WebRTC | 灵矽 WS | 豆包 WS | 千问 WebRTC | 千问 WS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 338 ms (+1ms) | 141 ms (+8ms) | 218 ms | 318 ms | 58 ms |
| TTFT | 341 ms (🔴 +89ms) | 589 ms (🔴 +229ms) | N/A | 215 ms | 218 ms |
| 端到端首音 | 1993 ms (-129ms) | 1596 ms (🟢 -933ms) | 1148 ms | 1329 ms | 898 ms |
| ↳ TTFA | 1154 ms (🟢 -133ms) | 891 ms (🟢 -932ms) | 407 ms | 476 ms | 367 ms |
| 打断延迟 | 164 ms (-4ms) | 94 ms (-2ms) | 849 ms | 707 ms | 265 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 0% | 0% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 0% | 66.7% | 100% |
| ↳ 误回复率 | 0% (🟢 -16.7pp) | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 2 版）</summary>

#### 灵矽 WebRTC

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| --- | ---: | ---: |
| 连接延迟 | 337 ms | 338 ms |
| TTFT | 252 ms | 341 ms |
| 端到端首音 | 2122 ms | 1993 ms |
| ↳ TTFA | 1287 ms | 1154 ms |
| 打断延迟 | 168 ms | 164 ms |
| ↳ 打断成功率 | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% |
| ↳ 误回复率 | 16.7% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% |
| ↳ 误回复率 | 0% | 0% |

#### 灵矽 WS

| 指标 | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| --- | ---: | ---: |
| 连接延迟 | 133 ms | 141 ms |
| TTFT | 360 ms | 589 ms |
| 端到端首音 | 2529 ms | 1596 ms |
| ↳ TTFA | 1823 ms | 891 ms |
| 打断延迟 | 96 ms | 94 ms |
| ↳ 打断成功率 | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% |
| ↳ 误回复率 | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% |
| ↳ 误回复率 | 0% | 0% |

</details>

### 版本趋势

![Realtime · 端到端首音 趋势](charts/realtime-e2e.svg)

## 发布历史

| 版本 | 日期 | Xiaozhi 首音 | Realtime 首音 (WebRTC / WS) | 明细 |
| --- | --- | ---: | ---: | --- |
| `v0.12.0` ([#3404](https://github.com/qbox/xrobotd/issues/3404)) | 2026-12-02 | 1311 ms | 1993 / 1596 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| `v0.11.100` ([#3364](https://github.com/qbox/xrobotd/issues/3364)) | 2026-11-30 | 1248 ms | 2122 / 2529 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) |

---

<sub>🟢/🔴 表示较上版显著变化（延迟 ≥10% 且超阈值，比率 ≥5pp） · 环境：`production` · 共 `2` 个发布版本 · 更新于 `2026-12-08 23:38:50 UTC+8` · Raw JSON：[index](data/index.json) / [xiaozhi](data/xiaozhi.json) / [realtime](data/realtime.json)</sub>
