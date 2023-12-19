# STARS – Systematic Threat Analysis of Radiation from Space
Welcome to the STARS project wiki!
The rough outline of the project is given below

```mermaid
graph TD

subgraph Test data pipeline
  A[Pre1 Internal abstract screening] -->|5000 papers to 150 per project| B[Pre2 Internall full text screening]
  B -->|Around 80 included papers per project| C[Pre3 Data extraction]
  C -->|If data not available| D[Pre4 Author contact]
end

subgraph Full data pipeline
  K[Full1 Ai abstract screening] -->|Included papers, about 10 000 per project| L[Full2 Crowd sourcing campaign]
  L -->|Papers that were included by at least 2/5 screeners| M[Full3 Ai full text screening]
  M -->|Papers that were included| N[Full4 Data extraction]
end

A -->|Training data| K
A -->|Training data| L
B -->|Training data|M

```

## Pre1  Internal abstract screening (FINNISHED)
After the initial data collection, the project is separated to pre phase, that uses 5000 randomly sampled papers.
The initial abstract screening was performed in SyRF 
The goals were
- Defining the inclusion exclusion criteria
- Providing training and testing data for the full data pipeline

## Pre2  Internall full text screening (ONGOING)
From the 5000 initial papers approximately 200 papers were included and proceeded to the full text screening.
Done in SYRF as well
The final data structure is:
??

## Pre3 

## Pre4

## Full1 Ai abstract screening (FINISHED)
Done by Emmy 
Link to GitHub repository with more documentation: https://github.com/ESA-RadLab/BERTCSRS 


## Full2 Crowd sourcing abstract screening (ONGOING)

## Full3 Ai full text screening

**Objective:** Given an any pdf of a research paper this model should answer the exclusion/inclusion criteria questions, specified in the corresponding decision tree. If the model performs this well enough it can be used to make include/exclude decisions based on the full data. As the amount of data from the pre phase is really limited (around 150 papers per topic) the approach should be few shot or zero shot learning.

**Code and documentation:** https://github.com/ESA-RadLab/FullTextTagging.git
