# tpcds-kit-v4

A TPC-DS 4.0.0 data-generator kit that builds cleanly on modern toolchains and carries the practical bug fixes that have accumulated in the community since the reference release.

The official TPC-DS specification and source drop lives at [tpc.org](https://www.tpc.org/tpc_documents_current_versions/current_specifications.asp). The community-maintained fork that most Databricks-adjacent tooling has tracked for years is [databricks/tpcds-kit](https://github.com/databricks/tpcds-kit), but it is based on the much older TPC-DS v2.13. This repository starts from the **current TPC-DS 4.0.0 reference kit** and backports every relevant Databricks patch onto it — and then adds a handful of fixes specific to the 4.0 codebase.

## What changed versus the stock 4.0.0 kit

### Build portability

- Added a `MACOS` target to `Makefile.suite` and `makefile`, plus the matching `MACOS` blocks in `config.h` (HUGE_TYPE / USE_STDLIB_H / FLEX) and `porting.h` (MAXINT).
- Added `-fcommon` to `BASE_CFLAGS` so the kit's legacy tentative-definition globals still link under gcc 10+ / clang 14+ (modern toolchains default to `-fno-common`).
- Gated the unconditional `#include <malloc.h>` in `misc.c`, `date.c`, `dist.c`, `tokenizer.l` on `USE_STDLIB_H` (BSD/Darwin libc has no `<malloc.h>`).
- Converted three pre-C89 K&R function definitions (`getDateWeightFromJulian`, `getSimpleTdefsByNumber`, `getTdefFunctionsByNumber`) to ANSI prototypes so modern clang/gcc don't reject them with `-Wimplicit-int`.

### Correctness

- **scaling.c `LogScale`**: was adding the base row count of bucket 1 regardless of which bucket the target scale fell into, so any non-calibrated scale factor above SF=1 produced wrong row counts. Now uses the correct bucket index.
- **scaling.c `getUpdateBase`**: was reading from `arRowcount[nTable - S_BRAND]` while `setUpdateScaling` wrote to `arRowcount[nTable]`, so successive `-update N` cycles all reused primary keys 1..K in `s_purchase_N.dat`, `s_catalog_order_N.dat`, `s_web_order_N.dat`, making multi-cycle maintenance loads impossible. IDs now continue across cycles as the spec requires.
- **tpcds_ri.sql**: renamed three pairs of foreign-key constraints that shared names (`cr_i`, `wr_ret_cd`, `ws_b_cd`) so strict RDBMSes can load the RI script without `constraint already exists` errors.
- **tpcds.sql**: dropped `NOT NULL` on `date_dim.d_date` and `time_dim.t_time` — the generator legitimately emits NULLs in those columns.
- **tpcds_source.sql**: added CREATE TABLE DDL for 12 `s_*` staging tables whose generator code ships in 4.0.0 but whose DDL was missing (`s_catalog_page`, `s_zip_to_gmt`, `s_customer`, `s_customer_address`, `s_item`, `s_store`, `s_call_center`, `s_web_site`, `s_warehouse`, `s_web_page`, `s_promotion`, `s_web_returns`).
- **query_templates/query35.tpl, query_variants/query35a.tpl**: removed the `aggone1 / aggtwo1 / aggthree1` alias series that conflict with engines that validate ORDER BY against unqualified names.
- **query_templates/\*.tpl (dialect wrappers)**: added `define _BEGIN = ...` and `define _END = ...` to all five dialect files (`ansi`, `netezza`, `oracle`, `sqlserver`, `db2`). Without these, `dsqgen` aborted on the first template with `Substitution '_END' is used before being initialized` — a pre-existing defect in both 4.0.0 and the older Databricks tree. `dsqgen` can now emit all 99 queries per dialect.

### Performance

The output is byte-identical to the stock generator at the scale factors we tested (SF=1 / single `-update 1`), but significantly faster at high SF:

- **print.c**: row output goes through a 128 KB in-memory `linebuf` with hand-rolled integer / long / fixed-point decimal formatters; each row becomes one `fwrite` instead of ~70 per-field `fprintf` calls. Null checks are snapshotted once per row.
- **genrand.h**: `genrand_integer` / `genrand_decimal` are now `static inline` specialisations of the `DIST_UNIFORM` hot path. The full dispatchers remain in `genrand.c` as `*_org` for any caller that needs `DIST_EXPONENTIAL`.
- **pricing.c + decimal.h**: the `ds_limits_dec_t` table is precomputed once at init instead of `strtodec`-converting on every call; the `nTabId → limits` lookup is a switch instead of a linear scan; frequent `decimal_t_op(OP_*, ...)` calls are replaced with inline `decimal_t_op_plus / minus / mult0 / mult2` specialisations.
- **tdefs.c `getTableFromColumn`**: replaced the per-call linear scan over all tables with a one-shot cached array lookup keyed by column id. The cache-fill also stops at `PSEUDO_TABLE_START`, which fixes a latent out-of-bounds read past the end of `s_tdefs[]` in the original loop.

### Not backported

The Databricks fork adds a `FILTER` / `_CHILD_ONLY` parallel-generation feature and the `w_*_sales.c` child-only gating that goes with it. Those are incompatible with the 4.0.0 `-update` maintenance-query design (both touch the same loop in `driver.c`) and have been deliberately left out. It also reverted a few encoding / distribution choices (e.g. `CÔTE D'IVOIRE` → `?`, the `reason 30` / `reason 31` pair) that the 4.0.0 release already handles correctly; those reverts were skipped.

## Setup

### Linux

Install the required development tools:

```bash
sudo apt-get install gcc make flex bison byacc git       # Debian/Ubuntu
sudo yum     install gcc make flex bison byacc git       # CentOS/RHEL
```

Clone and build:

```bash
git clone https://github.com/diegofanesi/tpcds-kit-v4.git
cd tpcds-kit-v4/tools
make OS=LINUX
```

### macOS

Install the Xcode command-line tools:

```bash
xcode-select --install
```

Clone and build:

```bash
git clone https://github.com/diegofanesi/tpcds-kit-v4.git
cd tpcds-kit-v4/tools
make OS=MACOS
```

## Using the TPC-DS tools

### Data generation

Data generation is done via `dsdgen`. See `dsdgen --help` for all options. If you do not run `dsdgen` from the `tools/` directory you will need to pass `-DISTRIBUTIONS /path/to/tpcds-kit-v4/tools/tpcds.idx`.

Generate the full SF=1 warehouse schema:

```bash
./dsdgen -sc 1 -dir /data -force
```

Generate the first data-maintenance update set (staging tables and delete keys):

```bash
./dsdgen -sc 1 -update 1 -dir /data -force
```

Subsequent cycles (`-update 2`, `-update 3`, …) produce non-overlapping primary keys in `s_purchase_N.dat` / `s_catalog_order_N.dat` / `s_web_order_N.dat`, which is a prerequisite for the TPC-DS maintenance phase of the benchmark.

### Query generation

Query generation is done via `dsqgen`. See `dsqgen --help` for all options.

The following command generates all 99 queries in numerical order (`-QUALIFY Y` locks the substitutions to the canonical values the shipped `answer_sets/*.ans` were produced against) for the 10 TB scale factor, using the Netezza dialect:

```bash
./dsqgen \
  -DIRECTORY ../query_templates \
  -INPUT ../query_templates/templates.lst \
  -VERBOSE Y \
  -QUALIFY Y \
  -SCALE 10000 \
  -DIALECT netezza \
  -OUTPUT_DIR /tmp
```

Output is written to `/tmp/query_0.sql`. Each query is wrapped with `-- start query N in stream 0 using template queryN.tpl` and `-- end query N ...` comments for easy splitting.

## License

The TPC-DS kit itself is distributed under the TPC EULA shipped in `EULA.txt`. Patches in this repository are offered under the same terms.
