# For Review

This page documents issues found during the testing of the CRISP-T wiki commands and proposes new ideas for analysis.

## ⚠️ Issues & Broken Commands

The following commands found in the Wiki or README encountered errors during testing (Date: 2025-12-29).

### 1. Visualization CLI Argument Error
**Command:**
```bash
crispviz --inp crisp_input --wordcloud --ldavis --pca --out viz_out/
```
**Error:**
`Error: No such option: --pca`
**Recommendation:**
The `--pca` flag seems to be unsupported in the current version of `crispviz`. It should be removed from the documentation or checked against the installed version.

### 2. Machine Learning Pipeline Failure
**Command:**
```bash
crisp --inp crisp_input --ml --regression --cart --kmeans --pca --out crisp_input
```
**Error:**
`Error: Found array with 0 sample(s) (shape=(0, 16)) while a minimum of 1 is required by KMeans.`
**Cause:**
K-Means clustering removes rows with `NaN` values. If the dataset (after merging text and numeric data) has missing values in the numeric columns selected for analysis, the resulting dataframe may be empty.
**Recommendation:**
Users should be advised to inspect their CSV data for missing values or impute them before running K-Means. Alternatively, documentation should warn that strict data completeness is required for this module.

## 💡 New Analysis Ideas

### 1. Interactive Coding with MCP
Instead of just static analysis, use the MCP server for "Interactive Coding":
1.  **Search**: Use `semantic_search` to find all chunks related to a concept (e.g., "burnout").
2.  **Verify**: The user reviews the chunks.
3.  **Code**: Use a custom tool or text editor to tag these chunks with a code (e.g., `#BURNOUT`).
4.  **Repeat**: Build a "Construct" from these codes.

### 2. Graph-Based Sense-Making
The `crispt --graph` command (mentioned in README) creates a network of documents and keywords.
*   **Idea**: Export this graph to Gephi or use `crispviz` (if supported) to visualize the "Community Structure" of the discourse.
*   **Insight**: Nodes that bridge two distinct clusters (e.g., "Clinical Staff" and "Admin Staff") might represent "Boundary Spanners"—people or concepts that translate meaning between groups. This is a powerful qualitative insight.

### 3. "Deviant Case" Analysis via Outliers
Use the Regression or Decision Tree modules to find **Outliers**—cases that the model predicts *poorly*.
*   **Action**: Filter for these specific Document IDs.
*   **Qualitative Goal**: Read these documents deeply. Why didn't they fit the pattern? These "deviant cases" often hold the key to refining your theory (Theoretical Sampling).
