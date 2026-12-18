---
title: "Metadata, Permissions and Activities"
teaching: 60 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

## Metadata and Catalogues

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use APKs to augment our catalogue?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand the AndroZoo catalogue
- Use metadata to augment that catalogue
- Trace permission changes over a series of apps
- Trace Language change in reference files. 

::::::::::::::::::::::::::::::::::::::::::::::::

AndroZoo provides a catalogue that is generally used to extract the relevant APK files. 

As you might notice, the catalogue data is minimal and focused on its origina task. 

This lesson will use extract metadata from the APKs and create a new CSV file.

### Prep

You can use the dummy data for metadata.jsonl files
If you want to create your own, then run:

```python
cim-apps metadata - -apk-dir <dir> - - outdir <output>
```

Before we go any further, we need to import the various libraries. 

```python
import pandas as pd
import os
from cim_app_histories.general.helpers import Helper
from cim_app_histories.general.create_image import Animate

h = Helper()
a = Animate()

json_files = [jsonfile for jsonfile in os.listdir("results/tiktok/metadata/") if "metadata" in jsonfile]
df = pd.DataFrame([pd.read_json("results/tiktok/metadata/" + p, typ="series") for p in json_files])
df = df.sort_values('version_code')

```

This loads the libraries that we will need and sets up the data for us by reading the metadata.jsonl files. 

These files contain all the metadata that is extracted.

### Permissions

The first thing that we will explore are the permissions. As app versions change over time, so do their permissions. These can be an interesting site of change to see how they change.

```python
# use the permissions_changes method to create a dataframe. 
p = h.permissions_changes(df, "permissions", 'permissionsadded', 'permissionsremoved')
#use seaborn histogram to show the changes
a.visualise_changes(p, 'permissionsadded', 'permissionsremoved', './permissions.png')
```

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: What does permissions provide?

Does this enable a tracing of permissions change? 

One thing it does not show is the timeline of external factors. Given that this is TikTok, what might we need to consider? 

:::::::::::::::::::::::: solution 

## Output

* It shows the growth (and occasional removal) of permissions be requested. 

* The growth might raise questions about data being tracked. 

* The TikTok threats and its eventual separation into two versions.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::


### Launchers

Some phone manufacturers develop their own user interfaces(UI) and have permissions that can access these UIs.

```python
l = h.get_launchers(df)

a.visualise_launchers(l, 'launchers.png')

```

We can use these to trace ways in which the User Interface is customised and who make the changes. 

### Activities

Activities

```python
p = h.permissions_changes(df, "activities", 'activitiesadded', 'activitiesremoved')
a.visualise_changes(p, 'activitiesadded', 'activitiesremoved', 'activities.png')
```
 

### Languages

In this exercise, we can use the resource files to explore the customisations to support varying questions. 

One is to explore the language features that are available in the application. Application developers can define
template for specific languages, countries, or devices. These provide some evidence for specific language changes
in the application that can be traced over time. 

#### Filter by a Language

In the first example, we will filter the data by the language names. These use the ISO Codes, so en for English, zh for Chinese. 

```python
langs = h.localisation(df, "country", lang="en", contry="")
a.visualise_langs(langs,'./langs.png')
```

We further explore this by filtering the data by country to identify whether there are changes or anomalies. 

#### Filter by Language and Country

In the second example, we will focus on filtering by a country code. 

While language lets us trace the addition of languages in an application, filtering by country enables us to 
explore focus on changes in specific territories. 

```python
langs = h.localisation(df, "flatten", lang = "", contry="FR")
a.visualise_langs(langs,'./cntry.png')
```

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: What does languages provide?

Does this enable a tracing of language change? 

When you focus by country, do you lose languages? 

:::::::::::::::::::::::: solution 

## Output

* Languages are not always explictly defined by custom files. 

* Sometimes a language that you expect in a country does not appear, but does when a country is removed. 

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Metadata overviews

We can use an online tool, the [App Histories metadata viewer](https://iaine.github.io/app_histories/viewer/metadata.html), to compare the metadata file details. 

### Exercise

Drop the metadata files onto the drag and drop part of the viewer. You should see a graph. 

The details section will provide details of the code, such as languages.

What might we begin to infer from this data?

In this lesson, we look at some of the metadata that can be extracted. We focus on the growth of permissions and activities over time. We also look at the custom languages that are used and ways of filtering them. 