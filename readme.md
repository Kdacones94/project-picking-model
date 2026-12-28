# Systems Leverage & Friction Analysis

> **Disclaimer:** **This is not a production model, and it is not scientific.** It was created quickly as an experimental prototype to explore whether a real-world problem could be framed and turned into a new analytical solution. Please treat the calculations, thresholds, and outputs as conceptual exercises rather than validated science.

---

## What is this?

This project is a lightweight framework designed to measure how efficiently a system turns effort into outcomes—or how much "friction" slows it down. Instead of looking at raw metrics in isolation, it combines them into a single **Leverage Score** ($L$) and tracks how that score shifts across different phases.

---

## Visual Overview of the Model

### 1. How the Model Flows
At a high level, the model takes raw inputs across different phases, normalizes or handles missing values, computes a leverage ratio, and maps the result onto a log scale for easier interpretation:

```text
+-------------------+      +-------------------+      +-----------------------+      +-----------------------+
|   Raw Phase Data  | ---> |   Data Cleaning   | ---> |   Leverage Calculation| ---> |   Interpretation      |
|  (Inputs/Outputs) |      | (Handle missing   |      |   (Compute L and      |      |   (Plot trends &      |
|                   |      |  values / scales) |      |    ln(L) score)       |      |    compare phases)    |
+-------------------+      +-------------------+      +-----------------------+      +-----------------------+
```

### 2. Visualizing Leverage vs. Friction
By plotting the natural log of leverage, $\ln(L)$, the model makes it easy to spot whether a system is accelerating (positive leverage) or fighting against drag (friction):

```text
  ln(L)
   ^
+2 |                          *  (High Leverage / Accelerating)
   |                       *
+1 |                    *
   |                 *
 0 +--------------*--------------------------------------------> Phase
   |           *       ^
-1 |        *      Equilibrium
   |     *         (Input ≈ Output)
-2 |  *  (High Friction / Drag)
```

---

## How It Works (in Simple Steps)

1. **Collect Phase Data:** Gather the basic metrics for each subject or run (`R1`, `R2`, etc.) across sequential phases (e.g., Phase 1, Phase 2, Phase 3).
2. **Clean & Prep:** Address gaps or missing values (for example, deciding whether to fill a missing reading with zero or an estimated value) so the math doesn't break.
3. **Calculate Leverage ($L$):** Compare the productive output against the resistance or effort required to achieve it.
4. **Apply the Log Scale ($\ln(L)$):** Convert the raw leverage ratio into a natural log scale so that extreme highs and lows are easier to compare side-by-side.
5. **Visualize & Compare:** Plot the trajectories across phases to quickly see which runs are gaining momentum and where friction is creeping in.

---

## How This Was Created

*(Placeholder: Creation steps and background story will be added here after the first draft.)*
