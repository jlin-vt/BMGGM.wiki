In this tutorial, we give a brief introduction about how to learn the structure of the graphical model and discuss some of their uses.

## Structure Learning
Graphical models describe the relationships between a set of random variables where nodes represent random variables and edges represent their relationships. One of the main applications of structure learning is knowledge discovery, which requires a graph topology. For example, differential structures between cases and controls show functional relevance to the diseases and thus can help generate systematic insights into mechanisms of complex biological processes.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jlin-vt/BMGGM/images/pathway_network.png" width="50%" height="50%"/></p>

To learn the graph structure for knowledge discovery, one needs to estimate the adjacency matrix, <a href="https://www.codecogs.com/eqnedit.php?latex=$G$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$G$" title="$G$" /></a>. For each pair of variables, <a href="https://www.codecogs.com/eqnedit.php?latex=$j,j'$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$j,j'$" title="$j,j'$" /></a>, if <a href="https://www.codecogs.com/eqnedit.php?latex=$g_{j,j'}&space;=&space;1$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$g_{j,j'}&space;=&space;1$" title="$g_{j,j'} = 1$" /></a>, then these two variables are conditionally dependent. Otherwise, they are conditionally independent. To achieve this, one may visualize covariance matrix <a href="https://www.codecogs.com/eqnedit.php?latex=$\Sigma$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\Sigma$" title="$\Sigma$" /></a>. The results are also known as "relevance network". However, relevance networks usually result in dense graphs since most variables are dependent on most other variables. For example, suppose <a href="https://www.codecogs.com/eqnedit.php?latex=$X_1$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_1$" title="$X_1$" /></a> directly influences <a href="https://www.codecogs.com/eqnedit.php?latex=$X_2$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_2$" title="$X_2$" /></a> which directly influences <a href="https://www.codecogs.com/eqnedit.php?latex=$X_3$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_3$" title="$X_3$" /></a>. Thus, then <a href="https://www.codecogs.com/eqnedit.php?latex=$X_1$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_1$" title="$X_1$" /></a> indirectly influences <a href="https://www.codecogs.com/eqnedit.php?latex=$X_3$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_3$" title="$X_3$" /></a>. One may achieve a relevance network where these three nodes all connected.

One solution is to use graphical models that represent conditional independence relationships (also known as "Markov Networks"). In the above example <a href="https://www.codecogs.com/eqnedit.php?latex=$X_1$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_1$" title="$X_1$" /></a> is conditionally independent of <a href="https://www.codecogs.com/eqnedit.php?latex=$X_3$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_3$" title="$X_3$" /></a> given <a href="https://www.codecogs.com/eqnedit.php?latex=$X_2$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$X_2$" title="$X_2$" /></a>, so there will not be a 1 − 3 edge. In this way, we can achieve a sparse graph.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jlin-vt/BMGGM/images/nodes.png" width="50%" height="50%"/></p>

## Gaussian graphical model
"Gaussian graphical models" refer to a class of undirected graphs or Markov Networks that are able to infer graph structure based on the assumption the data has joint Gaussian distribution. That is,

<div align="center">
    <a href="https://www.codecogs.com/eqnedit.php?latex=\mathbf{x}&space;\sim&space;N(\mathbf{0},\boldsymbol\Sigma)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathbf{x}&space;\sim&space;N(\mathbf{0},\boldsymbol\Sigma)" title="\mathbf{x} \sim N(\mathbf{0},\boldsymbol\Sigma)" /></a>
</div>

The inverse covariance matrix, <a href="https://www.codecogs.com/eqnedit.php?latex=$\Sigma^{-1}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\Sigma^{-1}$" title="$\Sigma^{-1}$" /></a>, indicates conditional dependency between random variables. In other words, the zeros in the inverse covariance matrix <a href="https://www.codecogs.com/eqnedit.php?latex=$\Sigma^{-1}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\Sigma^{-1}$" title="$\Sigma^{-1}$" /></a> correspond to pairs of random variables that are conditionally independent. Then, the problem of estimating the graph is transformed to estimating zeros of <a href="https://www.codecogs.com/eqnedit.php?latex=$\Sigma^{-1}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\Sigma^{-1}$" title="$\Sigma^{-1}$" /></a>.

