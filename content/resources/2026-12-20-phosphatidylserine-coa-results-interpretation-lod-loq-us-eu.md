# Phosphatidylserine COA Results Interpretation: LOD, LOQ and Pass/Fail Calls for US & EU Buyers

## Publishing Note

Site: Nutranexa (nutranexaps). Publish date: 2026-12-20. Audience: US and EU supplement brand owners, QA managers, contract manufacturers, procurement and regulatory reviewers who receive phosphatidylserine (PS) certificates of analysis and must convert reported numbers into accept, hold or reject decisions. Commercial B2B buyer-intent article; no thought-leadership filler.

## Topic Planning Notes

Cluster: PS quality / documents. Angle: the existing library covers how to audit COA structure and spot document-level red flags, how supplier assay methods are validated, and how disagreements between two laboratories are resolved — but no article teaches buyers how to *read* the numbers themselves: the difference between LOD and LOQ, what "<LOQ" and "not detected" actually mean, how measurement uncertainty changes a pass/fail call at a specification limit, and how to write decision rules into the specification so interpretation does not depend on whoever happens to hold the report. Distinct intent from the COA red-flags audit (fraud and document review), the HPLC assay method validation guide (supplier-side method development) and the test-method discrepancy resolution guide (two-lab disagreement workflow). Verified against all 285+ existing slugs; no overlap.

## SEO Keywords

- phosphatidylserine COA interpretation
- LOD vs LOQ certificate of analysis
- phosphatidylserine test results below LOQ
- measurement uncertainty supplement ingredient specification
- COA pass fail decision rules US EU
- not detected vs below LOQ supplement testing

## SEO Metadata

- SEO Title: Phosphatidylserine COA Interpretation: LOD, LOQ & Pass/Fail Rules
- Meta Description: How US and EU buyers should read phosphatidylserine COA results — LOD vs LOQ, what "<LOQ" means, measurement uncertainty at spec limits, and documented decision rules.
- URL Slug: /resources/phosphatidylserine-coa-results-interpretation-lod-loq-us-eu/
- H1: Phosphatidylserine COA Results Interpretation: LOD, LOQ and Pass/Fail Calls for US & EU Buyers

## Outline

1. Why a COA number is an estimate, not a fact
2. LOD and LOQ: what "<LOQ" and "not detected" actually mean
3. Comparing results to specification limits: decision rules and guard bands
4. Data-presentation red flags on phosphatidylserine COAs
5. Writing interpretation rules into your incoming QC process
6. FAQ
7. Conclusion

## Introduction

Every phosphatidylserine programme produces a steady stream of certificates of analysis — assay, peroxide value, moisture, heavy metals, micro — and each one ends in the same deceptively simple question: does this lot pass? Most QA teams answer it by scanning the numbers against the specification, and most of the time that works. But the errors that survive into production are rarely arithmetic errors. They are interpretation errors: treating "<0.5%" as a measured value, accepting a result that sits exactly on the limit without asking how uncertain it is, or failing to notice that two reports used different reporting bases before being compared.

Reading a PS certificate correctly is a skill worth formalising, because the certificate is the document your entire incoming-release decision rests on — and the specification behind it is the document that defines your [phosphatidylserine powder](/products/phosphatidylserine/) quality in the first place. US and EU frameworks both reward this rigour: under 21 CFR 111.75, a US dietary supplement manufacturer may rely on a supplier COA only after establishing its reliability, which implicitly includes knowing how the data were generated and reported; EU food business operators under Regulation (EC) No 178/2002 carry the same evidentiary burden for the lots they place on the market. This article covers the four reading tasks that matter: understanding what a reported number represents, decoding LOD and LOQ, comparing results to limits with defensible decision rules, and building those rules into your process.

## Main Content

## Why a COA Number Is an Estimate, Not a Fact

The first mental shift is that every value on a certificate of analysis is a measurement with uncertainty, not a property of the lot itself. Take a PS assay reported as 52.3%: the true phosphatidylserine content of the drum could plausibly sit anywhere within a band around that number, set by sampling variability (one draw from a 25 kg drum represents the whole lot imperfectly), by method precision (HPLC assay repeatability is typically ±1–2% relative), and by calibration and reference-standard error. None of this makes the number wrong — it makes it an estimate, and your specification should be written to tolerate that.

