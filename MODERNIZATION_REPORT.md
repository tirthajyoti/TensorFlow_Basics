# Modernization report (work in progress)

Modern TensorFlow/Keras; explicit compat.v1 for graph/session teaching; Keras models replace discontinued Estimator and contrib examples; deterministic offline MNIST/Fashion-MNIST and image fixtures in CI. Intentional error demonstrations are caught explicitly.
Direct-cell checks established successful execution of multiple notebooks; fresh-kernel verification is required on GitHub Actions.

## Regression gate
Python 3.12 and 3.13 GitHub Actions matrix installs requirements, runs pytest, executes every notebook in a fresh kernel, and uploads executed notebooks. No failing notebook is silently excluded. Reduced training budgets and generated data test execution, not model quality.

**Draft: do not merge until both CI jobs are green and any reported failures have been corrected.**

Initial hosted CI exposed incompatibility between NumPy 2.6.0 and TensorFlow 2.22.1; NumPy is now constrained below 2.6.
