# Semantic filtering

## Overview

Semantic filtering in CRISP-T aligns textual and numeric data by leveraging shared identifiers, metadata, and similarity-based retrieval. It supports grounded theory by enabling targeted examination of document subsets whose qualitative content can be compared against quantitative patterns (e.g., regression coefficients, cluster assignments).

## Components

| Component | Mechanism | Purpose |
|-----------|----------|---------|
| Keyword Filters | `--filters keywords=mask` | Focus on documents with specific assigned topics/keywords |
| Cluster Filters | `--filters cluster=0` | Examine thematic concentration within numeric clusters |
| Semantic Search | `--semantic QUERY` / `--semantic-chunks QUERY` | Retrieve conceptually relevant documents or passages |
| Similarity Thresholds | `--rec` parameter | Control precision vs. recall of semantic retrieval |
| Cross-modal Alignment | Shared IDs | Filter numeric DataFrame rows and documents simultaneously |

## Workflow Example

1. Assign topics: `crisp --inp crisp_input --assign --out crisp_input`
2. Filter by keyword: `crisp --inp crisp_input --filters keywords=mask --topics`
3. Perform semantic chunk search for deeper contextual passages: `crispt --inp crisp_input --semantic-chunks "public health guidance" --doc-id DOC123 --rec 8.8`
4. Run regression: `crisp --inp crisp_input --ml --regression --out crisp_input`
5. Compare documents returned by semantic search against high-magnitude coefficients.

## Sense-making and Triangulation

Semantic filtering fosters constant comparison—a core grounded theory technique—by:

* Enabling retrieval of exemplar documents for emergent categories.
* Providing chunk-level granularity for coding validation.
* Supporting theoretical sampling: refine queries to explore underdeveloped conceptual regions (e.g., low-frequency themes).

### Business Example

Filter e-commerce reviews by keyword "return" and run semantic search for "policy clarity". Regression shows `return_process_time` significant. Combined evidence builds a theoretical category around procedural friction affecting satisfaction.

### Medical Example

Semantic search for "sleep disturbance" within patient narratives retrieves chunks overlapping with high `fatigue_score` rows. Logistic regression confirms `sleep_balance` association—triangulating narrative emphasis and quantitative effect.

## Best Practices

* Use high similarity thresholds (e.g., >0.8) for confirmatory analysis; lower thresholds for exploratory sampling.
* Document semantic queries and resulting document IDs in analytic memos.
* Chain filters cautiously to avoid overly narrow subsets that impede theoretical saturation.

## Limitations

* Embedding-based similarity approximates semantic relevance; manual review remains necessary.
* Over-reliance on single queries risks confirmation bias—vary phrasing.

## Future Enhancements

* Automated suggestion of counterfactual queries to challenge emerging propositions.
* Integration of semantic chunk tagging directly into corpus metadata for advanced filtering.
* Multi-query consensus scoring to reduce retrieval variance.

## References

* Mettler et al. (2025) — Computational text analysis for qualitative research.

## See Also

* [[Human Sense-making and triangulation]]
* [[Predictive Methods]]
* [[Clustering]]
