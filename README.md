# LLM Semantic Dataset Sorter

## LLM Semantic Dataset Sorter at a glance

**LLM Semantic Dataset Sorter is a workspace for exploring and organising a collection of data by meaning, using an AI model on your own computer.** You choose what you want to sort by and how many groups you want; the model suggests the groups and sorts the material into them.

With the sorter, you can:

- **Explore your own material** from text files, folders, or structured datasets, choosing which fields to include where supported.
- **Choose what matters for the sort**, such as topic, code, a style of reasoning, or a question of your own.
- **Set the number of groups** and see the model's assessment of whether that number suits the material before deciding how to proceed.
- **See how the groups were formed** and compare a plan based on a sample of your data with one created before the model sees it.
- **Keep the sort consistent** with a group plan that stays fixed during a run, plus a separate group for material that does not fit cleanly.
- **Review and compare results** with notes, saved snapshots, and exports you can use in other tools.

Together, these features help you find patterns, examine how different ways of grouping change the picture, and take a more organised dataset into your next project. You supply a compatible local model and supporting components; the results are suggestions to review, not guaranteed judgments.

**Your data. Your question. A clearer view.**

Local semantic dataset sorting with a GGUF LLM, a Rust backend, and a web-native dashboard.

## License

This project is licensed under the GNU Affero General Public License v3.0.

See [LICENSE](./LICENSE).

## What This Tool Does

This repo is a local-first workbench for asking an LLM to sort a dataset into semantic buckets under a fixed bucket budget.

You provide:

- a dataset
- a sort intent such as `general`, `code`, `linear_reasoning`, `abstract_reasoning`, `topic`, or custom instructions
- a requested number of positive buckets
- for Parquet datasets, the fields that should be projected into model-facing text

The system then:

1. inspects the dataset
2. runs a semantic preflight
3. judges whether your requested bucket count looks too low, about right, or too high
4. generates exactly `N` positive buckets plus one required `junk` bucket
5. explains why it chose that bucket shape
6. freezes that bucket plan for the run
7. assigns items into the frozen buckets
8. writes human-facing and machine-facing artifacts to disk
9. lets you review, compare, snapshot, and export analyst state from the dashboard

The governing rule is:

> The user defines the budget.  
> The model defines the semantic partition inside that budget.  
> The runtime enforces structure and preserves the audit trail.

## Semantic Sorting Pipeline

```mermaid
flowchart LR
    dataset["Dataset<br/>file, folder, JSONL, text, or Parquet"] --> projection["Projection / normalization<br/>model-facing item stream"]
    intent["Sort intent<br/>topic, code, reasoning, custom"] --> preflight
    budget["Bucket budget<br/>N positive buckets + junk"] --> preflight["Preflight<br/>budget-fit judgment"]
    projection --> preflight
    preflight --> decision{"Operator decision"}
    decision -->|accept or force| genesis["Bucket genesis<br/>data_skim or blind_label"]
    genesis --> plan["Frozen bucket plan<br/>exactly N positive buckets + junk"]
    plan --> assign["Assignment pass<br/>items sorted against locked plan"]
    projection --> assign
    assign --> artifacts["Run artifacts<br/>assignments, events, summaries, exports"]
    artifacts --> dashboard["Dashboard review<br/>bucket browser + comparison"]
    dashboard --> analyst["Analyst state<br/>verdicts, notes, watchlists, snapshots"]
    analyst --> triangulation["Semantic triangulation<br/>compare budgets, modes, models, junk behavior"]

    classDef input fill:#eef7f2,stroke:#25624f,color:#14231d;
    classDef process fill:#fff8ec,stroke:#9b5b2e,color:#2a1b10;
    classDef review fill:#f3f0ea,stroke:#777,color:#333;

    class dataset,intent,budget input;
    class projection,preflight,decision,genesis,plan,assign process;
    class artifacts,dashboard,analyst,triangulation review;
```

## Core Concepts

### Sort Intent

The semantic dimension you want the model to sort on.

Examples:

- `topic`
- `code`
- `linear_reasoning`
- `abstract_reasoning`
- a custom instruction such as "sort by operational failure mode and implementation risk"

### Positive Buckets

The main semantic categories the model is allowed to create.

If you request `4`, the run must produce:

- `4` positive buckets
- `1` `junk` bucket

The model can say the number is semantically poor, but it cannot silently change it.

### Junk Bucket

The mandatory overflow bucket for:

- weak-fit items
- ambiguous items
- mixed-content items
- records that do not fit the requested intent cleanly

### Bucket Genesis Modes

The tool supports two bucket-creation modes:

- `data_skim`
  The model sees dataset material before naming buckets.
- `blind_label`
  The model must name the bucket structure before seeing dataset content for bucket creation.

This lets you compare:

- "what bucket shape does the data suggest to the model?"
- versus
- "what ontology does the model impose before seeing the data?"

### Preflight

The preflight stage is the model's chance to say:

- this bucket count is good
- this is too many buckets
- this is too few buckets

You can still force the run if you want.

### Frozen Plan

Once a plan is generated for a run, that plan is locked in. The model does not get to drift into new categories halfway through assignment.

## Current Feature Set

### Dataset inputs

- top-level file datasets in `input-datasets/`
- top-level folder datasets in `input-datasets/`
- recursive text-file discovery for folder datasets
- Parquet dataset discovery and preview

### Sorting workflow

- dataset preview
- preflight bucket-count judgment
- force override
- plan generation
- full sort execution
- background jobs with persistence across server restart

### Human-facing explanation

Each plan can explain:

- sorting intent interpretation
- why the bucket shape was chosen
- what each bucket means
- signals the model noticed
- weak or junk signals
- why the requested bucket count was good or bad
- surprising groupings
- "zoom in here" suggestions
- caution notes against over-interpretation

