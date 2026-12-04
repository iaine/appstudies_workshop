---
title: "Trackers"
teaching: 15 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

# Trackers and Data flows
Here we can use the network code to explore the software in the applications to use it as a lens into other things. 

:::::::::::::::::::::::::::::::::::::: questions 

- How can we use the archives to explore App archives?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- How can we look at software change over time?

::::::::::::::::::::::::::::::::::::::::::::::::

## Prep

Install Gephi and the App Studies plugin to enable timelines.

## Trackers

Software Development Kits (SDK) enable applications to use other platforms and software. However, they also pass across data on what is being used, such as logging in using Google. 

We can use these to trace dependencies on other platforms, such as Google, over time. 

### Set Up

We will use the pre-prepared JSONL data. 

If you want to prepare your own, then please use the following Python to create the graph:

```{python}
cim-apps network --apk-dir <path> --outdir <path>
```

Open Gephi

Load the ```network.gexf``` file into Gephi. 

Select Force Atlas 2 and enable the timeline. 


### Exercise

Set the layout to Force Atlas 2. You may need a stronger gravity for this. 

Set up the appearance. Go to appearance. 

What happens when you change the relationship to type or kind? 

If you enable the timeline, you can get observe the change over time. 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: How else can we use this?

Exploring changing platforms can be useful to track their dependencies. 

Waht other concept might be useful in potentially tracing?

:::::::::::::::::::::::: solution 

## Output

* We can begin to test for the "splinternet" and specific platforms being used or not. 

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::