# Client EDA Report Plan

This working template supports the preparation of a client report and presentation. The figures below refer to `Data/knowledge_base.csv`; date-based metrics use December 9, 2026 as the analysis date. 

## 1. Objective and executive summary
Examining the databases in the training project was necessary to understand how the data table was generated, what data it contains, and whether that data is suitable for further work.

During the initial analysis, I identified:
- The dataset contains 50 documents. Each row represents a knowledge base document, identified by `document_id`. The source table contains metadata, content, tags, and related document IDs. 
- All records have unique identifiers; no missing values or exact duplicate rows were found. 
- All 145 internal links point to existing IDs, but one points to an archived article. 

Recomendations:
- Agreeing on a policy for archived materials  
- Conducting a content review of business priority articles.

## 2. Scope and limitations

The analysis covers `knowledge_base.csv`: 50 rows, 12 original fields, and one document per row. It includes 48 active and 2 archived documents. I reviewed metadata, exact matches, internal links, distributions, and text characteristics. EDA does not establish factual accuracy, answer completeness, absence of contradictions, or RAG quality. External links, user access to documents, and change history were not checked.

The data will be supplemented as the `customer_support_tickets.csv` document is analyzed and linked to `knowledge_base.csv`

Need confirm with the client:
- Is the export current and complete? 
- Are all statuses equally accessible in search? 
- Are there other knowledge sources?

## 3. Knowledge base composition and structure

The base spans 8 categories, each with 5 to 7 documents. 
<img src="../Data Base Quality Assessment./Images/Knowledge Base Distribution by Category.png" width="700">

 Step-by-step instructions are the most common document type, with 17 of 50 records. 
 <img src="../Data Base Quality Assessment./Images/Knowledge Base Distribution by Document Type.png" width="700" >

 The documentation contains 48 distinct subcategories. A similar number of documents across categories does not imply equal coverage of customer needs.

The data will be supplemented as the `customer_support_tickets.csv` document is analyzed and linked to `knowledge_base.csv`

**Future Tasks:**
- Compare topics against support-request data. 
- Ask which customer journeys and segments matter most.
- Answer: Does the structure reflect the product? This helps identify areas for a subsequent coverage assessment.

## 4. Structural data quality

No were find missing values or whitespace-only strings in the original fields. 
No duplicate identifiers, titles, full texts, or complete rows were found; no update date precedes its creation date. These checks identify exact matches and structural issues, but do not detect semantic duplicates.

## 5. Relationships between articles

None of the 145 directed links point to a missing ID. 
The link `BIL_003 → BIL_008` points to an archived article about a previous refund policy. 
Need to confirm whether archived content is visible to users or eligible for search; then update the link or document the exception.

**Limitation:** An existing ID does not establish that the link is relevant or that the target article is accessible.

## 6. Freshness and content governance

<img src="../Data Base Quality Assessment./Images/Days Since Update by Category.png" width="700" >

As of December 9, 2026, the median time since the last update was 595 days, with a range of 274–693 days. Forty of 50 documents were last updated more than a year ago. The one-year threshold is a screening guide, not proof that an article is outdated. Consider prioritizing the most relevant data. 

Need confirm with the client: 
- Are there content review dates separate from `updated_at`? 
- Who owns each topic? 
- How often do rules change, and what review interval is appropriate?

## 7. Text characteristics and similar materials

**Answer:** 
- How much does article length vary? 
- Which terms and tags recur? 
- Which pairs deserve manual review, and what does this imply for search? 
- This provides a starting point for preparing a corpus for RAG.

The average content length is about 103 words, with a range of 54–139 words;
<img src="../Data Base Quality Assessment./Images/Document Length by Document Type.png" width="700">
 the shortest article concerns archived pricing. Length is not a measure of completeness. 
 
Semantic similarity analysis identified document pairs requiring further review, including active and archived articles related to refund policies.

A cosine similarity threshold of 0.70 was selected to flag potential content overlap. However, high semantic similarity alone does not confirm duplication or contradiction.

Further review of `potential_duplicates.csv` is required to determine whether the identified documents contain duplicated information, partial content overlap, or complementary knowledge.

