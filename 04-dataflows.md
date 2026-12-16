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

We can explore data flows to explore media history to follow the evolving relationships between media, such as video and audio, within an application. Through this, we can infer some of the network connections and begin to see whether these flows change, how, and what might be connected and where?   

This code relies building a graph of how data potentially flows within the app. This resulting network nodes are tested against known model or file classifications that exist within the code. It is a form of static analysis. It traces code connections, but we cannot argue that all these flows constantly run. 

### Set Up

We will use the pre-prepared flows JSONL data. 

If you want to prepare your own, then please use the following Python to create the graph:

```{python}
cim-apps flows --apk-dir <path> --outdir <path>
```

This workflow can take time to explore the flows in the files. The APKs in the test directory can be used
This workflow can take time to explore the flows in the files. The APKs in the test directory can be used

Run Gephi with the App Studies plugin installed. 

Open the results/tiktok/flows folder to load all the *.flows.jsonl files. 

Select the option to either append these to an existing graph if you have opened a flows  file or merge into a new graph. 

The timeline bar should be enabled. 

### Exercise

Set the layout to Force Atlas 2. You may need a stronger gravity for this. 

Set up the appearance. Go to appearance. 

If using flows, we can set up appearance of the nodes to track forms of modality. 

* modality - the initial modality

* modality-effective - the combination of modalities

* modality-primary - the main modality of the flow. 


If you enable the timeline, you can get observe the change over time. 


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: How can you show media flows?

What do you need to set in Gephi to arrange the media flows and use models?
What do you need to set in Gephi to arrange the media flows and use models?


:::::::::::::::::::::::: solution 

## Output

* We can alter the appearance from modality to type. 
* We can alter the appearance from modality to type. 

* We can also alter node size to find sany nodes with large incoming connections. 
* We can also alter node size to find sany nodes with large incoming connections. 

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

### What listens and watches?

The timeline helps us find the networks. We can also explore the data using [Flows Viewer](https://iaine.github.io/app_histories/viewer/sankey.html) to expore individual files in closer form. 


### Exercise

Take one of the flows files from the data. 

Drop it onto the drag and drop part of flows viewer. You should see two buttons and a graph. 

The details section will provide details of the code, such as discovered model names.

What might we begin to infer from this data? How does it link to the network above? 



In this lesson, we construct a network to trace flows between inputs, processing methods, and endpoints, such as network calls. This enables a view onto the way that media is processed and where that can be augmented by using the timeline application in Gephi and AppStudies timeline plugin. 

We return to questions of time. Application histories do not provide manufacturing dates. Instead we use the application version as a substitute marker.