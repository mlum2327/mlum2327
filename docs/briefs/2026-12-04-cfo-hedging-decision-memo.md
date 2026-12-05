# CFO Decision Memo — EUR Receivable FX Hedging

**To:** Chief Financial Officer / Director of Treasury  
**From:** Treasury Analyst  
**Date:** December 4, 2026  
**Subject:** Provisional hedge selection for EUR receivable

## Executive recommendation

For the updated Stage 4 scenario, the forward contract is the leading provisional hedging strategy because it fixes the company's USD proceeds at **$22,924,200** using the supplied forward rate of **1.1756 USD/EUR** on a **€19,500,000 receivable**. The forward produces a fixed amount across all 11 sensitivity scenarios, avoiding uncertainty from future EUR/USD movements.

This is not yet approval to execute a trade. The forward quote must be verified with the bank, the day-count convention must be confirmed, and the scenario discrepancy between the original Stage 2 specification and the updated Stage 4 workbook must be resolved. The original Stage 2 specification describes €4,500,000 due in 365 days, while the updated Stage 4 workbook describes €19,500,000 due in 273 days. This memo uses the updated Stage 4 scenario for its numerical comparison.

## Exposure and scenario inputs

The company expects to receive euros but reports in U.S. dollars. A weaker euro reduces the dollar value of the receivable. The updated Stage 4 workbook records a receivable of €19.5 million due in 273 days, an initial spot rate of 1.0801 USD/EUR, a forward rate of 1.1756 USD/EUR, a USD interest-rate proxy of 4.72%, and a EUR interest-rate proxy of 2.98%. It also records an at-the-money put strike of 1.0801 USD/EUR and a premium of 0.0224 USD per euro.

The spot and interest-rate observations are documented in the workbook as Dec. 4, 2026 (ECB reference rate), Dec. 2, 2026 (FRED DGS1), and Dec. 3, 2026 (ECB yield proxy), respectively. The rate observations are one-year proxies even though the updated scenario has a 273-day maturity. The forward, strike, and premium are assignment-scenario inputs; the workbook's Notes tab indicates that original bank/option documentation was not retrieved.

## Strategy comparison

**Unhedged position.** The company converts the euros at the future market rate. At the initial spot rate, the receivable is worth $21,061,950. In the −5% scenario, the rate falls to 1.026095 USD/EUR and proceeds fall to approximately $20,008,853. Remaining unhedged preserves all upside if the euro appreciates, but it also leaves the company exposed to a decline in the euro and makes budgeting less certain.

**Forward contract.** Selling the euros forward at 1.1756 USD/EUR locks in $22,924,200. This amount remains constant across the sensitivity grid. The forward provides the clearest cash-flow certainty and, using the supplied scenario inputs, exceeds the unhedged proceeds and the put option's gross proceeds throughout the modeled range. The trade-off is that the company gives up the benefit of a more favorable market rate above the contracted rate. The unusually favorable scenario quote makes independent bank verification especially important.

**Money-market hedge.** The company would borrow euros today, convert the borrowed euros into dollars at spot, and invest the dollars until settlement. The future euro receivable repays the euro borrowing. This can establish a known dollar outcome and should approximate the forward hedge under covered interest-rate parity when inputs and conventions are consistent. However, the Stage 4 workbook leaves the day-count denominator blank, so the accumulation factors and final money-market proceeds cannot be completed. No numerical ranking against the forward should be made yet.

**EUR put option.** The put establishes a minimum conversion rate at the strike while allowing the company to benefit if the euro appreciates. With the scenario strike at 1.0801 USD/EUR, gross proceeds are protected at $21,061,950 when the market rate is below the strike. The premium is 0.0224 USD per euro, or $436,800 before carrying it to settlement. The final net option proceeds are lower by the future value of that premium. Because the day-count denominator is missing, the final premium carry and net option proceeds cannot be finalized.

## Sensitivity findings

The Stage 2 specification calls for 11 deterministic settlement-rate scenarios from 5% below to 5% above the initial spot rate in 1% increments. Three calculations were independently checked:

- Forward proceeds: €19,500,000 × 1.1756 = **$22,924,200**.
- Base unhedged proceeds: €19,500,000 × 1.0801 = **$21,061,950**.
- Unhedged proceeds at −5%: €19,500,000 × 1.026095 = **$20,008,853** rounded.

These checks support the basic arithmetic in the independent analysis. They do not validate the money-market hedge, the parity test, or the final net put payoff because the day-count denominator remains missing.

## Decision and required actions

The forward is the preferred provisional strategy if management's priority is certainty of USD proceeds and if the quoted rate is confirmed as available for the correct amount, maturity, and settlement terms. Before execution, Treasury should:

1. Confirm whether the exposure is €4.5 million due in 365 days or €19.5 million due in 273 days.
2. Obtain written bank confirmation of the 1.1756 USD/EUR forward quote, including amount, maturity, quote direction, and settlement terms.
3. Confirm the applicable day-count conventions for both currency legs.
4. Recalculate the money-market hedge and covered-interest-parity difference using maturity-matched rates and confirmed day-count conventions.
5. Obtain the original option terms and calculate the future value of the premium and final net put proceeds.
6. Include transaction costs and counterparty considerations before final approval.

## Conclusion

The forward contract is the strongest provisional choice in the updated Stage 4 scenario because it locks in $22,924,200 and removes settlement-rate uncertainty. The put option offers flexibility at a premium, the money-market hedge remains unquantified, and the unhedged position retains full currency exposure. Final approval should wait until the exposure mismatch, quote documentation, and day-count convention are resolved.
