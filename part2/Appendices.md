# Appendices

## Appendix A – Courtsite Registration, Checkout, and Policy Investigation

**Figure A1.** Registration requirement before booking (captured 3 December 2026).  
An unauthenticated user attempting to proceed with a booking is prompted to create an account or sign in, showing that browsing works without registration while booking requires an account.

![Figure A1 – Registration prompt](figures/A1_registration_prompt.png)

**Figure A2.** Sign-up process and agreement to platform policies (captured 3 December 2026).  
The sign-up page links account creation with agreement to Courtsite's Terms of Use and Privacy Policy without a separate consent checkbox or marketing opt-out, alongside Google and Facebook login options.

![Figure A2 – Sign-up process](figures/A2_signup_policy.png)

**Figure A3.** Profile completion and personal information requirements (captured 3 December 2026).  
Profile setup requires a name and telephone number, while date of birth, gender, and postcode are optional. The interface states telephone numbers will not appear publicly and postcodes are used to suggest nearby venues.

![Figure A3 – Profile setup](figures/A3_profile_setup.png)

**Figure A4.** Customer support channels (captured 3 December 2026).  
The help page offers email support (replies within one working day), a business partnerships contact, and WhatsApp live chat daily from 9:00 am to 10:00 pm.

![Figure A4 – Customer support channels](figures/A4_customer_support.png)

**Figure A5.** Inability to revise billing name after booking (captured 3 December 2026).  
Courtsite's help documentation confirms that users cannot change the billing name after completing payment, illustrating limited post-booking payment controls.

![Figure A5 – Inability to revise billing name after booking](figures/A5_billing_name.png)

**Figure A6.** Cancellation and refund restrictions disclosed before payment (captured 3 December 2026).  
Checkout communicates the no-refund and no-cancellation restriction before users confirm payment, providing advance notice prior to commitment.

![Figure A6 – Cancellation and refund restrictions disclosed before payment](figures/A6_cancellation_refund.png)

**Figure A7.** Venue-specific court policies and available safety information (captured 3 December 2026).  
Venue pages display facility amenities and house rules covering refunds, rescheduling, and theft, but did not list safety standards, inspection criteria, or known hazards during our audit.

![Figure A7 – Venue-specific court policies and available safety information](figures/A7_venue_policies.png)

**Figure A8.** Venue information can be accessed by the user before login. (Taken in incognito mode)

![Figure A8 – Venue Loading](figures/A8_venue_loading.png)

Figure A9. Cloudflare Real User Monitoring script (`beacon.min.js`) loaded during logged-out browsing (captured 9 December 2026)

The screenshot shows Chromium DevTools Network traffic in a clean incognito session filtered by `beacon`. The `beacon.min.js` script loads with status 200 on initial page load before any user interaction or visitor notice.

![Figure A9 – Cloudflare beacon script in DevTools](figures/A9_devtools_beacon.png)

Figure A10. Sentry telemetry requests fired during logged-out browsing (captured 9 December 2026)

The screenshot shows Chromium DevTools Network traffic in the same clean incognito session filtered by `sentry`. Seven `envelope` fetch requests return status 200, transmitting client diagnostics to Sentry on first load without visitor disclosure.

![Figure A10 – Sentry telemetry requests in DevTools](figures/A10_devtools_sentry.png)

## Appendix B – Correspondence with Courtsite Legal Team (20 October 2026)

This enquiry was first reported in our Part 1 proposal.

![Figure B1 – Enquiry email sent to Courtsite's legal team on 20 October 2026](figures/B1_legal_enquiry.png)

The enquiry asked six questions:

1. **Sign-up data:** Which details listed in the Privacy Policy are required to create an account, and which are optional.
2. **Retention:** How long account and booking records are kept, and what happens to them after a deletion request.
3. **Sharing and storage:** Which categories of third parties receive user data, and in which countries data is stored.
4. **Requests:** How long access, correction, or deletion requests normally take, and whether a Data Protection Officer or portability process exists.
5. **CCTV at automated centres:** Who operates it, how long footage is kept, and which notice covers it.
6. **Refunds:** What counts as a "technical glitch" under Clause 5 of the Terms of Use, and how a user can report one.

A reply was requested by 28 October 2026. No response had been received as of 7 December 2026.
