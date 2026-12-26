# SWYNEX-Define-requirements-internship-Project-(ID-SWX-2026-007617)

Task 01 — Define Requirements (Low-Voltage Circuit Simulation)
Educational Practice Notice: This work uses synthetic, fictional practice data provided in practice-data.csv and data-dictionary.csv. It is strictly for educational simulation purposes—not clinical, construction, or physical safety guidance, and simulated values must not be treated as validated hardware design or experimental evidence. No credentials or personal data are included.

1. Objective
Define clear educational low-voltage circuit simulation requirements, units, input constraints, and validation rules, then verify them against three test cases (normal, missing/empty input, and constraint violation).

2. Requirements & Input Specification
Field	Data Type	Unit	Required	Educational Constraint	Missing-Value Rule	Observed Range (practice-data.csv, n = 24)
case_id	Text (string)	None (identifier)	Yes	Non-empty unique ID (CASE-XXXX; synthetic tests prefixed SYN-)	Flag INVALID; preserve as text	CASE-0001 to CASE-0024 (0 missing)
voltage_v	Numeric	V (Volts DC)	Yes	0 < voltage_v <= 24	Flag INVALID; do not replace silently	3.0 to 12.0 V (mean 6.92 V; 0 missing)
resistance_ohm	Numeric	Ω (Ohms)	Yes	resistance_ohm > 0	Flag INVALID; do not replace silently	102.0 to 987.0 Ω (mean 578.04 Ω; 0 missing)
tolerance_pct	Numeric	% (Percent)	Yes	0 < tolerance_pct <= 10	Flag INVALID; do not replace silently	1.0 to 5.0 % (mean 3.71 %; 0 missing)
load_ohm	Numeric	Ω (Ohms)	Yes	load_ohm > 0	Flag INVALID; do not replace silently	109.0 to 914.0 Ω (mean 491.58 Ω; 0 missing)

3. Simulation Model & Assumptions
Topology: Simple ideal DC series circuit (source voltage_v feeding series resistor resistance_ohm and load load_ohm).
Derived outputs (computed only when status is VALID):
Total resistance: total_resistance_ohm = resistance_ohm + load_ohm (Ω)
Circuit current: current_ma = (voltage_v / total_resistance_ohm) * 1000 (mA)
Load voltage: v_load_v = (voltage_v / total_resistance_ohm) * load_ohm (V)
Total power: power_mw = voltage_v * current_ma (mW)
Assumptions:
Steady-state DC conditions; ideal voltage source with zero internal impedance.
Component tolerance (tolerance_pct) is documented and validated as an input constraint (nominal calculations use stated values).
No missing values are imputed, averaged, or replaced with zero.

4. Tools & Original-to-Output Workflow
Tools used: Python 3 standard library (csv, statistics) in a local sandbox environment.
Files:
Original inputs (preserved unchanged): practice-data.csv (24 records, 5 fields), data-dictionary.csv, validation-template.csv
Working output: working-output.csv (original 5 fields plus validation_status, validation_notes, total_resistance_ohm, current_ma, v_load_v, power_mw)
Validation evidence: validation-results.csv (completed copy of validation-template.csv)
Documentation: README.md (this file)
Steps performed:
Read practice-data.csv and data-dictionary.csv without modifying the original input files.
Defined educational low-voltage DC requirements, units, ranges, and missing-value rules.
Validated all 24 records (24/24 VALID) and calculated derived series-circuit outputs in working-output.csv.
Executed 3 required validation tests (1 real record + 2 clearly labeled synthetic edge cases) and logged expected results, observed results, pass/fail status, and evidence in validation-results.csv.

5. Validation Summary
Test ID	Scenario	Input	Expected	Observed	Status
T01	Normal input	CASE-0001: 4 V, 476 Ω, 2%, 783 Ω	VALID; R_total = 1259.00 Ω, I = 3.177 mA, V_load = 2.488 V, P = 12.708 mW	VALID; R_total = 1259.00 Ω, I = 3.177 mA, V_load = 2.488 V, P = 12.708 mW	PASS
T02	Missing/empty input (synthetic)	SYN-MISSING-01: 5 V, (blank), 2%, 500 Ω	INVALID; flag missing resistance_ohm without replacement	INVALID; missing resistance_ohm; derived outputs blank	PASS
T03	Constraint violation (synthetic)	SYN-VIOL-01: 30 V, 0 Ω, 5%, 470 Ω	INVALID; flag voltage_v > 24 and resistance_ohm <= 0	INVALID; voltage_v=30.0 out of range (0, 24] V; resistance_ohm=0.0 must be > 0 ohm	PASS

6. Limitations
Uses an idealized DC linear model (ignores temperature drift, wire resistance, power ratings, reactive/AC effects, and worst-case tolerance corners).
Educational upper limits (24 V DC, 10% tolerance) are chosen to frame this fictional practice exercise and are not regulatory safety limits.
