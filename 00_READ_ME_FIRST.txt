EECS 312 FINAL PROJECT - GROUP 3 - HANDOFF PACKAGE FOR LUISCAR
From: johnspit (all Cadence work)     Package date: Sat Nov 28, 2026
Reading time: about 20 minutes. Sections 1-2 are the must-reads (5 min).

=====================================================================
SECTION 1. THE 60-SECOND VERSION
=====================================================================

We built and submitted five versions of the 4x4 multiplier. Every one
passed 256/256 functional vectors on the autograder. The latest submit
(R4) is our best and is what the leaderboard shows now: rank #6, J =
7.9326e-32. That is 38% better than the baseline and 27% better than
the next-best design.

  Design  Cell          FETs  E (fJ)  D (ps)  A (um^2)  J           J vs D1
  D1      mult4x4        392   53.15   920.5   2.82     1.2712e-31   1.000
  R2      mult4x4_R2     392   49.08   907.5   2.82     1.1408e-31   0.897
  R3      mult4x4_R3     424   74.65   619.2   4.20     1.2036e-31   0.947
  R3B     mult4x4_R3B    420   72.15   619.2   3.95     1.0916e-31   0.859
  R4      mult4x4_R4     382   59.19   632.0   3.36     7.9326e-32   0.624

  J = E x D^2 x A (lower is better). These are autograder numbers from
  ./submit. The same table, with every ratio computed, is in
  00_Results_and_J/J_facts_all_designs.csv. I recomputed each J from
  E, D and A and all five match the reported value within 0.1%
  (rounding).

The story in one line per design:
  D1  = baseline ripple-carry array (required, unchanged since CP2).
  R2  = same cells, rewired as a carry-save array + 3-bit ripple
        adder at the bottom. Free improvement: same FETs, same area.
  R3  = R2 + a 2-inverter buffer on all 8 outputs. Delay -32%, but
        energy and area went up so much that J got WORSE than R2.
  R3B = R3 with tapered buffers (no buffer on P0, small ones on P1/P2,
        big ones on P3-P7). Saved area/energy, kept the delay. Best
        design until R4.
  R4  = the big leap. Back to R2, but: (a) upsize only the output
        inverter inside the full adders that drive pins, (b) keep
        buffers only on the two weak half-adder outputs (P1, P4),
        (c) rebuild the first-row half adders to share complement
        signals that already exist, cutting 6 FETs per half adder.
        Fewer FETs than any other design, nearly R3's speed.

R2 -> R4 is the jump that matters for the report.

=====================================================================
SECTION 2. WHAT YOU STILL NEED FROM ME (COMING SEPARATELY)
=====================================================================

These are NOT in this zip yet. I'll send them:

  1. The autograder report files report_D1.md, report_R2.md,
     report_R3.md, report_R3B.md, report_R4.md (they live in our group3
     folder on CAEN). Check them for max VOL / min VOH, which the
     results table needs and which this package does not have.
  2. Clean white-background exports of cells that only have dark
     screenshots here: buffer_4T12, fa28_8S4, fa28_8SC4, the three
     upsized inverters, nor2_R4, the original half_adder/and2/inv,
     and the R4 testbench.

Things the report rules need that are NOT done yet (flagging so we
plan for them):
  - Critical path for R3, R3B and R4. D1 and R2 are traced and
    waveform-tested (Section 5). For R3/R3B/R4 we only know the
    autograder's worst delay, not which output/vector causes it.
  - The project doc asks for labeled schematic DRAWINGS in the
    appendix, not raw Cadence screenshots. The exports here are the
    source material; they will probably need redrawing or labeling.
  - Transistor sizes table: everything is in Section 4 of this file.

=====================================================================
SECTION 3. FILE GUIDE (folder by folder)
=====================================================================

File names are descriptive. Where a file came from a screenshot, the
original timestamp name is listed in [brackets] so you can match it
to the timeline. "Dark" = screenshot of the Cadence window (black
background); the white ones are proper File -> Export Image files.

---- 00_Results_and_J ----
J_facts_all_designs.csv
  All 5 designs: FET count, E, D, A, J, J recomputed, and every ratio
  vs D1 and vs the previous design. Start your J section here.

