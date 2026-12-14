# Client EDA Report: Knowledge Base and Customer Support Tickets

## 1. Objective and executive summary

This exploratory analysis assesses the structure and quality of the knowledge base and support-ticket datasets, examines the recorded links between them, and identifies preparation work for a retrieval-augmented generation prototype. 

The knowledge base is a candidate source for retrieval. 

Сustomer questions are candidate inputs for evaluating whether the system finds useful evidence and responds appropriately.

The snapshot contains **50 knowledge-base documents** and **1,000 support tickets**. Structural checks found unique document and ticket IDs. All 145 recorded knowledge-base internal links point to existing documents, although one points to an archived article. All 965 parsed ticket-to-document links point to existing document IDs and none directly to an archived article. These checks do not establish that the linked content answers the customer’s question.

The ticket dataset contains 164 records labeled Partial or None for knowledge coverage and 336 without a CSAT rating. 

Existing coverage and automation labels are hypotheses, not independently verified measurements. 

The datasets provide a starting point for a prototype and its evaluation. They do not yet establish factual accuracy, actual customer-need coverage, representativeness, or readiness for automatic customer-facing answers.

## 2. Scope and limitations

| Dataset | Scope | Main fields and use |
|---|---|---|
| `Data/knowledge_base.csv` | 50 documents, 12 original fields; 48 Active and 2 Archived | Each row represents a knowledge base document, identified by `document_id`. The source table contains metadata, content, tags, and related document IDs. The ID uniqueness check confirms this granularity for the current data. Dates and statuses are metadata and do not guarantee that the content is current.|
| `Data/customer_support_tickets.csv` | 1,000 tickets, 22 original fields, 488 distinct customer IDs | One row is assumed to represent one ticket. Confirm the source and generation method, the meaning of each status, and whether a ticket can contain several messages. These facts cannot be established from the CSV alone; candidate evaluation material |

Knowledge-base age figures below use **9 December 2026** as the analysis date.

Ticket creation dates range from **2 March to 30 November 2026, UTC**. 

EDA screens for patterns and structural issues. It does not independently verify business rules, article accuracy, answer quality, user access, privacy compliance or RAG performance.

## 3. Knowledge-base composition and structural quality

The knowledge base spans eight categories, with five to seven documents per category, and contains 48 distinct subcategories. Step-by-step instructions are the most common document type, with 17 of 50 documents. Similar category sizes do not prove equal coverage of customer needs.

No missing or whitespace-only values were found in the original fields. There were no exact duplicate document IDs, titles, full texts or rows, and no update date preceded its creation date. These checks do not rule out semantic duplication or conflicting instructions.

All 145 directed internal links point to existing IDs. One link, `BIL_003 → BIL_008`, leads to an archived article on a previous refund policy. Confirm whether archived content is accessible and decide whether to update the link or document the exception. Direct ticket links to active articles do not guarantee that an archived article cannot be reached through an internal link.

As of 9 December 2026, the median time since an article update was 595 days, and 40 of 50 documents had not been updated for more than a year. This threshold is a review guide, not proof that the content is outdated. Confirm review dates, article ownership and suitable review intervals.

## 4. Support-ticket composition and quality

There are 1,000 unique ticket IDs and no exact duplicate rows, messages or subject/message/response combinations. Exact checks do not rule out near-duplicates or legitimate repeated contacts. The three timestamp fields were originally read as strings; parsing into UTC succeeded for all non-empty values.

Product Features (177), Billing (172) and Account Management (169) are the largest categories; Security is the smallest (50). Monthly ticket counts range from 106 to 120 across March–November 2026. Until provenance and sampling are understood, these figures describe the file rather than actual customer demand or seasonality.

The checks found no first response or resolution before creation, no resolution before the first response where both timestamps exist, and no discrepancy greater than one minute between recorded and timestamp-derived resolution time where both are available. The tolerance is an exploratory assumption, and the business definition of resolution time needs confirmation. No negative handling or resolution times and no CSAT outside the assumed 1–5 range were found.

Missing values largely follow status patterns:

- All 20 missing agent responses occur in Open tickets; response text and first-response timestamp are consistent in the checks performed.
- All 87 missing resolution dates belong to Open or Pending tickets; all 913 Closed or Resolved tickets have a resolution date.
- CSAT is missing for 336 tickets: all 87 unfinished tickets and 249 completed tickets. Confirm how ratings are collected and investigate potential response bias.
- All 48 missing document links occur on tickets labeled None for coverage. All Full and Partial tickets have a recorded link, but this agreement does not validate the labels.

These patterns may be consistent with the workflow; status definitions and missing-value meaning still require confirmation. Median handling time is 13 minutes among 980 available values; median resolution time is 578 minutes among 913 available values. The maximum recorded resolution time is 15,018 minutes and merits contextual review. Mean CSAT is 4.14 among the 664 recorded ratings, not all tickets.

## 5. Ticket-to-knowledge relationships and observed patterns

The dataset contains 965 parsed ticket-to-document links across 952 tickets. All target existing document IDs, and none directly target archived articles. The remaining 48 tickets have no recorded document link. One ticket can link to several articles, so link counts are not ticket counts.

