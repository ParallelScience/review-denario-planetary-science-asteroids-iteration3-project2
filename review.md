# **_Skepthical_** review: *Unveiling the Yarkovsky Effect: Enhanced V-Shape Clarity in Asteroid Families via a Spin-Diameter Metric*

## Summary

This manuscript investigates how the Yarkovsky/YORP-driven dispersion of asteroid-family members appears in log–log parameter spaces that combine semimajor-axis offset with spin and size information. The authors compare the baseline representation $y=\log_{10}(P)$ versus $x=\log_{10}(|\Delta a|)$ against a proposed composite ordinate $y=\log_{10}(\sqrt{P}/D)$, motivated as a proxy for the inverse Yarkovsky drift rate under “slow-rotator” assumptions. For each family, a lower-envelope line is extracted by decile-binning in $x$, taking the 5th percentile of $y$ per bin, fitting a line $y=fx+c$, and scoring the result with (i) a Steepness Coefficient $f$ (slope) and (ii) a Consistency Metric $C$, defined as the inverse mean squared perpendicular distance of points above the fitted line. Using a compiled dataset of 12,879 asteroids across a set of families (reported inconsistently as 42 selected vs 35 analyzed), the paper finds that the $\sqrt{P}/D$ representation typically yields higher $C$ values and more visually apparent envelopes, increasing the number of families labeled “Well-defined” under the authors’ $C$-threshold scheme.

The empirical observation that incorporating $D$ improves envelope clarity is potentially useful as an exploratory diagnostic of Yarkovsky-like structure in the presence of YORP-driven spin evolution. However, several core elements need revision/clarification to make the results physically interpretable and reproducible: (1) inconsistent family/sample accounting and corrupted/insufficient data provenance, (2) an internally inconsistent/underspecified physical derivation for $\sqrt{P}/D$ (including algebraic sign and $D$-dependence issues), (3) envelope extraction and the $C$ metric being sensitive and potentially biased (notably due to censoring points below the fitted line), (4) unclear definition/robustness of the family center $a_c$ and whether $a$ is proper or osculating, and (5) limited statistical validation (robustness checks, uncertainty estimates, null tests, and quantitative correlation tests with age). Addressing these would substantially strengthen the manuscript and make the main conclusion (that $\sqrt{P}/D$ clarifies Yarkovsky-like envelopes relative to $P$ alone) more compelling.

## Strengths

- Clear motivating question: how to visualize Yarkovsky-driven family dispersion in the presence of YORP-driven spin evolution (Sec. 1).
- Simple, testable proposal ($\log_{10}(\sqrt{P}/D)$ vs $\log_{10}(|\Delta a|)$) that, empirically, often increases apparent envelope clarity across many families (Sec. 3.1–3.2).
- Uniform pipeline applied family-by-family with consistent outputs ($C$ and $f$), and many side-by-side figure comparisons that make the main empirical pattern easy to see (Sec. 2.2–2.3; Figures 1–21).
- The manuscript attempts to connect the new ordinate to physical scaling arguments (Sec. 3.2.2) and acknowledges some limitations (Sec. 3.4, Sec. 4).
- Good instinct to quantify “clarity” rather than relying only on visual inspection, and to report family-level examples that illustrate successes and failure modes.

## Major issues

1.  **Sample definition is internally inconsistent (42 vs 35 families) and the selection/filtering pipeline is not documented end-to-end (Sec. 2.1, Sec. 2.4, Sec. 3.1, Sec. 4).** The manuscript states that 42 families meeting $N \geq 50$ members and complete data were selected, but results are reported for 35 families without listing the excluded 7 or giving exclusion criteria. This undermines all aggregate statements (e.g., counts of “Well-defined” families, median $\Delta C$).
    
    *Recommendation:* Add a stepwise accounting table/flow in Sec. 2.1/Sec. 2.4: total families in the starting catalog $\rightarrow$ families with family assignment $\rightarrow$ with $D$ $\rightarrow$ with $P$ $\rightarrow$ with complete $(a,D,P)$ $\rightarrow$ with $N \geq 50$ $\rightarrow$ families actually analyzed. Explicitly list the 7 dropped families and the reason each was excluded (e.g., missing/ambiguous $a_c$, insufficient bins, undefined $C$, negative/unstable fits). Ensure the same family count is used consistently in Abstract, Sec. 2, Sec. 3, and Sec. 4, and add a full per-family results table (not just a “representative subset”).

