# UlpStepReceipt

[配布ZIPをダウンロード](./UlpStepReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local regression workbench for migrations of Python **math.nextafter** and **math.ulp** boundary generation. Floating-point test datasets, endpoint scans, and representable-value probes may change when a single-step call is rewritten as an explicit multi-step call, a target sign is changed, or step count is increased. Preserve exact value bits, rank movement, target saturation and spacing while finding a minimum permitted policy change. This is a bounded validation tool, not a numerical accuracy proof or a safety-critical validator.

A subtle verified example on CPython 3.12.16: nextafter(-smallest_subnormal, +0.0) with omitted steps produces -0.0 on the tested platform; explicit steps=1 produces +0.0. Both compare numerically equal to the target. Example 02 preserves the bitwise difference; example 03 permits the change when only numeric reach is required. A second example moves from -smallest_subnormal toward +smallest_subnormal: one explicit step reaches -0.0, two reach +smallest_subnormal. For larger requests, movement stops at the target; numerical distance and bit identity need separate observations. This project distinguishes those cases and reports the actual result bits.

## Run offline

Requirements: CPython 3.12, IEEE binary64, round-to-nearest and matching semantic probes (verified CPython 3.12.16). No additional package, network, account, arbitrary code evaluation or external service. The CPython runtime is not bundled.

```sh
python3 -B ulp_step.py plan examples/02-default-vs-explicit-zero-sign.json --out receipt.json --export replay
python3 -B ulp_step.py check examples/02-default-vs-explicit-zero-sign.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

Use new paths only. A certified match/repair exports a standalone replay program, recipe, full trace, observations, raw report bytes (one 16-digit big-endian binary64 word per LF-terminated row; E for caught exception) and steps JSON. Those report bytes are produced by this app, not stdout from math.nextafter. Inherited diagnostic fields exit_code/stderr_hex represent the application diagnostic (0/1 and encoded structured JSON), not a subprocess's status. HOLD produces no export. Exit: plan/replay 0 certified, 3 HOLD, 2 malformed input or I/O. Check recomputes the entire receipt and returns 0 for a matching HOLD as well as a matching success receipt.

## Contract v1

- Each of 1–48 independent step sites contains old and 1–5 distinct permitted policies in choices. Choice 0 is candidate. Stage 0 is empty; all later stages independently use a selected batch, not previous stage results.
- Policy: batch A/B/C/S/O; steps integer from -1000 to 2^80 inclusive; call explicit/default; target fixture/positive_inf/negative_inf/positive_zero/negative_zero. Default means omit the keyword entirely and requires steps=1. Explicit passes integer steps. Negative finite integers intentionally exercise exceptions; a nonempty invalid stage is never certified. An empty batch makes no call. Fixture target uses the second original literal; other settings replace it, retaining original and effective target in the record.
- Fixture: 1–6 named fixtures with five batch lists, each up to 24 ordered pairs of operand string literals, duplicate pairs retained. Combined literal character count <=4096 per fixture; each string <=48. Probes up to 16 unique lowercase hex byte strings (1–8 bytes).
- Allowed literals: decimal strings with optional sign/fraction/exponent (1–3 digits after e/E); nan, inf, -inf; or bits: followed by exactly 16 lowercase hex digits. The sole bit-form NaN allowed is canonical positive quiet NaN 7ff8000000000000. Examples: "1", "-0", "5e-324", "bits:0000000000000001". Decimal overflow/underflow can decode to signed infinity/zero; input bits are recorded. Arbitrary expressions, whitespace, JSON numeric operands and arbitrary NaN payloads are excluded.
- Views: 1–60 observations named by id, fixture, stage, metric and target old/candidate/soft; hard targets required. Metric count also specifies a declared byte probe. Metrics: state/status, output_hex/size/valid_utf8/lf_count/nul_count/counts/count, parts, pair_count, records, result_bits, distances, advanced, remaining, reached_bits, reached_numeric, saturated, reasons, ulp_bits, error_count, zero_count, infinite_count, nan_count, pair_evidence, diagnostic, unsafe_hex.
- Rank distance: signed-magnitude IEEE-word integer order over non-NaN values including infinities, with both signed zeros at one numeric rank. Distances, actual rank movement and remaining rank count are exact JSON integers; they are not uniform real distances or counts of distinct bit patterns including both zero signs. For reachable numeric results, distance=advanced+remaining. NaN distances are null; bit equality and numeric equality are separately reported. The sign at an interior zero encounter depends on the source sign; exact explicit target hit adopts the target bits. Default one-step may retain the source zero sign at numeric zero, as described above.
- Saturated means requested valid steps strictly exceed the rank distance (not just reach it), including zero rank distance. Requested 0 always retains the origin under explicit style, even with a NaN target. The rank-distance field does not increase for signed zero. NaN is never numerically equal, even if canonical NaN output bits equal target bits; nonzero requests to/from canonical NaN return canonical NaN on the tested runtime. Errors have no result or movement; input/target ULPs are still measured.
- ulp_bits records math.ulp on origin, effective target and result (null result for error). It is the positive-magnitude spacing toward the next higher magnitude; max finite uses the previous magnitude's spacing. ±0 have the smallest positive subnormal spacing, infinity gives +inf, canonical NaN gives canonical NaN. At a power of two, backward movement and forward ULP may differ, so ULP is not interchangeable with rank distance.
- Production uses signed rank, exponent-derived spacing and bit decoding; actual CPython calls math.nextafter in selected style and math.ulp for each relevant value, comparing exact result/exception/spacing bits. Unsupported runtime or mismatch HOLD. Old invalid stage HOLD; invalid candidate may be repaired by valid allowed choice only. Successful identical policies cached within a fixture trace.
- Optimization: lexicographic number of nonzero choice indices, all-view differences vs candidate, vector order; all hard views must equal declared references. Fully explore first successful depth before proof, up to 10,000 candidate vectors; HOLD if cap before proof. Max JSON input/receipt size 6 MB. No claim outside supplied fixture/choice space.

## Verification and sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Official sources: [Python 3.12 math.nextafter](https://docs.python.org/3.12/library/math.html#math.nextafter), [math.ulp](https://docs.python.org/3.12/library/math.html#math.ulp), [CPython v3.12.16 mathmodule.c](https://github.com/python/cpython/blob/v3.12.16/Modules/mathmodule.c) (nextafter/ulp implementation). The source takes a separate libm fast path for omitted steps, and an explicit integer stepping path when provided. Our verified result is platform/runtime-specific, not a universal libm promise or prediction about future versions. The built-in functions already generate boundary values; our workbench provides observational preservation and minimal permitted changes, including the omitted-vs-explicit call distinction.

Independent oracle decodes decimal as Decimal/Fraction and manually rounds ties-even to binary64; short explicit paths walk neighboring words; long ones use sign-separated magnitude intervals; ULP is reconstructed by exact rational neighbor subtraction instead of exponent arithmetic. The matrix separately compares repeated explicit native single-step calls with direct multi-step and compares actual omitted steps against explicit one-step. See VALIDATION.md and verification JSON. Synthetic fixtures only. MIT, with reused MIT scaffold contributor notices retained.
