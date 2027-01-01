# Mistral 5 Nano automatic prompt staging

The ordinary staging and routed paths go first. A single slot on one card can stage smaller expert groups when
the narrowest whole layer cannot fit, every expert has RAM backing and the read exceeds the minimum chunk.
The fallback checks the allocated groups before writing pointers. Peer tiers, permanent card homes, adapters,
grouped images, active external loans and `--reproducible` keep the existing paths.

This changes rounding compared with decode windows. The two paths can produce different text. The comparison
of `66e12bd49c` against `5897373245` used 417 conversations and 491,059 assistant positions on one
RTX 5060 8 GB at 145 W. Both runs started with the same 308 expert copies and `--diag-tier-frozen`.
On the seven tiled prompts the automatic build temporarily borrowed 0.96 GiB from those slots.
Stock borrowed none. No experts spilled to disk. The reference is the as-released Mistral 5 Nano Preview
with MXFP4 experts.

The results below apply to those revisions. Prompt staging now leaves frozen slots in place, so the
available tile sizes and selected path can change. Host KV staging can also reserve space up to the
current prompt end. Both arms need fresh measurements under these rules.

| Measure | Stock | Automatic | Paired change |
| --- | ---: | ---: | ---: |
| Mean KLD | 0.00588413 ± 0.00015662 | 0.00588452 ± 0.00015658 | +0.00000039 ± 0.00000213 |
| Top-1 agreement in % | 97.319263 ± 0.059025 | 97.319670 ± 0.059028 | +0.000407 ± 0.001223 |
| PPL ratio | 1.00515892 ± 0.00020060 | 1.00513046 ± 0.00019951 | -0.00002846 ± 0.00001889 |

Errors are one standard error from 2,000 conversation resamples. The change in agreement is in percentage
points. Both primary changes fall within the paired quality criterion at this placement.
See the [review discussion](https://github.com/jesdga95/basalt/pull/3624) for the commands and raw reports.