2.  **Data provenance and summary tables are insufficient and partially corrupted, preventing reproducibility and bias assessment (Sec. 2.1, Table 1, Table 2).** The manuscript references six CSV files but does not clearly cite the upstream catalogs/versions (spin periods, diameters, family membership, proper elements), and Table 1/2 contain overwritten narrative text rather than clean numeric summaries.
    
    *Recommendation:* Rewrite Sec. 2.1 to explicitly cite data sources and versions (e.g., LCDB version for $P$; NEOWISE/WISE release for $D$; proper-element catalog for $a$; family list source such as Nesvorný/Milani; family ages and references). Reconstruct Table 1 as numeric counts only (unique objects, with family ID, with $D$, with $P$, with complete $D/P/a$, number of families, number with $N \geq 50$). Clean Table 2 (and/or move to an appendix) so every cell is numeric and consistently defined (age$\pm$uncertainty, $N$, median $P$, median $D$). State how duplicates/conflicting measurements are handled (e.g., multiple $P$ solutions, $D$ uncertainties, quality flags). Provide the merged dataset and scripts via an archive/repository (or, if not possible, provide enough detail for reconstruction).

3.  **Physical justification for $\log_{10}(\sqrt{P}/D)$ is underspecified and (as currently written) internally inconsistent in its proportionality chain (Sec. 1, Sec. 3.2.2, Conclusions).** The manuscript states $\dot{a} \propto \sqrt{\omega}/D$ (slow rotators) and implies $\sqrt{P}/D \propto \log(1/|\dot{a}|)$, but since $P \propto 1/\omega$, $\sqrt{P}/D \propto 1/(D\sqrt{\omega})$ while $1/\dot{a} \propto D/\sqrt{\omega}$ under the stated scaling—opposite $D$-dependence. In addition, Yarkovsky’s spin dependence generally enters via $\Theta \propto \sqrt{\omega}$ and $\Theta/(1+\Theta^2)$ (diurnal), not a pure power law without specifying regime, $\epsilon$ ($\cos \epsilon$), thermal properties, and heliocentric distance.
    
    *Recommendation:* Revise Sec. 3.2.2 to make the physics consistent and appropriately qualified. Either: (i) provide a correct regime-specific derivation (diurnal vs seasonal; $\Theta$ range) with references and show the implied dependence on $D$ and $\omega$; or (ii) clearly present $\sqrt{P}/D$ as an empirical proxy chosen for envelope tightening, without claiming direct proportionality to $1/\dot{a}$. Fix the algebra explicitly ($P=2\pi/\omega$) and correct the $D$-scaling mismatch. Also clarify expected slope sign given the axis definitions, and ensure all statements about “physically consistent” slopes match that expectation throughout the paper.

4.  **Definition of the family center $a_c$ and the nature of ‘$a$’ are not sufficiently justified; results may be sensitive to this choice (Sec. 2.2.1–2.2.2; implicit throughout).** The manuscript sets $a_c$ to the semimajor axis of the largest-$D$ member, but (a) this may not coincide with the dynamical center in proper-element space, and (b) it is unclear whether $a$ is proper or osculating semimajor axis—using osculating elements would add substantial scatter and could change envelope fits and $C$.
    
    *Recommendation:* State explicitly whether $a$ is proper semimajor axis (preferred) and cite the catalog used. Justify $a_c= a$(largest $D$) or replace/compare it with standard alternatives: published family center, centroid/median of proper $a$ for vetted members, or a fitted center. Add a sensitivity test (Sec. 3.4): recompute $C$, $f$, and $\Delta C$ for a subset of families using at least one alternative $a_c$ definition, and report how often the qualitative conclusion ($\Delta C>1$; “Well-defined” counts) changes.

5.  **Envelope extraction (10 equal-count bins + 5th percentile + OLS) is ad hoc and not validated; several reported negative/near-zero slopes suggest instability or model mismatch (Sec. 2.3.1–2.3.4, Sec. 3.2.4).** Without robustness checks, it is unclear whether changes in $C$ reflect true structural tightening or fitting hyperparameters/bias.
    
    *Recommendation:* Add a robustness section (Sec. 3.4) that varies: bin counts (e.g., 8/12/15), percentile (e.g., 1\%, 2.5\%, 10\%), and fitting approach (e.g., direct quantile regression at $\tau=0.05$ without binning, Theil–Sen on boundary candidates). Report stability of $f$, $C$, and the family classifications under these choices. Also define the $x$-coordinate used for each binned point (median/mean/midpoint) in Sec. 2.3.1 and keep it consistent across representations.

6.  **The Consistency Metric $C$ is potentially biased and not directly comparable across representations because it is computed only over points above the fitted line (censoring), which can artificially inflate $C$ if the fitted line is not truly the lower envelope (Sec. 2.3.4; used centrally in Sec. 3.1).** The fraction of excluded points may differ between $\log(P)$ and $\log(\sqrt{P}/D)$, confounding $\Delta C$. Additionally, perpendicular distances in log–log space can conflate geometry (slope) with scatter.
    
    *Recommendation:* For each family and representation, report the fraction/count of points below the fitted line (excluded) and above it (used). Consider redefining the clarity score to avoid censoring bias, e.g.: (i) a quantile-regression objective (pinball loss) at fixed $\tau$; (ii) distances computed for all points with asymmetric penalty for points below the envelope; or (iii) compute scatter around the fitted quantile line without discarding points. If you keep censoring, justify physically why ‘below line’ points are uninformative rather than evidence the line is misplaced, and show that $\Delta C$ remains $>1$ under an alternative non-censored metric.

