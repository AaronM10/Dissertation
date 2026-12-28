# Diversity-Based Test Selection and Generation

Dissertation project comparing **Adaptive Random Testing (ART)** variants against **random testing (RT)**, and looking at how **test generation** affects them.

## What the program does

1. **Creates faults:** an `ast` mutator changes operators in each subject program (`+` → `-`, `<` → `<=`) to make mutants.
2. **Generates candidate tests (generation):**
   - **RG:** random inputs from the input domain (baseline)
   - **Hill climbing:** nudges inputs to maximise diversity (minimum pairwise distance)
3. **Chooses which test to run next (selection):**
   - **RT:** picks at random (baseline)
   - **FSCS-ART:** picks the candidate furthest from the tests already run (k = 10)
   - **RRT:** picks a candidate outside the exclusion zones around the tests already run
4. **Runs each test** on the original program and on the mutant. If the outputs differ, the mutant is **killed**.
5. **Records results:** F-measure (tests needed to the first kill), time taken, and mutation score for the generated sets.
6. **Analyses results:** Wilcoxon signed-rank tests on paired runs (same seeds and mutants), plus tables and box plots.

```mermaid
flowchart LR
    A[Subject programs] --> B[AST mutator]
    B --> C[Mutants]
    D[Test generation<br/>RG / Hill climbing] --> E[Candidate tests]
    E --> F[Test selection<br/>RT / FSCS-ART / RRT]
    F --> G[Test runner<br/>original vs mutant]
    C --> G
    G --> H[Results CSV<br/>F-measure, time, mutation score]
    H --> I[Analysis<br/>Wilcoxon, tables, box plots]
```

## Research questions

- **RQ1:** Under what conditions does ART beat RT (input dimension, failure rate), and is it worth the extra computational cost?
- **RQ2:** Are there major differences in effectiveness between FSCS-ART and RRT?
- **RQ3:** How does the test generation method (RG vs hill climbing) affect the selection methods?

## Folder structure

```
subjects/     subject programs under test
mutation/     ast mutator and generated mutants
generation/   RG, hill climbing
selection/    RT, FSCS-ART, RRT
runner/       runs tests, checks kills, logs results
results/      CSV output
analysis/     statistical tests and plots
```

## To-do

### Holidays (28 Dec – 10 Jan)
- [ ] Set up repo, folders and virtual environment (NumPy, SciPy)
- [ ] Choose 3–5 subject programs covering 1D, 2D and 3D+ inputs
- [ ] Build the `ast` mutator: arithmetic and relational operators
- [ ] Build the test runner: original vs mutant, killed or not
- [ ] Estimate each mutant's failure rate and flag likely equivalent mutants
- [ ] Implement RT
- [ ] Shared seed list and CSV logging
- [ ] Implement FSCS-ART (k = 10)

### Spring term
- [ ] Implement RRT (exclusion ratio R from the literature)
- [ ] Implement RG and hill climbing (1000 iterations, stop early after 250 with no improvement)
- [ ] Feed generated sets into RT and FSCS-ART (RQ3)
- [ ] Pilot runs to set parameters (step size, R, number of runs)
- [ ] Full experiment runs
- [ ] Statistical analysis and plots
- [ ] Optional: exclusion ratio sensitivity, extra generation/selection pairings

## Notes

- All methods use the **same distance function**, so the timing comparisons are fair.
- Every method uses the **same mutants and seeds**, so the results are paired.
- Each run stops after **1000 tests**; mutants that are never killed are reported separately.
