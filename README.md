# Fidy Heritiana Andrianarivony

**Analysis of algorithms · Analytic combinatorics · Statistical data analysis**

Temporary lecturer and researcher (ATER), Université de Montpellier —
Institut Montpelliérain Alexander Grothendieck (IMAG).

PhD in Mathematics — Université de Fianarantsoa & Université de Montpellier.

I study how the structure and distribution of data influence the behaviour of
algorithms. My research combines mathematical proofs, generating functions,
combinatorial models and computational experiments. Here I share research code,
data and interactive demonstrations to help others explore and reproduce the
results.

[ORCID: 0009-0008-5371-3262](https://orcid.org/0009-0008-5371-3262)

## Interactive research projects

### Random oriented hierarchies made of chains

Study a random model of oriented hierarchies whose blocks are implicative
chains: an Ewens partition conditioned on every block being a chain. The number
of blocks grows like n<sup>3/5</sup> with Gaussian fluctuations, and the largest
block follows a Gumbel law. Run the random experiment, draw exact samples,
compare the exact laws with their limits, and fit the model to real hierarchies.

[Try the chain-model demo](https://oriented-chains.streamlit.app/)
· [Notebook in Colab](https://colab.research.google.com/github/Fidy-Heritiana/A-random-model-for-oriented-hierarchies-asymptotics-simulations-and-real-data-analysis/blob/main/demo.ipynb)
· [Notebook in Binder](https://mybinder.org/v2/gh/Fidy-Heritiana/A-random-model-for-oriented-hierarchies-asymptotics-simulations-and-real-data-analysis/main?labpath=demo.ipynb)
· [Source code and data](https://github.com/Fidy-Heritiana/A-random-model-for-oriented-hierarchies-asymptotics-simulations-and-real-data-analysis)
· [Citable software release](https://doi.org/10.5281/zenodo.24799480)

### Geometrically cohesive oriented hierarchies

Build oriented hierarchies with the exact maximum-cohesion rule of statistical
implicative analysis (heap and quadratic matrix-tournament implementations),
compare it with the two-stage greedy selection, and apply both to three public
data sets of test responses: fraction subtraction, ECPE and TIMSS 2003.

[Try the cohesion demo](https://oriented-hierarchies-sia.streamlit.app/)
· [Notebook in Colab](https://colab.research.google.com/github/Fidy-Heritiana/Oriented-Hierarchies-SIA/blob/main/demo.ipynb)
· [Source code and data](https://github.com/Fidy-Heritiana/Oriented-Hierarchies-SIA)
· [Citable software release](https://doi.org/10.5281/zenodo.24544349)

### Quicksort under the Mallows distribution

Explore how an input distribution affects the number of comparisons made by
first-pivot Quicksort. Compare finite-size means and variances with simulations,
and inspect moment convergence and normal approximations.

[Try the Quicksort demo](https://quicksort-mallows-ak6ykvfg6rf4taeffvvgbc.streamlit.app/)
· [Source code and documentation](https://github.com/Fidy-Heritiana/Quicksort-Mallows)
· [Citable software release](https://doi.org/10.5281/zenodo.24186089)

### Greedy construction of oriented hierarchies

Investigate a greedy algorithm for constructing oriented hierarchies, a
classification model used in statistical implicative analysis. Explore
parameter sensitivity and compare running times.

[Try the greedy-algorithm demo](https://greedy-oriented-hierarchy.streamlit.app/)
· [Source code and experiments](https://github.com/Fidy-Heritiana/Study-of-the-greedy-algorithm-for-constructing-an-oriented-hierarchy)
· [Citable software release](https://doi.org/10.5281/zenodo.24129903)

### Comparing Gras's algorithm with an optimized algorithm

Compare two methods for constructing oriented hierarchies on simulated data.
This project accompanies the study published in *Annals of Mathematics and
Artificial Intelligence*.

[Try the algorithm-comparison demo](https://gras-oriented-hierarchy.streamlit.app/)
· [Source code and datasets](https://github.com/Fidy-Heritiana/Gras-algorithm-for-constructing-an-oriented-hierarchy)
· [Research article](https://doi.org/10.1007/s10472-025-10001-1)
· [Citable software release](https://doi.org/10.5281/zenodo.24185484)

## Research interests

- Probabilistic analysis of algorithms and the influence of input distributions.
- Analytic combinatorics, generating functions and random generation.
- Random partitions (Ewens and Gibbs partitions), saddle-point asymptotics and
  limit laws.
- Oriented hierarchies, statistical implicative analysis and association rules.

Further code: [Boltzmann sampling of oriented hierarchy structures](https://github.com/Fidy-Heritiana/Random-generation-of-the-oriented-hierarchy-structure).

## Selected publications

- **Andrianarivony, F., Ravelomanana, V., Régnier, J.-C., & Raherinirina, A. (2026).**
  [Combinatorial and algorithmic analysis of oriented hierarchies in statistical implicative analysis](https://doi.org/10.1007/s10472-025-10001-1).
  *Annals of Mathematics and Artificial Intelligence*, **94**, 605–646.

- **Andrianarivony, F. H., Cortella, A., Salone, J.-J., Durand-Guerrier, V., & Raherinirina, A. (2024).**
  [Extraction des règles d’association basée sur la mesure classique d’intensité d’implication : application en didactique des mathématiques](https://doi.org/10.46298/arima.12231).
  *ARIMA*, **40**.

## Reproducing and citing the work

Each project links to its code and documentation. For the featured software,
the Zenodo links identify archived releases. When reproducing an experiment,
record the release or commit, parameters and random seed, and use the citation
information provided in the corresponding repository.

## En français

Docteur en mathématiques et ATER à l’Université de Montpellier (IMAG), je
travaille sur l’analyse des algorithmes, la combinatoire analytique et l’analyse
statistique des données. Je m’intéresse notamment au coût des algorithmes, aux
partitions aléatoires et aux hiérarchies orientées en analyse statistique
implicative. Ces dépôts donnent accès aux codes, aux simulations
et aux démonstrations interactives associés à mes travaux.