Recorded knowledge coverage is Full for 836 tickets, Partial for 116 and None for 48. Recorded automation potential is Full for 738, Partial for 214 and None for 48. These are existing labels, not measured coverage or demonstrated automation performance. Product Features has the highest observed proportion labeled None for coverage: 25 of 177 tickets, or 14.1%.

Security has the highest observed escalation rate, 27 of 50 tickets (54.0%), followed by Billing, 79 of 172 (45.9%). These groups are useful priorities for workflow and content review; the figures do not establish causes, and the Security denominator is small.

Of 130 tickets marked as repeat contacts, 125 mention a ticket ID and five do not. All explicitly referenced IDs exist, match the customer and are not later-created than the referencing ticket in the checks performed. The five without an explicit ID are not necessarily errors; review the original conversations and the flag definition.

Two illustrative checks show how a content review can work: `TEC_001` supports the lockout guidance in `TKT-00001`; `BIL_003` supports the refund-policy statements in `TKT-00807`, although the individual payment outcome remains unknown. These examples cannot validate the remaining links or coverage labels.

## 6. Text characteristics and preparation for evaluation

Median customer message length is 18 words, with a range of 5–47 words. All messages are exactly unique, but lexical similarity screening found pairs with very similar wording. For example, `TKT-00105` and `TKT-00425` ask the same Google Calendar question with capitalization differences. Such pairs may reflect common templates or independent similar questions; similarity does not prove a duplicate record or synthetic origin.

Frequent exact responses and recurring request wording also warrant attention. When preparing development and evaluation sets, keep related customer histories, referenced tickets and near-duplicate templates together across the split to reduce leakage. Consider time-based separation and document the sampling approach. Similarity thresholds are screening aids, not final judgments.

## 7. RAG suitability and recommended data outputs

The knowledge base can be used as a **candidate source for a RAG prototype**, subject to confirming article authority, currency, access and content quality. Past support tickets do not need to be indexed as knowledge; using them as a source would require a separate decision and quality, privacy and authority checks.

Customer messages are candidate evaluation questions. Historical agent answers, linked article IDs and coverage labels provide useful review leads, but should not automatically become ground truth. An independently reviewed evaluation set should identify relevant evidence, acceptable answers and situations requiring clarification or escalation, including cases the knowledge base cannot answer. Evaluate retrieval, grounded answers, uncertainty and escalation separately.

Keep the original datasets separate and preserve their versions. For review, create a reproducible derived table combining ticket context with linked article content. Use a left join from all tickets so the 48 tickets without links remain visible; a ticket with several articles will appear in several rows. Store ticket–article links separately as one row per relationship. Record source versions and generation date, limit access to sensitive information, and rebuild the derived table when inputs change. The notebook’s existing `article_review` starts from recorded links and therefore excludes unlinked tickets; it is not yet a complete ticket-level review export.

## 8. Prioritized action plan

| Priority | Action | Expected outcome |
|---|---|---|
| High | Confirm provenance, export dates, dataset completeness, status and field definitions, article access and authoritative sources. | Defined scope and interpretation of the results. |
| High | Review `BIL_003 → BIL_008`, archive visibility and the most business-critical, potentially stale articles. | Decisions on archived material and prioritized content updates. |
| High | Produce a review table including all tickets and their recorded article links, keeping source files and link relationships separate. | Reproducible material for assessing linked and unlinked requests. |
| High | Review Partial/None coverage cases and samples of Security and Billing escalations against current authoritative content. | Candidate coverage gaps and workflow questions, with individual evidence. |
| Medium | Investigate CSAT missingness, five repeat contacts without explicit IDs and unusually long resolution times. | Better understanding of workflow and metric limitations. |
| Medium | Select a representative evaluation set, define annotation criteria and obtain independent review of sources, expected answers and escalation. | A defensible basis for testing retrieval and answers. |
| Medium | Review sensitive data and access rules; separate related tickets and similar templates across development and evaluation sets. | Safer data use and lower risk of evaluation leakage. |
| Next | Build and test a prototype against the verified evaluation set; document retrieval and answer failures separately. | Evidence for improvement and a later readiness decision. |

## 9. Client decisions and open questions

- Are the exports current and complete, and were the records generated, sampled or collected from production?
- What do ticket statuses, repeat contact, escalation, coverage and automation labels mean, and how are CSAT ratings collected?
- Which knowledge sources are authoritative, and are archived articles or linked resources accessible to the intended users and the RAG system?
- Who owns each knowledge topic, when was content last reviewed, and which customer journeys matter most?
- What privacy, retention and access rules apply to ticket text and historical responses?
- What answer quality and escalation criteria must a prototype meet before any customer-facing use?

## 10. Method and reproducibility

This report summarizes the saved outputs of `Knowledge data base EDA.ipynb` and `Customer Support Tickets EDA.ipynb` and the existing `Client EDA Report Plan.md`. Counts describe the input snapshots used by those notebooks. Knowledge-base age calculations use 9 December 2026; ticket timestamps are parsed as UTC. Exact-match, formatting, ordering and link checks have the limits described above. Character n-gram TF-IDF similarity in the ticket notebook is a lexical screening method; its 0.85 threshold is exploratory.

For a repeat analysis, record input file versions or hashes, export and analysis dates, library versions, code and thresholds; run notebooks in order and regenerate derived outputs. Recalculate date-dependent metrics using the new analysis date and retain reviewer decisions and evidence separately from unverified source labels.