7.  **The method is not benchmarked against classic family V-shape diagnostics (e.g., $1/D$ or $H$ vs $|a-a_c|$), so it is unclear whether the reported improvement is mostly driven by including $D$ (size) rather than by a meaningful spin–size combination (Sec. 1, Sec. 3.1–3.2).**
    
    *Recommendation:* Add a baseline comparison: replicate the same envelope/clarity analysis for $y=\log_{10}(1/D)$ (or $-\log_{10} D$) vs $x=\log_{10}(|\Delta a|)$. Then compare $C_{1/D}$, $C_P$, and $C_{\sqrt{P}/D}$ family-by-family. Also consider a simple null test: permute $P$ within each family (keeping $a$ and $D$ fixed) and recompute $C_{\sqrt{P}/D}$; if the clarity remains similar under permutation, the gain is likely dominated by $D$ rather than by spin information.

8.  **Use of $|\Delta a|$ collapses inward/outward drift branches and can mask physically relevant asymmetries from obliquity distributions, resonances, truncation, or interlopers; the manuscript calls the structure a ‘V-shape’ but fits a single envelope in the folded coordinate (Secs. 1–2; figures throughout).**
    
    *Recommendation:* Clarify terminology: the analysis fits an envelope in folded $|a-a_c|$ rather than two $V$ arms. Add a diagnostic check on asymmetry by repeating the analysis separately for $(a>a_c)$ and $(a<a_c)$ for a subset of families (Sec. 3.4 or appendix). Report whether $f$ and $C$ are consistent between sides and discuss how resonant depletion regions are handled (e.g., gaps in $\Delta a$). If the method is intended as a folded-envelope detector, state that explicitly and discuss limitations.

9.  **Uncertainty treatment and statistical validation are limited: $C$ and $f$ are reported without uncertainties; measurement errors in $P$ and $D$ are ignored; and the $\Delta C$–age relationship is discussed qualitatively without correlation statistics (Sec. 2.4.1–2.4.3, Sec. 3.3).**
    
    *Recommendation:* Add uncertainty estimates for $C$, $f$, and $\Delta C$ via bootstrap resampling per family (and, if available, Monte Carlo perturbations using $P$ and $D$ uncertainties). In Sec. 3.3, quantify $\Delta C$ vs age using Spearman/Pearson correlations (and $p$-values), optionally with $\log$(age), and show a scatter plot with age error bars where available. This will substantiate the ‘no clear trend’ claim and clarify which results are robust versus marginal.

## Minor issues

1.  $C$-threshold classification (“Absent/Obscure/Well-defined” at $C \leq 1.5$, $1.5<C \leq 3$, $C>3$) is central to the narrative but not justified or calibrated (Sec. 3.1).
    
    *Recommendation:* Explain how thresholds were chosen (distribution-based, visual calibration, prior work, or synthetic tests). Provide a histogram of $C$ with thresholds marked and show a few borderline families near $C\approx1.5$ and $C\approx3$ (appendix is fine). Also state how sensitive headline counts are to modest threshold shifts.

2.  Slope sign and interpretation are inconsistent across the manuscript: parts of Sec. 3.2.2 suggest an expected negative slope, while results interpret “larger positive $f$” as better/physically consistent (Sec. 2.3.3, Sec. 3.2.4). Negative slopes are reported for some families without a clear decision rule.
    
    *Recommendation:* After fixing the physical mapping in Sec. 3.2.2, explicitly derive the expected sign of $f$ given $x=\log_{10}(|\Delta a|)$ and your chosen $y$-proxy. Then adopt a consistent interpretive rule: e.g., flag fits with the “wrong” sign as non-detections or analyze why (overlap, mis-centering, resonances, sparse data). Summarize how many families have negative $f$ in each representation and whether excluding them changes median $\Delta C$.

3.  Figures frequently omit key metadata (log base, units, $a_c$ value, $N$ per family, and sometimes clear panel labels), reducing interpretability and reproducibility (Figures 1–21; captions).
    
    *Recommendation:* Standardize all axes to explicitly show $\log_{10}$ and units (AU, hours, km), annotate $a_c$ in each panel/caption, and include $N$. Consider consolidating repetitive family-by-family plots and adding one summary figure: $C_{\sqrt{P}/D}$ vs $C_P$ (with $y=x$ line) plus $\Delta C$ histogram.

4.  The boundary-point construction is incomplete: the manuscript defines taking the 5th percentile $y$ in each $x$-bin but does not specify the $x$-coordinate used for regression (median/mean/midpoint), which affects $f$ (Sec. 2.3.1–2.3.2).
    
    *Recommendation:* Define $x_{{\rm bin}, j}$ precisely (recommend: median $x$ within bin) and confirm this is identical across representations. Report how bins with ties or very narrow $x$-range are handled.

