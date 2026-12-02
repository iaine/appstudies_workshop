---
title: Setup
---



## Data Sets

<!--
FIXME: place any data you want learners to use in `episodes/data` and then use
       a relative link ( [data zip file](data/lesson-data.zip) ) to provide a
       link to it, replacing the example.com link.
-->
Download the [data zip file](https://example.com/FIXME) and unzip it to your Desktop

## Software Setup

You will need a recent copy of [Gephi](https://gephi.org). It needs to be over version 11.1 or the plugin will not work.

You will need the App Studies plugin to enable version timelines. 

::::::::::::::::::::::::::::::::::::::: discussion

### Details

Please install the software using pip in a virtual environment if you are not using Anaconda. 

#### Set up virtual environment

```{python}
python -m venv venv
```
Will use Python to create a virtual environment. 

```{python}
source venv/bin/activate
```
Will activate the virtual environment. 

#### Install CIM Apps Package

```{python}
pip install git+https://github.com/iaine/app_histories
```

This will install the CIM Apps package along with the dependencies.

:::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::: spoiler

### Windows

Use PuTTY

::::::::::::::::::::::::

:::::::::::::::: spoiler

### MacOS

Use Terminal.app

::::::::::::::::::::::::


:::::::::::::::: spoiler

### Linux

Use Terminal

::::::::::::::::::::::::

