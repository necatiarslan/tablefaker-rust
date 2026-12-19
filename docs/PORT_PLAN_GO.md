# tablefaker → Go: implementation plan

Companion to [`PORT_PLAN.md`](PORT_PLAN.md) (the Rust plan). This plan is for a Go port with the same goal:
one CLI for macOS, Linux and Windows, with the same features and the same YAML format.

Source analysed: `github.com/necatiarslan/table-faker` @ `77f6195` (2026-12-02).
Python package ≈ 2,800 LOC in 9 modules, 103 pytest tests, 10 sample schemas.

---

## 1. Summary

| | Go plan |
|---|---|
| Expression engine for `data:` | **Starlark** (`go.starlark.net`) plus a small Python→Starlark compatibility pre-pass |
| Binary | one static `tablefaker` binary, `CGO_ENABLED=0`, 6 targets from one machine |
| YAML compatibility | the same keys and structure; nearly all expressions in today's samples run unchanged (see §2.3) |
| What changes for users | Python plugin files (`python_import` of `.py` modules) become `.star` files or built-in Go functions |
| Effort | ~8–10 weeks for one developer (vs 10–12 for Rust) |

Choose this plan if Python-like expressions are enough and Python plugin files can be replaced.
If `.py` plugins and Python package imports must keep working unchanged, use the Rust + RustPython plan.

## 2. Expression engine: Starlark

### 2.1 Why Starlark
Go has no complete embeddable Python 3:
- `gpython`: partial Python 3.4, most of the stdlib missing (including `datetime`), no f-strings.
- CPython via cgo: needs libpython on every machine and breaks `CGO_ENABLED=0` cross-compilation.

`go.starlark.net` is mature and pure Go. Its syntax is a Python subset: `def`, `if/elif/else`, `for`, conditional
expressions, list/dict comprehensions, slicing, `in`, `%` formatting, `str.format`. It's also deterministic and
sandboxed, which is a plus for a data generator.

Enable these `syntax.FileOptions`: `While`, `TopLevelControl`, `GlobalReassign`, `Recursion`, `Set`.

### 2.2 Compatibility pre-pass (`internal/expr/compat.go`)
Before compiling each `data:` value, rewrite the source:
1. **Block detection** (same rule as Python): if the code contains `"return "`, wrap it in `def _f():` with every line
   indented, then evaluate `_f()`. Otherwise evaluate it as an expression.
2. **Imports:** drop `import x` / `from x import a, b` lines when every name is already a predeclared global
   (`datetime`, `timedelta`, `date`, `math`, `random`, `string`, …). An unknown import is a clear error that names the
   line and suggests `config.python_import`.
3. **f-strings:** rewrite `f"...{expr}..."` to `"...{}...".format(expr)`. A small tokenizer handles nested quotes
   and `{{ }}`. Format specs (`{x:.2f}`) are passed to our `format` implementation.
4. **Raw strings:** `r"170 cm"` is valid Starlark already.
5. **`None` / `True` / `False`:** already the same in Starlark.

### 2.3 Fit with existing YAML (scan of `samples/` + `tests/`)
- Run unchanged: `fake.*(...)`, `random.choice/uniform/randint/gauss/choices`, `row_id`, column references,
  `first_name + " " + last_name`, `round(...)`, literals, multi-line `if/return` blocks, dict lookups
  (`{'standard': 80, ...}[room_type]`), `copy_from_fk`, `foreign_key(... distribution="zipf", param=1.1)`,
  `datetime.today().strftime(...)`, `datetime.strptime`.
- Fixed by the pre-pass: `from datetime import datetime, timedelta` inside blocks (`samples/hotel/hotel.yaml`), and f-strings.
- Not supported: classes, `try/except`, `with`, `lambda` (none of these appear in the samples or tests),
  and Python plugin modules (§2.5).

