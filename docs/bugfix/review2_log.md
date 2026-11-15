# Second (adversarial) review: log

Branch `bugfix-review2`, cut from `bugfix-experiments` at `8451da0`. Review and corrections
by Claude Fable 5.2 for Paul Burch, 15 November 2026. Numbers `R1`–`R17` are this review's
corrections (there is no R10); `#n` are the items of `docs/bug_review.md`.

## What was done

1. **Review of the earlier fixes.** Every code change between the unfixed code (`957ee77`)
   and `bugfix-experiments` was re-read against the surrounding code and the inputs.
2. **Review of the source.** Six independent reviewers each read one part line by line,
   with the earlier review in hand so known items were not repeated:
   `RatpackR.R`; `Assessment.R` (SS file writers); `Assessment.R` (tiers, HCR, insurance)
   with the parallel driver; `ReadIn.R`; `DataGen.R`, `WriteOut.R` and `SaveFiles.R`;
   `Model.cpp` and `Utils.cpp`. Each finding was then checked again before any change.
3. **Corrections.** One commit per correction, as before. Each was applied on its own and
   tested before the next.

## How each correction was tested

- **Targeted test:** the faulty path was run before and after the change (a copy of the
  inputs with the option switched on, or a load of the inputs with `SetSpec`).
- **Regression after every correction:** the 23 checks in `docs/bug_checks.R`, and the
  Tier 4a P.cod run (4 areas), compared file by file with a baseline made on this PC from the
  unchanged `bugfix-experiments` code. All 16 corrections left both unchanged.
- **Full regression at the end (16 November 2026):** `bash tests/run_all.sh --full` (the checks,
  `E1`, `E2`, Tier 4a P.cod, `E99` and the 2-simulation parallel run) was run on this PC on the
  code before the review (`bugfix-experiments`, `8451da0`) and on `bugfix-review2`, with
  r4ss 1.56.0. **Every output file of every case is identical** between the two (11, 10, 10,
  10 and 10 files). The Stock Synthesis cases could not be run during the review itself,
  because r4ss 1.52.1 could not read the report of the SS build in `CodeBase/`.
- **Committed references:** `tests/reference/` was made on Linux. On this Windows PC both
  code versions differ from it in a few files at a tolerance of 1e-6 (`E2` 1 file, Tier 4a
  1, `E99` 2, parallel 5), as `tests/README.md` warns for another machine or SS build. The
  references were not changed.

## Result for the earlier fixes

All earlier fixes were confirmed except these:

| Earlier fix | Problem found | Correction |
|---|---|---|
| #15 (step 15b, F filled from the `.OM.SAV`) | **Regression.** The fill ran for every `CatchType` and assumed `Fleet.F.data` is `Nhist` × `Ncat_fleet`. The multispecies `.OM.Sav` files keep the original fleets and years, so `SetSpec` stopped with "subscript out of bounds": every run on `Inputs CSIROM/` and `Inputs OtherM/` (School.whiting and Mirror.dory reproduced) | R1 |
| #11 (catch bias) | Incomplete. Break years were still capped at the last model year before the slope was computed | R13 |
| #37 (CAA seeds) | Incomplete. `set.seed` stayed inside the loop over sexes, so both sexes used one random stream; the sample was halved whatever `Nsex` is | R14, R17 |
| #3 (clean-up) | Note only. The condition is now `Estimation.test %in% 99`; a value above 99 would have cleaned up before the fix and no longer does. No run stream uses such a value | none |

## Corrections

