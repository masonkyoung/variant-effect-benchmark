# variant-effect-benchmark

Benchmarking ESM-2 zero-shot missense variant scores against ClinVar classifications.

## Environment
- Python venv at .venv, CPU-only torch. Activate before running anything.
- Scripts in src/, outputs in results/, plots in figures/, raw downloads in data/ (gitignored).
- Each script is standalone, run from the repo root: `python src/01_build_dataset.py`.
  Scripts hand data to each other through CSV files in results/, never by importing each other.

## Conventions
- Print row counts after every filter and every join. Silent row loss is the main failure mode.
- Protein positions are 1-based. The ESM token index for residue N is N (<cls> is index 0).
- Never fabricate a number. If something cannot be computed, raise rather than guess.

## My background - pitch explanations here
I finished UC Berkeley E7 (intro programming and numerical methods) in December 2026.

I know: Python basics, lists/tuples/dicts/sets, slicing, functions, lambda, scope,
control flow, list comprehensions, recursion, try/except/raise, f-strings, common error
types. NumPy: np.array/arange/linspace/zeros/ones, .shape and .size, 1-D and 2-D
indexing, boolean masks with & and |, element-wise math, @ for matrix multiply,
vectorizing instead of looping. Numerical methods: root finding, finite differences,
quadrature, Euler/Heun/RK4, error order and step size. Matplotlib: plot, scatter,
subplots. MATLAB equivalents of most of the above.

I do NOT know: classes and object-oriented programming, pandas, PyTorch, git, or how to
structure a project of several files. File I/O only at a basic level.

So: before you use a class, an object attribute, a pandas idiom, or any torch concept,
explain it in one or two lines. Relate it to NumPy wherever you can - that is my
strongest footing. Show an explicit for loop first, then the vectorized version with a
word on why it is faster. Use a comparison table when two things are similar. Keep
explanations short with one small worked example. Do not just hand me code.
