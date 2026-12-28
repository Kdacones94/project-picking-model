# Systems Leverage & Friction Analysis

> **Disclaimer:** **This is not a production model, and it is not scientific.** I am a self-taught uneducated piece of shit swine and I love making you all mad. But understand that it was created quickly as an experimental prototype to explore whether a real-world problem could be framed and turned into a new analytical solution. Please treat the calculations, thresholds, and outputs as conceptual exercises rather than validated science.

> [!WARNING]
> **Sampled Data & The Pain of Operationalizing Inputs**
>
> The test data in this repo is **strictly sampled**—and if you're wondering how any of this gets measured consistently, *yeah, I know. I get it.*
>
> Turning messy, real-world concepts like effort, personal value, and network friction into clean, repeatable numbers is a total pain in the ass. Right now, scoring is manual and subjective. Operationalizing the data collection—building actual rubrics, standardized scales, and a reliable way to gather inputs without wild variance—is the next big hurdle (and easily the hardest part of this whole project).
>
> Until that pipeline exists, treat these numbers as **placeholder proof-of-concept data** to test the model's mechanics, not empirical truth.

---


## Why I Built This (Background)

I am someone who can never decide what to do. I have endless ideas and I constantly work on projects, though I have rarely shared them publicly. That changes now.

To deal with my own indecision, I asked myself: *Can I build a model to help me pick between projects and prioritize which ones to actually pursue?*

I realized I could:

* **The Numerator (Benefits):** Everything I find beneficial, exciting, or personally valuable about a project.
* **The Denominator (Friction & Costs):** Everything I usually ignore or underestimate—the things that actually hold me back or drag me down.

I structured this as a ratio **intentionally**. I tend to be overly optimistic and overlook limitations, thinking *"I can do this project I have zero experience in"* or *"the hard parts later won't be that bad."* By putting the negatives in the denominator, I designed the math to **aggressively weigh down** ideas that look great on paper but carry hidden drags.

This is less about formal science and more about the fun of taking abstract, messy personal feelings and turning them into an algorithmic, computational model.

## Visual Overview of the Model

### 1. How the Model Flows

```mermaid
flowchart LR
    A["Phase Data<br/>(Stages 1-5)"] --> B["Total Benefits<br/>(Numerator)"]
    A --> C["Total Friction<br/>(Denominator)"]
    B --> D["Leverage Ratio<br/>(Benefits / Friction)"]
    C --> D
    D --> E["Log Scale<br/>ln(Leverage)"]
    E --> F["Decision Profile<br/>Track momentum over time"]
```

### 2. Visualizing Leverage vs. Friction

By plotting the natural log of leverage, $\ln(L)$, the model makes it easy to spot whether a project is gaining momentum (positive leverage) or fighting against drag (friction) at any given stage:

```text
  ln(L)
   ^
+2 |                          *  (High Leverage / Accelerating)
   |                       *
+1 |                    *
   |                 *
 0 +--------------*--------------------------------------------> Phase (t = 1..5)
   |           *       ^
-1 |        *      Equilibrium
   |     *         (Benefits ≈ Friction)
-2 |  *  (High Friction / Drag)
```

## The Model at a Glance

> **Want to get into the weeds?** The full technical implementation, variable scoring rules, missing-data checks, and statistical tests live inside the **Jupyter notebook** in this repository. Below is the high-level guide to how it works.

### 1. The Core Formula

At its heart, the model asks one question for each stage of a project: *Do the benefits outweigh the friction?*

$$L = \frac{\text{Total Benefits}}{\text{Total Friction}} = \frac{\sum \text{Benefits}}{\text{Effort} + \text{Network Friction}}$$

### 2. The Inputs