| | File | What was wrong | Test | Commit |
|---|---|---|---|---|
| R1 | `ReadIn.R` | Fix #15 fill stopped all multispecies inputs (above) | `General_Multi0.OM`: 2 of 4 stocks failed to load before, all 4 load after | `8b3ce07` |
| R2 | `ReadIn.R` | Male columns of `#Growth:Time-varying` are SS offsets but were used as values. Blue.grenadier: male M 0.029, L_at_Amin 0, L_at_Amax −0.108, K 0.165 from model year 19 | After: 0.246, 8.0, 88.82, 0.262. P.cod (one sex) unchanged | `db67a82` |
| R3 | `Assessment.R`, `ReadIn.R`, `RatpackR.R` | Tier 5: option 0 stopped (`#Tier_5:Years` not read); options 21–210 read `Outs$F40_SPR`, which `GetRefs` never returned; options 22, 23, 25, 29 passed `FMSY_pro` | P.cod with options 0, 21, 22: all three stopped before, all complete after | `4cb1476` |
| R4 | `Assessment.R` | Tier 4a used the negated year of delayed index rows as a row index, which overwrote the whole CPUE column | P.cod, index delay 3: RBC 15 295 t before (fitted to a constant series), same as the no-delay result after | `20b66cb` |
| R5 | `Assessment.R` | Tier 4b stopped when exactly one CPUE row matched, and with an unclear error when none did | P.cod, index 4: stopped before; completes after; clear message when no recent CPUE | `d124a4b` |
| R6 | `Assessment.R` | Insurance projection used the negated no-F cut-off (a flag for the SS forecast file), so F was 0.73 of target at 20% depletion | Rule evaluated by hand; not run end to end (no input uses insurance) | `aedd013` |
| R7 | `WriteOut.R` | `HistBiol`: growth block written for the last sex only; rec devs by linear index. `LogFile`: `Beta1` twice; Tier 4a names | Pink.ling: 114 rows for sex 2 before, 57 + 57 after; no other output changed | `3a01d88` |
| R8 | `ReadIn.R` | Richards phase and bias overwrote Kappa's; no default for `n.earlyDevsEst`; `.OM.Sav` spelling | `.EM` without `#Early_devs_est`: stopped before, loads after | `0f3131e` |
| R9 | `RatpackR.R` | Per-fleet F vector filled into the area × fleet matrix by column (`CatchType` 2, `#Initial_F`) | Matrix fill shown for 2 areas × 3 fleets; identical for 1 area | `c8d05cb` |
| R11 | `RatpackR.R` | 0/0 when a stock's TAC is zero (indicator species; PGMSY minimum TAC) | Old NaN, new finite; positive TACs unchanged | `66e7747` |
| R12 | `RatpackR.R` | Multispecies solver tested `TAC.management` for the last stock only, then called the undefined `stopping` | File parses; regression | `ffc1d9d` |
| R13 | `ReadIn.R` | Fix #11 follow-up (above) | Ramp 1 → 2 over 2025–2124: last model year 2.00 before, 1.25 after | `76bc2f6` |
| R14 | `DataGen.R` | Fix #37 follow-up: seed set once, before the sex loop | Pink.ling run completes, outputs identical | `846bb2d` |
| R15 | `Assessment.R` | Male M (offset approach 1) written with the female phase | Regression (only Mirror.dory uses approach 1, equal phases) | `b80e219` |
| R16 | `SaveFiles.R` | `write()` wrapped vectors at 5 values; the reader takes one row (`Pink.ling.EM`, `Deepwater.flathead.EM`) | File parses; regression | `580d835` |
| R17 | `DataGen.R` | CAA length sample `/2` whatever `Nsex`: one-sex stocks (P.cod, Morwong) got half | Regression. **Changes the CAA data of one-sex stocks; André to confirm** | `6fbfb18` |

`c409623` lets `tests/run_all.sh` use references made on another machine (`RATPACK_REF`).

## Findings not changed (for André)

Left alone because they depend on intent, need the SS source to settle, or cannot be tested
with the inputs in the repository.

**Could affect current inputs**

- **Input creation, male M** (`CreateInputs SingleSpecies.R:174-175`). `Mvals` is filled from
  the female M for both sexes, so a male M offset is dropped. Blue.grenadier: base male M is
  0.2392, but the SS value is 0.2392 × exp(0.0295) = 0.2464. After R2 the time-varying table
  gives 0.2464 from model year 19, so male M steps up there.