## Methods
Estimating a inverse covariance matrix is known to be statistically challenging especially for high dimensional data. One can compute the maximum likelihood estimator (MLE) for non-decomposable Gaussian graphical models, also known as "covariance selection".

<div align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\max_{\boldsymbol\Sigma^{-1}>0}&space;\&space;\log\big(\det(\boldsymbol\Sigma^{-1})\big)&space;-&space;\text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\max_{\boldsymbol\Sigma^{-1}>0}&space;\&space;\log\big(\det(\boldsymbol\Sigma^{-1})\big)&space;-&space;\text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1})" title="\max_{\boldsymbol\Sigma^{-1}>0} \ \log\big(\det(\boldsymbol\Sigma^{-1})\big) - \text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1})" /></a>
</div>

In the high dimensional case where the number of observations is less than the number of variables, the sample covariance matrix is singular and thus non-invertible. Another problem will also arise because MLE can hardly yield exact zeros in the inverse covariance matrix. In other words, MLE does not result in sparse graphs thus making it hard to interpret for network analysis.

The most common way to learn sparse graph structure is to perform penalized regression of all nodes to a target node

<div align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\max_{\boldsymbol\Sigma^{-1}>0}&space;\&space;\log\big(\det(\boldsymbol\Sigma^{-1})\big)&space;-&space;\text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1})&space;-&space;\lambda\||\boldsymbol\Sigma^{-1}\||_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\max_{\boldsymbol\Sigma^{-1}>0}&space;\&space;\log\big(\det(\boldsymbol\Sigma^{-1})\big)&space;-&space;\text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1})&space;-&space;\lambda\||\boldsymbol\Sigma^{-1}\||_1" title="\max_{\boldsymbol\Sigma^{-1}>0} \ \log\big(\det(\boldsymbol\Sigma^{-1})\big) - \text{tr}(\hat{\boldsymbol\Sigma}\boldsymbol\Sigma^{-1}) - \lambda\||\boldsymbol\Sigma^{-1}\||_1" /></a>
</div>

where <a href="https://www.codecogs.com/eqnedit.php?latex=$\lambda$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\lambda$" title="$\lambda$" /></a> is a tuning parameter. The solution to this optimization problem is referred to as the "graphical lasso".

## Real Data Analysis
We apply methods described above to reveal the dependence structure for the breast cancer gene expression data. According to literature, American white women were slightly more likely to develop breast cancer than African American, Hispanic, and Asian women. Therefore, our goal is to compare differential networks among racial groups to better understand the genetic difference. In this example, genes can be viewed as random variables. The figure below shows networks for white women and non-white women, where the color represent the pathway (genes can be grouped into pathways).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jlin-vt/BMGGM/images/nw.png" width="50%" height="50%"/></p>
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jlin-vt/BMGGM/images/w.png" width="50%" height="50%"/></p>

The results show that the graph of white women has more edges than that of non-white women which is consistent with the literature.

## Conclusion
We reviewed the background and motivation for dependence network. In specific, we discuss one popular technique, Gaussian graphical model. We demonstrate that Gaussian graphical model is a powerful network analysis under the framework of conditional dependence. In recent years, Gaussian graphical model has been widely used for high-dimensional biological data (microarray, RNA-seq and NGS data) to reconstruct gene regulatory networks.

## Reference
- [Machine Learning: a Probabilistic Perspective](https://www.cs.ubc.ca/~murphyk/MLbook/)
- [The joint graphical lasso for inverse covariance estimation across multiple classes](https://arxiv.org/abs/1111.0324)
- [Ethnicity and breast cancer: Factors influencing differences in incidence and outcome](https://www.ncbi.nlm.nih.gov/pubmed/15770008)
