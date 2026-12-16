---
title: "AndroZoo Catalogue"
teaching: 10 # teaching time in minutes
exercises: 10 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use the archives to explore App archives?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand Apps 
- Using App Studies for Humanities

::::::::::::::::::::::::::::::::::::::::::::::::

## Metadata

AndroZoo provides a catalogue that is generally used to extract the relevant APK files. 

We can use the store column as a way of reading the archive.  

### Exercise

Here we use the tool to explore the archives that our APKs come from. 

We will use the dummy catalogue data to create a scatter plot. 

```python
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
```

Load in the catalogue data

```python
catalogue_df = pd.read_csv('catalogue.csv')
catalogue_df.columns = ['sha256','sha5','md5','dexdate','dexsize','package','version','viruses', 'scandate', 'size','market']
```

Filter the data

```python
new_df = (
    catalogue_df
    .assign(market=catalogue_df['market'].str.split('|'))
    .explode('market')
    [['sha256', 'market']]
    .reset_index(drop=True)
)
new_df
```

Let's visualise it

```python
plt.figure(figsize=(16, 8))
sns.scatterplot(data=new_df, x="sha256", y="market")
plt.xticks(rotation=45, ha='right', fontsize=6)
plt.tight_layout()
plt.savefig('markets.png')
```

`![Plot of Archives in a Plot](images/markets.png){alt='Scatterplot of markets in catalogue'}`


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: How can we consider the archive?

How can we use this plot to read archives? 

Consider the names and the time in both the plot and the catalogue data?

:::::::::::::::::::::::: solution 

## Output

* Chinese stores are included. 

* Sometimes there are multiple sources.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::