- **Male CV_old under offset approach 3** (`Assessment.R:598, 1179` against
  `CreateInputs SingleSpecies.R:20, 208`). The EM writes `log(CV2_m/CV2_f)`; input creation
  assumes a different rule. They cannot both match SS. Blue.grenadier is the largest case.
  One SS run on a written control file would settle it.
- **`ss3.par` rec devs** (`Assessment.R:1236-1240`). `max_bias_adjust` is not applied
  (the line is commented out), the last main rec-dev year is left out, and later years get
  no adjustment. Only matters when SS starts from the par file (`Estimation.test` 0–6).
- **Multi-area compositions** (`RatpackR.R:468-480`, `DataGen.R:73-78`). Catch-at-age and
  length arrays are stored without F ("Comps don't need to worry about F"), then summed over
  the biological areas of an assessment area. Areas are therefore weighted by selected
  abundance, not catch, and a closed area still contributes. Affects 4-area inputs.
- **PGMSY attribution** (`RatpackR.R:73-111`). Byproduct catch is predicted fleet by fleet
  from each fleet's linked stock, but the whole reduction goes to one primary stock. In
  `General_Multi0.OM` the two differ.
- **RBC in non-assessment years** (`RatpackR.R:1256`). `Stock$RBC` is set only in assessment
  years, so the RBC column is NA between assessments.
- **Tier 4a and discards** (`Assessment.R:2062, 2182`). Fitted to retained catch, then
  `AdjustTACS` removes discards again.
- **Tier 4a optimiser** (`Assessment.R:2137`). `control=` is passed to `MakeADFun`, which
  ignores it, so `nlminb` runs with default limits (related to #45).
- **Year 1 recruitment by area** (`RatpackR.R:1055, 1131`) uses each area's depletion; the
  projection uses whole-stock depletion. `SSB0` and `SSBR` include age 0; `SSB` drops it.
- **Lognormal discard observations** (`DataGen.R:60`) are mean-unbiased; SS centres on the
  median, so discards are read 4–12% low at CV 0.3–0.5.

**Latent (no current input)**

- Mixed `Species.Hybrid` stocks: the multispecies solver overwrites F for "Yes" stocks
  (`RatpackR.R:1384`).
- `NassArea > 1`: change limits and minimum TAC use the whole-stock TAC per area
  (`AdjustTACS`); Tier 4a/4b return a whole-stock RBC for each area; composition sample sizes
  are multiplied by the CV factor (`EffN.Area`, `ReadIn.R:1283` and others).
- Tier 5 options 27 and 29 use an undefined covariate (`cov`) and `inv.logit`; option 25 uses
  `Depl` where `Depl.BMSY` seems meant; option 210 can never reach its upper branch.
- Tier 6a (`Assessment.R:2553`): matches the year in the month column; threshold 150 000
  against a subtraction of 15 000.
- Insurance: relative F is 0/0 when the forecast catch is zero (`Assessment.R:1485`);
  `TAC_Year1` is total catch matched against retained catch.
- `Do_Jitter` jitters every parameter whose phase is not −2, fixed ones included.
- Richards growth: `LenA1TV`/`LenA2TV` are overwritten with powers and reused as lengths
  (`ReadIn.R:402-403`).
- `#Index:Qinc.Yr1` is written with `##`, so the reader never finds it (`SaveFiles.R:437`).
- `RecrDist` columns are matched by an 8-character prefix that also matches other columns
  (`ReadIn.R:761`).
- Retention pattern 4 writes `5+Nsex` parameters (SS has 7); par and ctl disagree for
  approach 2 CV_old (`Assessment.R:1066`); male selectivity offsets written before retention.
- `write.out.Gen2` (multispecies, `RunType` not "Test") uses an undefined `Nstocks`.
- `Parameters_*.Out` "true value" row does not line up with the estimate rows
  (`ReadIn.R:2357`).
- Parallel driver: output of a failed simulation is still appended before the run stops.
- `Model.cpp`: `Project` returns the SSB of the last simulation only; `Project2`,
  `GetRecruit`, `CalcWcatch2` and all of `Utils.cpp` are never called.