---- 01_Top_Level_Schematics ----
D1_mult4x4_baseline_ripple_array.png   Clean export of the baseline.
D1_mult4x4_baseline_page.pdf           Same, as a letter page.
D1_mult4x4_screenshot_dark.png         Cadence window view of D1.
R2_mult4x4_R2_carry_save.png           Clean export of R2. Looks almost
                                       identical to D1 because only net
                                       labels changed (it's a rewire).
R2_mult4x4_R2_screenshot_dark.png      [Nov 27 16:44] R2 right after
                                       relabeling.
R3_mult4x4_R3_8_buffers.png            R3: the 8 buffer_R3 cells
                                       (I31-I38) sit in two rows at the
                                       top, P0o->P0 ... P7o->P7.
R3_buffer_rows_zoom_dark.png           [Nov 28 15:14] zoom of those rows.
R3B_mult4x4_R3B_tapered_buffers.png    R3B: 7 buffers (no P0 buffer).
R3B_buffer_rows_zoom_dark.png          [Nov 28 15:46] shows buffer_4T8
                                       on P1/P2, buffer_4T12 on P3-P7.
R4_mult4x4_R4_FINAL.png                R4 clean export. Two buffers at
                                       the top (I31 on P1, I32 on P4).
R4_mult4x4_R4_full_screenshot_dark.png [Nov 28 17:51] the final wiring
                                       as checked before simulation.
R4_adder_rows_zoom_dark.png            [Nov 28 17:54] adder rows zoom.
D1_screenshot_during_trace_Nov25.png   [Nov 25 14:59] D1 in Cadence.
D1_and2_array_zoom_Nov25.png           [Nov 25 15:00] the 16 and2 block.

NOTE: the schematic is laid out like a chip floorplan, so the cells
are not in textbook row/column order. Refer to cells by their
instance name (I0, I8, I31...), not by position.

NOTE: in my original "luiscar super package" folder, mult4x4_R2.png
and mult4x4_R3.png were the same file, and both showed R3. I fixed
that here: the R2 file above is the real R2 export.

---- 02_Transition_Arrow_Traces ----
These are the "transition arrow" pictures: for one worst-case input
change, every net is marked rising (green up), falling (red down) or
held (black bar). Following the arrows from the flipping input to
the slowest output IS the critical path.

D1_worst_vector_V1_arrows_99to121.png
  D1, X = 1011 fixed, Y 1001 -> 1011 (product 99 -> 121, P =
  0110 0011 -> 0111 1001). Header text on the image says this.
R2_worst_vector_arrows_FIRST_TRY_has_errors.png
  R2 first attempt. Contains a known mistake (Y1 was marked rising;
  it falls). Kept only to show the process. Do NOT use as a figure.
R2_worst_vector_arrows_CORRECTED_36to24.png
  R2 corrected trace for X = 0110, Y 0110 -> 0100 (36 -> 24).
  All nets and directions verified. Use this one.

---- 03_Cells ----
original_D1_R2/  (cells used by D1 and R2, all FETs W 120n, L 60n)
  nand2_4T.png                          2 PMOS parallel, 2 NMOS series.
  and2_nand2_plus_inv.png               and2 = nand2 -> inv (6 FETs).
  xor2_12T_static_with_input_inverters.png
  xor2_12T_screenshot.png               8-FET static XOR core + 2 input
                                        inverters that make A-bar/B-bar.
  half_adder_and2_plus_xor2.png         HA = and2 (carry) + xor2 (sum),
                                        18 FETs.
  fa28_28T_mirror_adder.png
  fa28_28T_screenshot.png               24-FET mirror adder + 2 output
                                        inverters (DT -> S, CN -> Co).
  inv_nfet_properties_W120n_L60n.png    Proof of sizing: NMOS 120n/60n.
  inv_pfet_properties_W120n_L60n.png    PMOS 120n/60n (same width as
                                        NMOS, which is why rising edges
                                        are slow; see Section 6).
R3_R3B_buffers/
  inverter_variant_list.png             inv, inv_W4P2N, inv_W8P4N,
                                        inv_W12P6N.
  buffer_R3_later_buffer_4T12_W4P2N_to_W12P6N.png
                                        The big buffer. Was named
                                        buffer_R3, renamed buffer_4T12.
  buffer_R3_symbol.png                  Its symbol (A, Y, VDD, VSS).
  buffer_4T8_W4P2N_to_W8P4N.png         The small buffer (P1/P2 in R3B,
                                        P1 in R4).
R4_complement_cells/
  xor2_R4_8T_takes_A_Ao_B_Bo.png        xor2 with the input inverters
                                        removed; Ao (A-bar) and Bo
                                        (B-bar) come in as pins. 8 FETs.
  xor2_R4_screenshot_with_pins.png      Same, Cadence view.
  nor2_R4_4T_carry.png                  4-FET NOR. NOR(A-bar, B-bar) =
                                        A AND B, i.e. the HA carry.
  half_adder_R4_xor2_R4_plus_nor2_R4.png
                                        12-FET half adder (was 18).
                                        Ignore the "Nov 28 16:40:38
                                        Added input pins" text in the
                                        corner; it's a leftover Cadence
                                        note, not part of the circuit.
  and2_R4_with_Yn_complement_pin.png    Same and2, but the internal
                                        nand2 output is brought out as
                                        pin Yn (= product-bar). No new
                                        FETs; it feeds Ao/Bo of the HAs.

---- 04_Testbenches ----
D1_sweep_testbench_8_vpwl_20fF_loads.png
D1_sweep_testbench_screenshot.png
  The test fixture: 8 piecewise-linear sources (X0-X3, Y0-Y3), 20 fF
  on every output P0-P7, VDD 1.2 V. Each input = 1.2*b until 2.0 ns,
  then 1.2*|b - f| at 2.02 ns, so "b" variables set the before-state
  and "f" variables pick which bits flip at 2.01 ns.
R3_testbench_DUT_mult4x4_R3.png         Same fixture, DUT swapped to R3.
R4_testbench_DUT_mult4x4_R4.png         Same fixture, DUT = R4 (+ the
                                        maestro window).
sweep_corners_setup_C1_to_C7_one_flip_each.png
sweep_corners_setup_verified_Nov28.png
  How the full sweep was organized: Nominal = flip X0, corners C1-C7
  each flip one other bit (fX1 ... fY3), with b's swept 0:1:1.
  256 before-states x 8 single-bit flips = 2048 simulations.
sweep_vars_example_X1111_rerun.png      Variables for the X = 1111
                                        tail rerun (Nov 27).
Nov25_D1_sweep_testbench_first_build.png    The fixture as first built.
Nov25_source_X0_props_b_and_f_variables.png The pwl pairs: 0 s / 1.2*bX0,
Nov25_source_Y3_props.png                   2n / 1.2*bX0, 2.02n /
                                            1.2*abs(bX0-fX0).
Nov25_sources_zoom_VX0_to_VY3.png       Sources renamed VX0..VY3 (they
                                        can't share a name with the
                                        X0..Y3 nets).
Nov25_first_trial_dP0_356ps_outputs_dP0_to_dP7.png
                                        First working measurement:
                                        P0 = one and2 into 20 fF, 356 ps.
Nov25_run_preview_256_points.png        One flip bit = 256 sims.
Nov25_corners_C0_to_C6_overnight_run.png
Nov25_setup_summary_1792_sims_8_jobs.png
                                        The 7-flip overnight run on D1
                                        (corner names C0-C6 here; the R2
                                        runs later used C1-C7).
delay_expression_calculator.png         The delay measurement used for
                                        every number in this package:
                                        cross(VT("/Pn") 0.6 1 "either")
                                        - 2.01e-09, i.e. time of the
                                        output's 50% (0.6 V) crossing
                                        minus the input edge at 2.01 ns.

---- 05_Waveforms ----
D1_V1_dP_values_dP3_1063ps.png          D1 worst vector V1: dP1 408 ps,
                                        dP3 1.063 ns, dP4 677.5 ps.
D1_V1_P3_rise_clean_1063ps.png          P3 waveform: one clean rise, no
                                        glitch, so 1.063 ns is real.
R2_critical_path_5_strips_998ps.png     BEST R2 FIGURE. 5 time-aligned
R2_critical_path_5_strips_998ps_page.pdf  strips along the critical path.
R2_CP_combined_screenshot.png           Cadence versions of the same.
R2_CP_overlay_screenshot.png
R2_CP_hop1_Y1_fall.png ... hop5         One screenshot per hop.
R4_run1_X6_Y6to4_36to24_all_outputs.png All 8 outputs, R4, product
R4_run1_screenshot.png                  36 -> 24 (correct).
R4_run2_X3_Y13to12_39to36_all_outputs.png
R4_run2_screenshot.png                  R4, product 39 -> 36 (correct).
  (The file name says "0011 1011 0001" but the run that was actually
  plotted was X = 3, Y 13 -> 12, flip Y0. The before/after products
  on the plot, 39 -> 36, confirm it.)

---- 06_Delay_Data_and_Vector_Search ----
Nov25_D1_X0_batch_first_results_eval_err_explained.png
  First D1 batch (flip X0). "eval err" just means that output never
  crossed 0.6 V because that bit didn't change. Expected, not an error.
Nov25_D1_X0_batch_complete.png          256/256 done (~32 min).
Nov25_D1_X0_batch_sorted_dP6_max_702ps.png
Nov25_D1_X0_batch_sorted_dP3_max_1042ps.png
                                        Sorted views: P6 max only 702 ps,
                                        but P3 hit 1.042 ns, the first
                                        sign that D1's worst output is P3.
Nov25_overnight_run_crash_MPS_9pm.png   The overnight run dying at ~91%.
312_R2.xlsx                             Google Sheet export, 2 tabs:
  Sheet1 = R2 wiring table + "R2 Commandments" (the rules used to
  derive R2). Use the TOP table (rows 1-13): it is the verified
  wiring. The "Inputs" grid lower down has a stale RA row; ignore it.
  NARROW R2 CHECKS = all 256 (X,Y) with flip Y1; columns mark which
  transitions make P4 rise and how many middle bits toggle. Filtered
  to the 24-row worst-case roster, with measured delays in DELAY.
  One cell reads "2.963ns" (X=7, Y=14): that's an absolute crossing
  time; the real delay is 2.963 - 2.010 = 953 ps.
D1_7corner_sweep_results_table.png (+ _2)
                                        D1 sweep results grid (Nov 27).
R2_V1 ... R2_V5_results.png             R2 on D1's 5 worst vectors.
R2_V2r_results_77to55_981ps.png         The accidental reverse vector
                                        that exposed P4-rising.
R2_vs_D1_5vector_summary_table.png      R2 is 13-42% faster than D1 on
                                        D1's own worst vectors.
R2_roster_*.png                         The 24-row hunt (Nov 28).
R2_sweep_2048_running.png               Full R2 sweep running.
leaderboard_top3_Nov27.png              Context for rankings.

---- 07_R2_Derivation_Sheets ----
Screenshots of how the R2 wiring was worked out from carry-save rules,
oldest to newest: commandments_v1, v2, grids_in_progress,
grids_filled, wiring_table_FINAL (all green = verified).

---- 08_Reference ----
Lec12_ripple_carry_array_slide.png      The course slide of the baseline
                                        array (16 AND, 8 FA, 4 HA) that
                                        D1 was built from.

---- 99_Extra_Process_Screenshots ----
54 leftover screenshots from Nov 27-28, plus Nov25_laptop/ (47 more
from Nov 25), all with original names: menus, error dialogs,
intermediate states, the Virtuoso crash at 6:05 PM Nov 28, xor2_R4 and
nor2_R4 build attempts, etc. None are needed for the report. They're
here so nothing is lost and you can match any timeline moment.

=====================================================================
SECTION 4. CELL AND SIZING FACTS (for the transistor-size table and
your J estimates)
=====================================================================

Process: cmos10lpe (65 nm), VDD 1.2 V, minimum W 120n, L 60n.
Every FET in every design uses L = 60n. Width only changes in the
upsized inverters.

FET counts per cell:
  inv 2 | nand2 4 | and2 6 | xor2 12 | half_adder 18 | fa28 28
  xor2_R4 8 | nor2_R4 4 | half_adder_R4 12 | and2_R4 6 (Yn is free)
  buffer_4T8 4 | buffer_4T12 4 (each FET is 1 finger, just wider)

Upsized inverters (name = PMOS/NMOS width as multiples of 120n; PMOS is
2x NMOS so rise and fall are balanced):
  inv          P 120n  N 120n   gate area 0.0144 um^2
  inv_W4P2N    P 480n  N 240n   0.0432 um^2
  inv_W8P4N    P 960n  N 480n   0.0864 um^2
  inv_W12P6N   P 1440n N 720n   0.1296 um^2
  buffer_4T8  = inv_W4P2N -> inv_W8P4N   = 0.1296 um^2
  buffer_4T12 = inv_W4P2N -> inv_W12P6N  = 0.1728 um^2

Area model (the autograder's A = sum of W x L over all FETs; one min
FET = 0.12 x 0.06 = 0.0072 um^2). This reproduces every A exactly:
  D1/R2: 16 and2 + 4 HA + 8 fa28 = 392 min FETs x 0.0072 = 2.82
  R3:    2.82 + 8 x 0.1728                                = 4.20
  R3B:   2.82 + 2 x 0.1296 + 5 x 0.1728                   = 3.94 (3.95)
  R4:    2.82 - 18 x 0.0072      (3 HAs lose 6 FETs each)
              + 3 x 0.0720       (fa28_8S4: S inverter -> W8P4N)
              + 1 x 0.1440       (fa28_8SC4: S and Co -> W8P4N)
              + 0.1296 + 0.1728  (the two buffers)        = 3.35 (3.36)

Where each upsized part sits in R4:
  fa28_8S4 at I1 (drives P2), I3 (P3), I6 (P5)
  fa28_8SC4 at I7 (drives P6 and P7)
  buffer_4T8 I31: I8 sum -> P1      buffer_4T12 I32: I9 sum -> P4
  half_adder_R4 at I8, I10, I11 (first-row HAs). Their complements come
  from and2_R4 at I17 (pp10), I22 (pp01), I16 (pp20), I21 (pp11),
  I15 (pp30), I20 (pp21). I9 (bottom-row HA) stays a normal
  half_adder because its inputs (sums/carries of full adders) have no
  ready-made complements.
  P0 = plain and2 I18, unbuffered (measured 214 ps; never the slow one).

=====================================================================
SECTION 5. CRITICAL PATHS AND MEASURED DELAYS
=====================================================================

All delays: 0.6 V output crossing minus the 2.01 ns input edge, into
20 fF, from our own testbench (not the autograder).

D1 (traced and waveform-confirmed):
  Worst vector V1: X = 1011, Y 1001 -> 1011 (99 -> 121), dP3 = 1.063 ns.
  Path: Y1 -> and2 (pp01) -> I8 HA carry -> I0 FA carry -> I1 FA sum
        -> I2 FA sum -> I11 HA sum -> P3.   6 cell hops.
  Found by sweeping all 256 before-states x 8 single-bit flips
  (2048 sims). Top 5: 1.063, 1.060, 1.054, 1.043, 1.039 ns, all on P3
  rising. Our worst (1.063 ns) is 15% slower than the autograder's
  920.5 ps, because the autograder's 256 random vectors don't hit
  every transition.

R2 (traced and waveform-confirmed):
  Worst vector: X = 0110, Y 0110 -> 0100 (36 -> 24), dP4 = 998.1 ps.
  Path: Y1 -> and2 (pp21) -> HA sum S_1_3 -> FA carry C_2_3
        -> FA sum S_3_4 -> bottom HA sum -> P4.   5 cell hops.
  Hop timing from the waveform: the 4 internal hops take about
  280 ps total; the LAST hop (HA sum driving the 20 fF pin) takes
  about 710 ps, ~70% of the total. Same vector, P5 (falling, same
  hop count) = 538 ps. So the output drive and the rising edge, not
  the number of hops, set the delay. That observation is the reason
  for R3/R3B/R4.
  R2 on D1's 5 worst vectors: 929, 617, 863, 911, 738 ps vs D1's
  1063, 1060, 1054, 1043, 1039 ps (13-42% faster).

R3: same vector as R2's worst: dP4 = 427.4 ps (-57% vs R2), dP2 265.5,
  dP3 328.0, dP5 410.6. Autograder D = 619.2 ps, so R3's worst vector
  is somewhere else (not traced yet).
R3B: vector X = 0011, Y 1011 -> 1010: dP0 214.7, dP1 177.3, dP2 265.0 ps.
R4: run 1 (36 -> 24): dP2 317.9, dP3 308.6, dP4 408.6, dP5 461.4 ps.
  Run 2 (39 -> 36): dP0 214 ps, P1 ~140 ps (read off the plot).
  Autograder D = 632 ps, worst vector not traced yet.

=====================================================================
SECTION 6. WHY EACH DESIGN DID WHAT IT DID (ammo for the write-up)
=====================================================================

R2 vs D1 (J -10.3%): In a ripple array, carries move sideways inside a
row, so a carry can chain across the whole array. In carry-save,
carries go DOWN one row, and only the bottom row ripples (the vector-
merging adder). Same 12 adders and 16 ANDs, only wires changed, so
area is identical. Energy dropped 8% (fewer glitching transitions).
Autograder delay barely moved (-1.4%), because the slow part was
never the hop count: it was the weak output drive (see R2 path).

Root cause of slow outputs: every original FET is 120n, including the
PMOS. A PMOS that is the same width as the NMOS pulls up much more
weakly, so rising outputs are slow (R2: P4 rising 998 ps vs P5
falling 538 ps on a same-length path). The xor2 sum output also goes
through 2 PMOS in series, which makes it the weakest pin driver of all.

R3 vs R2 (J +5.5%, worse): 2-stage buffers (small inverter then a 6x
inverter with 2:1 PMOS) on all 8 outputs cut D by 32%, but E rose 52%
and A rose 49%. Since J = E x D^2 x A: 1.52 x 0.68^2 x 1.49 = 1.05.
The lesson: speed bought with size can lose on J.

R3B vs R3 (J -9.3%): P0 is a single AND (214 ps), nowhere near the
worst output, so its buffer was pure cost. P1/P2 had lots of slack,
so they got smaller buffers. D unchanged (619.2 ps), A -6%, E -3%.

R4 vs R3B (J -27%): three ideas stacked:
  1. Drive the pins from inside the cell. The fa28 already ends in an
     inverter; making only THAT inverter bigger (W8P4N) on the cells
     that drive pins gives a strong pin driver without adding a
     buffer stage.
  2. Keep buffers only where the cell can't drive well: the two
     half-adder sums (P1, P4), because the xor2 output is the weak
     2-series-PMOS stack.
  3. Shared complements. The xor2 needs A-bar and B-bar, and spent 4
     FETs making them with inverters. But and2 already makes
     product-bar internally (its nand2 output). Exposing that as a
     pin (Yn) and feeding it in removes the xor2's input inverters
     (12 -> 8 FETs). And the carry can be NOR(A-bar, B-bar) = A AND B,
     a 4-FET gate instead of the 6-FET and2. Each first-row HA goes
     18 -> 12 FETs. R4 ends up with the fewest FETs of any design
     (382).
  Considered and rejected: a 4-FET pass-transistor XOR (two of its
  four input cases output a degraded level, |Vtp| low or VDD - Vtn
  high, and it sits on the critical path). R4 uses the full-swing
  static 8-FET XOR instead.

Where we stand: #1 on the board has J 5.0871e-32 (E 48.04, D 609,
A 2.85). Our gap to them is mostly energy (x1.23) and area (x1.18),
much less delay (x1.08). #5 is 7.6554e-32, only 3.5% better than R4.

