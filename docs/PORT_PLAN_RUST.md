# tablefaker → Rust: implementation plan

Source analysed: `github.com/necatiarslan/table-faker` @ `77f6195` (2026-12-02).
Python package ≈ 2,800 LOC in 9 modules, 103 pytest tests, 10 sample schemas.
Target repo: `necatiarslan/tablefaker-rust` (currently only LICENSE + .gitignore).

---

## 1. The one hard problem: `data:` is Python

Everything else is a straightforward port. The `data:` field is **arbitrary Python** that gets
`exec`'d. It can be a single expression (`first_name + " " + last_name`, `round(random.uniform(1,9),2)`),
a multi-line function body with `return`, `if/elif`, dict literals, comprehensions, slicing,
`in`, f-strings, `from datetime import ...`, and so on. It also has access to `fake`, `random`,
`datetime/date/timedelta/time/timezone/UTC`, `math`, `string`, `row_id`, the sibling columns,
`foreign_key`, `copy_from_fk`, `get_table`, and any module listed in `config.python_import`.

To keep "the same YAML format", the Rust tool has to run those Python snippets.

| Option | Single static binary for 3 OSes | Runs existing YAML unchanged | Effort | Verdict |
|---|---|---|---|---|
| **A. Embed RustPython** (pure-Rust Python 3 interpreter, `freeze-stdlib`) | ✅ | ✅ for built-ins; pure-Python plugins work too | Medium | **Recommended** |
| B. PyO3 + embedded CPython | ❌ needs libpython on each machine | ✅ incl. real Faker | Low | Defeats the purpose |
| C. Write our own Python-subset interpreter | ✅ | Partly (subset only) | Very high | Not worth it |
| D. New expression language (e.g. Rhai/minijinja) | ✅ | ❌ YAML changes | Medium | Breaks the requirement |

**Decision: RustPython (`rustpython-vm` with the `freeze-stdlib` feature).**
- It bundles `random`, `math`, `string`, `datetime`, `calendar`, `re`, `json` and so on inside the binary.
- We register the tablefaker globals as **native Rust modules or objects** in the VM: `fake`, `foreign_key`,
  `copy_from_fk`, `get_table`, `row_id`, and the column values.
- We compile each column's code once to a code object, then for each row we only set variables and run it.
- `python_import` modules are resolved against the YAML file's folder first, then a `--python-path` dir.
  Pure-Python plugins (e.g. `hotel_custom_calendar_utils.py`, `test_plugin_utils.py`) keep working.
  `from tablefaker.plugin_loader import tf_expose` is provided by a small frozen shim module.
- **Known limit:** C-extension packages (numpy, pandas) cannot load. Pure-Python packages
  (`dateutil`, `faker_education`) work only if their source is on the path. We document this
  and add a `tablefaker doctor <yaml>` command that lists which imports resolve.

**Spike first (week 1, go/no-go):** build a 200-line prototype that runs every `data:` snippet from
`samples/**/*.yaml` and `tests/**/*.yaml` in RustPython with a stub `fake`. Measure:
(a) whether all of them parse and run, and (b) rows/sec on `school.yaml` (15k rows). If speed is below
about 5k rows/s, add a **fast path**: a tiny Rust evaluator for the most common shapes
(`fake.x(...)`, `random.choice([...])`, `random.randint/uniform`, literals, `row_id`, `None`, `r"..."`).
Everything else falls back to the VM.

## 2. The second hard problem: `fake` (Faker)

Python Faker exposes 292 `fake.*` methods (listed in `BUILT_IN_FUNCTIONS.md`) plus locale data.
The Rust `fake` crate is not API-compatible and has fewer locales.

**Plan:** write our own `faker` module in Rust (crate `tablefaker-faker`). It is exposed to
RustPython as a native class with **the same method names and keyword arguments as Python Faker**.
- Data: import Faker's locale word lists (names, cities, streets, companies, lorem, …) into
  build-time generated Rust tables via a one-off script that dumps them from Python Faker (MIT licence;
  keep the attribution). Start with `en_US`. Add `en_GB, de_DE, fr_FR, es_ES, it_IT, pt_BR, nl_NL, ja_JP, zh_CN, tr_TR`
  in phase 2. An unknown locale warns and falls back to `en_US`.
- Faker's format mini-language (`{{first_name}} {{last_name}}`, `#`, `?`, `%`, `^`) is implemented once
  and drives most providers, the same way Faker does.
