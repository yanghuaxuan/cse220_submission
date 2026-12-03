# CSE 220 Lab 4 Prefetching Championship

## Changes from the Golden Cove baseline

| Scarab parameter | Baseline | Submission | Effect |
| --- | --- | --- | --- |
| `--pref_num_dcache_prefetchers` | `0` | `1` | Enables one DCACHE prefetcher. |
| `--pref_dcache_prefetchers` | Omitted | `TYPE_STREAM,DEST_DCACHE` | Selects STREAM and targets DCACHE. |
| `--stream_prefetch_n` | `2` | `4` | Raises the STREAM prefetch degree. |

The degree setting is global, so degree 4 applies to both the DCACHE and
last-level STREAM instances in the submission. The experiment uses a 16-line
lookahead (`--stream_length 16`).

## Reproduce the experiment

1. Use Scarab at commit `63fc7eb77080ff0aa6d68368877a64148aa84527` and
   Scarab-infra at commit `58f20763f981402e4302e2d81a4791841af981da`.
   Set up Scarab-infra's Docker environment and have the course's SPEC2017
   integer memtraces available.
2. Copy `lab4exp.json` into the Scarab-infra `json/` directory. In that copy,
   set `scarab_path` to the Scarab checkout, `traces_dir` to the trace
   directory, `root_dir` to a writable run directory, and `application_dir`
   to the local applications directory. Use absolute paths.
3. From Scarab-infra, build and run the experiment.

   ```bash
   ./sci --build-scarab lab4exp
   ./sci --sim lab4exp
   ```

The experiment runs 59 Top3 SimPoints across 20 SPEC2017 integer inputs for
each configuration, with 50 million warmup and 10 million measured
instructions per run. The measured geometric-mean IPC improvement over
Golden Cove was **4.92%**. For each input, divide the SimPoint-weighted
instruction count by the SimPoint-weighted cycle count, then take the
geometric mean of the per-input IPC ratios.
