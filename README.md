# 基准测试报告

最新：`v0.12.2`（2026-12-03） · [Xiaozhi](#xiaozhi) · [Realtime](#realtime) · [发布历史](#发布历史)

## Xiaozhi

`v0.12.2`（较 `v0.12.1`） · [xrobotd#3430](https://github.com/qbox/xrobotd/issues/3430) · [完整报告](https://e-bench.qiniu.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report)

| 指标 | 灵矽 WS | 小智官方 WS | 小智官方 MQTT |
| --- | ---: | ---: | ---: |
| 连接延迟 | 119 ms (+9ms) | 214 ms | 284 ms |
| 文本首音 | 780 ms (🟢 -184ms) | 656 ms | 446 ms |
| 端到端首音 | 1391 ms (-88ms) | 899 ms | 1022 ms |
| ↳ TTFA | 765 ms (🟢 -100ms) | 327 ms | 291 ms |
| 打断延迟 | 456 ms (+3ms) | 522 ms | 459 ms |
| ↳ 打断成功率 | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% |
| 附和 · 误停止率 | 0% | 100% | 66.7% |
| 背景人声 · 误打断率 | 100% | 100% | 100% |
| ↳ 误回复率 | 50% | 60% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 5 版）</summary>

| 指标 | [`v0.11.99`](https://e-bench.qiniu.io/benchmarks/80857c5a-e130-5c78-86d1-dd113e6880b1/report) | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) | [`v0.12.2`](https://e-bench.qiniu.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 130 ms | 99 ms | 105 ms | 110 ms | 119 ms |
| 文本首音 | 898 ms | 869 ms | 671 ms | 964 ms | 780 ms |
| 端到端首音 | 1296 ms | 1248 ms | 1311 ms | 1479 ms | 1391 ms |
| ↳ TTFA | 702 ms | 658 ms | 733 ms | 865 ms | 765 ms |
| 打断延迟 | 542 ms | 456 ms | 460 ms | 453 ms | 456 ms |
| ↳ 打断成功率 | 100% | 100% | 66.7% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 0% | 0% | 0% | 0% | 0% |
| 背景人声 · 误打断率 | 100% | 100% | 100% | 100% | 100% |
| ↳ 误回复率 | 50% | 60% | 50% | 50% | 50% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

</details>

### 版本趋势

![Xiaozhi · 端到端首音 趋势](charts/xiaozhi-e2e.svg)

## Realtime

`v0.12.2`（较 `v0.12.1`） · [xrobotd#3430](https://github.com/qbox/xrobotd/issues/3430) · [完整报告](https://e-bench.qiniu.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report)

| 指标 | 灵矽 WebRTC | 灵矽 WS | 豆包 WS | 千问 WebRTC | 千问 WS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 341 ms (-1ms) | 124 ms (+1ms) | 149 ms | 325 ms | 60 ms |
| TTFT | 227 ms (🟢 -81ms) | 298 ms (+6ms) | N/A | 227 ms | 223 ms |
| 端到端首音 | 1870 ms (🟢 -228ms) | 1500 ms (-7ms) | 1146 ms | 1312 ms | 886 ms |
| ↳ TTFA | 1034 ms (🟢 -227ms) | 791 ms (-9ms) | 360 ms | 459 ms | 358 ms |
| 打断延迟 | 170 ms (+3ms) | 96 ms | 1040 ms | 739 ms | 253 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 0% | 0% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 0% | 33.3% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 5 版）</summary>

#### 灵矽 WebRTC

| 指标 | [`v0.11.99`](https://e-bench.qiniu.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) | [`v0.12.2`](https://e-bench.qiniu.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 338 ms | 337 ms | 338 ms | 342 ms | 341 ms |
| TTFT | 314 ms | 252 ms | 341 ms | 308 ms | 227 ms |
| 端到端首音 | 1972 ms | 2122 ms | 1993 ms | 2098 ms | 1870 ms |
| ↳ TTFA | 1140 ms | 1287 ms | 1154 ms | 1261 ms | 1034 ms |
| 打断延迟 | 169 ms | 168 ms | 164 ms | 167 ms | 170 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 100% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% | 100% | 100% |
| ↳ 误回复率 | 0% | 16.7% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

#### 灵矽 WS

| 指标 | [`v0.11.99`](https://e-bench.qiniu.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) | [`v0.11.100`](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) | [`v0.12.2`](https://e-bench.qiniu.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 112 ms | 133 ms | 141 ms | 123 ms | 124 ms |
| TTFT | 289 ms | 360 ms | 589 ms | 292 ms | 298 ms |
| 端到端首音 | 1452 ms | 2529 ms | 1596 ms | 1507 ms | 1500 ms |
| ↳ TTFA | 745 ms | 1823 ms | 891 ms | 800 ms | 791 ms |
| 打断延迟 | 96 ms | 96 ms | 94 ms | 96 ms | 96 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 100% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% | 100% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

</details>

### 版本趋势

![Realtime · 端到端首音 趋势](charts/realtime-e2e.svg)

## 发布历史

| 版本 | 日期 | Xiaozhi 首音 | Realtime 首音 (WebRTC / WS) | 明细 |
| --- | --- | ---: | ---: | --- |
| `v0.12.2` ([#3430](https://github.com/qbox/xrobotd/issues/3430)) | 2026-12-03 | 1391 ms | 1870 / 1500 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| `v0.12.1` ([#3422](https://github.com/qbox/xrobotd/issues/3422)) | 2026-12-02 | 1479 ms | 2098 / 1507 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) |
| `v0.12.0` ([#3404](https://github.com/qbox/xrobotd/issues/3404)) | 2026-12-02 | 1311 ms | 1993 / 1596 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| `v0.11.100` ([#3364](https://github.com/qbox/xrobotd/issues/3364)) | 2026-11-30 | 1248 ms | 2122 / 2529 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/efecba0a-3389-5b15-9869-9909574c8c9d/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) |
| `v0.11.99` ([#3334](https://github.com/qbox/xrobotd/issues/3334)) | 2026-11-19 | 1296 ms | 1972 / 1452 ms | [Xiaozhi](https://e-bench.qiniu.io/benchmarks/80857c5a-e130-5c78-86d1-dd113e6880b1/report) · [Realtime](https://e-bench.qiniu.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) |

---

<sub>🟢/🔴 表示较上版显著变化（延迟 ≥10% 且超阈值，比率 ≥5pp） · 环境：`production` · 共 `5` 个发布版本 · 更新于 `2026-12-09 01:01:24 UTC+8` · Raw JSON：[index](data/index.json) / [xiaozhi](data/xiaozhi.json) / [realtime](data/realtime.json)</sub>
