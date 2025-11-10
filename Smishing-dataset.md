# Smishing dataset

## Overview

This page documents a smishing (SMS phishing) dataset walkthrough analogous to the COVID demos, focusing on text-first analysis and optional numeric integration where labels exist.

## Steps

1. Prepare folders and import:

```bash
mkdir smishing_demo && cd smishing_demo
mkdir crisp_source
# Copy dataset CSV to crisp_source
crisp --source crisp_source --out crisp_input --unstructured text
```

2. Qualitative analysis:

```bash
crisp --inp crisp_input --assign --out crisp_input
crisp --inp crisp_input --print "documents metadata"
```

3. Semantic filtering examples:

```bash
crisp --inp crisp_input --filters keywords=bank
crisp --inp crisp_input --filters keywords=otp
```

4. Visualization:

```bash
crispviz --inp crisp_input --wordcloud --out viz_out/
```

5. Optional quantitative steps (if labels available):

```bash
crisp --inp crisp_input --ml --cart --regression --out crisp_input
```

## Sense-making Notes

* Examine themes (e.g., urgency, impersonation) and relate to numeric predictors (e.g., message length) when available.
* Use semantic chunk search for exemplar phrases to refine categories (e.g., "verify account").

## See Also

* [[Getting Started]]
* [[NLP based techniques]]
* [[Semantic filtering]]