5.  Handling of $\Delta a=0$ objects (excluded to avoid $\log_{10}(0)$) is not quantified; if many members cluster near the center, exclusion could alter the small-$|\Delta a|$ envelope (Sec. 2.2.2, Sec. 2.3.1).
    
    *Recommendation:* Report, per family (or summary statistics), the number/fraction with $\Delta a=0$ and excluded. Consider applying a small $\Delta a$ floor (e.g., machine epsilon or a physically motivated minimum) and show that results for a few families are unchanged.

6.  Logs are taken of dimensional quantities without explicitly fixing reference units; intercepts depend on unit choices (Secs. 2.2.3, captions).
    
    *Recommendation:* State explicitly that $P$ is in hours, $D$ in km, $\Delta a$ in AU before applying $\log_{10}$, and note that changing units shifts intercepts but not slopes; ensure this is consistently applied.

7.  Language occasionally overstates what is demonstrated (e.g., ‘disentangle Yarkovsky and YORP’) given the method is an envelope-clarity diagnostic rather than a direct YORP measurement (Sec. 1, Sec. 4).
    
    *Recommendation:* Temper claims to reflect the actual inference: the method shows that including $D$ reduces scatter and clarifies Yarkovsky-like structure, consistent with (but not directly measuring) YORP-driven spin evolution effects.

8.  Several methodological corner cases are not defined: what happens if the ‘above-the-line’ set is empty/small ($C$ undefined), how minimum $N$ per bin is ensured, and whether outliers are handled beyond censoring (Sec. 2.3.4).
    
    *Recommendation:* Add explicit rules: minimum number of points required to compute $C$; what to report if undefined; and any additional QC (e.g., remove obvious interlopers, or none). Include these rules in Sec. 2.3 and apply consistently.

## Very minor issues

1.  Author affiliation appears to contain placeholder/non-scholarly text (title page).
    
    *Recommendation:* Replace with the actual institutional affiliation(s) (or the journal’s standard anonymized format if double-blind).

2.  Numerous typographical/formatting glitches (likely OCR/copy artifacts) appear across sections, tables, and captions (e.g., corrupted Table 1/2 entries; inconsistent thousands separators; stray markup; inconsistent ‘log’ vs ‘log10’; hyphenation such as ‘Vshape’).
    
    *Recommendation:* Proofread and clean the LaTeX/source: standardize notation ($\log_{10}$, $\Delta a$, V-shape), fix tables so they contain only intended content, and ensure consistent numeric formatting (e.g., 12,879).

3.  Minor notation monotonicity error: the text states “slower rotation (or lower $\sqrt{P}/D$ values)”, but for fixed $D$ slower rotation means larger $P$ and thus larger $\sqrt{P}/D$ (Sec. 2.3.3).
    
    *Recommendation:* Correct the statement and, if relevant, clarify how varying $D$ can change the ordering.


## Key statements and references

- • **For slowly rotating asteroids, the Yarkovsky semimajor-axis drift rate $\dot{a}$ is theoretically proportional to $\sqrt{\omega}/D$, where $\omega = 2\pi/P$ is the angular spin rate and $D$ is the diameter, so that the composite variable $y = \log_{10}(\sqrt{P}/D)$ is directly proportional to $\log_{10}(1/\dot{a})$.**
  - _Reference(s):_ $\dot{a}$

- • **The YORP effect continuously modifies an asteroid’s spin rate and obliquity over gigayear timescales, including spin-up, spin-down, and possible rotational fission, thereby scrambling the initial spin distribution within an asteroid family and progressively obscuring the Yarkovsky-induced V-shape, especially in older families.**
  - _Reference(s):_ YORP

- • **Thermal inertia $(\Gamma)$ directly affects the efficiency and magnitude of both the Yarkovsky and YORP effects, so compositional and structural differences among asteroid-family members lead to family-specific evolutionary pathways in spin and orbital properties.**
  - _Reference(s):_ $\Gamma$

- • **The YORP effect can drive asteroids toward specific spin states (very fast, very slow, or tumbling), producing complex, non-random structures in the spin-rate distribution that are not fully captured by simplified empirical models of family evolution.**
  - _Reference(s):_ YORP

- • **The Yarkovsky-driven V-shape in asteroid families is classically most prominent when orbital separation is plotted against $1/D$, reflecting the strong inverse dependence of the drift rate $\dot{a}$ on asteroid diameter compared to its weaker dependence on spin period alone.**
  - _Reference(s):_ Yarkovsky


## Mathematical consistency audit

This section audits **symbolic/analytic** mathematical consistency (algebra, derivations, dimensional/unit checks, definition consistency).

**Maths relevance:** substantial

The paper’s analytic content defines transformed variables ($\log_{10} P$ and $\log_{10}(\sqrt{P}/D)$ vs $\log_{10} \Delta a$), a procedure to extract a lower-envelope boundary via binned percentiles, a linear boundary model $y=fx+c$, a perpendicular-distance based consistency metric $C=1/{\rm MSD}$ computed on points above the boundary, and a relative clarity ratio $\Delta C$. The main internal-consistency problems occur in the claimed physical derivation linking $\sqrt{P}/D$ to $1/\dot{a}$ and in the expected sign/interpretation of the fitted slope $f$.

