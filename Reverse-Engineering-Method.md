# Reverse Engineering Method

The order of operations for taking apart a gate-level netlist you know nothing about: eight steps
from census to reconstruction, plus the epistemics that decide what each step is allowed to claim.
For anyone holding an imported (possibly blinded) netlist and no leads.

This is a map, not a replacement for the material it was distilled from. Every step below is
executable in
[`examples/agilex3_walkthroughs/`](https://github.com/fpga-professional-association/hal/tree/master/examples/agilex3_walkthroughs) —
every number a guide quotes comes from a script beside it and is re-asserted by that walkthrough's
`check.py`. Read one `guide.html` end to end before trusting this summary. The canonical short form
is [`ai/skills/re-walkthrough-method/SKILL.md`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/re-walkthrough-method/SKILL.md).

**When this applies:** a gate-level netlist, imported or blinded or both, and no leads yet. It
scales from a 24-bit counter to a real control/datapath split. It is *not* for picking a specific
`tools/hal_*` analysis once you already know the question — that is the `netlist-analysis-tools`
skill and [Tool Reference](Tool-Reference).

---

## Step 1 — Census

**Produces:** gate-type histogram, primary I/O, net and module counts, ground/power nets.

Flip-flop count is a hard upper bound on state. Gate diversity says shallow vs. deep logic. Names,
hierarchy and encoding are already gone in a flat vendor export — nothing here says what anything
*means*.

```python
histogram = {}
for gate in netlist.get_gates():
    name = gate.get_type().get_name()
    histogram[name] = histogram.get(name, 0) + 1

top = netlist.get_top_module()
{"gates": len(netlist.get_gates()), "nets": len(netlist.get_nets()),
 "gate_types": dict(sorted(histogram.items())),
 "global_inputs":  sorted(n.get_name() for n in netlist.get_global_input_nets()),
 "global_outputs": sorted(n.get_name() for n in netlist.get_global_output_nets())}
```

(`01_blinky_counter/analysis.py`, `step_stats`.) Two pictures belong here too:

```bash
python3 tools/hal_viz module_tree    "$EX/netlist.hal.v" -g "$GL" -o "$EX/images/module_tree.svg" -q
python3 tools/hal_viz netlist_graph  "$EX/netlist.hal.v" -g "$GL" \
    --show-boundary --pin-labels -o "$EX/images/netlist_graph.svg" -q
```

## Step 2 — Flip-flop control-pin signatures

**Produces:** buckets of flip-flops keyed by (clock, async clear, enable) net.

One net on every `clk`/`clrn` pin means one clock domain and a reset polarity/value read off the
*primitive*, not guessed. Multiple enable groups are design intent leaking through synthesis.

```python
key = (_fan_in_name(gate, "clk"), _fan_in_name(gate, "clrn"), _fan_in_name(gate, "ena"))
buckets.setdefault(key, []).append(gate.get_name())
```

This is a **necessary** condition, never a sufficient one: two unrelated same-width registers on
the same clock land in the same bucket. And a design with no clock enables anywhere — the debouncer
in `08_shift_debouncer`, where every hold lives in the LUT driving `D` rather than in `ena` —
produces exactly one group and tells you nothing at all. That is a deliberate teaching case.

## Step 3 — Gate-level SCCs

**Produces:** the split between "logic" and "memory", without knowing anything about either.

Combinational logic is a DAG, so every cycle in the gate graph is a value feeding its own future —
i.e. state.

```python
graph_algorithm = __import__("hal_plugins.graph_algorithm", fromlist=["graph_algorithm"])
graph = graph_algorithm.NetlistGraph.from_netlist(netlist)
components = graph_algorithm.get_connected_components(graph, True, min_size)   # True = strong
```

Read the shapes:

- many size-2 components (one flop + one cell) — bit slices: a counter, or independent toggles;
- one big component spanning many registers — word-level feedback (LFSR/CRC/scrambler/FSM state
  vector); this is the `05_lfsr_prng` signature;
- a huge mixed component — a control blob that step 4 must take apart. The SCC merges everything
  mutually reachable and exposes no internal structure.

A ripple counter's carry chain is **invisible here**: bit *i* flows to *i*+1 and never back, so it
looks like N size-2 SCCs, not one machine. Steps 4 and 5 resolve that.

## Step 4 — Register dependency graph

**Produces:** the control/datapath split, shift chains in stage order, and the feedback core.

Per flip-flop, walk backward from `D` (and separately from the enable) through combinational cells
only, stopping at another flop's output or an unmodelled net:

```python
def _walk(net, seen):
    if net is None or is_const(net) or net.get_id() in seen:
        return set(), set()
    seen.add(net.get_id())
    src = source_gate(net)
    if src is None:
        return set(), {net.get_name()}      # no driver inside: a primary input
    if is_ff(src):
        return {src}, set()
    ...                                     # recurse over DATA_PINS + ("cin", "sharein")
```

(`03_uart_tx/analyze.py`, `cone_support`/`_walk`.) Then take the **flip-flop-only** subgraph — drop
the combinational cells so a shared LUT cannot merge unrelated registers, drop self-loops so "holds
via its own enable" is not read as "machine" — and find *its* SCCs with Tarjan.

- Flops outside every loop can only pass a value along: a **shift chain**, whose stage order falls
  out free, since each names exactly one predecessor.
- Flops still cyclic are the real control/datapath core. A minimum feedback-vertex search (remove
  one flop, retest) finds a lone mode/flag bit — in `03_uart_tx` exactly one flop carries all the
  feedback, and it is `busy`.
- Enable-cone membership separates a *gating* counter from a *gated* one when width cannot. Two
  same-width counters is a deliberate trap in the series (`baud_cnt[0..3]` gates `bit_cnt[0..3]`).
- Bit order inside a non-chain group comes from nested D-support (bit *i* depends on 0..*i*-1) for
  a plain counter; or, when support is symmetric across all bits, from the **transition orbit**. A
  saturating counter needs the whole word to know "am I at an end stop", so apply the transition
  repeatedly: a path with a fixed point at each end gives every state a position, and a flop's
  toggle period along it is its binary weight. That is how `08_shift_debouncer` recovers bit order
  with no carry chain and no comparator cells in the netlist at all.

## Step 5 — Carry chains and `lut_mask` decoding

**Produces:** exact chain order, and per-slice arithmetic semantics.

A dedicated `cout → cin` wire is unambiguous — walk it, no heuristic needed:

```python
for gate in cells:
    cout = gate.get_fan_out_net("cout")
    for endpoint in (cout.get_destinations() if cout else []):
        if endpoint.get_pin().get_name() == "cin":
            successor[gate.get_name()] = endpoint.get_gate().get_name()
```

Then **decode the mask** rather than pattern-matching a known shape. For the Altera ALM the
arithmetic-mode equations are what Quartus itself prints next to every arithmetic instance in the
export (`// Equation(s):`):

```
combout = lut_mask[ a + 2b + 4c + 8d + 16e + 32f ]
f0      = lut_mask[      a + 2b + 4c + 8d ]     (bits  0..15)
f1      = lut_mask[ 16 + a + 2b + 4c + 8d ]     (bits 16..31)
sumout  = f0 XOR cin
cout    = (f0 AND cin) OR (NOT f0 AND f1)
```

Split the mask per those equations and read `f0`/`f1` against the *actual* data pins. One signal
operand with a tied-zero second is an increment; two signal operands is `a + b`; an inverted
operand with `cin = 1` is a subtractor (`a - b == a + ~b + 1`, the trick `06_accumulator_alu` is
built around). The mask is read out of gate data, and the constants out of the fan-in:

```python
"lut_mask": (gate.get_data("generic", "lut_mask") or ("", ""))[1],
"constant_inputs": {pin: (1 if gate.get_fan_in_net(pin).is_vcc_net() else 0) ...}
```

Mask reading covers any shape, which is why a *recognizer* correctly returning `unknown` (never
`refuted`) on a degenerate slice is the schema working, not a tool failure. `08_shift_debouncer`
has **no** carry chain — a counter that must count both directions and clamp was cheaper for
Quartus as four independent 5-input LUTs — and `hal_agilex recognize` finding no adder there is the
correct answer.

## Step 6 — Behavioural probing of the black box

**Produces:** periods, frame layout, control-vs-payload port roles — measured, not inferred.

Drive the netlist as an N-in, M-out box, independently of anything read structurally. The
walkthroughs do this with `hal_agilex`'s reference simulator, which needs **no HAL build**:

```python
from hal_agilex import simulate, vo_netlist
netlist = vo_netlist.parse_file(netlist_path)
sim = simulate.build(netlist)
# reset, then per cycle: set_input(...) -> settle() -> read outputs -> clock()
```

The probe repertoire, in the order `03_uart_tx/probe.py` and `08_shift_debouncer/probe.py` use it:

- **toggle one input at a time from quiescent** — separates *control* (moves an output) from
  *payload* (does nothing alone: it is captured, not observed continuously);
- **pulse a suspected request and count transitions** — one excursion is a status flag; structure
  inside the window is a data line;
- **toggle each payload bit alone and time *when* the output changes** — window width is a period
  measured directly, never inferred from bit width; window order is transmission/significance
  order;
- **vary a stimulus parameter** (press length, half period, burst) to find the non-linearity —
  state-dependent latency or a hard threshold is a counter signature that a fixed pipeline lacks.

Structure and behaviour are **independent evidence**. Run both without either reading the other's
output, then check they agree — a chain's wiring order should match its probed timing order, name
for name. Disagreement can mean *both are right*: in `03_uart_tx` the structural half finds a
**nine**-stage shift chain and the behavioural half measures a **ten**-slot frame, because the
top bit was loaded with 1 and shifted in as 1, so synthesis deleted it as a constant. Deleted logic
leaves no trace; only the mismatch between the two halves reveals it. Hold both facts, do not round
either away.

## Step 7 — Reference model, and negative controls

**Produces:** a bounded agreement claim, and a measurement of what that bound is worth.

Write the hypothesis as an executable model and simulate the *actual netlist* against it:

```bash
python3 tools/hal_agilex behavior "$EX/shift_debouncer.vo" \
    --reference "$EX/reference.py" --cycles 200 -o /tmp/behavior_rerun.json
```

The model is a plain Python module declaring `INPUTS`/`OUTPUTS`, `initial_state()`, `next_state()`
and `outputs()` — `08_shift_debouncer/reference.py` is 71 lines.

**This is meaningless without a negative control.** Break the model on purpose, confirm the check
catches it, and note *at what cycle*. `08_shift_debouncer`'s `run_analysis.sh` ships two, generated
by `sed` from the reference itself so they cannot drift:

```bash
# control A: remove the saturation clamp
sed 's/ and not at_max:/:/; s/ and not at_min:/:/' "$EX/reference.py" > /tmp/ctl_nosat.py
python3 tools/hal_agilex behavior "$EX/shift_debouncer.vo" --reference /tmp/ctl_nosat.py --cycles 200 ...

# control B: keep the clamp, but one count early
sed 's/^CNT_MAX = 0xF/CNT_MAX = 0xE/' "$EX/reference.py" > /tmp/ctl_max14.py
python3 tools/hal_agilex behavior "$EX/shift_debouncer.vo" --reference /tmp/ctl_max14.py --cycles 200  ...
python3 tools/hal_agilex behavior "$EX/shift_debouncer.vo" --reference /tmp/ctl_max14.py --cycles 2000 ...
```

Control A is caught at **cycle 2**. Control B — an end stop at 14 instead of 15 — **passes** the
200-cycle run the shipped findings document uses, and is only caught at **cycle 280**:

```
summary : Mismatch at cycle 280: expected {'btn_state': 1, 'btn_rise': 1},
          got {'btn_state': 0, 'btn_rise': 0}.
```

Both outcomes are the point. A model wrong in a way the reachable state space rarely exercises
passes clean for a long time. This is why the bounded run is reported as `proven_bounded` with the
cycle bound recorded, never as a proof — see [Capabilities and Findings](Capabilities-and-Findings).

## Step 8 — Reconstruction, optionally a re-synthesis round trip

**Produces:** `recovered.v`, with every claim traceable to a step above; and, with the vendor
toolchain, a primitive-census diff against the original export.

Check the reconstruction the same way as step 7 (`recovered_reference.py` against the export). Then,
if you have the toolchain, synthesize `recovered.v` in a second project with the same device and
the same settings and count primitives:

```bash
cd examples/agilex3_walkthroughs/03_uart_tx
for f in uart_tx.vo recovered.vo; do
    printf '%s: %s tennm_ff, %s tennm_lcell_comb\n' "$f" \
        "$(grep -o tennm_ff "$f" | wc -l)" "$(grep -o tennm_lcell_comb "$f" | wc -l)"
done
```

```
uart_tx.vo:   18 tennm_ff, 22 tennm_lcell_comb
recovered.vo: 18 tennm_ff, 22 tennm_lcell_comb
```

A matching census is real corroboration and it is *structural*, which makes it complementary to
every simulation above: it would catch a reconstruction that behaved correctly while carrying an
extra register — a ten-bit shift chain, say. It is **not** an equivalence proof and not even a
strong structural match. Two designs can share a census and differ in their wiring, and the
synthesizer could have absorbed a redundant register and hidden the difference. Read it as one more
independent way the reconstruction could have been wrong, and was not.

---

## The epistemics

This is what the series is actually teaching; the eight steps are the vehicle.

**Structure and behaviour are independent evidence, not a pipeline.** The two halves are run
without either reading the other's output — in `03_uart_tx` the behavioural half runs on the
*anonymised* netlist and never opens `netlist.hal.v`, `design.v`, `spec.md` or the rename map.
Agreement between methods that never read each other is real evidence. Disagreement is information
(the nine-flops-and-ten-slots case above). Both must run; neither is a substitute.

**Every bound needs a negative control.** A green "matches for N cycles" means nothing until you
know what a wrong answer would take to catch. The `08_shift_debouncer` clamp is the canonical
demonstration: the clamp removed entirely is caught at cycle 2, the clamp placed one count early
passes 200 cycles and is caught at 280. The same 200-cycle run that "validated" the design would
have blessed a wrong model. Report the bound, not the pass.

**Simulation only checks what the reachable state space reaches.** A wide counter that never
leaves its low bits can hide a wrong top-bit index indefinitely. Widen the window or the stimulus,
or fall back to structure — do not trust a run's reach.

**Wrong predictions get corrected in the open, and `unknown` is a real result.** A conclusion
reached "by exclusion" is flagged as weaker, not presented as clean. "Nothing found" means the
shape does not match what the tool knows — fall back to the general method rather than trying
recognizer variants until one fires. A recognizer that returns `unknown` on a degenerate slice,
instead of `refuted`, is the contract working.

---

## Where the material lives

Per walkthrough, under
[`examples/agilex3_walkthroughs/<n>_<name>/`](https://github.com/fpga-professional-association/hal/tree/master/examples/agilex3_walkthroughs):

| file | role |
|---|---|
| `guide.html` | the walkthrough itself — offline-safe, open it from a checkout |
| `analyze.py` / `analysis.py` | the structural half, one function per step |
| `probe.py` | the behavioural half, black-box only |
| `reference.py` / `recovered_reference.py` | the step 7/8 executable models |
| `check.py` | re-derives every load-bearing number and exits non-zero when one stops holding; `--with-hal` gates the tier that needs a built HAL |

`check.py` is the pattern worth copying: assert claims instead of eyeballing them, so a HAL or
plugin change that invalidates a conclusion fails loudly.

## See also

- [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs) — the executable series this method was distilled from
- [Capabilities and Findings](Capabilities-and-Findings) — the status vocabulary each step's claim must fit
- [Tool Reference](Tool-Reference) — picking a specific analysis once you know the question
- [Visualization](Visualization) — `hal_viz module_tree` / `netlist_graph`, used in steps 1 and 4
- [Bitstream to Netlist](Bitstream-to-Netlist) — getting a netlist when you start from a bitstream
