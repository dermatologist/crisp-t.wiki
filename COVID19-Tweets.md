## [[About Dataset|https://www.kaggle.com/datasets/gpreda/covid19-tweets]]

## Install crisp-t following the [[Getting Started]] steps. 

## Steps 1: Download

* Create a project folder `mkdir covid_tweet`
* cd to the new folder `cd covid_tweet/`
* create the source folder `mkdir crisp_source`
* Download and copy the CSV file from [[here|https://www.kaggle.com/datasets/gpreda/covid19-tweets]] to the _crisp_source_ folder.

## Step 2: (Ignore _uv run_ if you are not using uv)

* Import with `uv run crisp --source crisp_source --out crisp_input --unstructured text` where `text` field has the tweet content. 
