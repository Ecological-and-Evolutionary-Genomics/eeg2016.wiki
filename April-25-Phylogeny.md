### Maximum Parsimony
https://en.wikipedia.org/wiki/Maximum_parsimony_(phylogenetics)

"Maximum parsimony is an optimality criterion under which the phylogenetic tree that minimizes the total number of character-state changes is to be preferred. Under the maximum-parsimony criterion, the optimal tree will minimize the amount of homoplasy (i.e., convergent evolution, parallel evolution, and evolutionary reversals). In other words, under this criterion, the shortest possible tree that explains the data is considered best. The principle is akin to Occam's razor, which states that—all else being equal—the simplest hypothesis that explains the data should be selected."

### Distance methods

![](https://www.mun.ca/biology/scarr/Transitions_&_Transversions.gif)
https://www.mun.ca/biology/scarr/Transitions_vs_Transversions.html

"DNA substitution mutations are of two types. Transitions are interchanges of two-ring purines (A  G) or of one-ring pyrimidines (C  T): they therefore involve bases of similar shape. Transversions are interchanges of purine for pyrimidine bases, which therefore involve exchange of one-ring and two-ring structures. 

Although there are twice as many possible transversions, because of the molecular mechanisms by which they are generated, transition mutations are generated at higher frequency  than transversions. As well, transitions are less likely to result in amino acid substitutions (due to "wobble"), and are therefore more likely to persist as "silent substitutions" in populations as single nucleotide polymorphisms (SNPs)."

https://homes.cs.washington.edu/~ruzzo/courses/gs559/09wi/lectures/7A_distance.pdf

- First choose a model:
  - Jukes-Cantor (JC): all mutations equally likely
  - Kimura 2-parameter (K2P): transitions (A-G, C-T) more like than transversions
  - Felsentstein 84 (F84): K2P plus unequal base frequencies
  - Generalized Time Reversible (GTR): 

- Then, choose a tree-ing algorithm
  - Minimum evolution / neighbor joining (least squares) most common
  - Molecular clock / UPMGA (constant rate) can be useful


### Maximum Likelihood
http://ib.berkeley.edu/courses/ib200a/lect/ib200a_lect11_Will_likelihood.pdf

"Likelihood is defined to be a quantity proportional to the probability of observing the data given
the model, P(D|M). Thus, if we have a model (i.e. the tree and parameters), we can calculate the
probability the observations would have actually been observed as a function of the model. We
then examine this likelihood function to see where it is greatest, and the value of the parameter of
interests (usually the tree and/or branch lengths) at that point is the maximum likelihood estimate
of the parameter."

### Bayesian Phylogenetics

- Bayes Theorem allows the calculation of the probability of the hypothesis given the data, compared to ML which calculates the probability of the data given the hypothesis

- use if you care more about the distributions of parameters than the shape of the tree

- in practice, prior probabilities are impossible to know, but sometimes don't really matter

- "Bayesian inference also incorporates a model of evolution and the main advantages over MP and ML are that it is computationally more efficient than traditional methods, it quantifies and addresses the source of uncertainty and is able to incorporate complex models of evolution."
    - https://en.wikipedia.org/wiki/Bayesian_inference_in_phylogeny
