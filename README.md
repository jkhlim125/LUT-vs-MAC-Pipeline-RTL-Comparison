# LUT vs MAC Inference Pipeline

**Portfolio page:** https://jkhlim125.github.io/project-pipeline.html

Two small inference pipelines in Verilog that differ only in the scoring stage. One scores with a lookup table (LUT) and the other with multiply-accumulate (MAC) operations. Both receive the same input and control signals, and the testbench logs how many clock cycles pass between the input-valid pulse and each pipeline's output-valid signal.

## Result

The output-valid signal rises 4 cycles after the input-valid pulse in the LUT pipeline and 5 cycles after it in the MAC pipeline, in all 18 saved runs (9 input patterns, each run twice; `results/comparison_results.csv`, every row is `4,5`). The extra valid cycle is the `valid_s2_d` delay in `rtl/inference_top_mac.v`.

The MAC data path has two more register boundaries than the LUT path, not one: the MAC scoring neuron registers its products and then registers the summed scores (`rtl/class_scoring_neuron_mac.v`). The valid signal is delayed by only one cycle, and the testbench does not log the class outputs, so it is not verified that the MAC output marked valid belongs to the same transaction. The 4 and 5 cycles are control-signal timing, not verified classification latency.

![Event-based latency: latency_lut=4, latency_mac=5](results/latency_comparsion.png)

In the waveform, the LUT output-valid signal rises one cycle before the MAC one.

## How latency is measured

The testbench sends one transaction per run, so each output is paired with its input. Latency is the number of clock cycles from the rising edge of `in_valid` to the rising edge of `out_valid` of each pipeline, and each run is logged as `run_id, latency_lut, latency_mac`.

```
start = rising edge of in_valid
end   = out_valid_lut  -> latency_lut
        out_valid_mac  -> latency_mac
latency = end_cycle - start_cycle
```

## Datapath

```
Input -> Register -> Feature extraction -> Scoring -> Aggregation -> Decision -> Output
```

The input register, feature layer, aggregation, decision logic and output register are the same RTL in both pipelines. Only the scoring stage differs: the LUT neuron is a combinational table, while the MAC neuron sums input bits multiplied by fixed weights and registers both the products and the sums.

![Pipeline overview](results/pipeline_overview.png)

| LUT path | MAC path |
|---|---|
| ![LUT path](results/lut_path.png) | ![MAC path](results/mac_path.png) |

## Files

```
rtl/
  inference_top.v, inference_top_mac.v          top levels of the two pipelines
  lut_feature_layer.v, lut_feature_neuron.v     feature extraction (LUT)
  class_scoring_layer.v, class_scoring_neuron.v scoring (LUT)
  class_scoring_layer_mac.v, class_scoring_neuron_mac.v   scoring (MAC, products and sums registered)
  class_aggregator.v, decision_logic.v
tb/
  inference_top_tb.v                            one transaction per run, logs valid-signal offsets
results/
  comparison_results.csv                        18 runs, offsets of 4 cycles (LUT) and 5 cycles (MAC)
  *.png                                         figures
```

## Run

```bash
iverilog -g2012 -o simv tb/inference_top_tb.v rtl/*.v   # run from the repo root
vvp simv
gtkwave wave.vcd      # optional, to inspect signals
```

## Limits

- Clock frequency, area, power and throughput were not measured, so the result does not show that LUT inference is faster in general.
- Alignment between the output-valid signal and the class output was not checked.
- Results come from RTL simulation only.
- The MAC scoring weights are small fixed constants in `class_scoring_neuron_mac.v`, not a trained model.