- Must-have tier (every method used in samples/tests/README): `first_name last_name name email
  company_email user_name phone_number street_address secondary_address address city state state_abbr
  postcode zipcode country company job bs sentence paragraph word url domain_name uuid4 isbn13
  random_int pyfloat pybool bothify date_between date_time_between date_of_birth date_time_this_decade
  credit_card_number credit_card_expire credit_card_security_code school_district`, plus `fake.unique.*`.
- Then the remaining ~250 methods, generated from a table where possible. A CI test compares the method list
  with `BUILT_IN_FUNCTIONS.md`, so coverage gaps are visible.
- Faker's relative date strings (`'-30y'`, `'today'`, `'+1d'`) need a parser.
- `community_providers: - faker_education(SchoolProvider)`: try to load the module as pure Python
  in the VM and attach its provider methods to `fake`. Also ship `school_district`/`school_name`/
  `school_level`/`school_type` natively, because the README and tests use them.

## 3. Determinism (`seed`)

Python seeds `random`, `numpy` and `Faker` globally, and the FK sampler uses `random.Random(md5(...))`.
- **Goal: same seed + same YAML ⇒ identical output on Mac, Linux and Windows from the Rust tool.**
- **Non-goal: byte-identical output to the Python tool.** Faker's internal call order cannot
  be reproduced. State this in the README.
- RustPython's `random` is already Mersenne Twister, like CPython. Seed it, our `fake` RNG
  (`rand_mt` / `rand_chacha`, seeded from the same value) and the null-injection RNG.
- Port `_stable_seed` exactly (MD5 of `"|".join(parts)`, first 4 bytes little-endian). Then
  `foreign_key` matches Python's FK picks for uniform, zipf and weighted_parent whenever the PK lists match.

## 4. Feature inventory → Rust modules (exact parity checklist)

### Config / YAML (`config.rs`)
- [ ] Load `.yaml` (serde_yaml / `serde_norway`) and `.json`. Any other extension → error with the same message.
- [ ] Validation errors match Python: missing `tables`, empty tables, missing `table_name`/`columns`/`column_name`/`data`.
- [ ] `config`: `locale`, `seed`, `infer_entity_attrs_by_name`, `python_import`, `community_providers` (`module(Class)` parse).
- [ ] Table keys: `table_name`, `row_count` (default 10), `start_row_id` (default 1), `export_file_count`,
      `export_file_row_count`, `export_file_name`, `columns`.
- [ ] Column keys: `column_name`, `data`, `is_primary_key`, `type`, `parquet_type`, `null_percentage`, `description`.
- [ ] `data` may be a YAML string, number, bool or null. Normalise it to a Python source string (`None` for null).
      Keep unknown keys and pass them through untouched.

### Generation engine (`engine.rs`)
- [ ] Table order = YAML order (parents first; no topological sort, same as Python).
- [ ] Per-column compile: if the code contains `"return "`, wrap it in `def _f():` with an indented body and call it;
      otherwise `result = <expr>`.
- [ ] Two-phase evaluation, identical heuristic: phase A = PK, or contains `foreign_key(`, or no other column
      name occurs as a substring; phase B = the rest, in YAML order, with the current row visible to `copy_from_fk`.
- [ ] `row_id` = `start_row_id + offset`, where the offset continues across export file chunks.
- [ ] PK cache (table → column → Vec<Value>) and parent row index (table → pk value → row).
- [ ] `foreign_key(table, col, distribution="uniform"|"zipf"|"weighted_parent", param, parent_attr,
      weights, is_unique)` with the same error messages. `is_unique` pool keyed by (child, parent, col).
- [ ] `copy_from_fk(parent_table, fk_col, parent_attr)` and its error message.
- [ ] `data: auto` inference via `<prefix>_id` → positional `foreign_key("t","c")` (same naive
      `find(')')` + literal parse, so behaviour matches). Unresolved `auto` → same error.
- [ ] Guard: a PK with `null_percentage` → error.
- [ ] `get_table(name)` returns a list of dicts of the rows generated so far.
- [ ] Error mapping: NameError → "Function can not be found. <cmd>", AttributeError → "Attribute can not be found. <cmd>".

### Typing (`types.rs`). This replaces pandas `convert_dtypes()` + `astype()`.
- [ ] Internal value enum: `Null | Bool | Int(i64) | Float(f64) | Str | Date | DateTime | Time | Decimal | Bytes | List/Dict (→ JSON string)`.
- [ ] Column type inference that mirrors `convert_dtypes`: all ints → Int64, ints+floats → Float64
      (or Int64 if every float is integral), all bools → boolean, all str → string, otherwise object.
