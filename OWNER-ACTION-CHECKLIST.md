# Owner action checklist: fixes outside the websites

These problems came out of the customer walkthrough on 2026-11-12. They can't be fixed in website code; they need changes in the intake/checkout platform admin (start.evevolutionwellness.com), Google Ads, or your domain DNS.

## 1. Google Ads: turn off Search Partners (biggest money leak)
Lovable analytics for Nov 4–11: 580 visits, **421 from ads, 308 of them from `syndicatedsearch.goog`**, which is Google's Search Partner network. Visitors averaged 1.27 pages per visit. Search Partner traffic is often low-intent or automated.
- Google Ads → each campaign → Settings → Networks → **uncheck "Include Google search partners"**. Also uncheck "Display Network" if it's on.
- Check that the conversion action fires on the intake platform's order-complete page, not on a page view.

## 2. Intake platform admin (start.evevolutionwellness.com)
The intake and checkout run on a separate platform (hosted on Azure), not on Lovable.
1. **Make the intro price text match checkout.** The first questionnaire screen says *Tirzepatide Starter $269/month or $699 for 3 months; Semaglutide $199/month or $499*. Checkout charges **$249/month or $710 for 3 months** for tirzepatide. The website now shows **from $159 (semaglutide) / $249 (tirzepatide)**. Update the intro text so all three agree.
2. **Default the billing cadence to Monthly.** Checkout currently opens on "3-month — Amount authorized today $710."
3. **Fix the checkout footer.** It reads "SSL ENCRYPTED · ONE-TIME PAYMENT · SHIPS AT ONCE" on the 3-month plan. That contradicts the subscription and the "only charged if a provider approves" banner. Change it to something like "SSL encrypted · Charged only if a provider approves."
4. **Explain the "Monthly" wording.** It says "Billed $249 every 28 days, 3 payments ($747 total)." If monthly is a 3-month commitment, say so plainly. If it isn't, remove "3 payments."
5. **Remove the internal note from the catalog.** The Compounded Tirzepatide card says "filled by Vios for Ohio and North Dakota."
6. **Reconsider the lab panel wording.** "$189 … billed when you submit your answers, even if a provider doesn't prescribe" scares buyers. Either bill it only on approval or make it clearly optional with softer wording.
7. **Ask the vendor for a women's intimacy (libido/desire) questionnaire.** Today Eve's Secrets has to use the HRT intake because the only sexual-health form is for erectile dysfunction. The website now tells customers this up front.
8. **Delete test records** named "Audit TestDoNotTreat" (info@evevolutionhealth.com, (713) 555-0147). They are unpaid partial submissions from the walkthrough.

### Re-check on 2026-11-13 (phone walkthrough)
Already fixed in the intake platform: tirzepatide intro price ($249 / $710), checkout now opens on Monthly, and the "ONE-TIME PAYMENT · SHIPS AT ONCE" label is gone. Still open:
1. **Semaglutide intro price is wrong.** The first intake screen says *$199 billed monthly OR $499 for 3 months*. Checkout charges **$159/month or $453 for 3 months**, which matches the website. Change the intro to $159 / $453. Right now it overstates your price by $40 before people even start.
2. **"Not sure, I'd like my provider to recommend" defaults checkout to tirzepatide at $249**, the most expensive option. Default it to semaglutide at $159 (your advertised "from" price), or show both with the clinician choosing.
3. **The intro price screen adds a tap** ("Start my assessment") before the first question. Consider showing the price box above question 1 instead.
4. **"Billed $159 every 28 days, 3 payments ($477 total). Pause anytime."** Say plainly whether Monthly is a 3-month commitment. "Every 28 days" also means 13 charges a year, not 12.

### Re-check on 2026-12-11 (phone walkthrough, stopped before payment)
Fixed since November: semaglutide intro price now matches checkout ($189 every 28 days for 3 payments, or $539 for 3 months; tirzepatide $299 / $849), and checkout opens on Monthly.

Note: checkout uses the **live** Stripe account (`pk_live_…`). There is no test mode on the real flow, so a full test purchase needs a staging copy with Stripe test keys.

Still open in the intake platform:
1. **Visit fees: decision made 2026-12-12, needs Karpa's confirmation.** The intro screen says "Includes your first clinician visit… additional visits are separate." Owner decision (hybrid model):
   - Included with an approved plan: initial evaluation, scheduled follow-ups, routine renewal evaluations, clinician-directed dose adjustments, and routine treatment questions (subject to provider availability), including side-effect reports.
   - Billed separately, with the fee disclosed before booking: consultations for a new or unrelated condition, and optional additional video consultations.
   - Labs stay separate unless a package includes them.

   Ask Karpa to confirm that the platform bills this way, then change the intro screen to: *"Your treatment plan includes ongoing clinical monitoring, routine follow-ups and prescription management. Additional consultations outside your treatment plan may incur a separate fee, disclosed before booking."* The matching website copy waits in the Lovable draft "Visit fee wording (pending Karpa confirmation)"; publish it only after Karpa confirms.
   Karpa takes a processing fee, a medication fee and a consultation fee out of each transaction. Before confirming the hybrid model, ask Karpa:
   - What is the consultation fee per transaction, and is it charged on every 28-day refill? If it is, routine renewal reviews are already paid for inside each plan payment.
   - Does a follow-up **between** refills (a side-effect report, a dose-adjustment message) start a new consultation fee with no patient payment attached? If it does, every "included" follow-up costs you that fee.
   - Can the platform sell a separate consultation product for out-of-plan visits, priced above its own consultation fee and shown to the patient before booking?
   - Is the $30 "not prescribed" fee the same as Karpa's consultation fee, so a declined patient covers it?
2. **Lab panel wording.** "Your results are for you; they aren't part of your provider's review." Confirm this is intended; the website is being updated to say the same.
3. **Add-ons.** MIC-B12 ($109) was never offered at checkout; ondansetron 4mg ($199, 90 tablets) appeared only on the 3-month plan. Confirm which add-ons each plan should offer.
4. **Checkout says "Pause anytime" and "1-month supply"** on a plan billed every 28 days for 3 payments. Match the cancellation policy (cancel anytime, effective at the end of the program period) and say "28-day supply."
5. **Text/email consent is required to continue.** Continue stays disabled until "I agree to receive SMS and email messages" is ticked, while the calls box says consent isn't required. Have counsel review; consider making marketing texts optional and keeping only treatment messages required.
6. **"Oral tablet" is offered** under treatment preference, but the website only sells injections for weight loss. Remove it, or tell us so the website can list it.
7. **The medication chosen on the website doesn't carry over;** the intake asks again. Ask the vendor whether the questionnaire link can accept a preselected medication (for example `?medication=semaglutide`).
8. **Delete the new test record** "Audit TestDoNotTreat" (info@evevolutionhealth.com, (713) 555-0147, shipping to 901 Bagby St, Houston), an unpaid partial submission from this walkthrough.

## 3. Content only you can provide
- **Care team:** the "NAME & PHOTO TO COME" cards were removed. Send real clinician names, credentials and photos (with their permission) to put them back. This is one of the strongest trust signals for telehealth.
- **Reviews:** the site has a testimonials section that stays hidden until reviews are verified. Add only real customer reviews, with their consent. Fake reviews violate FTC rules.

## 4. Email for evevolutionwellness.com
The domain has **no MX record**, so mail to any `@evevolutionwellness.com` address bounces. If the intake platform sends patient emails from that domain, replies are lost. Add MX records at your DNS provider (or set up email forwarding), or have the platform send from @evevolutionhealth.com.
