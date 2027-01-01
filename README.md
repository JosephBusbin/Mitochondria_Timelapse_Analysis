# Mitochondria time-lapse analysis

> The work continues in [Mitochondria_Topology](https://github.com/JosephBusbin/Mitochondria_Topology), with corrected results. The numbers here are those of December 2026.

A pipeline that sorted a 3 TB archive of 545 microscope files and processed 97 3D time-lapse recordings of living brain cells on a computing cluster. It covers in vivo rapid 3D time-lapse imaging of neural progenitor cells in albino *Xenopus laevis* tadpoles, in collaboration with the Bestman Lab at William & Mary.

**Jump to:** [Results](#results-so-far) · [Every step in one figure](#pipeline-at-a-glance) · [Running it](#running-on-sciclone) · [Known limits](#known-limits) · [Manuals](#manuals-and-records)

## Background

**The data.** Radial glia are the neural progenitor cells of the developing brain: long, thin cells with a cell body, a process that spans the tissue, and an endfoot at its far end. In living albino *Xenopus laevis* tadpoles, their mitochondria are labelled with a mitochondria-targeted GFP (mls-EGFP), often together with a red label, and recorded on a spinning-disk confocal microscope as 4D time-lapses: a 3D stack (pixels about 0.16–0.29 µm, Z-steps about 1 µm) typically every 5–30 s, for a few to tens of minutes. The lab's archive holds several years of these SlideBook (`.sld`) recordings. They are too many and too dense to measure by hand, and the coarse Z-step rules out tools that need near-isotropic voxels.

The in vivo 3D time-lapse imaging of live cells is challenging: imaging deep into tissue adds noise, the cells are alive and moving, the equipment has limits, and each session produces a large amount of data.

## The questions

The pipeline turns each recording into per-mitochondrion measurements over time, which can address:

- **Amount and shape:** how many mitochondria a cell holds, and how large and elongated they are.
- **Position:** where they sit along the cell (cell body, process, endfoot) and how far they are from the cell body.
- **Movement:** how far and how fast they move, what fraction moves, and whether they move toward or away from the cell body.
- **Comparisons:** how these measures differ between developmental stages or experimental conditions.

Fission and fusion are not measured: in these recordings they cannot be told apart reliably by eye (see the [exclusion register](DATA_EXCLUSIONS.md)).

## Results so far

Of 97 recordings, 67 were kept, 27 were excluded, and 3 were stopped by the signal check. The measurements below use the recordings where both the outlines and the tracks were judged good by eye (the main set, 50 recordings), with one value per recording.

| Measure | Median | Recordings |
|---|---|---|
| Mitochondrion size | 0.87 µm³ | 50 |
| Mitochondrion length | 1.68 µm | 50 |
| Movement in about 60 s | 0.32 µm | 22 |
| Mitochondria per frame, whole cells | 95 | 15 |

- **Movement is an upper limit.** Part of it may be small errors in position.
- **Recordings may not be independent.** Some show the same cell, and the number of animals is not known.
- **No experimental groups are compared here.**

## What was done

- Sorted and moved 545 SlideBook files (3 TB) from the lab to William & Mary's cluster, then found and extracted the 3D time-lapses.
- Built the stages that correct drift, outline the cell, separate touching mitochondria, track them, and measure where they sit along the cell.
- Trained four rounds of an ilastik classifier to recognize mitochondria.
- Processed 97 recordings, checked results by eye, and logged every exclusion with its reason.
- Dropped fission and fusion counts, because those events could not be told apart reliably by eye.
- Not done yet: returning the results to the lab. The apical/basal and endfoot labels are not usable.

## How this was made

The recordings and the biological questions come from Professor Bestman's lab. I started the project with the goals of a class project in APSC 424 (Supercomputing) with Professor Zahn, but its final ambitions, design, and direction were mine.

I worked with AI coding assistants (Google Gemini, then Claude), and we checked each other's work. The architecture was developed together, and the assistants wrote much of the code and tests. I trained the classifiers, reviewed all 73 completed recordings by eye, set the rule for excluding cells that leave the frame, ran the lab transfers, and decided what to keep, cut or leave out of scope.

The record of changes, by me and by the assistants, is in [CHANGELOG.md](CHANGELOG.md). The log of prompts is kept privately, because it names unpublished recordings. For the same reason this public history starts with one commit.

## Pipeline at a glance

![The pipeline step by step: each step's software and files (left) and the same frame of one recording after that step (right)](docs/images/pipeline_graphic.png)

*One frame of one recording after every step.*

| Stage | Where | What it does | Script |
|---|---|---|---|
| 0. Construct filter | lab PC / SciClone | Classifies files by name (`mls`, lab plasmid IDs, common mito markers) → `MITO` / `MITO_PHOTOACTIVATABLE` / `NOT_MITO` / `REVIEW`, with mito colour | `scripts/construct_classifier.py` |
| 1–2. Scan + extract | SciClone (sharded arrays) | Health-audits `.sld` files, finds 4D series, extracts LZW OME-TIFF with checksums | `scripts/collect_4d_sld_timelapses.py` |
| 3. Preprocess | SciClone, 1 core | Drift registration (background-subtracted phase correlation), cell mask (glow-subtracted Triangle), **raw-signal QC (exit 3 = no mito signal)**, haze removal then gating, depth gain from the cell channel, bleach matching, normalisation | `scripts/preprocess_4d_stack.py` |
| 4A. Foreground | SciClone, 4 cores | ilastik Pixel Classification, headless → probability map; **exit 5 if it covers > 50% of the cell** (bad classifier) | `scripts/run_hybrid_segmentation.py` |
| 4B. Instances | same job | Splits **touching mitochondria**: seeded 3D watershed (default) or Cellpose (`engine: cellpose`, GPU on hima) | same |
| 5A. Tracking | same job | LAP linking and gap closing. Fission/fusion links are off (out of scope since 2026-12-08) | `scripts/run_trackmate_sparse_lap.py` |
| 5B. Profiling | same job | Soma/process/endfoot compartments, internal geodesic distance, morphology, 0.5 µm profiles | `scripts/run_arbor_and_mitolandscape.py` |
| Aggregate | 1 job | Cohort tables, QC dashboard (with the manual review's verdicts), failure list | `scripts/aggregate_results.py` |
| Describe | 1 job | Whole-set summary, figures and a small exploratory comparison of groups | `scripts/describe_run.py` |

Every stage is Python plus headless ilastik. TrackMate, Fast4DReg and MitoLandscape are published methods that were followed, not programs that were run.

**Runtime.** On SciClone's bora cluster a typical recording takes about 6 minutes in Stage 3 and 6 minutes in Stages 4–5 (the largest up to about 30 and 80 minutes). Recordings run in parallel, so the 97-recording set finished overnight.

## Running on SciClone

Run everything from `dev.sciclone.wm.edu` (never a login node). Heavy work goes through Slurm; run `module load slurm/bora` in every shell. The Python environment only works on compute nodes.

```bash
module load slurm/bora
source scripts/mito_env.bash                          # storage paths (change MITO_DATA_ROOT for lab storage)
srun -p batch -N1 -c4 --mem=16G -t 01:00:00 bash scripts/setup_hpc_env.bash      # one-time install
srun -p hima --gres=gpu:1 -c4 --mem=32G -t 01:00:00 bash scripts/setup_gpu_env.bash   # optional: GPU Cellpose env

# Whole archive: dry-run every phase first, then add --execute (manual: manuals/full_run_playbook.md)
bash scripts/submit_full_run.bash scan   --run-id RUN --source-dir <raw .sld dir> --plasmid-csv <plasmid table> --chain-extract
bash scripts/submit_full_run.bash canary --run-id RUN
bash scripts/submit_full_run.bash stage3 --run-id RUN
#   human gate: retrain ilastik on a stratified QC-PASS sample (manuals/ilastik_training_protocol.md); check + validate it
bash scripts/submit_full_run.bash stage45   --run-id RUN
bash scripts/submit_full_run.bash aggregate --run-id RUN
bash scripts/submit_full_run.bash status    --run-id RUN --execute
```

Exit codes worth knowing:
- **3**: Stage 3 found no mito signal (a result, not retried).
- **5**: the Stage 4 foreground is implausible, so retrain ilastik (not retried).
- **4**: extraction failure in shard mode.

Every stage writes a `.done` marker keyed to its config, code and `.ilp`, so re-submitting only redoes what changed.

## Tests

These run on any computer with Python 3.12 or 3.13, using made-up data:

```bash
pip install -r requirements-test.txt
python -m pytest -q scripts/test_pipeline_suite.py scripts/test_construct_classifier.py
```

There are 56 tests for the pipeline and 36 for the file-name filter. Six are skipped without lab files. They run automatically on every push, on Linux. On Windows, three tests fail because they rely on Linux scripts and paths.

Tools for checking results:

- [`qc_pipeline_outputs.py`](scripts/qc_pipeline_outputs.py): per-stage quality report
- [`synthetic_benchmark.py`](scripts/synthetic_benchmark.py): benchmark on made-up data where the right answer is known
- [`check_ilastik_project.py`](scripts/check_ilastik_project.py): checks a trained classifier before it is used
- [`make_cell_body_check.py`](scripts/make_cell_body_check.py): images for checking the detected cell body, where every distance starts
- [`plot_time_series.py`](scripts/plot_time_series.py): kymograph and per-frame measures of one recording

## Known limits

- **Cell outline:** it is often not one whole cell. Of the 67 recordings kept, the assistant's reading of one frame each gives 22 whole cell, 21 part of a cell, 22 several cells and 2 unclear. Per-cell measures (count, total volume, distance from the cell body) are reported only for whole cells. The real table of labels is kept with the lab; [`config/movie_conditions.example.csv`](config/movie_conditions.example.csv) shows its format.
- **Movement is an upper limit:** in the 25 main-set recordings with a frame interval of 20 s or less, the median distance is 0.32 µm after one frame and 0.59 µm after 60 s, so part of it may be position jitter.
- **Alignment jumps inflate movement:** where the drift correction jumps in some frames (27 of the 50 main-set recordings), the median distance moved is 0.64 µm per minute, against 0.32 µm in the rest. Movement is reported only from recordings with `alignment_jumps` = 0 in `per_movie.csv`.
- **Repeated cells:** some recordings show the same cell, and not all were checked for this.
- **Image quality changes size and movement:** the original and the sharpened copy of one recording gave clearly different sizes and movement.
- **Crowded regions:** in long strings and cell bodies, outlines are cut differently from frame to frame, so tracks and lengths are less reliable there.

## Manuals and records

- [Full run playbook](manuals/full_run_playbook.md): a first test on an example file, data transfer (Globus), phases, checks and retries
- [Lab computer guide](manuals/windows_lab_extraction_guide.md): choosing files and sending them to the cluster
- [File-name filter guide](manuals/construct_filter_guide.md)
- [ilastik training protocol](manuals/ilastik_training_protocol.md)
- [Exclusion register](DATA_EXCLUSIONS.md): how many files and recordings were left out, and why
- [Bibliography](docs/BIBLIOGRAPHY.md)
- [Original plan](mitochondria_hpc_pipeline_plan.md) and [specification](pipeline_agent_spec.md), with a table comparing the plan with what was built
- [Software versions](config/environment/README.md) and [settings](pipeline_config.yaml) used for the results

## Credits

- **Professor Bestman**, for sourcing the data, patient explanation, and phenomenal support throughout the project.
- **Professor Geoffrey Zahn**, for an abundance of teaching and guidance. This project was conducted to fulfill the course requirements for APSC 424: Supercomputing.
- **William & Mary High Performance Computing support**, for their help with the cluster.

The authors acknowledge William & Mary Research Computing for providing computational resources and/or technical support that have contributed to the results reported within this paper. URL: https://www.wm.edu/it/rc

## License

The code and documentation are MIT licensed. The microscope image and the results come from the Bestman Lab at William & Mary, are shown with permission, and are not covered by this license.