### Checked items

1.  ✔ **Orbital separation definition** (Sec. 2.2.2, p.3)
    
    - **Claim:** Define $\Delta a_i = |a_i - a_c|$ and exclude $\Delta a_i = 0$ before taking logs.
    - **Checks:** definition consistency, domain/log validity
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $a_i$ and $a_c$ are semimajor axes in consistent units, Absolute value ensures $\Delta a_i \geq 0$
    - **Notes:** Excluding $\Delta a=0$ avoids $\log_{10}(0)$ undefined. Absolute value guarantees nonnegativity; additional exclusion of $\Delta a=0$ is logically consistent.

2.  ✔ **Log-variable definitions (P-a representation)** (Sec. 2.2.3, p.3)
    
    - **Claim:** Use $x=\log_{10}(\Delta a)$ and $y_P=\log_{10}(P)$.
    - **Checks:** domain/log validity, notation consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $\Delta a>0$ after filtering, $P>0$ (spin period), filtered for non-physical values
    - **Notes:** Analytically fine given stated filtering. Units in logs are not nondimensionalized (handled as a separate minor issue).

3.  ✔ **Composite log-variable definition ($\sqrt{P}/D$-a representation)** (Sec. 2.2.3, p.3)
    
    - **Claim:** Use $y_{\sqrt{P}/D} = \log_{10}(\sqrt{P}/D)$.
    - **Checks:** algebraic form, domain/log validity
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $P>0$, $D>0$ after filtering, $D$ is in a fixed unit (km) and $P$ in a fixed unit (hours)
    - **Notes:** Expression is well-defined for $P,D>0$. Algebraically, $y=\log_{10}(\sqrt{P}/D) = (1/2)\log_{10}(P) - \log_{10}(D)$, which may be useful to state explicitly.

4.  ⚠ **Boundary point construction via deciles + 5th percentile** (Sec. 2.3.1, p.3)
    
    - **Claim:** Divide $x$ into 10 equally populated bins and take the 5th percentile of $y$ in each bin to trace the lower boundary.
    - **Checks:** definition completeness, logical consistency
    - **Verdict:** UNCERTAIN; confidence: medium; impact: minor
    - **Assumptions/inputs:** Sufficient points per bin for percentiles, Percentile is computed consistently
    - **Notes:** The statistic for $x_{{\rm bin}, j}$ is not defined (midpoint/mean/median), which affects the regression inputs. The general idea is coherent but underspecified.

5.  ✔ **Linear boundary model** (Sec. 2.3.2, p.4)
    
    - **Claim:** Fit boundary points with $y = f x + c$ via OLS.
    - **Checks:** model/notation consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** OLS applied to the 10 boundary points, Line is intended to represent the lower envelope in $y$ given $x$
    - **Notes:** Model and parameter naming are consistent with later use in distance formula.

6.  ✔ **Perpendicular distance to fitted line** (Sec. 2.3.4, p.4)
    
    - **Claim:** Distance from $(x_i,y_i)$ to line $f\cdot x - y + c = 0$ is $d_i = |f x_i - y_i + c| / \sqrt{f^2 + 1}$.
    - **Checks:** algebra/geometry correctness
    - **Verdict:** PASS; confidence: high; impact: moderate
    - **Assumptions/inputs:** Line expressed as $A x + B y + C_0 = 0$ with $A=f$, $B=-1$, $C_0 = c$
    - **Notes:** Matches standard point-to-line distance: $|A x_0+B y_0+C_0|/\sqrt{A^2+B^2}$.

7.  ✔ **Filtering points ‘on or above’ the boundary** (Sec. 2.3.4, p.4)
    
    - **Claim:** Include only points with $y_i \geq f x_i + c$ when computing MSD.
    - **Checks:** inequality/constraint consistency
    - **Verdict:** PASS; confidence: medium; impact: moderate
    - **Assumptions/inputs:** The line represents a lower boundary in $y$, $y$ increases upward on plots
    - **Notes:** Condition matches ‘above the line’ given $y=fx+c$. However, if the fitted line is not truly a physical lower bound (e.g., due to negative slope interpretation issues elsewhere), the meaning becomes questionable; that is conceptual rather than algebraic.

8.  ⚠ **Consistency Metric definition** (Sec. 2.3.4, p.4)
    
    - **Claim:** Compute ${\rm MSD} = {\rm mean}(d_i^2)$ over filtered points and define $C = 1/{\rm MSD}$.
    - **Checks:** definition consistency, well-posedness
    - **Verdict:** UNCERTAIN; confidence: medium; impact: moderate
    - **Assumptions/inputs:** At least one filtered point exists, ${\rm MSD}>0$ unless points lie exactly on the line
    - **Notes:** Definition is algebraically consistent, but the paper does not specify what happens if the filtered set is empty or ${\rm MSD}=0$, which would make $C$ undefined or infinite.

