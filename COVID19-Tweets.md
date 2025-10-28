## [[About Dataset|https://www.kaggle.com/datasets/gpreda/covid19-tweets]]

## Install crisp-t following the [[Getting Started]] steps. 

## Steps 1: Download

* Create a project folder `mkdir covid_tweet`
* cd to the new folder `cd covid_tweet/`
* create the source folder `mkdir crisp_source`
* Download and copy the CSV file from [[here|https://www.kaggle.com/datasets/gpreda/covid19-tweets]] to the _crisp_source_ folder.

## Step 2: Import

* Import with `crisp --source crisp_source --out crisp_input --unstructured text` where `text` field has the tweet content. 

## Step 3: Qualitative analysis

* See the first 5 documents: `crisp --inp crisp_input --print documents`
* Assign topics & cluster: `crisp --inp crisp_input --assign --out crisp_input`
* See the assigned topics/keywords and cluster: `crisp --inp crisp_input --print "documents metadata"`
* Select all documents and dataframe rows belonging to cluster 0: `crisp --inp crisp_input --filters cluster=0`. You may save the results to a different folder using the `--out` option if you want to do further analysis only on this cluster.
* Select all documents tagged _mask_ along with the corresponding dataframe rows: `crisp --inp crisp_input --filters keywords=mask`. You may save the results to a different folder using the `--out` option if you want to do further analysis only on this cluster. Notice that the output says _Applied filters ['keywords=mask']; remaining documents: 62160_. The total number is _179108_.

## Step 4: Quantitative analysis



