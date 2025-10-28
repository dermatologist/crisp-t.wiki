## Step 0:

* Follow the [[Getting started]] instructions to install CRISP-T.

## Step 1: Download data

* Download COVID narratives data to  `crisp_source` folder in home directory or current directory using `crisp --covid covidstories.omeka.net --source crisp_source`.
* Download [[Psycological Effects of COVID|https://www.kaggle.com/datasets/hemanthhari/psycological-effects-of-covid]] dataset to `crisp_source` folder.

## Step 2: Data Import

* Create a `crisp_input` folder in the current directory for keeping imported data for analysis. Import data from `crisp_source` folder to `crisp_input` folder with:

```bash
crisp --source crisp_source --out crisp_input
```
* Ignore warnings related to PDF files.

## Step 3: Qualitative analysis

* Perform topic modelling and assign topics(keywords) to each narrative, redirecting the output to the same folder.

```bash
crisp --inp crisp_input --assign --out crisp_input
```

