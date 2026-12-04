---
title: "DataFlows"
teaching: 80 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

# Data flows
Here we can use the network code to explore the software in the applications to use it as a lens into other things. 

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use the data flows to explore change?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- How can we look at software change over time?

::::::::::::::::::::::::::::::::::::::::::::::::

## Prep

Install Gephi and the App Studies plugin to enable timelines.


## Flows

We can explore data flows to explore media history in data flows. 

This code relies building a graph of how data potentially flows within the app. This resulting network nodes are tested against known model or file classifications that exist within the code.

The flows network contructs the files that the Gephi plugin will read. 

### Set Up

We will use the pre-prepared flows JSONL data. 

If you want to prepare your own, then please use the following Python to create the graph:

```{python}
cim-apps flows --apk-dir <path> --outdir <path>
```

This workflow can take time to explore the flows in the files. The APKs in the test directory can be used

Run Gephi with the App Studies plugin installed and then open the folder to load all the *.flows.jsonl files. Append each file to the same graph. The timeline bar should be enabled. 

### Exercise

Set the layout to Force Atlas 2. You may need a stronger gravity for this. 

Set up the appearance. Go to appearance. 

If using flows, we can set up appearance of the nodes to track forms of modality. 

* modality - the initial modality

* modality-effective - the combination of modalities

* modality-primary - the main modality of the flow. 


If you enable the timeline, you can get observe the change over time. 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: How can you show media flows?

What do you need to set in Gephi to arrange the media flows and use models?


:::::::::::::::::::::::: solution 

## Output

* We can alter the appearance from modality to type. 

* We can also alter node size to find sany nodes with large incoming connections. 

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::