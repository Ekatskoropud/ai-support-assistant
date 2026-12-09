# Client EDA Report Plan

This working template supports the preparation of a client report and presentation. The figures below refer to `Data/knowledge_base.csv`; date-based metrics use December 9, 2026 as the analysis date. Refresh the data and confirm findings and decisions with the knowledge base owner before presenting.

## 1. Objective and executive summary

**Answer:** Why was the knowledge base assessed? What was checked? What were the main findings and recommended actions? What decision is needed from the client? This section gives decision-makers the outcome without requiring them to review the code.

**Draft:** “I explored the structure and metadata of the FlowDesk knowledge base in preparation for its use in support and answer retrieval. The dataset contains 50 documents. All records have unique identifiers; no missing values or exact duplicate rows were found. All 145 internal links point to existing IDs, but one points to an archived article. We recommend agreeing on a policy for archived materials and conducting a content review of priority articles.”

**Client decision:** Assign an owner to the review and agree on rules for archived articles and review intervals.

## 2. Scope and limitations

**Answer:** Which file and snapshot were analyzed? What is the unit of analysis? Which fields and statuses were included? What does the analysis not establish? This defines the limits of the findings.

**Draft:** “The analysis covers `knowledge_base.csv`: 50 rows, 12 original fields, and one document per row. It includes 48 active and 2 archived documents. I reviewed metadata, exact matches, internal links, distributions, and text characteristics. EDA does not establish factual accuracy, answer completeness, absence of contradictions, or RAG quality. External links, user access to documents, and change history were not checked.”

**Confirm with the client:** Is the export current and complete? Are all statuses equally accessible in search? Are there other knowledge sources?

## 3. Knowledge base composition and structure

**Answer:** How many documents are there by category, type, and status? Which areas contain few materials? Does the structure reflect the product? This helps identify areas for a subsequent coverage assessment.

**Draft:** “The base spans 8 categories, each with 5 to 7 documents. Step-by-step instructions are the most common document type, with 17 of 50 records. The documentation contains 48 distinct subcategories. A similar number of documents across categories does not imply equal coverage of customer needs.”

**Add:** A category chart and a document type by category table; compare topics against support-request data. Ask which customer journeys and segments matter most.

## 4. Structural data quality

**Answer:** Can records be processed reliably? Are there missing or empty fields, repeated identifiers, exact copies, or date errors? This matters for indexing and maintenance.

**Draft:** “No missing values or whitespace-only strings were found in the original fields. No duplicate identifiers, titles, full texts, or complete rows were found; no update date precedes its creation date. These checks identify exact matches and structural issues, but do not detect semantic duplicates.”

**Add:** Date parsing results from the latest run. Agree on valid status values and required fields.

## 5. Relationships between articles

**Answer:** Do linked documents exist? Are any links directed to archived content? What are the consequences for readers and search? This informs navigation and retrieval rules.

**Draft:** “None of the 145 directed links point to a missing ID. The link `BIL_003 → BIL_008` points to an archived article about a previous refund policy. Confirm whether archived content is visible to users or eligible for search; then update the link or document the exception.”

**Limitation:** An existing ID does not establish that the link is relevant or that the target article is accessible.

## 6. Freshness and content governance

**Answer:** When were articles last updated? Which should be reviewed first, and what review intervals apply? This helps manage the risk of outdated rules.

**Draft:** “As of December 9, 2026, the median time since the last update was 595 days, with a range of 274–693 days. Forty of 50 documents were last updated more than a year ago. The one-year threshold is a screening guide, not proof that an article is outdated. Consider prioritizing pricing, refunds, security, and other frequently changing rules.”

**Confirm:** Are there content review dates separate from `updated_at`? Who owns each topic? How often do rules change, and what review interval is appropriate?

## 7. Text characteristics and similar materials

**Answer:** How much does article length vary? Which terms and tags recur? Which pairs deserve manual review, and what does this imply for search? This provides a starting point for preparing a corpus for RAG.

**Draft:** “The average content length is about 103 words, with a range of 54–139 words; the shortest article concerns archived pricing. Length is not a measure of completeness. Similarity analysis suggests pairs for manual review, including active and archived refund articles; similarity proves neither duplication nor contradiction.”

**Add:** Results from the current model run, specific pairs, and expert decisions. Record the model and version; do not treat a two-dimensional UMAP projection as proof about the entire knowledge base. Review tag spelling variants such as `seat` and `seats`.

## 8. Coverage of customer needs and answer quality

**Answer:** Which common requests can be answered using the knowledge base? Where is a source missing? How accurate and useful are the answers? This links the state of the knowledge base to support outcomes.

**Status:** The current EDA does not answer these questions. Map anonymized support requests to categories and articles, select a representative set of questions, and have experts assess retrieved sources and answers. Agree on annotation methods, completeness criteria, and authoritative ground truth first. Do not insert figures until the assessment is complete.

## 9. Action plan and client decisions

| Priority | Action | Expected outcome | Owner and deadline |
|---|---|---|---|
| High | Agree on archive handling and review link BIL_003 → BIL_008 | Approved indexing policy and decision on the link | [add] |
| High | Assign owners and review policies that change frequently | Verified or updated articles | [add] |
| Medium | Review similar article candidates and normalize tags using an agreed vocabulary | Decisions on article pairs and consistent terminology | [add] |
| Medium | Map support requests to the knowledge base and assemble a question set | Measurable gaps and a basis for RAG evaluation | [add] |
| Next | Reassess after corrections and agree on monitoring | A comparable follow-up snapshot | [add] |

## 10. Appendix: methodology and reproducibility

**Answer:** Where did the figures come from? How were metrics calculated? Which thresholds and tools were used? How can the analysis be repeated? This allows findings to be verified and future snapshots to be compared.

**Include:** Export and analysis dates, field descriptions, library and model versions, metric definitions, validation results, selected charts, limitations, and the reviewed article pairs. For a repeat run, update the fixed analysis date in the notebook and recalculate the metrics.