### 2.4 Predeclared globals (native Go)
| Name | Implementation |
|---|---|
| `fake` | Faker-compatible object (§3), incl. `fake.unique.<method>` |
| `random` | Python-compatible `random` module on a ported MT19937 (§4): `random, randint, randrange, uniform, choice, choices, sample, shuffle, gauss, normalvariate, lognormvariate, expovariate, betavariate, gammavariate, triangular, paretovariate, weibullvariate, vonmisesvariate, binomialvariate, getrandbits, randbytes, seed` |
| `datetime`, `date`, `time`, `timedelta`, `timezone`, `tzinfo`, `UTC`, `MINYEAR`, `MAXYEAR` | Go `time` wrapped as Starlark values with Python semantics: arithmetic, comparisons, `.year/.month/...`, `strftime/strptime` (Python directives mapped to Go), `isoformat`, `today/now/fromisoformat`, `replace`, `.date()`, `.days/.total_seconds()` |
| `math` | Go `math` with Python names (`floor`, `ceil`, `sqrt`, `log`, `exp`, `pi`, `e`, …) |
| `string` | `ascii_letters`, `ascii_lowercase`, `ascii_uppercase`, `digits`, `punctuation`, … |
| `row_id`, sibling columns | set per row |
| `foreign_key`, `copy_from_fk`, `get_table` | engine builtins (§5) |
| Extra builtins | `round` (Python banker's rounding and `ndigits`), `sum`, `abs`, `isinstance`-lite, `float/int/str/bool` with Python conversion rules |

Each column's code is compiled to a `*starlark.Program` once per table. Per row we update a predeclared dict and run it.
Starlark has no global interpreter lock, so tables can later be generated in parallel by chunk if needed.

### 2.5 `python_import` and plugins
| Today | Go port |
|---|---|
| `python_import: [my_utils]` with `my_utils.py` next to the YAML | Look for `my_utils.star` next to the YAML and load it as a module named `my_utils`. Functions named in a top-level `tf_expose = ["fn", ...]` list (or `tf_expose({"name": fn})`) also become flat globals, like `@tf_expose` |
| `python_import: [dateutil]` | Built-in Go module `dateutil` with the commonly used parts: `easter.easter(year)`, `relativedelta`, `parser.parse` |
| `python_import: [faker_education]` + `community_providers: [faker_education(SchoolProvider)]` | Built-in provider: `school_name`, `school_district`, `school_level`, `school_type` |
| unknown module / `.py` file | Error: names the module, lists built-in modules, and links the migration guide |

Ship `tablefaker check <yaml>`, which compiles every expression and resolves every import without generating data,
then lists each problem with file, table, column and a suggested fix.
Port the two Python plugins in the repo (`samples/hotel/hotel_custom_calendar_utils.py`, `tests/test_plugin_utils.py`)
to `.star` as reference examples.

## 3. `fake`: Faker-compatible layer (`internal/faker`)

`gofakeit` has ~300 functions, but its names, arguments and locale data differ from Python Faker.
So, the same as in the Rust plan, we build our own layer with Python Faker's method names and keyword arguments:
- **Locale data:** `tools/dump_faker_locales.py` exports Faker's word lists (MIT licence; keep the attribution) to
  `data/locales/<locale>.json`. These are embedded in the binary with `//go:embed` (gzip-compressed).
- **Format engine:** Faker's `{{first_name}} {{last_name}}` templates and `#`, `?`, `%`, `^` placeholders, implemented once.
- **Must-have tier** (everything the samples, tests and README use): `first_name last_name name email company_email
  user_name phone_number street_address secondary_address address city state state_abbr postcode zipcode country
  company job bs sentence paragraph word url domain_name uuid4 isbn13 random_int pyfloat pybool bothify
  date_between date_time_between date_of_birth date_time_this_decade credit_card_number credit_card_expire
  credit_card_security_code school_district`.
- **Full tier:** the remaining methods of the 292 in `BUILT_IN_FUNCTIONS.md`. A CI test diffs our method list
  against that file.
- **Arguments:** Starlark gives positional + keyword args. Each method declares a Python-style signature and is parsed
  with `starlark.UnpackArgs`. Faker's relative date strings (`'-30y'`, `'today'`, `'+1d'`) get a parser.
- **`fake.unique`:** a per-method seen-set with retry limit, and the same `UniquenessException`-style error.
- **Locales:** `en_US` first. Then `en_GB, de_DE, fr_FR, es_ES, it_IT, pt_BR, nl_NL, ja_JP, zh_CN, tr_TR`.
  An unknown locale warns and falls back to `en_US`.

## 4. Determinism

- **Goal:** same seed + same YAML ⇒ byte-identical output on macOS, Linux and Windows.
- **Non-goal:** byte-identical to the Python tool (Faker's internal call order can't be reproduced).
- **Port CPython's Mersenne Twister** (`internal/pyrand`, ~200 LOC): `init_by_array` seeding from an int, `genrand_uint32`,
  `random()` (53-bit), `getrandbits`, `_randbelow`. Then `random.Random(seed).randrange(n)` and `.random()` give the
  same numbers as CPython, and seeded `random.*` calls in expressions behave like Python's.
- Port `_stable_seed` exactly: MD5 of `"|".join(str(p))` with Python's `str()` for `None`/floats/bools, first 4 bytes
  little-endian. With that, `foreign_key` picks match Python exactly for uniform, zipf and weighted_parent whenever the PK lists match.
- `fake`, `random` and the null-injection sampler each get their own pyrand stream, derived from the seed.
  Without a seed, they are seeded from `crypto/rand`.
- Avoid Go map iteration anywhere output order matters. Use ordered maps (insertion order) for rows, the YAML and JSON.

## 5. Feature parity checklist

### Config (`internal/config`)
- [ ] YAML via `github.com/goccy/go-yaml` (maintained; keeps key order through `yaml.MapSlice` / AST). JSON via `encoding/json`.
      Any other extension → same error text.
- [ ] Same validation errors: missing `tables`, empty tables, missing `table_name`/`columns`/`column_name`/`data`.
- [ ] `config`: `locale`, `seed`, `infer_entity_attrs_by_name`, `python_import`, `community_providers` (`module(Class)` parse).
- [ ] Table: `table_name`, `row_count` (default 10), `start_row_id` (default 1), `export_file_count`,
      `export_file_row_count`, `export_file_name`, `columns`.
- [ ] Column: `column_name`, `data` (string/number/bool/null → source text), `is_primary_key`, `type`, `parquet_type`,
      `null_percentage`, `description`. Unknown keys are kept as they are.

### Engine (`internal/engine`)
- [ ] Tables processed in YAML order (parents first, no topological sort).
- [ ] Two-phase evaluation, same heuristic: phase A = PK, or contains `foreign_key(`, or no other column name occurs as a
      substring; phase B = the rest, in YAML order, with the current row visible to `copy_from_fk`.
- [ ] `row_id` = `start_row_id` + offset, continuing across export chunks.
- [ ] PK cache (table → column → []Value) and parent row index (table → pk → row).
- [ ] `foreign_key(table, col, distribution="uniform"|"zipf"|"weighted_parent", param=None, parent_attr=None,
      weights=None, is_unique=False)`. Same algorithms, defaults (`zipf` param 1.2, missing weight 1.0) and error messages.
      `is_unique` pool keyed by (child, parent, col).
- [ ] `copy_from_fk(parent_table, fk_col, parent_attr)` and its error.
- [ ] `data: auto` inference via sibling `<prefix>_id` → positional `foreign_key("t","c")` (same naive parse). Unresolved → same error.
- [ ] Error: PK with `null_percentage`.
- [ ] `get_table(name)` → list of dicts of rows generated so far.
- [ ] Error mapping: undefined name → "Function can not be found. <cmd>", missing attribute → "Attribute can not be found. <cmd>".
      Starlark backtraces include table/column/row_id.

### Types (`internal/types`). Replaces pandas `convert_dtypes()` + `astype()`.
- [ ] Value kinds: `Null, Bool, Int64, Float64, String, Date, DateTime, Time, Decimal, Bytes, List/Dict (→ JSON text)`.
- [ ] Column type inference mirrors `convert_dtypes`: ints → Int64; ints+floats → Float64 (Int64 if all integral);
      bools → boolean; strings → string; mixed → object.
- [ ] `type:` mapping for `string/str`, `int`, `int8..int64`, `Int32/Int64`, `float/float32/float64/Float64`,
      `bool/boolean`, `datetime64[ns]`, `date`, `category`, `object`. Cast failures give a clear error.
- [ ] `null_percentage` accepts 0–1, 0–100, `"10%"`, `"%10"` (port `parse_null_percentage`). `int(row_count * p)` nulls,
      chosen without replacement. Keep Python's use of the table `row_count` per chunk, and add a regression test for it.

### Exporters (`internal/export`)
| Format | Library | Notes |
|---|---|---|
| csv | `encoding/csv` | header, no index, NULL → empty, pandas-style float text (`1.0`), ISO dates, `\n` line endings on all OSes |
| json | hand-written streaming writer | `orient=records`, indent 4, key order = column order, ISO dates like pandas (`2024-01-01T00:00:00.000`) |
| excel | `github.com/xuri/excelize/v2` | `Sheet1`, header row, native number/date cells, `StreamWriter` for large tables |
| parquet | `github.com/apache/arrow-go/v18` (`arrow` + `parquet/pqarrow`) | schema inferred from column types; `parquet_type` overrides int8–64, uint8–64, float16/32/64/double, string/utf8/large_string/large_utf8, binary/large_binary, bool/boolean, date32/64, time32[s/ms], time64[us/ns], timestamp[s/ms/us/ns], `decimal128(p,s)`; same unknown-type error text |
| sql | hand-written | `INSERT INTO <t>\n(<cols>)\nVALUES\n(...),\n...;`, `''` escaping, NULL, quoted str/date/datetime, identifiers verbatim |
| deltalake | **own minimal writer** (`internal/export/delta`) | writes parquet data files + `_delta_log/NNNNNNNNNNNNNNNNNNNN.json` commits (`protocol` minReader 1/minWriter 2, `metaData` with Spark-style schema JSON, `add` actions with stats; overwrite = `remove` all live files + `add` new). No mature Go Delta writer exists. Validated in CI by reading the result with `deltalake` (Python) / delta-rs |

- [ ] File naming `<table>_<YYYY-mm-dd_HH-MM-SS-ffffff><ext>` unless `export_file_name` is set; split files `<base>_<n><ext>`;
      `export_file_count > 1` overrides `export_file_row_count` (`ceil(rows / count)`).
- [ ] Target resolution: existing dir → one file per table; otherwise file path → first table only. Keep the delta-lake
      "last folder doesn't exist" special case, using `filepath` and not string `+ "/"`.
- [ ] Generate and write per chunk to bound memory.

### Metadata and LLM (`internal/meta`)
- [ ] `--relationships` → `<base>_table_relationships.yml` (port `relationships.py`, same key order).
- [ ] `--semantic-view` → `<base>_semantic_view.yml` (port `semantic_view.py`).
- [ ] `--generate-metrics <file> [--num-metrics 10]` → `<base>_generated_metrics.yml` (port `semantic_model_metrics.py`
      incl. the fallback metrics used when the LLM is disabled).
- [ ] LLM client with `net/http`: `llm.config`/`llm.config.yaml` in cwd or `--llm-config`; OpenAI-compatible
      `POST {base_url}/chat/completions`; trailing `/chat/completions` stripped; `enabled/api_key/model/temperature/max_tokens`.
      Prompts copied verbatim.

### Converters (Python API only today → CLI subcommands)
- [ ] `tablefaker avro-to-yaml <file.avsc> [--target]`, `csv-to-yaml <file.csv> [--target]`, `yaml-to-json <file.yaml> [--target]`,
      with the same type maps, name-inference map and defaults. YAML output keeps insertion order.

### CLI (`cmd/tablefaker`, `spf13/cobra` + `pflag`)
Keep every current flag spelled exactly the same: `--config --file_type --target --seed --infer-attrs true|false
--relationships --semantic-view --generate-metrics --num-metrics --llm-config`. Defaults: `file_type=csv`, `target=.`.
Add (non-breaking): `--table`, `--quiet`, `--no-color`, `--version`, subcommands `check`, `avro-to-yaml`, `csv-to-yaml`, `yaml-to-json`.
- [ ] Logs `[tablefaker][fn] - msg` in colour; progress bar in the same style (`schollz/progressbar/v3` or a small custom one);
      stats line `Elapsed:m:ss:ms, Memory:x MB, CPU:y%` via `shirou/gopsutil/v4` (pure Go). Colours turn off when stdout isn't a TTY
      (`mattn/go-isatty`) or `NO_COLOR` is set. Enable ANSI colours on Windows (`golang.org/x/sys/windows` `ENABLE_VIRTUAL_TERMINAL_PROCESSING`).

### Python-API-only features
`custom_function=` / `fake_provider=` (Python callables) map to `.star` plugins and built-in providers. `to_pandas` is dropped.
Optional later: a public Go package `tablefaker` with `RegisterFunc(name, func)` for embedding.

## 6. Cross-platform build and release

- Pure Go, `CGO_ENABLED=0`. Every dependency above is pure Go.
- Targets: `linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64` (+ universal binary), `windows/amd64`, `windows/arm64`.
- `goreleaser`: GitHub Releases, checksums, SBOM, Homebrew tap, Scoop bucket, winget manifest, `.deb/.rpm` via nfpm.
  `go install github.com/necatiarslan/tablefaker-go/cmd/tablefaker@latest` also works.
- macOS signing/notarisation and Windows Authenticode signing as optional release steps.
- Paths via `path/filepath` only; `\n` line endings everywhere; file-name timestamps contain no `:`.

## 7. Repository layout

```
tablefaker-go/                 (or a go/ folder in this repo)
  go.mod
  cmd/tablefaker/main.go
  internal/
    config/        load, validate, ordered YAML/JSON
    engine/        tables, rows, two-phase, PK cache, foreign_key, copy_from_fk, auto, get_table
    expr/          Starlark host, compat pre-pass, builtins, datetime/math/string modules, plugin loader
    pyrand/        CPython-compatible MT19937 + random module
    faker/         Faker-compatible providers, format engine, unique, locales (go:embed)
    types/         value model, dtype inference, casting, nulls
    export/        csv, json, sql, excel, parquet, delta
    meta/          relationships, semantic view, metrics, llm, avro/csv/json converters
    ui/            logging, colours, progress bar, stats
  data/locales/    generated JSON (embedded)
  tools/dump_faker_locales.py
  testdata/        YAML fixtures copied from the Python repo + golden outputs
  .goreleaser.yaml, .github/workflows/{ci.yml,release.yml}
```

## 8. Testing

1. Port the 103 pytest tests to Go table-driven tests (`testing` + `testscript` for CLI runs), grouped like the originals:
   cli, determinism, distributions, unique_fk, copy_from_fk, two_phase, relationships, semantic_view,
   semantic_model_metrics (`httptest` server for the LLM), parquet_type, pk, dict config, code_review_fixes, plugin.
2. **pyrand parity:** compare 10k outputs of `random()`, `randrange`, `getrandbits` for several seeds against CPython fixtures.
3. **FK parity:** with identical PK lists, `foreign_key` picks equal Python's for all three distributions.
4. **Expression corpus:** every `data:` value in `samples/` and `tests/` must compile and run (`tablefaker check` in CI).
5. Smoke-run every sample schema in all 6 formats on Linux, macOS and Windows. Compare SHA-256 of seeded outputs across OSes.
6. Statistical parity against the Python tool: row counts, null counts, referential integrity, `is_unique`, zipf head share,
   weighted ratios, parquet physical types.
7. Golden files for CSV/JSON/SQL formatting and the relationships/semantic-view YAML. Delta output is read back with delta-rs in CI.
8. `go test -race`, `golangci-lint`, fuzz tests for the compat pre-pass and the `strftime` mapper.

## 9. Milestones

| # | Milestone | Content | Est. |
|---|---|---|---|
| 0 | Spike / go-no-go | Starlark + compat pre-pass runs every sample `data:` value with a stub `fake`; measure rows/sec on `school.yaml` | 3 d |
| 1 | Skeleton | module layout, cobra CLI with all flags, config load/validate, logging, goreleaser + CI matrix | 2 d |
| 2 | pyrand + engine | MT19937 port, row loop, two-phase, PK cache, `foreign_key` (3 distributions + unique), `copy_from_fk`, `auto`, `get_table`, seed | 1.5 w |
| 3 | Builtin modules | datetime/date/timedelta/strftime, math, string, `round` etc., compat pre-pass incl. f-strings | 1 w |
| 4 | Faker must-have tier (en_US) | format engine, ~45 methods, `fake.unique`, date-string parser | 1 w |
| 5 | Types + exporters | inference, `type:`, nulls, csv/json/sql/excel/parquet (+`parquet_type`), splitting/naming | 1 w |
| 6 | Plugins | `.star` loader + `tf_expose`, built-in `dateutil` subset and school provider, `check` command | 3 d |
| 7 | Delta Lake | minimal writer + delta-rs read-back test | 4 d |
| 8 | Metadata + LLM | relationships, semantic view, metrics, LLM client, converters | 1 w |
| 9 | Faker full coverage + locales | remaining methods, 10 locales | 1.5 w |
| 10 | Hardening + release | ported tests green, parity tests, perf, docs incl. a migration guide | 1 w |

Roughly 8–10 weeks for one developer. Milestones 1–5 (about 4.5 weeks) give a usable CSV/JSON/SQL/Parquet/Excel MVP.

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| User YAML uses Python features Starlark lacks (classes, `try`, `lambda`, `with`) | `check` command with precise errors; migration guide; none appear in the current samples |
| Python `.py` plugins stop working | Port the in-repo plugins to `.star`; built-in replacements for common packages; documented as the main difference |
| `datetime`/`strftime` semantics drift from Python | Dedicated test suite against CPython fixtures; fuzzing |
| Own Delta Lake writer misses protocol details | Keep to protocol v1/v2 basics, overwrite + append only; read-back with delta-rs in CI; ship behind `--file_type deltalake` with a "basic" note |
| Parquet `float16` support in arrow-go | Check in M5; if missing, write `float32` with a warning |
| Faker surface is large | Codegen from Faker data; tiered coverage; CI diff against `BUILT_IN_FUNCTIONS.md` |
| pandas formatting quirks (float text, ISO dates) | Golden tests per quirk; document intentional deviations |

## 11. Differences from the Python tool (to document in the README)

1. Expressions run in Starlark (a Python subset). Classes, `try/except`, `with`, `lambda` and arbitrary Python imports aren't supported.
2. `python_import` loads `.star` files and a fixed set of built-in modules, not `.py` files or pip packages.
3. Seeded output is reproducible across OSes but not byte-identical to the Python version. FK picks and seeded
   `random.*` sequences do match Python.
4. `to_pandas`, `custom_function=` and `fake_provider=` (Python API) have no direct equivalent. Use `.star` plugins.
