# Decision Brief: New Chip and Model for Target Speaker Extraction

> Plain-language summary of the 10 Nov 2026 hardware proposal (NewChipProposal_v3). Prepared for decision-makers.

## The decision

Should we replace both the AI model and the processor that isolate the wearer's voice in our headset?

The engineering team proposes moving from the current model (**D1B**) on the main CPU (**i.MX95**) to a new model (**MeanFlowTSE + MossFormer2**) on a dedicated AI chip (NPU). The candidates are the Qualcomm-based **Arduino VENTUNO Q** and a **Rockchip** chip.

## Why change

- **The CPU is nearly full.** D1B uses about 90% of the CPU (0.45 s of work per 0.5 s of audio). There is no room for outgoing audio, spikes, or other product features.
- **The model removes the voice it should keep.** On 160 test cases, D1B scores −8.5 dB on voice quality (negative means mostly wrong). The new model scores +13.2 dB. The gap holds in every condition tested, in English and Vietnamese.
- **The old model cannot move to an NPU.** D1B processes audio strictly step by step, and an NPU needs work it can do in parallel. The new model is built for that.
- **Heat is a product constraint.** The headset should stay near 50 °C without a fan. Today it reaches 50 °C with a fan and about 100 °C without one.

## What the new setup promises

| Metric                  | Today (D1B on CPU) | Proposed (new model on NPU)   |
| ----------------------- | ------------------ | ----------------------------- |
| Voice quality           | −8.5 dB            | +13.2 dB                      |
| Load                    | 90% of CPU         | About 50% of NPU, CPU free    |
| Room for outgoing audio | None               | Yes                           |
| Power                   | No headroom        | NPU idles about half the time |

## How well supported each claim is

| Claim                                         | Evidence                                                                                          | Confidence  |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------- |
| New model sounds much better                  | 160 tests plus listening samples                                                                  | High        |
| Qualcomm speed fits (about 200 ms per 400 ms) | Measured on a real device in Qualcomm's lab; some steps excluded, listening check pending         | Medium-high |
| Rockchip speed (416–501 ms)                   | Compiler estimate only, no board; already above the 400 ms budget; second model not yet converted | Low         |
| Power and heat savings                        | Inferred from a different, larger board running vision models; not measured on our hardware       | Low         |

## Open risks and questions

1. **No heat or power data for the chosen chip.** Heat is the real product constraint. The reference board drew about 7 W with the NPU running, which is a lot for a headset.
2. **Is the D1B comparison fair?** Its poor score comes from aggressive post-filtering tuned for silence. Has a gentler D1B setting been tried?
3. **Could the existing i.MX95 NPU run the new model?** If so, a hardware change may not be needed.
4. **Latency definition.** A 400 ms update plus about 200 ms of processing could exceed the 0.5 s requirement, depending on how latency is measured.
5. **Vietnamese with target absent is weak.** New model 21.4 dB vs D1B 57.2 dB. If Vietnam is a key market, the planned fine-tune is a hard dependency.
6. **Slide inconsistencies.** The Rockchip benchmark is for the RK3576, but the three-core layout cites the RK3588, and the "Fits?" table is empty. Slide 11 mentions a "50 ms" low-power option that is not explained.
7. **Missing from the proposal:** unit cost, mass-production availability, software and SDK maturity, engineering effort and timeline, and a fallback plan.

## Recommendation

The quality case is strong and the Qualcomm path is credible. Heat and power are unproven, and Rockchip is a weaker second option for now.

**Suggested next step:** approve a prototype on the Qualcomm board with real thermal, power, and listening measurements before committing to the hardware change, and ask the team to answer questions 1–4 above first.

## Quick glossary

- **NPU:** a chip block specialized for AI math, fast and power-efficient.
- **LSTM vs Transformer:** step-by-step model (hard to speed up) vs parallel model (suits an NPU).
- **SI-SDR (dB):** voice-quality score; higher is better, negative means mostly wrong.
- **Suppression (target absent):** how quiet the output is when the target isn't speaking; higher is better.
- **Update / window:** how often the model refreshes, and how much recent audio it looks at.
