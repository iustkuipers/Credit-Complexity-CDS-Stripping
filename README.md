# Case 2: CDS Stripping and Hazard Rate Calibration

A comprehensive quantitative finance project implementing CDS (Credit Default Swap) pricing models and hazard rate stripping techniques using iterative root-finding methods.

## Overview

This project addresses four interconnected questions in credit risk modeling:

- **Q1**: Simple model - Calculate hazard rates using `spread/LGD` approximation
- **Q2**: Exact model - Strip forward hazard rates iteratively to price CDS at par
- **Q3**: Audit - Validate 7Y CDS pricing using Q2-stripped hazard curve
- **Q4**: Stress testing - Compare model outputs under different interest rate scenarios

## Project Structure

```
case 2/
├── data/
│   └── data.py                 # Input CDS quotes and market parameters
├── services/
│   ├── instruments/            # Core pricing components
│   │   ├── cds.py             # CDS premium/protection leg pricing
│   │   └── curves.py          # Hazard rate and discount curve utilities
│   ├── q1_simple/             # Q1: Simple model
│   │   ├── simple_model.py
│   │   ├── orchestrator.py
│   │   └── writer.py
│   ├── q2_exact/              # Q2: Exact stripping model
│   │   ├── stripping.py       # Iterative hazard rate stripping
│   │   ├── table_builder.py   # Results table construction
│   │   ├── orchestrator.py
│   │   └── writer.py
│   ├── q3_audit/              # Q3: 7Y CDS audit
│   │   ├── audit_7y.py        # 7Y pricing validation
│   │   ├── orchestrator.py
│   │   └── writer.py
│   └── q4_stress/             # Q4: Stress testing
│       ├── runner.py          # Scenario runner (baseline + stressed)
│       ├── orchestrator.py
│       └── writer.py
├── validation/
│   ├── q1_validation.py       # Q1 invariant checks
│   ├── q2_validation.py       # Q2 consistency validation
│   ├── q3_validation.py       # Q3 audit validation
│   └── q4_validation.py       # Q4 stress test validation
├── tests/
│   ├── tests_general/         # Shared instrument tests
│   ├── tests_q1/              # Q1 unit tests
│   ├── tests_q2/              # Q2 unit tests
│   ├── tests_q3/              # Q3 unit tests
│   └── tests_q4/              # Q4 unit tests
├── output/                    # Generated results (Q1-Q4 + validation)
└── main.py                    # Orchestration entry point
```

## Questions & Methodology

### Q1: Simple Model
Calculate hazard rates using the relationship: `λ_simple = spread / LGD`

- **Formula**: Average hazard = CDS spread ÷ LGD
- **Strengths**: Closed-form, rate-independent
- **Limitations**: Ignores discounting, time value of money

### Q2: Exact CDS Stripping
Strip forward hazard rates iteratively such that each tenor's CDS prices to par NPV ≈ 0.