* **Benefits (Numerator):** A sum of the core reasons a project is worth doing (e.g., personal growth, value, excitement). Each variable was defined with clear inclusion/exclusion rules so ideas don't get double-counted. *(Note: One variable, `v9`, is intentionally flagged in the notebook as still being a bit fuzzy/high-variance.)*
* **Effort (Denominator Part 1, 0–100):** How hard the work actually is—time, energy, learning curve, and cognitive load.
* **Network Friction (Denominator Part 2, 0–100):** The hidden killer of personal projects—needing connections/insider advice you don't have, or facing real-world pushback (like safety or legal/cease-and-desist risks).

Together, the denominator can reach **200**, which is deliberate: a bad score in *either* friction category is meant to sink the project's overall rating.

### 3. Why Use a Log Scale ($\ln$)?

Raw ratios can get lopsided fast. To keep the heavy friction weighting **measured and readable**, the final score uses the natural logarithm:

$$\text{Score} = \ln(L)$$

This centers the scale neatly around **0**:

* $\ln(L) > 0$: Benefits outweigh friction (green light / gaining leverage).
* $\ln(L) = 0$: Benefits and friction are tied (break-even).
* $\ln(L) < 0$: Friction outweighs benefits (red flag / heavy drag).

### 4. Discrete Time Phases (Stages 1–5)

Instead of looking at a project as one static score, each project is scored across **5 discrete stages** ($t = 1 \to 5$). This lets you see *when* a project might stall—whether it's hard up front due to missing connections, or easy to start and brutal in the middle.

## How This Was Created (Step-by-Step)

1. **Listing & Consolidating the Numerator:**
   I started with an exhaustive list of everything I find beneficial in a project, then merged overlapping ideas under shared variable names. Some values snuck in that aren't used cleanly yet—if you're a researcher, you know how fuzzy concepts can slip into early drafts.

2. **Defining Boundaries with Predicate Logic:**
   To make sure each variable stood on its own, I wrote out strict inclusion and exclusion rules using plaintext statements inspired by discrete math and predicate logic. Not every variable passed the test—for example, `v9` is still too vague and can swing wildly depending on how it's scored. In a production or scientific model, I would fix that. Here, this is a deeply personal sandbox to test my own values against reality (so be easy on me, internet!).

3. **Designing the Denominator (Effort + Network Friction):**
   I built the denominator to capture the two things that actually sink my personal projects:
   * **Effort:** Subjective, yes, but critical.
   * **Network Friction:** Getting halfway into a project and realizing you need a professional connection, consultation, or insider workflow context to derive the right metrics—or running into pushback when data analysis touches sensitive topics (which, for me, has even included safety concerns and two cease-and-desists).

   I gave each cost a wide range (up to **100 each**, for a combined **200 max**) **on purpose**. A single bad score in the denominator is meant to tank the final result so I can't ignore what could sink the project.

4. **Starting in Excel:**
   This began as an Excel spreadsheet, which made it easy to experiment and see where the model could grow. *(I plan to add the original spreadsheet to a folder in this repo soon!)*

5. **Adding Discrete Time (Phases 1–5):**
   The spreadsheet felt too static—it lacked movement. Rather than adding continuous time that stretches indefinitely, I introduced an ordinal, categorical scale (`1`–`5`) representing distinct stages of a project. Now I can see *when* a project is at risk of failing: whether it starts hard due to network friction and gets easier, or starts easy and hits a wall in the middle.

6. **Iterating & Visualizing:**
   From there, I iterated on the structure and focused on how to visualize the trajectories clearly so the patterns jump off the page.

7. **A Note on Standards, Self-Teaching & AI:**
   I know the scales are wide and not formally constrained—save the textbook critique unless you're offering a job. I'm self-taught, doing graduate-level analytical framing for fun, and bringing real-world experience analyzing data on scientific studies and building solutions for doctors and executives.

   And yes, I used AI—**to move fast** (taking this from concept to working prototype in ~3 weeks), write template code, and speed up documentation. I do *not* use AI to substitute for understanding concepts or designing systems. The logic, the rigorous conceptual definitions, and the design are 100% mine.