- [ ] `type:` mapping for the values used in practice: `string/str`, `int/int8..int64/Int32/Int64`,
      `float/float32/float64/Float64`, `bool/boolean`, `datetime64[ns]`, `date`, `category`, `object`.
      Casting failures produce a clear error.
- [ ] `null_percentage`: accepts 0–1, 0–100, `"10%"`, `"%10"` (port `parse_null_percentage` exactly).
      `num_nulls = int(row_count * p)`, chosen without replacement from the seeded RNG. Note: Python uses
      the *table's* `row_count`, not the chunk size. Copy that, and add a regression test for the chunked case.

### Exporters (`export/*.rs`)
| Format | Crate | Parity notes |
|---|---|---|
| csv | `csv` | header row, no index, NULL → empty, floats formatted like pandas (`1.0`), dates ISO |
| json | `serde_json` | `orient=records`, indent 4, ISO dates (pandas uses `2024-01-01T00:00:00.000`) |
| excel | `rust_xlsxwriter` | single sheet `Sheet1`, header row, native date/number cells |
| parquet | `arrow` + `parquet` | infer schema from column type; `parquet_type` overrides: int8–64, uint8–64, float16/32/64/double, string/utf8/large_string/large_utf8, binary/large_binary, bool/boolean, date32/64, time32[s/ms], time64[us/ns], timestamp[s/ms/us/ns], `decimal128(p, s)`; same unknown-type error text |
| sql | hand-written | `INSERT INTO <t>\n(<cols>)\nVALUES\n(...),\n...;` with `''` escaping, NULL, quoted str/date/datetime, identifiers emitted verbatim |
| deltalake | `deltalake` (delta-rs, `datafusion` feature off) | `mode=overwrite`; behind a cargo feature `delta` (default on) so a slim build can drop it |

- [ ] File naming: `<table>_<YYYY-mm-dd_HH-MM-SS-ffffff><ext>` unless `export_file_name` is set; split files
      `<base>_<n><ext>`; `export_file_count > 1` overrides `export_file_row_count` (`ceil(rows / count)`).
- [ ] Target resolution: an existing dir means one file per table; otherwise it is a file path and only the first table is written
      (`break`), same as Python. The delta-lake "last folder doesn't exist" special case is kept too.
- [ ] Write per chunk to keep memory bounded (Python regenerates per chunk; same here).

### Metadata generators
- [ ] `--relationships` → `<base>_table_relationships.yml` (port `relationships.py`; output key order kept).
- [ ] `--semantic-view` → `<base>_semantic_view.yml` (port `semantic_view.py`, 383 LOC).
- [ ] `--generate-metrics <semantic_view.yml> [--num-metrics 10]` → `<base>_generated_metrics.yml`
      (port `semantic_model_metrics.py`, 557 LOC, including the fallback metrics used when the LLM is off).
- [ ] LLM client (`llm.rs`): `llm.config`/`llm.config.yaml` lookup in cwd or `--llm-config`; OpenAI-compatible
      `POST {base_url}/chat/completions` via `reqwest` (rustls, blocking); strip a trailing `/chat/completions`;
      `enabled/api_key/model/temperature/max_tokens`. Copy the prompts verbatim from the Python source.

### Converters (Python API only today → expose as CLI subcommands)
- [ ] `avro-to-yaml <file.avsc> [--target]` (type maps, name-inference map, `null_percentage: 0.1` for nullable, `doc` → description).
- [ ] `csv-to-yaml <file.csv> [--target]` (allowed columns, warnings for unused ones, same defaults).
- [ ] `yaml-to-json <file.yaml> [--target]`.
- [ ] YAML output with insertion order kept (`sort_keys=False`).

