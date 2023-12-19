# STARS – Systematic Threat Analysis of Radiation from Space
Welcome to the STARS project wiki!
The rough outline of the project is given below

```mermaid
graph TD

subgraph Test data pipeline
  A[A1 Internal abstract screening] -->|5000 papers to 150 per project| B[A2 Internall full text screening]
  B -->|Around 80 included papers per project| C[A3 Data extraction]
  C -->|If data not available| D[A4 Author contact]
end

subgraph Full data pipeline
  K[B1 Ai abstract screening] -->|Included papers, about 10 000 per project| L[B2 Crowd sourcing campaign]
  L -->|Papers that were included by at least 2/5 screeners| M[B3 Ai full text screening]
  M -->|Papers that were included| N[B4 Data extraction]
end

A -->|Training data| K
A -->|Training data| L
B -->|Training data|M

```