9.  ✔ **Differential clarity ratio** (Sec. 2.4.2, p.4)
    
    - **Claim:** Define $\Delta C = C_{\sqrt{P}/D} / C_P$ and interpret $\Delta C > 1$ as improved clarity in the composite representation.
    - **Checks:** algebraic definition, domain constraints
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** $C_P \neq 0$ and both metrics are defined
    - **Notes:** Ratio definition is straightforward; requires $C_P>0$ in practice.

10.  ✔ **Rewrite of $\sqrt{P}/D$ in terms of $\omega$** (Sec. 3.2.2, p.7)
    
    - **Claim:** With $\omega=2\pi/P$ and $P\propto1/\omega$, $\sqrt{P}/D$ can be written as proportional to $1/(D\sqrt{\omega})$.
    - **Checks:** algebraic manipulation, log/proportionality handling
    - **Verdict:** PASS; confidence: high; impact: moderate
    - **Assumptions/inputs:** $\omega=2\pi/P$, Drop multiplicative constants inside the logarithm as additive intercept shifts
    - **Notes:** $\sqrt{P} = \sqrt{2\pi/\omega} = \sqrt{2\pi}/\sqrt{\omega}$, so $\sqrt{P}/D \propto 1/(D\sqrt{\omega})$; the omitted $\sqrt{2\pi}$ only adds a constant to $\log_{10}(\sqrt{P}/D)$.

11.  ✖ **Claim that $y$ is proportional to $\log_{10}(1/\dot{a})$** (Sec. 3.2.2, p.7–8; echoed in Conclusions, p.11)
    
    - **Claim:** Given $\dot{a}\propto\sqrt{\omega}/D$, $y=\log_{10}(\sqrt{P}/D)$ is directly proportional to $\log_{10}(1/\dot{a})$.
    - **Checks:** algebraic proportionality consistency
    - **Verdict:** FAIL; confidence: high; impact: critical
    - **Assumptions/inputs:** $\dot{a}\propto\sqrt{\omega}/D$ as stated in the text, $y=\log_{10}(\sqrt{P}/D)$
    - **Notes:** From $\dot{a}\propto\sqrt{\omega}/D$, $1/\dot{a} \propto D/\sqrt{\omega}$. But $\sqrt{P}/D \propto 1/(D\sqrt{\omega})$. These differ by a factor of $D^2$, so $y$ cannot represent $\log_{10}(1/\dot{a})$ under the stated $\dot{a}$ scaling (even up to an additive constant).

12.  ✖ **Expected sign of slope vs interpretation of ‘positive $f$’** (Sec. 2.3.3, p.4 vs Sec. 3.2.2, p.8)
    
    - **Claim:** Methods interpret larger positive $f$ as a more pronounced/physically aligned boundary, while Sec. 3.2.2 states the $\log_{10}(1/\dot{a})$ vs $\log_{10}(\Delta a)$ boundary should have negative slope.
    - **Checks:** cross-section consistency, sign analysis
    - **Verdict:** FAIL; confidence: high; impact: critical
    - **Assumptions/inputs:** $x=\log_{10}(\Delta a)$ increases with $\Delta a$, If $\Delta a$ increases with cumulative drift, it typically increases with $\dot{a}$ over fixed time
    - **Notes:** The paper simultaneously treats positive $f$ as the expected signature and also argues the physically motivated proxy should yield a negative slope. This is a direct internal contradiction unless axis definitions or proxy interpretation are changed.

13.  ✖ **Interpretation of slower rotation vs $\sqrt{P}/D$ monotonicity** (Sec. 2.3.3, p.4)
    
    - **Claim:** ‘slower rotation (or lower $\sqrt{P}/D$ values)’ correspond to confinement near the center.
    - **Checks:** monotonicity check, definition-consistency
    - **Verdict:** FAIL; confidence: high; impact: minor
    - **Assumptions/inputs:** Spin period $P$ inversely measures rotation rate, $D$ treated as fixed when discussing monotonicity with $P$
    - **Notes:** For fixed $D$, slower rotation means larger $P$, hence larger $\sqrt{P}/D$, not lower. The parenthetical appears inverted.

14.  ⚠ **Negative slopes labeled ‘physically inconsistent’ in $\log(P)$ plots** (Sec. 3.2.4, p.9)
    
    - **Claim:** A negative slope $f$ for the lower boundary in $\log_{10}(P)$ plots is ‘physically inconsistent’ with the expected Yarkovsky V-shape.
    - **Checks:** derivation completeness, internal justification
    - **Verdict:** UNCERTAIN; confidence: low; impact: moderate
    - **Assumptions/inputs:** Expected relation between $P$ and drift is not derived in the paper, Lower boundary is defined in $y$ ($P$) for given $x$ ($\Delta a$)
    - **Notes:** The paper does not provide a derivation linking the sign of $d(\log P)/d(\log \Delta a)$ to Yarkovsky physics. Without that missing step, it is not possible to verify the claim that negative $f$ is physically inconsistent for the $\log(P)$ representation.