- **Method**: Root-finding (Brent's method) with bisection fallback
- **Process**:
  1. For each tenor T, solve for λ_T that makes CDS(T) NPV = 0
  2. Use previously stripped λ₁...λ_{T-1} in the calculation
  3. Build piecewise-constant hazard curve
- **Validation**: All NPVs converge to machine epsilon

### Q3: 7Y CDS Audit
Validate that the 7Y CDS with spread=120 bps prices correctly using Q2-stripped hazards.

- **Calculation**: 
  - PV(Premium Leg) = sum of quarterly premium payments discounted at r, weighted by survival
  - PV(Protection Leg) = LGD × sum of accrued defaults discounted at r
- **Pass Criterion**: |NPV| ≤ tolerance (default 1e-6)

### Q4: Stress Testing
Compare Q1 and Q2 outputs under baseline and high-rate scenarios.

- **Baseline**: r = 3%
- **Stressed**: r = 10%
- **Key Insight**: Q1 is rate-independent; Q2 hazard curves diverge under rate stress
- **Gap Widening**: Shows how exact pricing becomes increasingly different from simple approximation at higher rates

## Running the Project

### Complete Workflow
```bash
python main.py
```

Executes Q1 → Q1 Validation → Q2 → Q2 Validation → Q3 → Q3 Validation → Q4 → Q4 Validation

### Run Tests
```bash
# All tests
python -m pytest tests/ -v

# By question
python -m pytest tests/tests_q1/ -v
python -m pytest tests/tests_q2/ -v
python -m pytest tests/tests_q3/ -v
python -m pytest tests/tests_q4/ -v

# Specific test file
python -m pytest tests/tests_q2/test_stripping.py -v
```

## Test Coverage

| Module | Tests | Status |
|--------|-------|--------|
| Q1 Simple Model | 92 | ✓ All passing |
| Q2 Exact Stripping | 130 | ✓ All passing |
| Q3 7Y Audit | 66 | ✓ All passing |
| Q4 Stress Testing | 91 | ✓ All passing |
| **Total** | **379** | **✓ All passing** |

### Test Categories
- **Unit tests**: Individual function behavior, edge cases, error handling
- **Integration tests**: Multi-step workflows, file I/O, full scenarios
- **Validation tests**: Numerical accuracy, invariant checks, mathematical properties
- **Parameter variation**: Extreme values, boundary conditions, different market scenarios

## Output Files

### Generated Artifacts
```
output/
├── q1/                          # Q1 simple model results
│   ├── q1_results_full.csv
│   ├── q1_results_submission.csv
│   └── q1_answer.md
├── q2/                          # Q2 exact stripping results
│   ├── q2_results_full.csv
│   ├── q2_pricing_diagnostics.csv
│   └── q2_results_submission.csv
├── q3/                          # Q3 7Y audit results
│   ├── q3_audit_7y.csv
│   └── q3_audit_7y.md
├── q4/                          # Q4 stress testing results
│   ├── baseline_r0p03_*.csv     # Baseline scenario outputs
│   ├── stressed_r0p10_*.csv     # Stressed scenario outputs
│   ├── delta_q1.csv             # Q1 differences
│   ├── delta_q2.csv             # Q2 differences
│   └── delta_gap.csv            # Gap widening analysis
└── validation/                  # Validation reports and metrics
    ├── q1/q1_validation_report.md
    ├── q2/q2_validation_report.md
    ├── q3/q3_validation_report.md
    └── q4/q4_validation_report.md
```

### Result Interpretation
- **Survival_T**: Probability of survival to maturity T
- **cum_default_prob**: Cumulative probability of default by time T
- **avg_hazard**: Average hazard rate (0 to T)
- **fwd_hazard**: Forward hazard rate for period [T_{i-1}, T_i]
- **avg_hazard_gap**: Difference between Q2 and Q1 hazard rates

## Key Quantitative Concepts

### Hazard Rate (λ)
Instantaneous default probability. For piecewise-constant hazard:
```
S(T) = exp(-∫₀ᵀ λ(u) du) = exp(-λ₁·1 - λ₂·2 - ... - λₙ·n)
```

### CDS Valuation
```
CDS_NPV = PV(Premium Leg) - PV(Protection Leg)
```

Premium Leg: Quarterly payments of (spread × notional), discounted by both r and survival probability
Protection Leg: LGD paid upon default, discounted by r and weighted by default probability

### Root Finding
Uses `scipy.optimize.brentq` for robust hazard rate calibration with fallback to bisection if bracketing fails.

## Dependencies

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **scipy**: Root finding (brentq) and optimization
- **pytest**: Unit testing and test discovery
- **openpyxl**: Excel file writing

Install with:
```bash
pip install pandas numpy scipy pytest openpyxl
```

## Mathematical Validation

### Invariants Checked
1. **Survival monotonicity**: S(t) strictly decreases with maturity
2. **PD monotonicity**: Cumulative default probability strictly increases
3. **NPV convergence**: CDS NPV < 1e-14 for all stripped curves
4. **Par pricing**: Exact model prices 7Y CDS at par (|NPV| < 1e-6)
5. **Q1 rate independence**: Hazard rates identical across interest rate scenarios
6. **Q2 rate sensitivity**: Hazard rates change with interest rate level
7. **Gap widening**: Q2-Q1 difference increases under rate stress

## Performance Notes

- Complete workflow: ~5-10 seconds
- All 379 tests: ~30 seconds
- Stripping iteration: ~50ms per tenor (5 iterations per tenor)
- File I/O (CSV + XLSX): ~1 second total

## Author

Created for quantitative finance coursework: Credit Complexity and Systemic Risk

## License

Educational use only.
