## 3. Analysis of Ethical Issues Using the SE Code of Ethics

### 3.1 Method and Comparison Baseline

We audited `https://www.courtsite.my` between 29 November and 3 December 2026 in clean incognito sessions of a Chromium-based browser (version 158.0.8127.92). We compared logged-out use with use through a registered account, inspected cookies and network traffic in DevTools, walked through registration and checkout, and read the Terms of Use and Privacy Policy clause by clause. Screenshots are in Appendix A (Figures A1–A7). To judge whether Courtsite's choices are industry norms or avoidable, we compared them with Playtomic, an international sports-booking platform, using its published help pages (Table 3.1).

**Table 3.1: Courtsite compared with Playtomic**

| Dimension | Courtsite | Playtomic |
| :--- | :--- | :--- |
| **Cancellation and refunds** | No refund or cancellation once a booking is confirmed, stated at checkout (Figure A6); rescheduling set by each venue (Figures A6–A7); refunds only for a "technical glitch" (ToS Cl. 5) | Users can cancel in the app within each club's cancellation window and are refunded to their payment method or club wallet (Playtomic, 2026a, 2026b) |
| **Venue information and support** | Venue policies and amenities on each venue page (Figure A7); email and WhatsApp support (Figure A4); all facility warranties and injury liability disclaimed (ToS Cl. 11, 13) | Venue policies shown before booking; Customer Care escalation forms (Playtomic, 2026a) |
| **Consent and terms** | Clicking "Sign Up" accepts both the Terms and the Privacy Policy, with no checkbox (Figure A2); terms take effect once posted (ToS Cl. 1) | Not tested |

---

### 3.2 Issue 1: Bundled Consent and Tracking Before Consent

* **Claim:** Courtsite **diverges from** Clauses **1.06** (avoid deception in public statements) and **3.12** (respect the privacy of those affected) by calling personal data "optional" while making booking depend on accepting bundled processing, including marketing (ACM, 1999).
* **Evidence:** Privacy Policy Clause 5 calls providing personal data "optional", but says that refusing consent to the Clause 3 purposes, which bundle payment processing with "direct marketing", "benchmarking" and "statistical purposes", "will" stop Courtsite providing its services. Clause 6 applies the same penalty to users who later limit processing (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5, 6). Our walkthrough found the same in practice (Table 3.2). Logged-out users can browse venues, but checkout requires an account (Figure A1). Clicking "Sign Up" counts as accepting both the Terms and the Privacy Policy, with no checkbox and no separate marketing opt-out (Figure A2), and the profile then requires a name and phone number (Figure A3). These screenshots answer the three questions our Part 1 proposal left open: which fields are mandatory, whether a marketing opt-out exists, and whether consent is a checkbox or implied by use.

**Table 3.2: Logged-out versus registered use**

| Stage | Logged out | Registered | Gap observed |
| :--- | :--- | :--- | :--- |
| **Browsing venues** | Venue details, photos and slots load without personal data `[Insert Figure 1A]` | Same, plus booking history | DevTools recorded analytics requests and tracking cookies (e.g. `_ga`) on first load, before any consent prompt `[Insert Figure 2]` |
| **Checkout** | Blocked by a login prompt (Figure A1) | Proceeds to payment | "Optional" data is required for the platform's core purpose |
| **Registration** | Required fields block submission (Figure A3) | Name, email and phone required; clicking "Sign Up" accepts both policies (Figures A2–A3) | No way to give booking data while declining marketing |

* **Reasoning:** Booking a court, Courtsite's core purpose, cannot be done without also accepting marketing, so calling the data "optional" is misleading under Clause 1.06. Solove (2013) argues that notice-and-consent breaks down when terms are take-it-or-leave-it, and Obar and Oeldorf-Hirsch (2020) show how little a click of acceptance means: 98% of participants joining a fictitious social network missed clauses sharing their data with the NSA. HCI research treats bundled opt-ins and tracking before consent as dark patterns that produce compliance rather than informed choice (Gray et al., 2018; Nouwens et al., 2020). Clause 3.12 asks engineers to build privacy into the design, for example with a separate marketing choice, rather than rely on one blanket acceptance.
* **Counterpoint:** Courtsite **partially meets** these clauses. It publishes its Privacy Policy in English and Bahasa Melayu, promises not to "sell, rent or trade" personal data, and lets visitors see prices and availability without an account (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 4, 6). The sign-up form also says phone numbers stay private and will not appear on profiles (Figure A3). Clause 4 still allows them to be shared with service providers and partners, so "private" here means hidden from other users rather than never shared.