### Limitations

- Audit performed only on the provided 12-page PDF text/images; there are no explicit numbered equations, and several physical scalings (e.g., $\dot{a}$ dependence on $D$ and $\omega$) are asserted without full derivations, limiting verifiability.
- This audit checks internal algebra/notation/logic only and does not assess whether any asserted Yarkovsky/YORP scalings are physically correct externally.
- Figures are referenced for slopes/metrics, but the audit does not validate plotted values or fits numerically; it only checks whether the stated analytic interpretations are self-consistent.


## Numerical results audit

This section audits **numerical/empirical** consistency: reported metrics, experimental design, baseline comparisons, statistical evidence, leakage risks, and reproducibility.

16 numeric checks were executed: 15 PASS and 1 FAIL. The only detected failure is a cross-section mismatch in the number of asteroid families analyzed (42 in Methods vs 35 in Results/Conclusions). Internal arithmetic and classification-threshold checks within the Results section (e.g., category totals summing to 35 and the six-fold increase claim) were consistent, and several example $\Delta C$ ratios computed from stated $C$-values aligned with captions/claims where comparable.

### Checked items

1.  ✔ **C001_table1_subsets_vs_total** (Page 3, Table 1)
    
    - **Claim:** Table 1 lists counts: total unique asteroid IDs loaded 810,437; assigned family 152,811; measured diameter 215,340; measured spin period 16,233; with assigned family, $D$, $P$, and semimajor axis 12,879.
    - **Checks:** subset_bounds
    - **Verdict:** PASS
    - **Notes:** All subset-bound constraints held (each subset $\leq$ total; and 12,879 $\leq$ each relevant subset count).

2.  ✖ **C002_family_count_consistency_42_vs_35** (Pages 2-4 (Methods) vs Pages 4-6 (Results) vs Page 11 (Conclusions))
    
    - **Claim:** Methods: analysis restricted to 42 asteroid families with at least 50 members (Table 1). Results/Conclusions: analysis encompassed 35 asteroid families with sufficient data.
    - **Checks:** cross_section_count_match
    - **Verdict:** FAIL
    - **Notes:** Counts are not identical (42 vs 35); discrepancy of 7 families requires reconciliation.

3.  ✔ **C003_results_class_counts_logP_sum_to_35** (Page 5, Section 3.1)
    
    - **Claim:** For $\log_{10}(P)$: 2 families 'Well-defined' ($C_P > 3.0$), 4 families 'Obscure' ($1.5 < C_P \leq 3.0$), 29 families 'Absent' ($C_P \leq 1.5$) out of 35 families.
    - **Checks:** parts_to_total
    - **Verdict:** PASS
    - **Notes:** $2 + 4 + 29 = 35$.

4.  ✔ **C004_results_class_counts_sqrtPoverD_sum_to_35** (Page 5, Section 3.1)
    
    - **Claim:** For $\log_{10}(\sqrt{P}/D)$: 12 families 'Well-defined' ($C_{\sqrt{P}/D} > 3.0$), 16 'Obscure', 7 'Absent' across 35 families.
    - **Checks:** parts_to_total
    - **Verdict:** PASS
    - **Notes:** $12 + 16 + 7 = 35$.

5.  ✔ **C005_six_fold_increase_claim** (Page 5, Section 3.1 and Page 11, Conclusions)
    
    - **Claim:** Claim: 'Twelve families' well-defined in $\log_{10}(\sqrt{P}/D)$ vs 'two families' in $\log_{10}(P)$, 'representing a six-fold increase'.
    - **Checks:** ratio_check
    - **Verdict:** PASS
    - **Notes:** $12 / 2 = 6$ matches the stated six-fold increase.

6.  ✔ **C006_deltaC_median_vs_twice_as_clear_wording** (Page 6, Section 3.1; Page 11, Conclusions; Page 1, Abstract)
    
    - **Claim:** Median $\Delta C$ reported as 2.22 and described as 'more than twice as clear on average'.
    - **Checks:** threshold_check
    - **Verdict:** PASS
    - **Notes:** $2.22 > 2.0$, so the 'more than twice' wording is numerically consistent with the reported median value.

7.  ✔ **C007_deltaC_greater_than_1_for_34_families_implies_1_not_greater** (Page 6, Section 3.1)
    
    - **Claim:** Across 35 families, $\Delta C$ was greater than 1 for 34 families.
    - **Checks:** complement_count
    - **Verdict:** PASS
    - **Notes:** Implied complement count: $35 - 34 = 1$ family with $\Delta C \leq 1$.

