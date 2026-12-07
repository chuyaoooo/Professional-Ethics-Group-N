## 4. Application of Selected Ethical Theories

### 4.1 Why the SE Code Alone Is Insufficient

While the ACM/IEEE-CS SE Code identifies clear implementation flaws—such as pre-consent analytics and bundled sign-up consent (Clause 3.12)—it cannot resolve Courtsite's central structural dilemma: **balancing venue revenue protection and low-cost intermediation against asymmetric financial risk, unannounced contract changes, and the safety responsibility gap** (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 5, 6, 11–13, 21). The Code reaches its limits for three reasons:

1. **Clauses in Tension:** Principle 1 (Clauses 1.02–1.04) requires engineers to safeguard user welfare, disclose safety dangers, and moderate stakeholder interests with the public good (ACM, 1999). Yet Principle 2 (**Clause 2.09**) directs engineers not to promote interests adverse to their employer or client unless a higher ethical concern is clearly compromised (ACM, 1999). Because Partner Centres are paying clients whose margins rely on preventing no-shows—and Courtsite cannot physically inspect every hall daily—the Code provides no formula for weighing small-venue viability against user losses or facility-safety exposure.
2. **Governance Outside Engineering Control:** Blanket injury waivers (Clause 13), refund exclusions (Clause 5), and uncompensated termination clauses (Clause 21) are drafted by management and lawyers rather than developers. Although Clause 2.07 instructs engineers to report significant concerns (ACM, 1999), the Code cannot determine when legally valid risk-shifting terms become morally unacceptable.
3. **Empirical Limits of Codes:** McNamara et al. (2018) found that referencing the ACM Code produced no statistically significant change in developers' ethical decisions under organisational pressure. Resolving this dilemma therefore requires applying two normative frameworks—**Kantian Deontology** and **Rule Utilitarianism**—directly to our Courtsite evidence.

### 4.2 Kantian Deontological Analysis

Kant's **Formula of Humanity** requires treating rational persons always as ends in themselves and never merely as means, while the **Formula of Universal Law** tests whether an action's underlying maxim can consistently be universalised (Kant, 1785/1998). Applied to our empirical findings, Deontology rejects three core Courtsite practices:

* **Undermining Informed Autonomy:** Valid contractual duties presuppose transparent, mutual consent. Although checkout displays the no-refund rule plainly before payment (Figure A6), Courtsite undermines genuine autonomy by pairing an undefined "technical glitch" remedy (Clause 5) with a broad internet-delay exclusion (Clause 12), binding users to silent amendments "whether or not reviewed by you" (Clause 1), and denying booking access unless users accept marketing (Figures A1–A2; Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5; 2024b, Clauses 1, 5, 12). Using dark patterns or retroactive policy changes treats players as revenue instruments rather than autonomous agents (Gray et al., 2018; Radin, 2013).
* **Unconsented Third-Party Waivers and Safety Disclaimers:** Disclaiming all facility warranties (Clause 11) and excluding injury liability for non-signing teammates and minors (Clause 13) while offering no safety disclosure or hazard-reporting channel (Figure A7) fails universalisation. If every booking intermediary collected payment while waiving third parties' safety recourse and providing no way to flag hazards, trust in mediated recreational spaces would break down (Nissenbaum, 1996).
* **Instrumentalising Front-Desk Staff:** Directing all post-booking disputes to venues (Clause 6) forces receptionists—who cannot view or reverse Courtsite's payment gateway—to absorb customer conflict purely to shield Courtsite's support costs.

Deontology therefore sets firm moral boundaries: silent terms edits, uncompensated termination (Clause 21), illusory refund remedies, and third-party injury waivers are **categorically impermissible**, regardless of commercial savings.

### 4.3 Utilitarian Analysis (Act vs. Rule Utilitarianism)

Utilitarianism assesses practices by their net well-being across *all* affected stakeholders (Mill, 1861/2001). Applying it to Courtsite exposes a sharp split between short-term **Act Utilitarianism** and long-term **Rule Utilitarianism**:

* **Short-Term Utility Gains:** Upfront digital payment and firm cancellation limits (Clause 5; Figure A6) curb last-minute no-shows, helping independent Malaysian venues maintain predictable revenue and affordable court access while keeping Courtsite's operating overhead low without physical venue inspections. Narrowly viewed, shifting cancellation risk onto individual users can appear efficient.
* **Long-Term Aggregate Disutility:** Evaluated as standing system rules, however, Courtsite's current design produces avoidable net harm:
  1. *Financial Loss and Support Friction:* Leaving the Clause 5/12 gap unresolved with no post-booking dispute tool (Figure A5) causes acute financial loss when payments fail and generates recurring conflict for venue staff (Clause 6).
  2. *Preventable Physical Harm:* Without hazard reporting or safety disclosures on venue pages (Figure A7), an unsafe floor or lighting defect encountered by one group stays invisible to incoming players—multiplying preventable injuries whose medical and human costs far exceed the modest engineering cost of adding cooperative safety tools (Helberger et al., 2018).
  3. *Erosion of Ecosystem Trust:* As documented in wider platform-liability research (Filatova-Bilous, 2021), persistent dark patterns and uncompensated termination (Clause 21) undermine long-term trust, pushing players and reputable venues back toward informal booking channels and forfeiting the convenience digital booking created.

Rule Utilitarianism therefore **accepts proportionate, venue-configured cancellation windows** (as seen in Playtomic, 2026a, 2026b) to deter no-shows, yet **condemns** zero-recourse failed payments, silent policy edits, uncompensated termination, and absent hazard reporting because their cumulative harms outweigh narrow cost savings.

### 4.4 Comparative Synthesis of Ethical Conclusions

**Table 4.1: Comparison of Kantian Deontology and Rule Utilitarianism**

| Core Courtsite Dilemma | Kantian Deontology Verdict | Rule Utilitarianism Verdict | Comparative Insight |
| :--- | :--- | :--- | :--- |
| **Silent Terms Changes (Cl. 1) & Uncompensated Termination (Cl. 21)** | **Strictly Impermissible:** Violates rational autonomy, contractual reciprocity, and universalisation. | **Impermissible:** Erodes platform trust and creates user insecurity for minimal administrative savings. | **Convergence:** Both theories require advance notice, version histories, and refunds on non-fraud termination. |
| **Safety Responsibility Gap (Cl. 11, 13 & No Hazard Reporting; Fig. A7)** | **Impermissible:** Waives injury recourse for non-signing teammates and minors without consent or disclosure. | **Impermissible:** Leaving hazards unreported causes preventable injuries whose harm outweighs lightweight reporting costs. | **Convergence:** Without owning venues, Courtsite should adopt cooperative safety reporting and remove third-party waivers. |
| **Non-Refundable Checkout & Ambiguous "Glitch" Rule (Cl. 5, 6, 12; Fig. A6)** | **Impermissible as Formulated:** Even with upfront checkout notice (Fig. A6), the Cl. 5/12 trap and absent dispute UI deny a promised remedy and instrumentalise venue staff. | **Conditionally Permissible (If Tiered):** Venue-set non-refundable windows protect local halls from no-shows, provided failed payments auto-refund and early cancellation tiers exist (Playtomic, 2026a, 2026b). | **Productive Divergence:** Deontology forbids misleading exceptions and unrefunded payment failures; Rule Utilitarianism guides proportionate cancellation windows inside those limits. |

##Reference

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Filatova-Bilous, N. (2021). Once again platform liability: On the edge of the 'Uber' and 'Airbnb' cases. *Internet Policy Review*, *10*(2), 1–26. https://doi.org/10.14763/2021.2.1559

Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The dark (patterns) side of UX design. In *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems* (Paper 534, pp. 1–14). ACM. https://doi.org/10.1145/3173574.3174108

Kant, I. (1998). *Groundwork of the metaphysics of morals* (M. Gregor, Trans.). Cambridge University Press. (Original work published 1785)

McNamara, A., Smith, J., & Murphy-Hill, E. (2018). Does ACM's code of ethics change ethical decision making in software development? In *Proceedings of the 2018 26th ACM Joint Meeting on European Software Engineering Conference and Symposium on the Foundations of Software Engineering* (pp. 729–733). ACM. https://doi.org/10.1145/3236024.3264833

Mill, J. S. (2001). *Utilitarianism* (G. Sher, Ed.; 2nd ed.). Hackett Publishing Company. (Original work published 1861)

Radin, M. J. (2013). *Boilerplate: The fine print, vanishing rights, and the rule of law*. Princeton University Press.
