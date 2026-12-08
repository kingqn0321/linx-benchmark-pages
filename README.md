# 基准测试报告

最新：`v0.12.2`（2026-12-03） · [Xiaozhi](#xiaozhi) · [Realtime](#realtime) · [发布历史](#发布历史)

## Xiaozhi

`v0.12.2`（较 `v0.12.1`） · [xrobotd#3430](https://github.com/qbox/xrobotd/issues/3430) · [完整报告](https://e-bench.8-136-149-131.sslip.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report)

| 指标 | 灵矽 WS | 小智官方 WS | 小智官方 MQTT |
| --- | ---: | ---: | ---: |
| 连接延迟 | 143 ms (-5ms) | 151 ms | 170 ms |
| 文本首音 | 913 ms (🔴 +192ms) | 1095 ms | 977 ms |
| 端到端首音 | 1337 ms (-134ms) | 1386 ms | 1309 ms |
| ↳ TTFA | 751 ms (🟢 -116ms) | 841 ms | 743 ms |
| 打断延迟 | 476 ms (+16ms) | 498 ms | 517 ms |
| ↳ 打断成功率 | 100% | 100% | 100% |

<details>
<summary>历史版本明细（最近 4 版）</summary>

| 指标 | [`v0.11.99`](https://e-bench.8-136-149-131.sslip.io/benchmarks/80857c5a-e130-5c78-86d1-dd113e6880b1/report) | [`v0.12.0`](https://e-bench.8-136-149-131.sslip.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) | [`v0.12.1`](https://e-bench.8-136-149-131.sslip.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) | [`v0.12.2`](https://e-bench.8-136-149-131.sslip.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report) |
| --- | ---: | ---: | ---: | ---: |
| 连接延迟 | 150 ms | 147 ms | 148 ms | 143 ms |
| 文本首音 | 802 ms | 820 ms | 721 ms | 913 ms |
| 端到端首音 | 1473 ms | 2097 ms | 1471 ms | 1337 ms |
| ↳ TTFA | 887 ms | 1454 ms | 867 ms | 751 ms |
| 打断延迟 | 500 ms | 490 ms | 460 ms | 476 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% |

</details>

### 版本趋势

![Xiaozhi · 端到端首音 趋势](charts/xiaozhi-e2e.svg)

## Realtime

`v0.12.2`（较 `v0.12.1`） · [xrobotd#3430](https://github.com/qbox/xrobotd/issues/3430) · [完整报告](https://e-bench.8-136-149-131.sslip.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report)

| 指标 | 灵矽 WebRTC | 灵矽 WS | 豆包 WS | 千问 WebRTC | 千问 WS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 275 ms (+21ms) | 216 ms (+35ms) | 156 ms | 327 ms | 118 ms |
| TTFT | 306 ms (🟢 -67ms) | 268 ms (🟢 -142ms) | N/A | 275 ms | 255 ms |
| 端到端首音 | 2093 ms (🔴 +380ms) | 1632 ms (+19ms) | 1208 ms | 1338 ms | 955 ms |
| ↳ TTFA | 1258 ms (🔴 +379ms) | 912 ms (+21ms) | 420 ms | 438 ms | 405 ms |
| 打断延迟 | 179 ms (-4ms) | 113 ms (+1ms) | 916 ms | 719 ms | 282 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 0% | 0% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 0% | 0% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

<details>
<summary>历史版本明细（最近 5 版）</summary>

#### 灵矽 WebRTC

| 指标 | [`v0.11.99`](https://e-bench.8-136-149-131.sslip.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) | [`v0.11.100`](https://e-bench.8-136-149-131.sslip.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.8-136-149-131.sslip.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.8-136-149-131.sslip.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) | [`v0.12.2`](https://e-bench.8-136-149-131.sslip.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 279 ms | 278 ms | 234 ms | 254 ms | 275 ms |
| TTFT | 222 ms | 293 ms | 500 ms | 373 ms | 306 ms |
| 端到端首音 | 1628 ms | 1650 ms | 1571 ms | 1713 ms | 2093 ms |
| ↳ TTFA | 792 ms | 811 ms | 736 ms | 879 ms | 1258 ms |
| 打断延迟 | 184 ms | 181 ms | 181 ms | 183 ms | 179 ms |
| ↳ 打断成功率 | 100% | 100% | 100% | 100% | 100% |
| 停顿 · 抢话率 | 0% | 0% | 0% | 0% | 0% |
| 附和 · 误停止率 | 100% | 100% | 100% | 100% | 100% |
| 背景人声 · 误打断率 | 100% | 100% | 100% | 100% | 100% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |
| 背景噪声 · 误打断率 | 0% | 0% | 0% | 0% | 0% |
| ↳ 误回复率 | 0% | 0% | 0% | 0% | 0% |

#### 灵矽 WS

| 指标 | [`v0.11.99`](https://e-bench.8-136-149-131.sslip.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) | [`v0.11.100`](https://e-bench.8-136-149-131.sslip.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) | [`v0.12.0`](https://e-bench.8-136-149-131.sslip.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) | [`v0.12.1`](https://e-bench.8-136-149-131.sslip.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) | [`v0.12.2`](https://e-bench.8-136-149-131.sslip.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 连接延迟 | 158 ms | 143 ms | 155 ms | 181 ms | 216 ms |
| TTFT | 284 ms | 405 ms | 321 ms | 410 ms | 268 ms |
| 端到端首音 | 1540 ms | 1596 ms | 1586 ms | 1613 ms | 1632 ms |
| ↳ TTFA | 821 ms | 875 ms | 864 ms | 891 ms | 912 ms |
| 打断延迟 | 117 ms | 118 ms | 116 ms | 112 ms | 113 ms |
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
| `v0.12.2` ([#3430](https://github.com/qbox/xrobotd/issues/3430)) | 2026-12-03 | 1337 ms | 2093 / 1632 ms | [Xiaozhi](https://e-bench.8-136-149-131.sslip.io/benchmarks/787ab64e-f3be-56e9-a57c-e4e1236c948d/report) · [Realtime](https://e-bench.8-136-149-131.sslip.io/benchmarks/be2ccfa2-bd02-53d2-a6d8-92bc14945455/report) |
| `v0.12.1` ([#3422](https://github.com/qbox/xrobotd/issues/3422)) | 2026-12-02 | 1471 ms | 1713 / 1613 ms | [Xiaozhi](https://e-bench.8-136-149-131.sslip.io/benchmarks/38d8fad7-6ff6-5b42-958a-1d4dbb3a8d32/report) · [Realtime](https://e-bench.8-136-149-131.sslip.io/benchmarks/aacd73c8-fca2-59a0-945c-34e3bef24a02/report) |
| `v0.12.0` ([#3404](https://github.com/qbox/xrobotd/issues/3404)) | 2026-12-02 | 2097 ms | 1571 / 1586 ms | [Xiaozhi](https://e-bench.8-136-149-131.sslip.io/benchmarks/19a738b0-ded9-58a5-9a9f-724517ffaa4c/report) · [Realtime](https://e-bench.8-136-149-131.sslip.io/benchmarks/d18f0740-8b42-5385-8095-d2662471fd66/report) |
| `v0.11.100` ([#3364](https://github.com/qbox/xrobotd/issues/3364)) | 2026-11-30 | — | 1650 / 1596 ms | [Realtime](https://e-bench.8-136-149-131.sslip.io/benchmarks/26225142-3963-5ae7-9cfe-82a3322307ad/report) |
| `v0.11.99` ([#3334](https://github.com/qbox/xrobotd/issues/3334)) | 2026-11-19 | 1473 ms | 1628 / 1540 ms | [Xiaozhi](https://e-bench.8-136-149-131.sslip.io/benchmarks/80857c5a-e130-5c78-86d1-dd113e6880b1/report) · [Realtime](https://e-bench.8-136-149-131.sslip.io/benchmarks/a5d3b75a-5616-50e6-bc56-18b456e29cee/report) |

---

<sub>🟢/🔴 表示较上版显著变化（延迟 ≥10% 且超阈值，比率 ≥5pp） · 环境：`production` · 共 `5` 个发布版本 · 更新于 `2026-12-08 21:00:58 UTC+8` · Raw JSON：[index](data/index.json) / [xiaozhi](data/xiaozhi.json) / [realtime](data/realtime.json)</sub>
