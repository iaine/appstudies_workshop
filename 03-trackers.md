---
title: "Trackers"
teaching: 15 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

# Trackers and Data flows


:::::::::::::::::::::::::::::::::::::: questions 

- How can we use the archives to explore App archives?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- How can we look at software change over time?

::::::::::::::::::::::::::::::::::::::::::::::::

## Prep

Install Gephi and the App Studies plugin to enable timelines.

## Trackers

Here we can use the network code to explore the software in the applications to use it as a lens into other things. 

Software Development Kits (SDK) enable applications to use other platforms and software. However, they also pass across data on what is being used, such as logging in using Google. 

We can use these to trace dependencies on other platforms, such as Google, over time. 

### Set Up

We will use the pre-prepared JSONL data. 

If you want to prepare your own, then please use the following Python to create the graph:

```{python}
cim-apps network --apk-dir <path> --outdir <path>
```

## Introduction

In this lesson, we will look at trackers that can be traced through Software Development Kits (SDK). 

Open Gephi

Load the ```network.gexf``` file into Gephi. 


### Exercise

Set the layout to Force Atlas 2. You may need a stronger gravity for this.
I suggest a scaling of 200.0 with a stronger gravity checked to set up the initial layout. 

Set up the appearance. In the layout field, keep nodes and partition selected. Use the drop down to get an overview by filtering on one of 'category', 'kind', or 'tracker'

What happens when you change the relationship to type or kind? 

If you enable the timeline, you can get observe the change over time. 


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: How else can we use this?

Exploring changing platforms can be useful to track their dependencies. 

Waht other concept might be useful in potentially tracing?

:::::::::::::::::::::::: solution 

## Output

* We can begin to test for the "splinternet" and specific platforms being used or not. 

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

In this lesson, we defined trackers and SDKs and then traced their presence within applications. We then use Gephi to build an timeline to explore its evolution over time. 

We return to questions of time. Application histories do not provide manufacturing dates. Instead we use the Android version as a substitute marker.