The same logic applies harder to trace-level results. A heavy-metal figure of 0.08 ppm carries proportionally more uncertainty than an assay figure, because the analyte sits closer to the method's detection floor. Buyers who treat every digit as equally reliable end up writing specifications with more decimal places than the method can honestly support — a specification of "lead: NMT 0.10 ppm" is only meaningful if the lab's method quantifies lead well below that limit with acceptable precision. When you review a supplier's assay method validation or negotiate specification limits, you are really negotiating how much uncertainty the number carries — which is why our guide to [HPLC assay method validation for PS](/resources/phosphatidylserine-hplc-assay-method-validation-us-eu/) and the heavy-metals spec negotiation piece belong in the same review as the COA itself.

## LOD and LOQ: What "<LOQ" and "Not Detected" Actually Mean

The two small-print values on contaminant lines — LOD (limit of detection) and LOQ (limit of quantification) — define what the method can and cannot honestly report. The LOD is the lowest level the method can reliably *distinguish from zero*; the LOQ is the lowest level it can measure with acceptable precision and accuracy, typically set around 3 and 10 times the signal-to-noise baseline respectively. The distinction changes what each reported phrase means:

- **"<LOQ" (or "ND", "not detected")** means the analyte was not measured above the quantification floor. It does not mean zero. A pesticide result of "<0.01 ppm" says the lot contains somewhere between nothing and just-under-0.01 ppm — the method simply cannot see below that floor.
- **A value between LOD and LOQ** (sometimes reported as "detected, <LOQ") means the instrument saw a signal it can attribute to the analyte but cannot quantify reliably. This is not a pass or fail by itself; it is information.
- **A value above LOQ** is a usable number and can be compared directly against a specification limit.

For US and EU buyers the practical consequence is the same: your specification limits for trace contaminants must sit *above* the LOQ of the method your lab actually runs, otherwise the spec cannot be verified. If you write "lead: NMT 0.01 ppm" but the laboratory's LOQ for lead is 0.02 ppm, every lot will report "<0.02 ppm" and formally comply while your limit remains untestable. Regulators recognise this — ICH Q2(R2) requires validated detection and quantitation limits for impurity methods, and ISO/IEC 17025-accredited laboratories must justify reporting floors — so ask your supplier which laboratory performs each test and what its LOQs are before you lock a limit. When "<LOQ" appears on a contaminant line whose limit exceeds the LOQ, the compliant reading is straightforward; when the limit and the LOQ are close together, treat the result as a review trigger, not an automatic pass.

<!-- Embedded CTA Box: Sample & Spec Match -->
<aside style="margin:36px 0;padding:24px 28px;background:#f5f8fc;border:1px solid #d7e0ec;border-left:4px solid #102a56;border-radius:3px;font-family:Arial,Helvetica,sans-serif;color:#1a2433;">
<p style="font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:#173b57;font-weight:700;margin:0 0 8px 0;">Factory Direct · Specification Review</p>
<h3 style="font-family:Arial,Helvetica,sans-serif;font-size:22px;font-weight:700;margin:0 0 10px 0;color:#102a56;">Validating a Phosphatidylserine Grade Before Your First Order?</h3>
<p style="font-size:15px;color:#45536b;margin:0 0 18px 0;line-height:1.6;">
Send your current specification, target assay and application. We review grade, source (soy or sunflower), concentration and documentation against your programme, then ship samples with a lot-specific certificate of analysis for validation on your own line.
</p>
<div style="display:flex;gap:12px;flex-wrap:wrap;">
<a href="/contact/" style="display:inline-block;padding:11px 22px;background:#102a56;color:#fff;font-weight:700;font-size:14px;text-decoration:none;border-radius:2px;">Request Samples &amp; Spec Review →</a>
<a href="/products/phosphatidylserine/" style="display:inline-block;padding:11px 22px;background:#fff;color:#102a56;border:1px solid #102a56;font-weight:700;font-size:14px;text-decoration:none;border-radius:2px;">View Product Specifications</a>
</div>
</aside>