### CLI (`main.rs`, `clap` derive)
Keep **every existing flag spelled exactly as today** so scripts keep working:
`--config --file_type --target --seed --infer-attrs true|false --relationships --semantic-view
--generate-metrics --num-metrics --llm-config`. `--file_type` defaults to `csv` and `--target` to `.`.
Add (non-breaking): `--table <name>` (the Python API's `table_name`), `--python-path <dir>` (repeatable),
`--quiet`/`--no-color`, `--version`, and the subcommands above plus `doctor`.
- [ ] Console output: `[tablefaker][fn] - msg` coloured logs, a progress bar (`indicatif`, same look),
      and the stats line `Elapsed:m:ss:ms, Memory:x MB, CPU:y%` (`sysinfo`). Colours turn off when not a TTY or when `NO_COLOR` is set,
      and work on Windows Terminal/conhost (`anstream`/`enable_ansi_support`).

### Python-API-only features (not reachable from the CLI today)
`custom_function=` and `fake_provider=` are Python callables. Their CLI equivalents already exist:
`python_import` + `@tf_expose`, and `community_providers`. Those are supported. We do **not** ship a Rust library API
for callables in v1 (optional later: a `tablefaker` lib crate with a `register_fn` hook).
`to_pandas` has no CLI meaning and is dropped.

## 5. Cross-platform: one tool, not three

**One codebase and one binary name, `tablefaker`, cross-compiled per target.** Three separate tools would triple
maintenance for no gain. Nothing in the design is OS-specific except paths and console colours.

Targets built in GitHub Actions:
`x86_64-unknown-linux-musl` (static), `aarch64-unknown-linux-musl`, `x86_64-apple-darwin`, `aarch64-apple-darwin`
(+ `lipo` universal binary), `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc`.
- Paths: `std::path` / `dunce` everywhere. No string concatenation with `/`. The Python code does
  `path.dirname(...) + "/"` in the delta-lake branch; replace it with `Path::parent`.
- Line endings: write `\n` on every OS so the same seed gives byte-identical files (matches pandas).
- Timestamps in file names: local time, same format; `:` is never used, so they are Windows-safe.
- Distribution: GitHub Releases (`cargo-dist`), Homebrew tap, Scoop/winget manifest, `cargo install tablefaker`,
  and optionally npm/pip shims later.

## 6. Workspace layout

```
tablefaker-rust/
  Cargo.toml                 # workspace
  crates/
    tablefaker-core/         # config, engine, types, FK sampling, exporters
    tablefaker-faker/        # Faker-compatible providers + locale data (build.rs codegen)
    tablefaker-py/           # RustPython VM setup, native module bindings, plugin loader, tf_expose shim
    tablefaker-meta/         # relationships, semantic view, metrics, LLM client, avro/csv→yaml
    tablefaker-cli/          # clap binary "tablefaker"
  tools/dump_faker_locales.py   # one-off: dumps Faker word lists → data/locales/*.json
  tests/
    fixtures/                # copied from python repo: tests/*.yaml, tests/test_yaml_configs/*, samples/*
    golden/                  # expected outputs for seeded runs
  .github/workflows/{ci.yml,release.yml}
```

## 7. Testing strategy

1. **Port the 103 pytest tests** to Rust integration tests (`assert_cmd` + `tempfile`), grouped like
   the originals: cli, determinism, distributions, unique_fk, copy_from_fk, two_phase, relationships,
   semantic_view, semantic_model_metrics (mock HTTP with `wiremock`/`httpmock`), parquet_type, pk, dict config,
   code_review_fixes, plugin.
2. **Smoke-run every sample schema** (`samples/*/*.yaml`) in all 6 formats on all 3 OSes in CI.
3. **Statistical parity tests** against the Python tool (run once, stored as fixtures): row counts, null counts
   per column, FK referential integrity, uniqueness under `is_unique`, zipf head share, weighted_parent ratios,
   column dtypes in parquet (`parquet_type` honoured).
4. **Exact FK parity:** with identical PK lists, `foreign_key` picks must equal Python's (thanks to the MD5 stable seed).
5. **Cross-OS determinism:** CI matrix generates seeded output on Linux, macOS and Windows and diffs the SHA-256 of the files.
6. Snapshot tests (`insta`) for SQL/CSV/JSON formatting and the relationships/semantic-view YAML.

## 8. Milestones

| # | Milestone | Content | Est. |
|---|---|---|---|
| 0 | **Spike / go-no-go** | RustPython runs all sample `data:` snippets with a stub `fake`; perf measured | 3–5 d |
| 1 | Skeleton + CLI | workspace, clap flags, config load/validate, logging, CI matrix building 6 targets | 3 d |
| 2 | Engine core | VM globals, compile, two-phase, row_id, PK cache, `foreign_key` (3 distributions + unique), `copy_from_fk`, `auto`, `get_table`, seed | 1.5 w |
| 3 | Faker must-have tier (en_US) | format engine, ~45 methods, `fake.unique`, date-string parser | 1.5 w |
| 4 | Types + exporters | inference, `type:`, nulls, csv/json/sql/excel/parquet(+parquet_type), file splitting/naming | 1.5 w |
| 5 | Plugins | `python_import` resolution, `tf_expose` shim, community providers, `doctor` | 3 d |
| 6 | Delta Lake | delta-rs writer behind feature flag | 2 d |
| 7 | Metadata + LLM | relationships, semantic view, metrics, LLM client, avro/csv/json converters | 1 w |
| 8 | Faker full coverage + locales | remaining ~250 methods, 10 locales | 2 w |
| 9 | Parity hardening | ported tests green, golden/statistical tests, perf tuning (fast path if needed) | 1 w |
| 10 | Release | cargo-dist, Homebrew/Scoop, README (incl. "differences from Python" section), skill doc update | 3 d |

Roughly 10–12 weeks for one developer. Milestones 1–4 (about 5 weeks) give a usable CSV/JSON/SQL/Parquet MVP.

## 9. Risks & mitigations

| Risk | Mitigation |
|---|---|
| RustPython misses a stdlib bit or is slow | Spike in M0; fast-path evaluator; RustPython is actively maintained, so pin a version |
| Users import C-extension packages (numpy) in `python_import` | Clear error + `doctor`; document as an unsupported difference |
| Faker surface is large; locale data volume | Codegen from Faker's own data; tiered coverage; CI coverage report |
| pandas dtype quirks (`convert_dtypes`, float formatting in CSV) | Targeted golden tests per quirk; document any intentional deviation |
| delta-rs bloats the binary and build time | Cargo feature; release both `tablefaker` and a slim build if size matters |
| Output not byte-identical to Python with the same seed | Stated non-goal; parity is statistical + FK-exact |

## 10. Open questions for you

1. Is **RustPython** acceptable (single binary, Python snippets keep working, C-extension imports don't)?
   Or would you accept requiring a local Python (PyO3) in exchange for 100% plugin compatibility?
2. Must seeded output be **byte-identical to the Python version**, or is "deterministic within the Rust tool" enough?
3. Which **locales** matter beyond `en_US`?
4. Are the **LLM features** (`--semantic-view`, `--generate-metrics`) in scope for v1, or can they come later?
5. Should Delta Lake be in the default build?
6. Is the public GitHub `main` (`77f6195`) the same as your local `/Users/necatiarslan/github/table-faker`? If the local copy
   has unpushed changes, push them or attach your Mac, and I'll update this plan.

---

## 11. Alternative considered: Go

Go would work, and for most of this project it's easier than Rust. It loses on the one thing that decides
the design: running the Python code in `data:` fields without changing the YAML.

### Where Go is better
- **Cross-compilation:** with pure Go (no cgo), each target is one command, e.g. `GOOS=windows GOARCH=arm64 go build`.
  No extra toolchains.
- **Development speed:** simpler language, faster compiles. Estimated 20–30% less effort on the engine,
  exporters, CLI and LLM client.
- **Libraries:** `excelize` (Excel, very mature), `apache/arrow-go` (Parquet), standard library for CSV/JSON/HTTP,
  `gofakeit` for fake data. `gofakeit` doesn't match Python Faker's method names or locales, so a Faker-compatible
  layer has to be written either way (same as in Rust).

### Where Go is worse
1. **Running the Python in `data:`.** Go has nothing like RustPython (a Python 3 interpreter written in Rust,
   with much of the standard library).
   - `gpython`: partial Python 3.4, most of the stdlib missing (including `datetime`), no f-strings. Not usable as-is.
   - `go.starlark.net` (Starlark): a mature Python-like configuration language with `def`, `if`, dicts,
     comprehensions and `%` formatting. It has no `import` / `from … import`, classes, `try` or `while`,
     and it can't load `.py` plugin files.
   - Calling CPython from Go via cgo needs a local Python on every machine, which defeats the goal of a standalone tool.
2. **Delta Lake.** No mature Go writer we know of. The main implementation (delta-rs) is in Rust, so Go would need
   a hand-written minimal writer or would drop the format.

### What Starlark would break in today's YAML
A scan of `samples/` and `tests/` shows that most snippets would run under Starlark with Go-native `fake`,
`random`, `datetime` and `math` modules. That includes the multi-line `if`/`return` blocks, dict lookups and
`copy_from_fk`. What breaks:
- `from datetime import …` inside blocks (`samples/hotel/hotel.yaml`).
- `python_import` plugins written in Python (`hotel_custom_calendar_utils.py`, `test_plugin_utils.py`) and
  pure-Python packages (`dateutil`, `faker_education`).
- Any user snippet using classes, `try` or `while`.

### Decision guide
| Requirement | Choose |
|---|---|
| Python helper files and Python imports must keep working ("exact same YAML") | **Rust + RustPython** (recommended) |
| Python-like expressions are enough; Python plugins can become built-in functions | Go + Starlark: simpler to build and maintain, weaker Delta Lake, plugins change |
