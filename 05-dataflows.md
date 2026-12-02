---
title: "DataFlows"
teaching: 80 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

#Data flows
Here we can use the network code to explore the software in the applications to use it as a lens into other things. 

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use the archives to explore App archives?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- How can we look at software change over time?

::::::::::::::::::::::::::::::::::::::::::::::::

## Prep

Install Gephi and the App Studies plugin to enable timelines.


## Flows

We can explore data flows to explore media history in data flows. 

### Set Up

We will use the pre-prepared flows JSONL data. 

If you want to prepare your own, then please use the following Python to create the graph:

```{python}
cim-apps flows --apk-dir <path> --outdir <path>
```

This workflow can take time to explore the flows in the files. 

Run Gephi with the App Studies plugin installed and then open the folder to load all the *.flows.jsonl files. Append each file to the same graph. The timeline bar should be enabled. 

### Exercise

Set the layout to Force Atlas 2. You may need a stronger gravity for this. 

Set up the appearance. Go to appearance. 

If using flows, we can set up appearance of the nodes to track forms of modality. 

* modality - the initial modality

* modality-effective - the combination of modalities

* modality-primary - the main modality of the flow. 


If you enable the timeline, you can get observe the change over time. 