8.  ✔ **C008_deltaC_example_Seinajoki_from_fig1** (Page 5, Figure 1 caption)
    
    - **Claim:** Seinajoki: $C_P = 3.1$ ($\log(P)$); $C = 6.34$ ($\log(\sqrt{P}/D)$).
    - **Checks:** derived_ratio_check
    - **Verdict:** PASS
    - **Notes:** Computed $\Delta C = 6.34/3.1 \approx 2.05$; sanity check $\Delta C > 1$ passed (no reported $\Delta C$ to compare).

9.  ✔ **C009_deltaC_example_Massalia** (Page 5, Section 3.1 and Figure 2 caption)
    
    - **Claim:** Massalia improved from $C_P = 1.23$ to $C_{\sqrt{P}/D} = 3.55$.
    - **Checks:** derived_ratio_check
    - **Verdict:** PASS
    - **Notes:** Computed $\Delta C = 3.55/1.23 \approx 2.89$; threshold checks also passed ($3.55 > 3.0$ and $1.23 \leq 1.5$).

10.  ✔ **C010_deltaC_example_Ino** (Page 5, Section 3.1 and Figure 3 caption)
    
    - **Claim:** Ino improved from $C_P = 1.17$ to $C_{\sqrt{P}/D} = 4.21$.
    - **Checks:** derived_ratio_check
    - **Verdict:** PASS
    - **Notes:** Computed $\Delta C = 4.21/1.17 \approx 3.60$; threshold checks passed ($4.21 > 3.0$ and $1.17 \leq 1.5$).

11.  ✔ **C011_deltaC_example_Merxia** (Page 5, Section 3.1 and Figure 4 caption)
    
    - **Claim:** Merxia improved from $C_P = 1.27$ to $C_{\sqrt{P}/D} = 3.31$.
    - **Checks:** derived_ratio_check
    - **Verdict:** PASS
    - **Notes:** Computed $\Delta C = 3.31/1.27 \approx 2.61$; threshold checks passed ($3.31 > 3.0$ and $1.27 \leq 1.5$).

12.  ✔ **C012_deltaC_example_Hoffmeister** (Page 5, Section 3.1 and Figure 5 caption)
    
    - **Claim:** Hoffmeister transitioned from $C_P = 1.69$ (Obscure) to $C_{\sqrt{P}/D} = 3.79$ (Well-defined).
    - **Checks:** threshold_and_ratio_check
    - **Verdict:** PASS
    - **Notes:** Bin-membership checks passed: $1.5 < 1.69 \leq 3.0$ (Obscure) and $3.79 > 3.0$ (Well-defined); computed $\Delta C \approx 2.24 > 1$.

13.  ✔ **C013_classification_boundary_checks_on_examples** (Pages 5-10, multiple figure captions (e.g., Figures 6-21))
    
    - **Claim:** Examples labeled 'Absent' or 'Obscure' should match numeric criteria: Absent if $C \leq 1.5$; Obscure if $1.5 < C \leq 3.0$; Well-defined if $C > 3.0$.
    - **Checks:** classification_rule_verification
    - **Verdict:** PASS
    - **Notes:** Applied the stated thresholds to provided examples (Hansa, Flora, Themis); all expected labels matched computed classifications.

14.  ✔ **C014_deltaC_old_families_examples** (Page 9, Section 3.3)
    
    - **Claim:** Themis (2.5 Gyr) $\Delta C = 1.28$; Alauda (3.5 Gyr) $\Delta C = 1.27$.
    - **Checks:** threshold_check
    - **Verdict:** PASS
    - **Notes:** Both example values satisfy $\Delta C > 1$.

15.  ✔ **C015_deltaC_young_families_examples** (Page 10, Section 3.3)
    
    - **Claim:** Massalia (0.3 Gyr) and Juno (0.5 Gyr) exhibited high $\Delta C$ values (2.89 and 2.78).
    - **Checks:** threshold_check
    - **Verdict:** PASS
    - **Notes:** Both claimed values exceed 1. (The separate rounding-consistency cross-check for Massalia is listed as unverified due to missing execution output for that sub-comparison.)

16.  ✔ **C016_veritas_deltaC_from_reported_C_values** (Page 10, Section 3.3)
    
    - **Claim:** Veritas: $C_P = 3.17$ and $C_{\sqrt{P}/D} = 5.43$, with reported $\Delta C = 1.71$.
    - **Checks:** derived_ratio_check
    - **Verdict:** PASS
    - **Notes:** Computed $\Delta C = 5.43/3.17 \approx 1.7129$, consistent with reported 1.71 within the stated $\pm0.01$ tolerance.

### Limitations

- Only the provided PDF text was available; the referenced augmented table of per-family metrics is not included, preventing recomputation of distributional summaries (e.g., median $\Delta C$) and many cross-family checks.
- No underlying CSV data or per-family member lists are present in the PDF, so any checks requiring recalculating $C$, $f$, binning, percentiles, or regression outputs cannot be performed.
- Figures are treated as non-extractable for numeric verification beyond their caption text; no plot-pixel/value extraction is used.