## 8. Coverage of customer needs and answer quality

- Which common requests can be answered using the knowledge base?
- Where is a source missing? 
- How accurate and useful are the answers? 
- This links the state of the knowledge base to support outcomes.

**Status:** The current EDA does not answer these questions. Map anonymized support requests to categories and articles, select a representative set of questions, and have experts assess retrieved sources and answers. Agree on annotation methods, completeness criteria, and authoritative ground truth first. Do not insert figures until the assessment is complete.

## 9. Action plan and client decisions

The following steps build on the findings and open questions in Sections 1–8. They are proposed exercises for this training project; findings that depend on client input or expert review remain unconfirmed.

| Priority | Action | Expected outcome |
|---|---|---|
| High | Confirm whether the knowledge base export is current and complete, whether other sources exist, and whether active and archived articles are accessible in search. | A defined scope for further analysis and an informed decision about archive handling. |
| High | Review `BIL_003 → BIL_008` and decide whether the link should be updated or retained as an explicit exception. | A documented decision on the link to the archived refund policy. |
| High | Review the most relevant articles for freshness, starting with business-critical rules; establish an appropriate review interval using the available review dates and context. | A prioritized list of articles to verify or update; age alone is not treated as proof of outdated content. |
| High | Review the document pairs in `Results/potential_duplicates.csv` against their source texts. Classify each pair as duplicate, partially overlapping, complementary, or requiring further investigation, including possible contradictions. | Evidence-based decisions on candidate pairs; the 0.70 similarity threshold remains a screening aid, not a verdict. |
| Medium | Analyze `Data/customer_support_tickets.csv` and compare request topics with knowledge base categories and articles; consider important customer journeys and segments. | An initial view of coverage gaps and whether the category structure reflects support needs. |
| Medium | Select a representative set of support questions and define annotation criteria and authoritative reference answers. Assess retrieved articles and answers with subject-matter review. | A basis for measuring source coverage and answer quality and for evaluating RAG. |
| Medium | Examine recurring terms and tag variants, and check whether article length and model token limits affect retrieval or chunking. | A vocabulary review and documented input for corpus preparation; length alone is not treated as a quality measure. |
| Next | Re-run the analysis after changes or new evidence and compare the results with the original snapshot. | A comparable follow-up assessment with documented changes and remaining limitations. |

## 10. Appendix: methodology and reproducibility

This appendix should let a reader trace each finding to its input, method, and date, and repeat the analysis. Record unknown details as pending rather than assuming them.

- **Inputs and scope:** Identify the source file `Data/knowledge_base.csv`, its export date if known, the 50-document snapshot, the 12 original fields, included statuses, and the meaning of each field. Record the analysis date separately from the export date. Treat customer tickets as a future input until their analysis is complete.
- **Environment:** Record Python and installed library versions, the notebook path (`Knowledge data base EDA.ipynb`), and the `all-MiniLM-L6-v2` model and exact revision if available. The first model download may require an internet connection. Record the UMAP parameters and random seed when reporting its projection.
- **Metrics and validation:** Define missing and whitespace-only values, the exact duplicate checks, date parsing and ordering checks, and directed-link validation. State that word count is based on whitespace splitting, and that days since update use December 9, 2026 as the fixed analysis date. Document the one-year freshness screening threshold and its limitations.
- **Text and similarity methods:** Describe tag normalization, tokenization and stop words, TF-IDF, the title-and-content embedding input, and cosine similarity. Identify `0.70` as the inclusive screening threshold for unique document pairs and link to [`Results/potential_duplicates.csv`](Results/potential_duplicates.csv). Similarity and UMAP are exploratory and do not establish duplication, contradiction, or categorization quality.
- **Evidence and limitations:** Include the relevant charts, validation outputs, reviewed pairs and expert decisions; note that factual accuracy, answer completeness, contradictions, customer-request coverage, external-link accessibility, and RAG quality have not been established by this EDA.
- **Repeat run:** Use the same input snapshot and environment where possible, run the notebook in order, and record any changes to the data, model, parameters, or code. Update the fixed analysis date when producing a new snapshot, regenerate the outputs and candidate-pair file, and recalculate every date-dependent figure before comparison.
