# 02 - The Vol Smile Saga: Catching Agent Errors

## The Question

Did the R4 vol surface change from R3? Should we recalibrate our single-vol BS architecture?

## The Error (Twice)

A sub-agent analyzed R4 options data and reported: "R4 smile has R² = 0.97 - strongly curved. You need per-strike IV calibration."

This contradicted our R3 finding (R² = 0.02–0.09, flat smile). A 50× jump in explanatory power would be extraordinary.

### What Went Wrong

The agent had included **sub-intrinsic strikes** (VEV_4000, VEV_4500) in the IV computation. These deep ITM options traded at intrinsic value - BS inversion on them produces nonsensical implied volatilities (extremely high or undefined). Including these garbage IVs in the parabola fit inflated the curvature and the R².

### The Catch

Our independent review process (Antigravity) flagged this by:

1. Recomputing IV only on strikes with meaningful extrinsic value (VEV_5000–5500)
2. Running the parabola fit on the cleaned dataset
3. Getting **R² = 0.01–0.05** - still flat, consistent with R3

**Actual R4 smile: flat.** Single-vol BS architecture was correct all along.

This was the **second** time a sub-agent produced wrong IV calibration (the first was in R3). Both times, the error was including inappropriate data points in the fit. Both times, independent verification caught it.

### The Rule We Instituted

After the second error: **no claim about implied volatility or smile shape ships into production without independent reproduction from raw data.** Period.

## Daily σ Recalibration

**Corrected:** an earlier version of this page showed σ rising from 0.31 to 0.36 and called that expected. It came from using the wrong days to expiry. The three data days had 7, 6 and 5 days left, not 4, 3 and 2.

| Day | TTE used first (wrong) | σ with wrong TTE | Correct TTE | σ with correct TTE |
|---|---|---|---|---|
| Day 1 | 4 days | 0.3133 | 7 days | **0.237** |
| Day 2 | 3 days | 0.3318 | 6 days | **0.235** |
| Day 3 | 2 days | 0.3636 | 5 days | **0.230** |

Option prices depend on σ√T, so a T that is too small makes σ look too big: σ_correct = σ_wrong × √(T_wrong / T_correct). With the right T, volatility is flat across the three days and matches the 0.232 from Round 3. The submitted Round 4 file used the correct days.

## Key Takeaway

The most valuable output of R4 wasn't a new signal or a better model. It was the **verification discipline**: every quantitative claim reviewed independently before deployment. This process would prove essential in R5, where the scale of research (50 products, 1,225 pairs) made casual error-checking impossible.

---

**Next round:** [Round 5](../round-5/README.md) - 50 new products, everything resets.