---

### 3.3 Issue 2: Third-Party Data and Over-Collection

* **Claim:** Courtsite **diverges from** Clauses **3.12** and **3.13** (use only accurate data obtained lawfully and ethically, and only as authorised) by reserving open-ended data categories and assuming consent for people who never use the platform (ACM, 1999).
* **Evidence:** Privacy Policy Clause 1 permits collecting "name, gender, date of birth, photographs or other images", booking histories and "any such information as we deem necessary or appropriate from time to time". When a user supplies someone else's data, Courtsite "shall assume, without independent verification, that you have obtained such individual's consent". Clause 4 allows transfers to overseas vendors, affiliates and marketing partners without naming recipients, countries or safeguards (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 1, 4). Our walkthrough found no verification step or privacy notice for accompanying players `[Insert Figure 3]`.
* **Reasoning:** Clause 3.12 covers "those who will be affected by that software", which includes teammates and minors without accounts. Shifting consent onto casual organisers through a legal assumption conflicts with Clause 3.13, because the system processes data without checking that its use is authorised. The catch-all clause also permits far more than a booking needs, which sits poorly with data minimisation and with the *Personal Data Protection (Amendment) Act 2024* (Act A1727). Cross-border transfer, Issue 4 in our Part 1 proposal, is a known weak point for this kind of app: Guo and Chen (2026) audited 286 sports and health apps in China and found it was the least well-disclosed area of their privacy policies.
* **Counterpoint:** In practice Courtsite collects less than its policy allows. Gender, date of birth and postcode are optional (Figure A3), so on data minimisation it **partially meets** Clause 3.12. It also **partially meets** Clause 3.14 by asking users to report inaccurate data (Courtsite Web Solutions Sdn. Bhd., 2024a, Clause 2). Requiring every teammate to register would add friction, but headcount-only bookings or opt-in invite links would protect non-users without slowing booking down.

---

### 3.4 Issue 3: Financial Risk Placed on Users

* **Claim:** Courtsite **diverges from** Clauses **1.02** (moderate the interests of all parties with the public good) and **1.03** (software should not diminish quality of life), and **partially meets** Clause **1.06**, by placing almost all financial risk on users while leaving its one refund exception unclear (ACM, 1999).
* **Evidence:**
  1. **An unclear refund exception.** Terms Clause 5 makes fees non-refundable "except in circumstances where there is an occurrence of a technical glitch at no fault of the User", but Clause 12 disclaims liability for "limitations, delays and other problems inherent in the use of Internet and electronic communications" (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12). The Terms do not say whether a payment that fails to confirm, or a dropped connection, counts as a "glitch", and users cannot see the transaction records needed to prove one.
  2. **Intermediary framing.** Clauses 1 and 5 describe Courtsite's role as "merely to link" users and say it "does not own, sell or resell" bookings, yet Courtsite runs the payment flow, collects fees upfront and applies the no-refund rule across venues (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 5).
  3. **Few controls after payment.** Checkout states that there is "no refund or cancellation allowed after booking is confirmed" (Figure A6). Rescheduling is set by each venue; the venue policies we examined required 48 hours' or three days' notice (Figures A6–A7). After booking, we found no self-service cancellation or way to dispute a failed payment `[Insert Figure 4]`, and Courtsite's help pages state that even the billing name on an invoice cannot be changed once payment is made (Figure A5). Playtomic, by contrast, lets users cancel in the app within each club's window and refunds them automatically (Playtomic, 2026a, 2026b).
* **Reasoning:** Mathur et al. (2019) and Gray et al. (2018) describe *obstruction*, where paying is easy but leaving or disputing is hard, as a dark pattern. Luguri and Strahilevitz (2021) show such patterns work: mild dark patterns more than doubled sign-ups to a dubious service without provoking backlash, and less-educated users were the most susceptible. The users least able to read the gap between Clauses 5 and 12 are therefore the most likely to lose money to it. An unclear exception with no dispute route harms users' welfare (Clause 1.03) and favours the platform's cost savings over fairness (Clause 1.02) (Radin, 2013).
* **Counterpoint:** Courtsite **partially meets** Clause 1.06, because the no-refund rule is shown plainly before payment rather than hidden in the Terms (Figure A6). Upfront payment also protects venues from no-shows, and Clause 13 caps claims at the fees paid rather than excluding recovery entirely (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 13). Even so, Playtomic shows that venue revenue can be protected through club-set cancellation windows without leaving users with no route when a payment fails.