## Comparing Results to Specification Limits: Decision Rules and Guard Bands

![Close-up of a printed analytical test report with chromatography results lying beside amber sample vials of white phospholipid powder on a laboratory bench](/assets/images/phosphatidylserine-coa-results-interpretation-lod-loq-us-eu-1.webp)

The hardest calls are results that land near the limit. A peroxide value of 4.9 against an NMT 5.0 limit, or a lead result of 0.09 ppm against NMT 0.1 ppm, is technically compliant — but a rounded number that close to the edge deserves scrutiny before release. Sophisticated quality systems handle this with explicit decision rules: a "shared-limit" rule (conformity is claimed only when the result plus its expanded measurement uncertainty sits below the limit), or a simpler internal guard band (results within 10% of a limit require supervisor review or a confirmatory retest before release).

Neither US nor EU food law prescribes one universal decision rule for buyer-side incoming testing; what both reward is a *documented, consistent* one. The failure mode is inconsistency — the same 4.9 result passing in one warehouse and triggering an investigation in another, purely because different people read the report. Fix it in the specification document: for each parameter, state the limit, the reporting basis (as-is versus dry basis — a recurring trap with PS powders, where moisture changes the arithmetic), the rounding convention, and the action for results inside the guard band. This is also the fastest way to short-circuit disputes: when your laboratory and the supplier's laboratory disagree, a pre-agreed decision rule keeps the conversation technical, as laid out in our guide to [resolving PS test method discrepancies](/resources/phosphatidylserine-test-method-discrepancy-resolution-us-eu/).

## Data-Presentation Red Flags on Phosphatidylserine COAs

Interpretation skill also works backwards: it helps you spot certificates that were not generated the way they claim. Four presentation patterns on PS COAs warrant a second look. First, impossibly clean numbers — an assay of exactly 50.0% with no variance across five consecutive lots suggests transcription from a target rather than measurement; real assays scatter. Second, missing method references — every result should cite a method (in-house code, USP, AOAC, EN) with a revision; "HPLC" alone is not a method. Third, trailing-zero inflation — a heavy-metal result of "0.000 ppm" is a reporting-floor problem: the honest form is "<LOQ" with the LOQ stated, and its absence suggests the certificate was assembled rather than produced. Fourth, unit and basis inconsistencies — peroxide value in meq/kg versus another batch in mmol/mol, or an assay that silently switches between as-is and anhydrous basis, will corrupt any trend analysis you attempt.

None of these patterns is proof of wrongdoing, but each is a legitimate reason to request the raw data package or an independent verification — the same instinct formalised in our COA red-flags audit checklist. Accredited laboratories under ISO/IEC 17025 report uncertainty and limits consistently, which is one more reason accreditation status belongs in your supplier lab qualification file.

## Writing Interpretation Rules into Your Incoming QC Process

The final step is procedural. A short "results interpretation annex" appended to the PS specification closes the loop: per parameter, one line stating the limit, the method and its LOQ, the reporting basis, the rounding rule, and the action at the guard band. Train the people who actually open the COAs — warehouse-release staff, contract manufacturers' QC, customer service teams answering retailer questions — so the rule survives beyond the person who wrote it. Review the annex annually against your supplier's current methods, because laboratories change instruments and reporting floors, and a specification that outlives its method's capability silently stops testing anything. Buyers who do this find that the occasional near-limit result stops being an argument and becomes a documented, repeatable decision.

