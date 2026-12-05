# Stage 5 — Project Retrospective

**FIN 321 — International Finance and Securities**  
**Prepared by:** Makayla Lum  
**Date:** December 4, 2026

## Project overview

This project developed a framework for evaluating the foreign-exchange risk associated with a company's EUR receivable. The work progressed from defining the exposure and model requirements in Stage 2, to building the Excel model in Stage 3, sourcing and documenting market inputs in Stage 4, and independently reviewing the results and preparing a decision memo in Stage 5.

The model compares four positions: no hedge, a forward contract, a money-market hedge, and a EUR put option. It uses USD per EUR throughout, so a higher exchange-rate quote represents a stronger euro.

## What worked well

The Stage 2 technical specification provided a consistent calculation structure and named inputs. It clearly described the forward, money-market, and put-option formulas, as well as the 11-point sensitivity grid from −5% to +5% in 1% increments. The workbook's separate Inputs, Calculations, Sensitivity, Summary, Notes, and Legend-Key tabs help distinguish market inputs from calculations and outputs.

The Stage 4 workbook also documents the source and observation date for the spot and interest-rate proxies. The independent analysis provided a second explanation of the hedge trade-offs and produced several numerical results that could be checked directly. The forward proceeds, base unhedged proceeds, and −5% unhedged sensitivity result were independently recalculated and matched the report after rounding.

## What did not work as well

The largest issue was the mismatch between the original Stage 2 exposure and the updated Stage 4 scenario. Stage 2 specifies €4.5 million due in 365 days, while the updated Stage 4 workbook specifies €19.5 million due in 273 days. This makes it important to label the scenario used in every analysis and not combine values from the two versions.

A second issue was incomplete market-data documentation. The day-count denominator remains blank, preventing final money-market and option-premium carry calculations. The workbook contains the forward, strike, and premium as scenario inputs, but its Notes tab also says the original bank quote and option documentation were not retrieved. These should be confirmed before the values are treated as executable market terms.

The independent AI analysis was useful as a comparison, but it could not replace checking the workbook and the original specification. It presented a provisional forward recommendation even though important inputs remain unverified. The recommendation therefore needs to be qualified.

## What I learned

I learned that an FX hedge comparison depends not only on the formulas but also on the quality and consistency of the inputs. A calculation can be arithmetically correct and still be unsuitable for a final decision if the exposure amount, maturity, market quote, or day-count basis is uncertain.

I also learned to separate results that can be checked from results that remain incomplete. The forward and unhedged scenario calculations can be verified using multiplication. The money-market hedge requires interest-rate accumulation factors, while the put option requires the future value of the premium. Missing day-count information affects both of those calculations.

## Improvements for future work

For a future version, I would first confirm the receivable amount and settlement date against the original assignment before entering market data. I would retain the original source documents for all forward and option quotes, record the day-count convention beside each rate, and use maturity-matched rates where available. I would also make the workbook display a clear warning whenever a required input is blank and prevent the executive summary from presenting an incomplete strategy as fully calculated.

Finally, I would complete a formula audit and independently recalculate the base-case and sensitivity outputs before preparing the final recommendation. The same version of the scenario should be used consistently in the workbook, validation document, and CFO memo.

## Final reflection

The project demonstrates how forward contracts, money-market hedges, and currency options can manage foreign-exchange exposure in different ways. The forward provides certainty, the money-market hedge creates a synthetic fixed outcome, the put option provides downside protection while preserving upside, and the unhedged position remains exposed to currency movements. The main lesson is that a strong recommendation requires both correct calculations and reliable, clearly documented inputs.
