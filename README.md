# Goldbach's Conjecture after the Generalised Riemann Hypothesis

What remains of Goldbach's conjecture once the Generalised Riemann Hypothesis is proved.

Goldbach's conjecture states that every even number greater than two is the sum of two primes.
Much of what is known about it has been proved under the Generalised Riemann Hypothesis (GRH).
Here, the weighted number of representations of an even number is written as an exact sum of a
main term, a linear sum over Dirichlet characters of small modulus, a bilinear term and a
remainder with explicit bounds. Under GRH the linear term is negligible, and the whole problem
rests on the bilinear term. This repository does not contain a proof of the conjecture. It
contains the numerical experiments that check the decomposition and measure its terms.

<img width="2685" height="1106" alt="Figure1" src="https://github.com/user-attachments/assets/71070fc8-c9a5-4a46-8a70-ae24d78c7f86" />


Paper:

H. Ugail, Is every even number the sum of two primes? What remains of Goldbach's conjecture after the
Generalised Riemann Hypothesis, 2026, under review. 


Notebook: goldbach\_after\_grh\_experiments.ipynb

## Installation

```
git clone https://github.com/ugail/Goldbach-Conjecture-after-Generalised-Riemann-Hypothesis.git
cd Goldbach-Conjecture-after-Generalised-Riemann-Hypothesis
pip install -r requirements.txt
```

Python 3.10 or later with NumPy, SymPy, pandas and Matplotlib. The notebook is self-contained
and runs on Google Colab without installing anything.

## Reproducibility

The notebook reproduces every number, table and figure in the paper. It computes the worked
example for n = 1000, checks the character form of the linear term, verifies the exact
decomposition for all n up to 2^21, draws Figure 1 and runs the Liouville experiment up to 2^23.
All computations are deterministic. With the default settings the notebook runs in about a
minute and needs under 3 GB of memory.

## Citing

1. H. Ugail, Is every even number the sum of two primes? What remains of Goldbach's conjecture
after the Generalised Riemann Hypothesis, 2026, https://doi.org/10.21203/rs.3.rs-12017958/v1

## Licence

MIT

