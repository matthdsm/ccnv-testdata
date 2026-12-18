# copynumber-cnv-testdata

Test datasets and fixtures for [`ccnv`](https://github.com/matthdsm/copynumber-cnv).

## Data index

### Extract (`extract/sample_data/`)

Minimal deterministic synthetic alignment fixtures (`136 KB` total) test `ccnv extract` across file formats, index types, contig naming conventions, read pairing modes, and filter flags.

| File | Format / Index | Layout / Build | Description |
| --- | --- | --- | --- |
| [`extract/sample_data/synthetic_ref.fa`](extract/sample_data/synthetic_ref.fa) | FASTA (`.fai`) | Synthetic UCSC (`chr1` 25 kb, `chr2` 12,345 bp, `chrX` 10 kb, `chrY` 10 kb, `chrM` 5 kb, `chrUn_decoy` 5 kb) | Minimal 67.3 kb reference genome with varying per-bin GC content, a partial trailing bin on `chr2`, sex contigs, and non-canonical contigs. |
| [`extract/sample_data/paired_end.bam`](extract/sample_data/paired_end.bam) | BAM (`.bai`) | Synthetic UCSC (6 contigs) | Paired-end proper-pair reads (`80` pairs total; `72` canonical, `8` non-canonical) spanning short (`[80, 150]` bp), mononucleosomal, dinucleosomal, and high-MW fragment bands; tests BAM + `.bai` extraction, multi-threaded tiling (`-t > 1`), fragmentomics, and `--all-contigs`. |
| [`extract/sample_data/paired_end.cram`](extract/sample_data/paired_end.cram) | CRAM (`.crai`) | Synthetic UCSC (6 contigs, ref `synthetic_ref.fa`) | Reads identical to `paired_end.bam`; tests CRAM + `--fasta`, `.crai` tile streaming, and BAM/CRAM extraction parity. |
| [`extract/sample_data/paired_end_csi.bam`](extract/sample_data/paired_end_csi.bam) | BAM (`.csi` only) | Synthetic UCSC (6 contigs) | Reads identical to `paired_end.bam` indexed only with `.csi` (no `.bai` sibling) to test the CSI index reader path. |
| [`extract/sample_data/paired_end_unindexed.bam`](extract/sample_data/paired_end_unindexed.bam) | BAM (unindexed) | Synthetic UCSC (6 contigs) | Reads identical to `paired_end.bam` with no index; tests index-free single-threaded streaming (`-t 1`) and missing-index rejection (`-t > 1`). |
| [`extract/sample_data/single_end.bam`](extract/sample_data/single_end.bam) | BAM (`.bai`) | Synthetic UCSC (6 contigs) | Single-end reads (`53` canonical, `6` non-canonical) testing 0-based `reference_start` binning, `paired_end=false` metadata, null `frag_bands`, 8-channel 5' cleavage `motif_groups`, and mixed PE/SE cohort rejection. |
| [`extract/sample_data/plain_contigs_filters.bam`](extract/sample_data/plain_contigs_filters.bam) | BAM (`.bai`) | Synthetic Ensembl (`1`, `2`, `X`, `Y`, `MT`, `GL000191.1`) | Plain contig names plus deterministic filter test reads (duplicates, MAPQ 0 and MAPQ 5, secondary, supplementary, improper pairs, placed and unplaced unmapped reads) verifying all `ReadFilters` flags and `ccnv.qc` counters. |
| [`extract/sample_data/truth.json`](extract/sample_data/truth.json) | JSON | — | Verified expected row counts, bin count vectors, contig orders/lengths, `paired_end` flags, and `ccnv.qc` counters across default, `--all-contigs`, relaxed-filter, and `--min-mapq 10` runs. |

### Archived pre-extracted samples (`extract/schema_2.0/`)

Archived Schema `2.0.0` real-world WGS sample sketches retained as `SchemaVersionError` boundary fixtures until Schema `3.0.0` re-extraction (`extract/schema_3.0/`) is staged.

| File | Schema | Build / Layout | Key Properties | Description |
| --- | --- | --- | --- | --- |
| [`extract/schema_2.0/sample3_equCab-T2T.ccnv`](extract/schema_2.0/sample3_equCab-T2T.ccnv) | `2.0.0` (archived sample) | `equCab-T2T` (32 contigs: `chr1`–`chr31`, `chrX`) | 5 kb bins, paired-end, `14.66M` kept reads | Archived Schema `2.0.0` equine WGS sample sketch verifying unwrapped `SchemaVersionError` rejection under `ccnv 2.0.0`. |
| [`extract/schema_2.0/sample4_GRCh38-noalt-WGS.ccnv`](extract/schema_2.0/sample4_GRCh38-noalt-WGS.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt` (24 contigs: `chr1`–`chr22`, `chrX`, `chrY`) | 5 kb bins, paired-end, `457.0M` kept reads | Archived Schema `2.0.0` deep human WGS sample sketch verifying unwrapped `SchemaVersionError` rejection under `ccnv 2.0.0`. |

### Covariate and plot tracks (`tracks/`)

Minimal synthetic tracks (`28 KB` total) match the 6-contig synthetic cohort genome (`chr1`–`chr4` 625 kb each, `chrX` 1.8 Mb, `chrY` 300 kb).

| File | Format | Layout | Description |
| --- | --- | --- | --- |
| [`tracks/synthetic_cohort_gc.bw`](tracks/synthetic_cohort_gc.bw) | BigWig | Synthetic 6-contig (5 kb bins) | Smooth GC content track (`0.40`–`0.54`) testing `bigtools` BigWig GC loading and Poisson covariate normalization. |
| [`tracks/synthetic_cohort_gc.bed.gz`](tracks/synthetic_cohort_gc.bed.gz) | Gzipped BED/bedGraph | Synthetic 6-contig (5 kb bins) | GC values identical to `synthetic_cohort_gc.bw` for verifying BED/BigWig GC loader parity. |
| [`tracks/synthetic_cohort_mappability.bw`](tracks/synthetic_cohort_mappability.bw) | BigWig | Synthetic 6-contig (5 kb bins) | Mappability track (`0.95` baseline with deliberate `0.15`–`0.20` low-mappability bins on every contig) testing `--mappability` and `--min-mappability` masking. |
| [`tracks/synthetic_cohort_cytobands.bed.gz`](tracks/synthetic_cohort_cytobands.bed.gz) | Gzipped UCSC cytoband BED | Synthetic 6-contig (`p12`/`p11`/`q11`/`q12`) | Synthetic cytoband ideogram track testing `--cytobands` override in interactive HTML plot output. |

### Synthetic reference cohort and `ref-qc` suite (`reference/synthetic_cohort/`)

Minimal deterministic Schema `3.0.0` cohort tests `ccnv reference`, `ccnv ref-qc`, samplesheet formats, rebinning, and schema rejection end to end.

| File | Format / Schema | Layout / Mode | Key Properties | Description |
| --- | --- | --- | --- | --- |
| [`reference/synthetic_cohort/samples/`](reference/synthetic_cohort/samples/) | `3.0.0` (12 samples) | Synthetic 6-contig | 5 kb bins, paired-end, 6 XX (`ctrl_f01`–`f06`) + 6 XY (`ctrl_m01`–`m06`), 9 columns (`mapq_sum` + `motif_groups`) | Minimal balanced control cohort for `ccnv reference` end-to-end tests, sex inference, and covariate normalization. |
| [`reference/synthetic_cohort/samplesheet_germline.yaml`](reference/synthetic_cohort/samplesheet_germline.yaml) | YAML | 12 entries (unlabeled `sex`) | Relative paths to `samples/` | Tests YAML samplesheet loading and automated sex inference. |
| [`reference/synthetic_cohort/samplesheet_germline.json`](reference/synthetic_cohort/samplesheet_germline.json) | JSON | 12 entries (explicit `sex`) | Relative paths to `samples/` | Tests JSON samplesheet loading and explicit `sex` branch assignment. |
| [`reference/synthetic_cohort/single_end_ctrl.ccnv`](reference/synthetic_cohort/single_end_ctrl.ccnv) | `3.0.0` (sample) | Synthetic 6-contig | 5 kb bins, single-end (`paired_end=false`), `mapq_sum` + `motif_groups` | Matching single-end sample verifying mixed paired-end/single-end cohort rejection. |
| [`reference/synthetic_cohort/non_nested_7kb_sample.ccnv`](reference/synthetic_cohort/non_nested_7kb_sample.ccnv) | `3.0.0` (sample) | Synthetic 6-contig | 7 kb bins, paired-end, `mapq_sum` + `motif_groups` | Non-nested bin grid sample testing cumulative knot interpolation (preserving `count` + `mapq_sum` while stripping fragmentomics) during rebinning. |
| [`reference/synthetic_cohort/germline_ref_5kb.ccnv`](reference/synthetic_cohort/germline_ref_5kb.ccnv) | `3.0.0` (reference) | Synthetic 6-contig / `germline` | 5 kb bins, `12` samples, 18 columns (`ref_mean_mapq`), GC + mappability + fragmentomics corrected | Full synthetic germline reference (`autosomal`, autosomal-anchored `female_sex` and `male_sex`) backing `predict/germline/synthetic/`. |
| [`reference/synthetic_cohort/ref_qc_pass_autosomal.ccnv`](reference/synthetic_cohort/ref_qc_pass_autosomal.ccnv) | `3.0.0` (reference) | Synthetic 8-autosome / `germline` | 5 kb bins, `16` samples (`autosomal` branch, SE) | Healthy reference fixture built with `ccnv reference` to produce `ref-qc` verdict `PASS`. |
| [`reference/synthetic_cohort/ref_qc_warn_flat.ccnv`](reference/synthetic_cohort/ref_qc_warn_flat.ccnv) | `3.0.0` (reference) | Synthetic UCSC (`synthetic_ref.fa`) / flat | 5 kb bins, `0` samples (`flat=true`) | Flat FASTA reference fixture verified to produce `ref-qc` verdict `WARN`. |
| [`reference/synthetic_cohort/ref_qc_fail_masked_male.ccnv`](reference/synthetic_cohort/ref_qc_fail_masked_male.ccnv) | `3.0.0` (reference) | Synthetic 6-contig / `germline` | 5 kb bins, `100%` masked `chrY` in `male_sex` | Degraded reference fixture verified to produce `ref-qc` verdict `FAIL`. |
| [`reference/synthetic_cohort/incompatible_v1_sample.ccnv`](reference/synthetic_cohort/incompatible_v1_sample.ccnv) | `1.0.0` (legacy sample) | `chr1` (10 kb) | 5 kb bins, incompatible schema | Legacy v1 Parquet fixture verifying `SchemaVersionError` rejection. |
| [`reference/synthetic_cohort/truth.json`](reference/synthetic_cohort/truth.json) | JSON | — | — | Verified `ref-qc` verdicts (`PASS`/`WARN`/`FAIL`), `sample_count`, branch lists, and inferred sexes. |

### Archived references (`reference/schema_2.0/`)

Archived Schema `2.0.0` real-world reference models retained as `SchemaVersionError` boundary fixtures until Schema `3.0.0` references (`reference/schema_3.0/`) are rebuilt.

| File | Schema | Build / Mode | Key Properties | Description |
| --- | --- | --- | --- | --- |
| [`reference/schema_2.0/NIPS.GRCh38-noalt.100kb.ccnv`](reference/schema_2.0/NIPS.GRCh38-noalt.100kb.ccnv) | `2.0.0` (archived reference) | `GRCh38-noalt` / `prenatal` | 100 kb bins (5 kb `prenatal_ffy`), `1,060` samples | Archived Schema `2.0.0` prenatal NIPS reference verifying `SchemaVersionError` rejection under `ccnv 2.0.0`. |
| [`reference/schema_2.0/WGS-full-pass.GRCh38-noalt.10kb.ccnv`](reference/schema_2.0/WGS-full-pass.GRCh38-noalt.10kb.ccnv) | `2.0.0` (archived reference) | `GRCh38-noalt` / `germline` | 10 kb bins, `79` samples | Archived Schema `2.0.0` high-coverage human WGS germline reference verifying `SchemaVersionError` rejection. |
| [`reference/schema_2.0/WGS-low-pass.GRCh38-noalt.15kb.ccnv`](reference/schema_2.0/WGS-low-pass.GRCh38-noalt.15kb.ccnv) | `2.0.0` (archived reference) | `GRCh38-noalt` / `germline` | 15 kb bins, `715` samples | Archived Schema `2.0.0` low-pass human WGS germline reference verifying `SchemaVersionError` rejection. |
| [`reference/schema_2.0/flat_equCab-T2T.100kb.ccnv`](reference/schema_2.0/flat_equCab-T2T.100kb.ccnv) | `2.0.0` (archived reference) | `equCab-T2T` / `germline` (flat) | 100 kb bins, `0` cohort samples | Archived Schema `2.0.0` flat equine FASTA reference verifying `SchemaVersionError` rejection. |

### Predict — germline (`predict/germline/synthetic/`)

Minimal deterministic Schema `3.0.0` germline prediction suite evaluated against `reference/synthetic_cohort/germline_ref_5kb.ccnv`.

| File | Schema | Layout / Properties | Description |
| --- | --- | --- | --- |
| [`predict/germline/synthetic/euploid_female.ccnv`](predict/germline/synthetic/euploid_female.ccnv) | `3.0.0` (sample) | Synthetic 6-contig, 5 kb, PE (`XX`) | Normal diploid female baseline; expects `sex="female"` and `0` calls. |
| [`predict/germline/synthetic/euploid_male.ccnv`](predict/germline/synthetic/euploid_male.ccnv) | `3.0.0` (sample) | Synthetic 6-contig, 5 kb, PE (`XY`) | Normal male baseline; expects `sex="male"` and `0` calls. |
| [`predict/germline/synthetic/cnv_events_female.ccnv`](predict/germline/synthetic/cnv_events_female.ccnv) | `3.0.0` (sample) | Synthetic 6-contig, 5 kb, PE (`XX`) | Positive CNV control carrying `CN=0` homozygous deletion (`chr1:100k–200k`), `CN=1` heterozygous deletion (`chr2:150k–250k`), and `CN=3` duplication (`chr3:200k–325k`). |
| [`predict/germline/synthetic/lowpass_homdel_male.ccnv`](predict/germline/synthetic/lowpass_homdel_male.ccnv) | `3.0.0` (sample) | Synthetic 6-contig, 5 kb, PE (~0.3x `XY`) | Ultra-low-coverage male sample with focal `CN=0` homozygous deletion (`chr1:150k–275k`), testing integer copy-number state selection at low depth. |
| [`predict/germline/synthetic/sex_cnv_amp_male.ccnv`](predict/germline/synthetic/sex_cnv_amp_male.ccnv) | `3.0.0` (sample) | Synthetic 6-contig, 5 kb, PE (`XY`) | Male sample carrying a high-copy amplification (`CN=4`, `chr4:150k–275k`) and haploid `chrX` deletion (`CN=0`, `chrX:400k–650k`), testing `CN>=4` calling and autosomal-anchored `male_sex` detection. |
| [`predict/germline/synthetic/truth.json`](predict/germline/synthetic/truth.json) | JSON | — | Independent planted ground truth (`sex`, event intervals, `call`, and integer `copy_number`) for all 5 germline samples. |

### Predict — prenatal (`predict/prenatal/synthetic/`)

Minimal deterministic Schema `3.0.0` prenatal cfDNA prediction suite paired with a 100 kb prenatal reference (`chr1`/`chr4`/`chr5`/`chr6` 25 Mb each, `chr2`/`chr3` 2.5 Mb each, `chrX` 3.0 Mb, `chrY` 5.0 Mb).

| File | Schema | Layout / Properties | Description |
| --- | --- | --- | --- |
| [`predict/prenatal/synthetic/prenatal_ref_synthetic.ccnv`](predict/prenatal/synthetic/prenatal_ref_synthetic.ccnv) | `3.0.0` (reference) | Synthetic 8-contig / `prenatal` (`100 kb`, `30` controls, `4` branches) | Self-contained Schema `3.0.0` prenatal reference (`autosomal`, `female_sex`, `prenatal_autosomal`, `prenatal_ffy`; `male_sex` omitted) with `f_ens`-primary 35-feature `FF_size`, unified 100 kb `FFA`/`FFX`, OOF forward calibrations (`ffa_cal_*`, `ff_size_cal_*`), within-sample DM concentrations (`alpha_dm_frag`, `alpha_dm_motif`), and 8-motif densities. |
| [`predict/prenatal/synthetic/euploid_xx.ccnv`](predict/prenatal/synthetic/euploid_xx.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~10% FF, female fetus) | Euploid female fetus baseline (`fetal_sex="F"`, `sca="XX"`, `0` calls, `chrY` omitted). |
| [`predict/prenatal/synthetic/euploid_xy.ccnv`](predict/prenatal/synthetic/euploid_xy.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~12% FF, male fetus) | Euploid male fetus baseline (`fetal_sex="M"`, `sca="XY"`, concordant whole-`chrX` hemizygous depletion against diploid maternal `female_sex`, haploid `chrY` emitted). |
| [`predict/prenatal/synthetic/trisomy_chr2_xy.ccnv`](predict/prenatal/synthetic/trisomy_chr2_xy.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~16% FF, male fetus) | Whole-chromosome `chr2` trisomy testing Student-t4 + dual-DM `FETAL_CONSTITUTIONAL` origin calling and concordant hemizygous `chrX`. |
| [`predict/prenatal/synthetic/maternal_dup_xx.ccnv`](predict/prenatal/synthetic/maternal_dup_xx.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~10% FF, female fetus) | Maternal duplication (`chr3:500k–2M`, ratio ~1.45x) testing `SUPER_FETAL_RATIO` discordance and `MATERNAL_UNINHERITED` origin classification. |
| [`predict/prenatal/synthetic/twin_fm.ccnv`](predict/prenatal/synthetic/twin_fm.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~22% total FF: 7% M + 15% F) | Mixed-sex `FM` twin pregnancy testing advisory-only `--no-twins` (`gestation="singleton"`, `suspected_twin_discordance`) vs opt-in `--twins` (`gestation="twin"`, `twin.call="FM"`, `male_ff`/`female_ff` splitting). |
| [`predict/prenatal/synthetic/sca_xo.ccnv`](predict/prenatal/synthetic/sca_xo.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~14% FF, `chrX` depleted with fetal-loss fragment length, no `chrY`) | Monosomy X (`45,X` / `XO`) test case exercising normalized diagonal 4D ray `XO` classification and vote-safe `chrX` DM retention. |
| [`predict/prenatal/synthetic/chry_del_high_mw_xy.ccnv`](predict/prenatal/synthetic/chry_del_high_mw_xy.ccnv) | `3.0.0` (sample) | 5 kb PE cfDNA (~18% FF, male fetus, `ultra_hmw_fraction > 0.03` in `(380, 600]` bp) | Male-fetus focal `chrY` MSY microdeletion (`chrY:600k–1.0M`) paired with elevated `(380, 600]` bp leukocyte lysis fragments triggering `WARN_HIGH_LEUKOCYTE_DNA`. |
| [`predict/prenatal/synthetic/truth.json`](predict/prenatal/synthetic/truth.json) | JSON | — | Independent planted ground truth (`fetal_sex`, `planted_ff`, `sca_call`, `gestation`, `twin_call`, advisory `*_no_twins` expectations, `frag_warnings`, and planted event intervals/discordance/`origin_call`). |

### Archived prenatal twins (`predict/prenatal/schema_2.0/twins/`)

Archived Schema `2.0.0` anonymized real-world paired-end cfDNA twin pregnancy sketches (`12` samples, `GRCh38-noalt`, `5 kb` bins, `6.4M`–`20.7M` kept reads) retained as `SchemaVersionError` boundary fixtures until Schema `3.0.0` re-extraction (`predict/prenatal/schema_3.0/twins/`). All internal paths and clinical identifiers have been stripped.

| File | Schema | Layout / Properties | Description |
| --- | --- | --- | --- |
| [`predict/prenatal/schema_2.0/twins/twin_ff_01.ccnv`](predict/prenatal/schema_2.0/twins/twin_ff_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `14.37M` kept reads | Archived confirmed `FF` (`female`/`female`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_ff_02.ccnv`](predict/prenatal/schema_2.0/twins/twin_ff_02.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `13.92M` kept reads | Archived confirmed `FF` (`female`/`female`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_ff_03.ccnv`](predict/prenatal/schema_2.0/twins/twin_ff_03.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `16.86M` kept reads | Archived confirmed `FF` (`female`/`female`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_fm_01.ccnv`](predict/prenatal/schema_2.0/twins/twin_fm_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `12.90M` kept reads | Archived confirmed `FM` (`female`/`male`) mixed-sex twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_fm_02.ccnv`](predict/prenatal/schema_2.0/twins/twin_fm_02.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `6.42M` kept reads | Archived confirmed `FM` (`female`/`male`) mixed-sex twin pregnancy at lower sequencing depth (`6.4M` reads). |
| [`predict/prenatal/schema_2.0/twins/twin_fm_03.ccnv`](predict/prenatal/schema_2.0/twins/twin_fm_03.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `20.70M` kept reads | Archived confirmed `FM` (`female`/`male`) mixed-sex twin pregnancy at higher sequencing depth (`20.7M` reads). |
| [`predict/prenatal/schema_2.0/twins/twin_fm_04.ccnv`](predict/prenatal/schema_2.0/twins/twin_fm_04.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `11.45M` kept reads | Archived confirmed `FM` (`female`/`male`) mixed-sex twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_mm_01.ccnv`](predict/prenatal/schema_2.0/twins/twin_mm_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `13.94M` kept reads | Archived confirmed `MM` (`male`/`male`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_mm_02.ccnv`](predict/prenatal/schema_2.0/twins/twin_mm_02.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `12.74M` kept reads | Archived confirmed `MM` (`male`/`male`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_mm_03.ccnv`](predict/prenatal/schema_2.0/twins/twin_mm_03.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `14.17M` kept reads | Archived confirmed `MM` (`male`/`male`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_mm_04.ccnv`](predict/prenatal/schema_2.0/twins/twin_mm_04.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `17.46M` kept reads | Archived confirmed `MM` (`male`/`male`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/twin_mm_05.ccnv`](predict/prenatal/schema_2.0/twins/twin_mm_05.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `14.49M` kept reads | Archived confirmed `MM` (`male`/`male`) twin pregnancy. |
| [`predict/prenatal/schema_2.0/twins/truth.json`](predict/prenatal/schema_2.0/twins/truth.json) | JSON | — | Anonymized ground-truth manifest recording expected twin sex pair (`FF`/`FM`/`MM`), fetal sexes, bin size, and read counts. |

### Archived prenatal SCAs (`predict/prenatal/schema_2.0/sca/`)

Archived Schema `2.0.0` anonymized real-world paired-end cfDNA sex chromosome aneuploidy (SCA) sketches (`3` samples, `GRCh38-noalt`, `5 kb` bins, ~`13M` kept reads) retained as `SchemaVersionError` boundary fixtures until Schema `3.0.0` re-extraction (`predict/prenatal/schema_3.0/sca/`). All internal paths and clinical identifiers have been stripped.

| File | Schema | Layout / Properties | Description |
| --- | --- | --- | --- |
| [`predict/prenatal/schema_2.0/sca/sca_xo_01.ccnv`](predict/prenatal/schema_2.0/sca/sca_xo_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `13.01M` kept reads | Archived confirmed Monosomy X (`45,X` / `XO`) singleton. |
| [`predict/prenatal/schema_2.0/sca/sca_xxx_01.ccnv`](predict/prenatal/schema_2.0/sca/sca_xxx_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `13.13M` kept reads | Archived confirmed Triple X (`47,XXX` / `XXX`) singleton. |
| [`predict/prenatal/schema_2.0/sca/sca_xxy_01.ccnv`](predict/prenatal/schema_2.0/sca/sca_xxy_01.ccnv) | `2.0.0` (archived sample) | `GRCh38-noalt`, 5 kb, PE, `13.03M` kept reads | Archived confirmed Klinefelter (`47,XXY` / `XXY`) singleton. |
| [`predict/prenatal/schema_2.0/sca/truth.json`](predict/prenatal/schema_2.0/sca/truth.json) | JSON | — | Anonymized ground-truth manifest recording expected SCA class (`XO`/`XXX`/`XXY`), karyotype, fetal sex, bin size, and read counts. |

### Stage QC & Run Provenance Reports (`qc/`)

Minimal deterministic stage-tagged JSON QC fixtures (`13` reports + `truth.json`, schema `3.0.0`, generated directly by `ccnv 2.0.0` with sanitized repository-relative paths) covering all four pipeline stages (`extract`, `reference`, `ref-qc`, `predict`), both `germline` and `prenatal` modes, and both cohort-based and flat FASTA references, each embedding a structured `"run"` provenance block (`tool`, `version`, `core_version`, `schema_version`, `command`, `argv`, `loglevel`, resolved `parameters` including all defaults and `checksum`, `started_at`, `duration_s`, role-keyed `inputs` with SHA-256 digests and order-invariant `cohort` aggregate SHA-256 on cohort references, and role-keyed `outputs`).

| File | Format / Schema | Layout / Mode | Key Properties | Description |
| --- | --- | --- | --- | --- |
| [`qc/extract_paired_end.ccnv.extract_qc.json`](qc/extract_paired_end.ccnv.extract_qc.json) | JSON (`3.0.0`, `extract`) | Synthetic UCSC (4 canonical contigs) | 5 kb bins, `12` bins, paired-end, `72` kept reads, `13` CLI params | Paired-end `ccnv extract` QC report with full `read_metrics`, `fragmentomics` (`WARN_HIGH_LEUKOCYTE_DNA`), and `"run"` provenance (`inputs` + `outputs` SHA-256). |
| [`qc/extract_single_end.ccnv.extract_qc.json`](qc/extract_single_end.ccnv.extract_qc.json) | JSON (`3.0.0`, `extract`) | Synthetic UCSC (4 canonical contigs) | 5 kb bins, `12` bins, single-end, `53` kept reads, `13` CLI params | Single-end `ccnv extract` QC report with `paired_end=false`, zeroed paired fragmentomic landmarks, and `"run"` `inputs` + `outputs` SHA-256. |
| [`qc/reference_germline_cohort.ccnv.reference_qc.json`](qc/reference_germline_cohort.ccnv.reference_qc.json) | JSON (`3.0.0`, `reference`) | Synthetic 6-contig / `germline` (cohort) | 5 kb bins, `12` controls (`6` XX + `6` XY), `flat=false`, verdict `WARN`, `23` CLI params | Cohort-based germline `ccnv reference` QC report with GC, mappability, and fragmentomics correction across `autosomal`, `female_sex`, and `male_sex`, plus `run.inputs.cohort` aggregate SHA-256 and `run.outputs`. |
| [`qc/reference_germline_fasta.ccnv.reference_qc.json`](qc/reference_germline_fasta.ccnv.reference_qc.json) | JSON (`3.0.0`, `reference`) | Synthetic UCSC / `germline` (flat FASTA) | 5 kb bins, `0` controls, `flat=true`, verdict `WARN`, `23` CLI params | Flat FASTA germline `ccnv reference` QC report exercising `--fasta` mode, GC-only normalization, flat-reference `WARN` escalation, and `run.inputs` + `run.outputs` SHA-256. |
| [`qc/reference_prenatal_cohort.ccnv.reference_qc.json`](qc/reference_prenatal_cohort.ccnv.reference_qc.json) | JSON (`3.0.0`, `reference`) | Synthetic 6-contig / `prenatal` (cohort) | 100 kb bins (5 kb `prenatal_ffy`), `12` controls (`autosomal` + `female_sex`; `male_sex` omitted), `flat=false`, verdict `WARN`, `23` CLI params | Cohort-based prenatal `ccnv reference --mode prenatal` QC report including the top-level `prenatal` summary block (`usable_autosomal_bins`, `informative_ffy_bins`, `yfrac_threshold`, `female_chrx_ratio_std`, `ff_size_std`, `ffa_oof_r2`, `ffa_cal_*`, `ff_size_cal_*`, `alpha_dm_frag`, `alpha_dm_motif`), dual-zero-slope calibration `WARN` diagnostic, `run.inputs.cohort` aggregate SHA-256, and `run.outputs`. |
| [`qc/ref_qc_germline_pass.ccnv.ref_qc.json`](qc/ref_qc_germline_pass.ccnv.ref_qc.json) | JSON (`3.0.0`, `ref-qc`) | Synthetic 8-autosome / `germline` (cohort) | 5 kb bins, `16` controls (`autosomal`), `flat=false`, verdict `PASS`, `4` CLI params | Healthy germline cohort `ccnv ref-qc` report verifying `overall_verdict="PASS"` with `run.inputs` SHA-256 and empty `run.outputs`. |
| [`qc/ref_qc_germline_cohort.ccnv.ref_qc.json`](qc/ref_qc_germline_cohort.ccnv.ref_qc.json) | JSON (`3.0.0`, `ref-qc`) | Synthetic 6-contig / `germline` (cohort) | 5 kb bins, `12` controls (`3` branches), `flat=false`, verdict `WARN`, `4` CLI params | Multi-branch cohort germline `ccnv ref-qc` report auditing `autosomal`, `female_sex`, and `male_sex` with `chrY` signal metrics and `run.inputs` SHA-256. |
| [`qc/ref_qc_germline_fasta.ccnv.ref_qc.json`](qc/ref_qc_germline_fasta.ccnv.ref_qc.json) | JSON (`3.0.0`, `ref-qc`) | Synthetic UCSC / `germline` (flat FASTA) | 5 kb bins, `0` controls, `flat=true`, verdict `WARN`, `4` CLI params | Flat FASTA `ccnv ref-qc` report verifying `flat=true`, `WARN` escalation, and `run.inputs` SHA-256. |
| [`qc/ref_qc_prenatal_cohort.ccnv.ref_qc.json`](qc/ref_qc_prenatal_cohort.ccnv.ref_qc.json) | JSON (`3.0.0`, `ref-qc`) | Synthetic 8-contig / `prenatal` (cohort) | 100 kb bins, `30` controls (`autosomal` + `female_sex`; `male_sex` omitted), `flat=false`, verdict `WARN`, `4` CLI params | Prenatal cohort `ccnv ref-qc` report with `prenatal` model summary block (`ff_size_std`, `ffa_oof_r2`, `ffa_cal_*`, `ff_size_cal_*`, `alpha_dm_frag`, `alpha_dm_motif`), `female_sex` `PASS` / overall `WARN` diagnostics, and `run.inputs` SHA-256. |
| [`qc/predict_germline_cohort.ccnv.predict_qc.json`](qc/predict_germline_cohort.ccnv.predict_qc.json) | JSON (`3.0.0`, `predict`) | Synthetic 6-contig / `germline` (cohort ref) | 5 kb bins, `XX`, `1` gain + `2` loss calls, `prenatal=null`, `26` CLI params | Germline cohort-reference `ccnv predict` QC report (`cnv_events_female.ccnv` vs `germline_ref_5kb.ccnv`) with inferred `sex="female"`, `lambda_gc`, `cnv_summary` (including `mosaic_calls`), and `run.inputs` + `run.outputs` SHA-256. |
| [`qc/predict_germline_fasta.ccnv.predict_qc.json`](qc/predict_germline_fasta.ccnv.predict_qc.json) | JSON (`3.0.0`, `predict`) | Synthetic UCSC / `germline` (flat FASTA ref) | 5 kb bins, `sex=null`, `0` calls, `prenatal=null`, `26` CLI params | Germline flat-FASTA-reference `ccnv predict` QC report (`paired_end.bam` vs `ref_qc_warn_flat.ccnv`) exercising direct BAM prediction without sex branches and `run.inputs` + `run.outputs` SHA-256. |
| [`qc/predict_prenatal_singleton.ccnv.predict_qc.json`](qc/predict_prenatal_singleton.ccnv.predict_qc.json) | JSON (`3.0.0`, `predict`) | Synthetic 8-contig / `prenatal` (singleton) | 100 kb + 5 kb `chrY`, `fetal_sex="M"`, `sca="XY"`, `1` gain (`FETAL_CONSTITUTIONAL`) + `1` concordant `chrX` loss, `26` CLI params | Prenatal singleton `ccnv predict --mode prenatal` QC report (`trisomy_chr2_xy.ccnv`) with fused `active_ff`, `sca`, `twin`, `origin_summary`, `lod_ff_*`, and `run.inputs` + `run.outputs` SHA-256. |
| [`qc/predict_prenatal_twin.ccnv.predict_qc.json`](qc/predict_prenatal_twin.ccnv.predict_qc.json) | JSON (`3.0.0`, `predict`) | Synthetic 8-contig / `prenatal` (`--twins`) | 100 kb + 5 kb `chrY`, `gestation="twin"`, `twin.call="FM"`, `male_ff` + `female_ff`, `26` CLI params | Prenatal mixed-sex twin `ccnv predict --mode prenatal --twins` QC report (`twin_fm.ccnv`) with twin posteriors, per-sex fetal fractions, and `run.inputs` + `run.outputs` SHA-256. |
| [`qc/truth.json`](qc/truth.json) | JSON | — | `13` fixture entries | Machine-readable contract manifest verifying `stage`, `schema_version`, `tool`, `version`, `core_version`, `parameter_count`, `has_inputs`, `has_outputs`, `checksum_enabled`, mode/verdict, and key QC properties for all mock QC reports. |

### Real-world data gaps (needed)

Synthetic fixtures above test pipeline mechanics, formats, tracks, `ref-qc` verdicts, and baseline calling on Schema `3.0.0`. Archived real-world Schema `2.0.0` fixtures are preserved under `extract/schema_2.0/`, `reference/schema_2.0/`, and `predict/prenatal/schema_2.0/{twins,sca}/` as `SchemaVersionError` boundary tests. The following real-world `5 kb` Schema `3.0.0` `.ccnv` datasets and rebuilt references (plus ground-truth manifests, stripped of internal paths and clinical IDs) are needed to validate empirical biological noise, MAPQ precision weighting, 8-channel cleavage motifs, autosomal-anchored gonosomes, germline mosaicism, and clinical prenatal edge cases:

| Target directory | Paired reference | Missing real-world dataset(s) | Behavior / edge case validated |
| --- | --- | --- | --- |
| `extract/schema_3.0/` | `reference/schema_3.0/flat_equCab-T2T.100kb.ccnv`, `reference/schema_3.0/WGS-full-pass.GRCh38-noalt.10kb.ccnv` | Re-extracted Schema `3.0.0` `sample3_equCab-T2T.ccnv` and `sample4_GRCh38-noalt-WGS.ccnv` (with `mapq_sum` and `motif_groups`) | Real-scale non-human and deep human WGS rebinning, MAPQ weighting, and germline prediction under Schema `3.0.0`. |
| `reference/schema_3.0/` | — | Rebuilt Schema `3.0.0` references: `NIPS.GRCh38-noalt.100kb.ccnv`, `WGS-full-pass.GRCh38-noalt.10kb.ccnv`, `WGS-low-pass.GRCh38-noalt.15kb.ccnv`, `flat_equCab-T2T.100kb.ccnv` | Full-scale `ref-qc`, autosomal-anchored sex branches, pre-EB repeat masking, `branch_sys_var_log2`, 35-feature `FF_size`, unified 100 kb `FFA`/`FFX`, and within-sample DM concentration calibration. |
| `predict/prenatal/schema_3.0/twins/` | `reference/schema_3.0/NIPS.GRCh38-noalt.100kb.ccnv` | Re-extracted Schema `3.0.0` anonymized `FF` (`3`), `FM` (`4`), and `MM` (`5`) twin cfDNA sketches + `truth.json` | Clinical twin stoichiometry (`--twins` vs advisory `--no-twins` `suspected_twin_discordance`), 16-node GL `FM` mixture marginalization, and `male_ff`/`female_ff` splitting. |
| `predict/prenatal/schema_3.0/sca/` | `reference/schema_3.0/NIPS.GRCh38-noalt.100kb.ccnv` | Re-extracted Schema `3.0.0` anonymized `XO`, `XXX`, `XXY` sketches plus remaining `XYY` (`47,XYY`) and maternal SCA / `DISCORDANT_MIXED` cases + `truth.json` | Normalized diagonal 4D ray SCA classification and vote-safe post-selection `chrX` DM `45,X` fetal-vs-maternal splitting on real cfDNA. |
| `predict/germline/` | `reference/schema_3.0/WGS-low-pass.GRCh38-noalt.15kb.ccnv`, `reference/schema_3.0/WGS-full-pass.GRCh38-noalt.10kb.ccnv` | Euploid `XX`/`XY` low-pass controls, confirmed focal `CN=0`/`1`/`3`/`4+` CNVs, germline SCAs (`45,X`, `47,XXX`, `47,XXY`, `47,XYY`), germline mosaicism (`>= 15%`), and centromere-flanking CNVs | Empirical germline specificity, autosomal-anchored gonosome calling, default-on continuous mosaic Bayes calling, and euchromatic arm-block splitting (`--max-blacklist-gap`). |
| `predict/prenatal/` | `reference/schema_3.0/NIPS.GRCh38-noalt.100kb.ccnv` | Euploid `XX`/`XY` singletons across 3–20% FF, high-lysis (`ultra_hmw_fraction > 0.03`) sample, T21/T18/T13 trisomies, biological origin cases (`FETAL_CONSTITUTIONAL`, `PLACENTAL_MOSAIC`, `MATERNAL_*`), and male-fetus `chrY` MSY deletion/gain | Real-cfDNA `FFY`/`FFX`/`FFA`/`FF_size` Student-t4 fusion, sample-adaptive `LoD_FF`, dual 24-band + 8-motif DM 5-state origin calling, and haploid `prenatal_ffy` `chrY` calling. |
| `tracks/` (optional) | `reference/schema_3.0/*` | Real GRCh38 / `equCab-T2T` `.gc.ccnv` GC tracks, mappability BigWigs, and non-hg38 cytoband tracks | Real-scale covariate re-normalization benchmarks and non-hg38 `--cytobands` plotting. |