<!-- Embedded CTA Box: Compliance & Documentation -->
<aside style="margin:36px 0;padding:26px 28px;background:#102a56;color:#eef2f8;border-radius:3px;font-family:Arial,Helvetica,sans-serif;">
<p style="font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:#c69a35;font-weight:700;margin:0 0 8px 0;">Compliance &amp; Documentation</p>
<h3 style="font-family:Arial,Helvetica,sans-serif;font-size:22px;font-weight:700;margin:0 0 10px 0;color:#fff;">Need COAs, SDS or Market-Specific Compliance Files?</h3>
<p style="font-size:15px;color:#c3cede;margin:0 0 18px 0;line-height:1.6;">
Every shipment ships with a certificate of analysis and a safety data sheet, and market documentation is prepared per destination — US, EU and APAC programmes each carry their own declaration set. Ask for the document package behind any grade before committing volume.
</p>
<div style="display:flex;gap:12px;flex-wrap:wrap;">
<a href="/contact/" style="display:inline-block;padding:11px 22px;background:#c69a35;color:#102a56;font-weight:700;font-size:14px;text-decoration:none;border-radius:2px;">Request the Document Package →</a>
<a href="/resources/documents-for-ps-ingredients/" style="display:inline-block;padding:11px 22px;background:transparent;color:#fff;border:1px solid rgba(255,255,255,0.4);font-weight:700;font-size:14px;text-decoration:none;border-radius:2px;">See the Document Checklist</a>
</div>
</aside>

## FAQ

### Is "<LOQ" the same as zero on a phosphatidylserine COA?

No. "<LOQ" means the analyte was not measured above the method's limit of quantification; the true content lies between zero and just below the LOQ. For contaminants whose specification limit sits above the LOQ, "<LOQ" is a compliant result — but it is an interval statement, not a measurement of zero.

### What is the difference between LOD and LOQ?

The LOD is the lowest level a method can reliably distinguish from background; the LOQ is the lowest level it can quantify with acceptable precision and accuracy (commonly ~3 and ~10 times the signal-to-noise baseline). Only results above the LOQ are usable numbers for pass/fail comparison against a specification.

### My PS spec limit is below the laboratory's LOQ — is that a problem?

Yes. A specification limit below the lab's quantification floor cannot be verified: every lot will report "<LOQ" and formally comply while the limit remains untested. Either lower the limit to match a validated method with a lower LOQ, or confirm the lab can quantify below your limit before locking it.

### Should a result exactly at the specification limit pass or fail?

Depends on your documented decision rule. Many quality systems apply a guard band: results within a defined distance of the limit (for example 10%) require supervisor review, uncertainty evaluation or a confirmatory retest before release. Write the rule into the specification so the decision does not depend on the individual reading the report.

### What reporting basis should PS assay results use?

Whichever the specification fixes — as-is or anhydrous (dry basis) — stated on every COA. Comparing an as-is assay against an anhydrous limit (or vice versa) without moisture correction is one of the most common interpretation errors in phospholipid documentation review.

## Conclusion

Reading a phosphatidylserine certificate well comes down to three habits: treating every reported value as an estimate with uncertainty, translating LOD and LOQ correctly before calling a trace result a pass, and comparing numbers to limits through a decision rule that is written down rather than improvised. Those habits turn the COA from a formality into the control document it is meant to be — and they surface specification problems, like limits set below a laboratory's quantification floor, before they reach a production batch. Suppliers make this easier when their own QC is transparent and their documentation is complete; you can review the analytical capability behind Nutranexa's [quality and R&D](/quality-rd/) operation, then send a current specification for review through our contact page and we will check your limits, methods and reporting bases line by line before your first order.

## Sources

- FDA, 21 CFR 111.75 — Establishment of component specifications and reliance on supplier COAs — https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-111/subpart-E/section-111.75
- ICH Q2(R2), Guideline on Validation of Analytical Procedures (validation characteristics including detection and quantitation limits) — https://www.ich.org/page/quality-guidelines
- EURACHEM/CITAC Guide, "Use of uncertainty information in compliance assessment" (decision rules and guard bands) — https://www.eurachem.org/index.php/publications/guides
- ISO/IEC 17025:2017, General requirements for the competence of testing and calibration laboratories — https://www.iso.org/standard/66912.html
- EU Regulation (EC) No 178/2002, General food law (food business operator responsibility for food placed on the market) — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32002R0178

## CTA

Struggling to interpret near-limit results or "<LOQ" lines on a phosphatidylserine COA, or rebuilding a specification whose limits no longer match your laboratory's methods? Send us the COA and specification in question — Nutranexa will walk the limits, methods, LOQs and reporting bases with you line by line, supply lot-specific certificates generated under validated methods, and help you write decision rules your incoming QC team can apply without debate.