---

### 3.5 Issue 4: The Gap Between Venue Promotion and Safety Responsibility

* **Claim:** Courtsite **diverges from** Clauses **1.03** and **1.04** (disclose actual or potential danger to users or the public) by presenting venues as places to book with confidence while disclaiming all responsibility for their safety (ACM, 1999).
* **Evidence:** Venue pages show photos, addresses, court counts, amenities and venue policies (Figure A7). The policies cover refunds, rescheduling and theft, but the pages we examined gave no safety standards, inspection criteria or known hazards. Terms Clause 11 disclaims any warranty "in respect of the sports facilities operated and managed by the Partner Centres" and says users "bear all risk" with "no recourse to Courtsite". Clause 13 excludes liability for "any loss, damage or injury" to the user "or to any person for whom you have made the Booking for", and Clause 6 sends complaints to the venue (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 6, 11, 13). Support is available by email and by WhatsApp from 9am to 10pm (Figure A4), but we found no dedicated way to report an unsafe facility, and our enquiry to the legal team received no reply (Appendix B).
* **Reasoning:** This is what Nissenbaum (1996) calls the problem of "many hands": when an outcome depends on several parties, each can point to the others and accountability disappears. Clauses 6, 11 and 13 formalise that pattern by sending every complaint and injury claim to the venue. A platform that curates listings, standardises booking and takes payment invites users to expect some care over venue quality, and Filatova-Bilous (2021) argues that platforms with this much control should not escape all duty of care once alerted to unsafe suppliers. Without a hazard-reporting route, a problem one player notices stays invisible to the next group booking that court, which undermines Clause 1.04. Extending the injury waiver to teammates and minors who never accepted the Terms (Clause 13) also conflicts with Clause 1.03.
* **Counterpoint:** Courtsite does not own or inspect the independent halls it lists, and holding a small software company strictly liable for a broken floodlight could make the platform unviable. It **partially meets** these clauses by showing venue policies and amenities, offering general support channels and keeping slot information current (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 11; Figures A4, A7). Helberger, Pierson and Poell (2018) argue for cooperative responsibility, in which platforms, users and public institutions share responsibility according to their role and capacity. Applied here, Courtsite need not guarantee every court, but it can give users and venues the tools to carry their share, such as hazard reports and safety information on venue pages.

---

### 3.6 Issue 5: Unilateral Terms Changes, Termination and Digital Exclusion

* **Claim:** Courtsite **diverges from** Clauses **1.06** and **1.07** (consider economic disadvantage and other factors that limit access) through silent changes to its terms, termination without compensation, unequal notice rules and cashless-only booking (ACM, 1999).
* **Evidence:** Terms Clause 1 lets Courtsite amend the Agreement "at any time", effective once posted, and says continued use "whether or not reviewed by you, shall constitute your agreement". Clause 21 allows Courtsite "at any time, without notice" to suspend or terminate accounts "for any reason", adding that it "shall not be required to compensate you". Under Clause 14, Courtsite's emails to users count as received after one hour, while users must write to Courtsite by registered post (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 14, 21). The Terms and Privacy pages show only "(Updated August 2024)", with no version history, change banner or request to re-accept `[Insert Figure 6]`, and checkout offered only cashless payment.
* **Reasoning:** First, users do not read terms: Bakos, Marotta-Wurgler and Trossen (2014) found that only one or two in every 1,000 software shoppers opened the licence agreement. Expecting users to re-check a legal page before every booking turns "agreement" into a legal fiction (Radin, 2013). Second, because changes are not announced, a user who paid under earlier terms can become bound by stricter ones simply by logging in to view their booking. Third, combining silent changes (Clause 1), uncompensated termination (Clause 21) and unequal notice (Clause 14) removes basic procedural fairness, against Clause 1.06. Cashless-only booking also leaves out older and unbanked residents, against Clause 1.07.
* **Counterpoint:** Courtsite **partially meets** its operational duties: Clause 21 reserves maintenance windows for security fixes, and the 18+ account rule matches Malaysian contract capacity (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 3, 21). But routine maintenance does not require silent contract changes, registered-post hurdles or forfeiting prepaid bookings.

