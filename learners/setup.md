---
title: Setup
---



## Data Sets

Download the [data zip file](https://livewarwickac-my.sharepoint.com/my?id=%2Fpersonal%2Fu1875067%5Flive%5Fwarwick%5Fac%5Fuk%2FDocuments%2Fapp%5Fworkshop&ga=1&share=cgrv3GRyIXrzT6IIQ5yiHBBtEgUDiL3IXRQ8tBk%5F%5FgEqxhpbaQ) and unzip it to your Desktop.

## Software Setup

You will need a recent copy of [Gephi](https://gephi.org). It needs to be over version 11.1 or the plugin will not work.

You will need the App Studies plugin to enable version timelines. It is available from the data set zip file. 

::::::::::::::::::::::::::::::::::::::: discussion

### Details

Please install the software using pip in a virtual environment if you are not using Anaconda. 

#### Set up virtual environment

If you are on a Mac, you may need to change python to python3. 
```{python}
python -m venv venv
```
We will use Python to create a virtual environment. 

```{python}
source venv/bin/activate
```
Will activate the virtual environment. 

You will need a Jupyter notebook and Pandas to run the code. 

```python
pip install jupyter pandas
```

#### Install CIM Apps Package

```{python}
pip install "cim_app_histories[viz] @ git+https://github.com/iaine/app_histories"
```

This will install the CIM Apps package along with the dependencies to analyse the code. 


:::::::::::::::::::::::::::::::::::::::::::::::::::