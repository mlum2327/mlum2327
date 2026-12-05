# Stage 5 — Independent Validation and AI Comparison

**FIN 321 — International Finance and Securities**  
**University of Hawaiʻi at Mānoa — Shidler College of Business**  
**Prepared by:** Makayla Lum  
**Analysis date:** December 4, 2026

## 1. Purpose and scope

This document compares the independent AI-generated EUR receivable FX hedging analysis with the Stage 2 technical specification and the Stage 4 Excel workbook. The four strategies are the unhedged position, forward contract, money-market hedge, and EUR put option. No call option or payable model is included.

The independent AI analysis uses the updated Stage 4 scenario: **€19,500,000 due in 273 days**. The original Stage 2 specification instead defines **€4,500,000 due in 365 days**. This is a material scope difference. The calculations below therefore validate the arithmetic for the updated Stage 4 scenario only; they do not represent a completed model for the original Stage 2 exposure.

## 2. Inputs found in the Stage 4 workbook

| Input | Stage 4 value | Workbook documentation |
|---|---:|---|
| EUR receivable | €19,500,000 | Updated assignment scenario |
| Settlement horizon | 273 days | Updated assignment scenario |
| Spot rate, USD/EUR | 1.0801 | ECB reference rate, dated Dec. 4, 2026 |
| Forward rate, USD/EUR | 1.1756 | Indicative assignment-scenario quote |
| USD interest rate | 4.72% | FRED DGS1, observation Dec. 2, 2026; one-year proxy |
| EUR interest rate | 2.98% | ECB AAA one-year yield, observation Dec. 3, 2026; one-year proxy |
| Put strike, USD/EUR | 1.0801 | Assignment scenario; at-the-money |
| Put premium, USD/EUR | 0.0224 | Assignment scenario |
| Day-count denominator | Not supplied | Required input remains blank |
| Sensitivity increment / range | 1% / ±5% | Stage 2 specification |

The Stage 4 workbook's Inputs tab contains the forward quote, strike, and premium as scenario inputs. Its Notes tab also contains entries saying the original bank forward and option documentation were not retrieved. These descriptions are not fully consistent. Accordingly, this review treats those values as **assignment-scenario inputs**, not independently verified executable market quotes.

## 3. Three hand-verified calculations

### Check 1 — Forward proceeds

Stage 2 formula:

`USD_FWD = FC_AMT × F0_in`

Substitution:

`€19,500,000 × $1.1756/€ = $22,924,200`

**Result: $22,924,200.** This matches the independent AI analysis.

### Check 2 — Base-case unhedged proceeds

At the base case, settlement spot is set equal to the initial spot rate.

`USD_NO_HEDGE = FC_AMT × S0_in`

Substitution:

`€19,500,000 × $1.0801/€ = $21,061,950`

**Result: $21,061,950.** This matches the independent AI analysis.

### Check 3 — Unhedged proceeds at the −5% sensitivity point

The Stage 2 grid changes the initial spot rate by −5%.

`S_T = 1.0801 × (1 − 0.05) = 1.026095 USD/EUR`

Then:

`USD_NO_HEDGE = €19,500,000 × 1.026095 = $20,008,852.50`

**Result: $20,008,853 rounded to the nearest dollar.** This matches the independent AI analysis.

## 4. Comparison with the independent AI analysis

| Topic | Validation result |
|---|---|
| Forward proceeds | Arithmetic verified at $22,924,200 using the Stage 4 scenario inputs |
| Base unhedged proceeds | Arithmetic verified at $21,061,950 |
| −5% unhedged scenario | Arithmetic verified at $20,008,853 rounded |
| Forward hedge behavior | Correctly described as fixed across future spot scenarios |
| Put option behavior | Correctly describes downside floor and appreciation participation before premium |
| Money-market hedge | Formula follows Stage 2, but a final numeric result cannot be verified without the day-count denominator |
| Put option net proceeds | Premium carry formula is stated correctly, but the final amount cannot be calculated without the day-count denominator |
| Sensitivity analysis | Uses the Stage 2 requirement of 11 scenarios from −5% to +5% in 1% steps |
| Recommendation | Forward is a provisional scenario-based choice, not a validated executable trade recommendation |

## 5. Important limitations and differences

1. **Exposure and maturity conflict.** Stage 2 specifies €4.5 million due in 365 days. The updated Stage 4 workbook specifies €19.5 million due in 273 days. The updated scenario is used for the calculations in this document because it is the scenario populated in the updated workbook.
2. **Day-count basis is missing.** The Stage 4 Inputs tab leaves `BASIS` blank. The USD and EUR accumulation factors therefore cannot be finalized. The money-market proceeds, covered-interest-parity comparison, and future value of the option premium remain unresolved.
3. **Rate maturities are proxies.** The workbook records one-year USD and EUR rate observations for a 273-day exposure. They are not maturity-matched 273-day rates.
4. **Forward quote verification is incomplete.** The value 1.1756 is recorded as an indicative assignment-scenario quote. The workbook's Notes tab says the original bank quote was not retrieved. It should not be described as a confirmed executable bank quote.
5. **Option terms are not independently documented.** The strike and premium are populated as assignment-scenario values, but the Notes tab says original option documentation was not retrieved.
6. **Transaction costs and other risks are excluded.** The Stage 2 model excludes transaction costs, counterparty risk, tax, and hedge accounting from the initial base case.

## 6. Overall validation conclusion

The three hand calculations above confirm the basic forward, unhedged, and sensitivity arithmetic in the independent AI analysis for the updated Stage 4 scenario. The report correctly explains the general payoff characteristics of the four strategies. However, the Stage 4 workbook intentionally leaves dependent outputs blank until the day-count basis is supplied. The money-market result, parity test, and final net put-option proceeds therefore remain unvalidated.

The forward contract is the leading **provisional** strategy under the supplied scenario because it fixes proceeds at $22,924,200. This conclusion depends heavily on verifying the 1.1756 forward quote and resolving the mismatch between Stage 2 and Stage 4 scenario terms. The analysis should not be represented as a fully validated recommendation until those items are resolved.

## 7. Sources reviewed

- Stage 2: *EUR Receivable — FX Transaction Hedge Model · Technical Specification*, especially §§1–6.
- Stage 4: `Stage4_FX_Hedging_Model_Updated_Scenario.xlsx`, especially Cover, Inputs, Calculations, Sensitivity, Summary, and Notes tabs.
- Independent AI-generated analysis supplied for Stage 5 in the conversation.