### 3.7 Summary of SE Code Assessment

**Table 3.3: Summary of SE Code verdicts**

| Issue | Clauses | Verdict | Key finding |
| :--- | :--- | :--- | :--- |
| **1. Bundled consent** | 1.06, 3.12 | **Diverges**; partially meets (bilingual notice, browsing without an account) | Checkout requires an account; sign-up accepts both policies with no marketing opt-out (Figures A1–A3); tracking before consent `[Insert Figure 2]` |
| **2. Third-party data** | 3.12, 3.13, 3.14 | **Diverges**; partially meets 3.12 (optional demographic fields) and 3.14 | Consent assumed for teammates and minors; policy permits broad data, but demographic fields are optional (Figure A3) |
| **3. Financial risk** | 1.02, 1.03, 1.06 | **Diverges** on 1.02 and 1.03; **partially meets** 1.06 | No-refund rule shown at checkout (Figure A6), but the "technical glitch" exception is unclear and there is no dispute route |
| **4. Safety gap** | 1.03, 1.04 | **Diverges**; partially meets (venue policies, support channels) | Venue pages show policies but no safety information (Figure A7); injury liability fully disclaimed; no hazard reporting |
| **5. Terms changes and exclusion** | 1.06, 1.07 | **Diverges**; partially meets (maintenance, 18+ rule) | No version history or change notice; uncompensated termination; one-hour email versus registered post; cashless only |

## References

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Bakos, Y., Marotta-Wurgler, F., & Trossen, D. R. (2014). Does anyone read the fine print? Consumer attention to standard-form contracts. *The Journal of Legal Studies*, *43*(1), 1–35. https://doi.org/10.1086/674424

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Filatova-Bilous, N. (2021). Once again platform liability: On the edge of the 'Uber' and 'Airbnb' cases. *Internet Policy Review*, *10*(2), 1–26. https://doi.org/10.14763/2021.2.1559

Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The dark (patterns) side of UX design. In *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems* (Paper 534, pp. 1–14). ACM. https://doi.org/10.1145/3173574.3174108

Guo, R., & Chen, F. (2026). Privacy policy compliance of mobile sports and health apps in China: Scale development, data analysis, and prospects for regulatory reform. *JMIR mHealth and uHealth*, *14*, e73651. https://doi.org/10.2196/73651

Helberger, N., Pierson, J., & Poell, T. (2018). Governing online platforms: From contested to cooperative responsibility. *The Information Society*, *34*(1), 1–14. https://doi.org/10.1080/01972243.2017.1391913

Luguri, J., & Strahilevitz, L. J. (2021). Shining a light on dark patterns. *Journal of Legal Analysis*, *13*(1), 43–109. https://doi.org/10.1093/jla/laaa006

Mathur, A., Acar, G., Friedman, M. J., Lucherini, E., Mayer, J., Chetty, M., & Narayanan, A. (2019). Dark patterns at scale: Findings from a crawl of 11K shopping websites. *Proceedings of the ACM on Human-Computer Interaction*, *3*(CSCW), Article 81, 1–32. https://doi.org/10.1145/3359183

Nissenbaum, H. (1996). Accountability in a computerized society. *Science and Engineering Ethics*, *2*(1), 25–42.

Nouwens, M., Liccardi, I., Veale, M., Karger, D., & Kagal, L. (2020). Dark patterns after the GDPR: Scraping consent pop-ups and demonstrating their influence. In *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems* (pp. 1–13). ACM. https://doi.org/10.1145/3313831.3376321

Obar, J. A., & Oeldorf-Hirsch, A. (2020). The biggest lie on the internet: Ignoring the privacy policies and terms of service policies of social networking services. *Information, Communication & Society*, *23*(1), 128–147.

Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727.

Playtomic. (2026a). *How to cancel a reservation*. Playtomic Help. https://playerhelp.playtomic.com/hc/en-gb/articles/19832121593873-How-to-cancel-a-reservation

Playtomic. (2026b). *Refunds and when you will receive your money*. Playtomic Help. https://playerhelp.playtomic.com/hc/en-gb/articles/19832175736593-Refunds-and-when-you-will-receive-your-money

Radin, M. J. (2013). *Boilerplate: The fine print, vanishing rights, and the rule of law*. Princeton University Press.

Solove, D. J. (2013). Privacy self-management and the consent dilemma. *Harvard Law Review*, *126*(7), 1880–1903.
