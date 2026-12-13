# Uncertainty and Bayesian networks

Assignment for the Artificial Intelligence course (CS3081) at Effat University, 2026.

The notebook builds a Bayesian network in Python with [pgmpy](https://pgmpy.org/) and answers questions about it in three ways, then compares them:

1. **Build the network:** variables and their conditional probability tables (CPDs).
2. **Exact inference** with Variable Elimination, for example P(heatwave | cancel = yes).
3. **Approximate inference** with rejection sampling over 10,000 samples.
4. **Comparison:** the exact answer was 0.5367, matching my hand calculation, and sampling gave 0.5430. The gap comes from the randomness of sampling and shrinks with more samples.

The PDF has the written exercises worked by hand.

## Files

- `bayesian_network_assignment.ipynb`: the Python part (Exercise 5c)
- `CS3081_Assignment3_Rawad_Osabi.pdf`: the written exercises

## Run it

```
pip install -r requirements.txt
jupyter notebook bayesian_network_assignment.ipynb
```

Or open the notebook in Google Colab.

---

More of my work: [rawadosabi.github.io](https://rawadosabi.github.io)