### Analyst review workflow

- run verdicts and notes
- experiment verdicts and notes
- watchlist targets
- trend tracking
- interestingness scoring
- experiment comparison
- snapshot save/load/export
- analyst-state import and export
- snapshot comparison with verdict and insight diffs

### Parquet lane

- Parquet dataset preview
- selected-field projection into normalized text items
- preserved row identity for auditability
- machine-facing bucket exports
- human-facing bucket browser in the dashboard
- bucket exports including `jsonl`, `csv`, and `parquet`

## Project Layout

```text
input-datasets/
models/
runtime/
outputs/
docs/
crates/
ui/
```

### `input-datasets/`

Put source datasets here.

Current behavior:

- each top-level file or folder is treated as one selectable dataset
- supported text-like top-level files include `jsonl`, `json`, `txt`, and `md`
- top-level folders are scanned recursively for supported text-like files
- folder datasets treat each discovered file as one dataset item
- Parquet files are treated as structured row datasets

### `models/`

Put GGUF model files here.

### `runtime/`

Put the local runtime binaries here, such as `llama-cli.exe`.

### `outputs/`

The tool writes runs, exports, logs, analysis state, and history here.

Representative shape:

```text
outputs/
  analysis/
  exports/
  history/
  logs/
  runs/
  state/
```

## Runtime Modes

The server currently supports:

- `mock`
  Stable development mode for UI, pipeline, and artifact verification.
- `llama_cli`
  Direct subprocess execution against a local runtime binary such as `runtime/llama-cli.exe`.

## Environment Variables

- `SORTER_RUNTIME_DIR`
- `SORTER_MODEL_PATH`
- `SORTER_APP_ROOT`
- `SORTER_INPUT_DATASETS_DIR`
- `SORTER_OUTPUTS_DIR`
- `SORTER_LLAMA_CLI_PATH`
- `SORTER_LLM_DRIVER`
- `SORTER_AUTO_OPEN_BROWSER`
- `SORTER_LLM_N_GPU_LAYERS`
- `SORTER_LLM_CTX_SIZE`
- `SORTER_LLM_TEMPERATURE`
- `SORTER_LLM_PREDICT_TOKENS`
- `SORTER_LLM_PREFLIGHT_PREDICT_TOKENS`
- `SORTER_LLM_PLAN_PREDICT_TOKENS`
- `SORTER_LLM_ASSIGNMENT_PREDICT_TOKENS`
- `SORTER_LLM_ASSIGNMENT_BATCH_SIZE`

## Running The Server

Mock mode:

```powershell
$env:SORTER_LLM_DRIVER = "mock"
cargo run -p server
```

Local GGUF mode:

```powershell
$env:SORTER_LLM_DRIVER = "llama_cli"
$env:SORTER_RUNTIME_DIR = ".\\runtime"
$env:SORTER_MODEL_PATH = ".\\models\\your-model.gguf"
$env:SORTER_LLM_ASSIGNMENT_BATCH_SIZE = "8"
cargo run -p server
```

The server listens on:

```text
http://127.0.0.1:3000
```

By default, starting the server also opens that local dashboard in your browser automatically.

If you want to disable that behavior, set:

```powershell
$env:SORTER_AUTO_OPEN_BROWSER = "0"
```

## Main API Endpoints

- `GET /health`
- `GET /api/datasets`
- `GET /api/datasets/{dataset_id}/preview`
- `POST /api/datasets/{dataset_id}/preflight`
- `POST /api/datasets/{dataset_id}/plan`
- `POST /api/datasets/{dataset_id}/sort`
- `POST /api/datasets/{dataset_id}/sort-jobs`
- `GET /api/jobs`
- `GET /api/jobs/{job_id}`
- `POST /api/jobs/{job_id}/cancel`
- `GET /api/analysis-state`
- `POST /api/analysis-state`

## Typical Operator Flow

1. Put a dataset in `input-datasets/`.
2. Put your GGUF in `models/` and runtime binary in `runtime/`, or use `mock`.
3. Start the server with `cargo run -p server`.
4. The local dashboard opens automatically at `http://127.0.0.1:3000`.
5. If it does not open, browse to `http://127.0.0.1:3000` manually.
6. Preview the dataset.
7. Choose a sort intent and bucket genesis mode.
8. Set the positive bucket count.
9. Run preflight.
10. Generate a plan.
11. Read the human explanation of why the buckets were chosen.
12. Run the sort.
13. Inspect saved outputs, bucket exports, and run details.
14. Review runs and experiments.
15. Save snapshots of analyst state and compare them later.

## Portable Folder Behavior

By default, the server uses local portable folders:

- `input-datasets/`
- `models/`
- `runtime/`
- `outputs/`

When run from a source checkout, those folders resolve under the repo root. When run as a packaged binary from another working directory, they resolve beside the executable unless you set `SORTER_APP_ROOT` or the more specific path variables above.

On first run, the server creates the needed dataset and output folders automatically. Model files and runtime binaries are operator-provided.

## Documentation

- [Glossary](./GLOSSARY.md)
- [Zero-Knowledge User Manual](./docs/05-user-manual.md)
- [Operations And Cleanup](./docs/06-operations-and-cleanup.md)
- [Release Checklist](./docs/07-release-checklist.md)
- [Product Plan](./docs/00-product-plan.md)
- [Architecture Plan](./docs/01-architecture-plan.md)
- [Schema Plan](./docs/02-schema-plan.md)
- [MVP Plan](./docs/03-mvp-plan.md)
- [Parquet Lane Plan](./docs/04-parquet-lane-plan.md)
