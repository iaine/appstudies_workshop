---
title: "Using Markdown"
teaching: 10 # teaching time in minutes
exercises: 2 # exercise time in minutes
---

## Metadata and Catalogues

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use APKs to augment our catalogue?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand the AndroZoo catalogue
- Use metadata to augment that catalogue

::::::::::::::::::::::::::::::::::::::::::::::::

AndroZoo provides a catalogue that is generally used to extract the relevant APK files. 

We can use it as a way of reading the archive.  

### Prep

You can use the dummy data for metadata.jsonl files
If you want to create your own, then run:

```{python}
cim-apps metadata - -apk-dir <dir> - - outdir <output>
```

Before we go any further, we need to import the various libraries. 

```{python}

```

### Permissions

The first thing that we will explore are the permissions. As app versions change over time, so do their permissions. These can be an interesting site of change to see how they change.

```{python}
<insert code here>
```

### Activities

Activities

### Languages

In this exercise, we can use the resource files to explore the customisations to support varying questions. One is to explore the language features that are available in the application. 

```{python}
<insert code here>
```

We further explore this by filtering the data by country to identify whether there are changes or anomalies. 

```{python}
<insert code here>
```

Does this enable a tracing of language change? When you focus by country, do you lose languages? 