=====================================================================
SECTION 7. TIMELINE
=====================================================================

Times are local (Ann Arbor). This covers everything after the
Checkpoint 1 hand-off, built from my session logs.

Mon Nov 9 - Tue Nov 10: Cells and baseline (CP2 work)
  - Built and verified nand2, inv, and2, xor2 (12T), half_adder,
    fa28 (28T mirror adder) with truth-table sims.
  - Found early that a min-size and2 into 20 fF takes ~1 ns to rise
    and the xor2 rises even slower. Output drive was flagged as a
    Design 2/3 candidate here, two weeks before it paid off.
  - Built mult4x4 (16 and2 + 4 HA + 8 fa28), fixed carry-label
    shorts, clean Check and Save.
  - Nov 10, 9:33 PM: first ./submit: 256/256 PASS, J 1.2712e-31
    (rank #1 on J at the time; bottom 40% on delay).

Wed Nov 25: Finding the real worst case of D1
  - Built the sweep testbench (8 pwl sources with before-bits b and
    flip flags f, 20 fF loads) and the delay expressions.
  - X0 batch (256 sims) found 1.042 ns, already 13% slower than the
    autograder's 920.5 ps.
  - Launched the other 7 flips as an overnight 1792-sim run. It died
    around 9 PM at ~91% done (Cadence messaging crash, likely the slow
    CAEN network disk). Results on disk survived.

Thu Nov 26: Thanksgiving. Agreed split: you = report + testbench +
  J estimates; me = all Cadence work.

Fri Nov 27: D1 wrapped, R2 built and submitted
  - Recovered 1694/1792 finished sims, reran only the missing
    X = 1111 tail. Full 2048-transition coverage of D1.
  - Top-5 worst vectors frozen as our test set (1.039-1.063 ns).
    Re-simmed #1 with a waveform: clean single rise, 1.063 ns real.
  - Traced D1's critical path by hand with the arrow method
    (6 hops).
  - Picked Design 2 (carry-save) and Design 3 (output buffers).
  - Derived the R2 wiring from carry-save rules ("R2 Commandments"
    sheet), relabeled the schematic, clean save.
  - 4:53 PM: R2 submitted: 256/256, J 1.1408e-31 (-10.3%).
  - Ran D1's 5 worst vectors on R2 (13-42% faster) and found R2's
    slow spot moved to P4 rising (bottom ripple adder, HA sum).
  - Launched the full 2048-sim R2 sweep overnight.

Sat Nov 28: R2 critical path, then R3, R3B, R4
  - Morning: the R2 sweep finished, but Cadence never stored the delay
    values (its auto-evaluation was broken all day). Instead of
    rerunning 3 hours, I built a spreadsheet of all 256 transitions,
    filtered to the 24 that make P4 rise with the most toggling bits,
    and simulated those by hand. Worst: 36 -> 24, 998.1 ps.
  - Traced the 5-hop R2 path and made the 5-strip waveform figure:
    70% of the delay is the last hop (output drive).
  - Built buffers (2:1 PMOS sizing): R3 submitted ~3:30 PM. D -32%,
    but J worse than R2.
  - R3B (tapered buffers) submitted ~4:15 PM: J 1.0916e-31, our best
    at that point, ~#8.
  - Learned the board shows the LATEST submit, and we only get 3
    submits per day, so the last submit must always be the best design.
  - R4 design: fa28 output-inverter upsizes + 2 buffers + shared-
    complement half adders (xor2_R4, nor2_R4, half_adder_R4,
    and2_R4). Built and wired by ~5:55 PM.
  - Sanity sims on R4: both vectors gave the correct product and all
    delays were under 620 ps.
  - 6:05 PM: Virtuoso crashed (the terminal it was launched from closed
    itself). Nothing was lost; relaunched and finished the checks.
  - ~6:20 PM: R4 submitted, last submit of the day: 256/256,
    J 7.9326e-32, rank #6.

=====================================================================
SECTION 8. NEXT STEPS AND REPORT NOTES
=====================================================================

Planned for Sun Nov 29 (me):
  - Find which output/vector sets R4's 632 ps, then fix that path.
    Plus shrink the upsizing on outputs with slack (P2 318 ps and
    P3 309 ps are far below 632). About -3.5% J reaches #5. With a
    fresh 3 submits/day, the last submit must stay the best design.
  - Send you the report_*.md files and the missing exports.

For the report (you):
  - Results table needs max VOL / min VOH per design: from the
    report_*.md files.
  - Waveform figures need 50% markers. The 0.6 V level = 50% of VDD;
    every delay here is measured there.
  - "Exhaustive over single-bit transitions" is the accurate wording
    for our D1 sweep (256 x 8 = 2048, not all 65,280 possible
    transitions).
  - Contributions/sources line: we used an AI assistant (Claude) as a
    tutor/dictation aid. It explained and dictated steps, and some
    test vectors/searches early on came from its scripts (Nov 25).
    I built and checked everything in Cadence. Word this however the
    course policy asks.

Questions? Text me. Everything here is reproducible from the
group3_poject library on CAEN.
