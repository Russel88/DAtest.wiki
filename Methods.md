**Note:** *mvabund* is not included by default in the various functions, as it is slow. It can be included by including "mva" in the `tests` argument.

----------------
### Overview of methods
<table>
<thead>
<tr class="header">
<th></th>
<th align="left">Abbr. (link)</th>
<th align="left">Response</th>
<th align="left">Paired/Blocked</th>
<th align="left">Covars</th>
<th align="left">Normalization</th>
<th align="left">Transf.</th>
<th align="left">Model</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ANCOM-BC</td>
<td align="left"><a href="https://www.nature.com/articles/s41467-020-17041-7">abc</a></td>
<td align="left">All</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">Bias-correction</td>
<td align="left"></td>
<td align="left">Log-linear</td>
</tr>
<tr class="even">
<td>ALDEx2</td>
<td align="left"><a href="http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0067019">adx</a></td>
<td align="left">Two-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">ILR</td>
<td align="left"></td>
<td align="left">Poisson/Dirichlet</td>
</tr>
<tr class="odd">
<td>ANOVA</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Analysis_of_variance">aov</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>ANOVA - ALR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Analysis_of_variance">aov</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">ALR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>ANOVA - CLR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Analysis_of_variance">aov</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">CLR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>ANOVA log</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Analysis_of_variance">lao</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left">Log (3)</td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>ANOVA log #2</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Analysis_of_variance">lao2</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">TSS</td>
<td align="left">Log</td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>baySeq</td>
<td align="left"><a href="https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-422">bay</a></td>
<td align="left">Two-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">Quantile (4)</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="odd">
<td>Correlation - Pearson</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Pearson_correlation_coefficient">pea</a></td>
<td align="left">Quantitative</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Bivariate Normal</td>
</tr>
<tr class="even">
<td>Correlation - Spearman</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient">spe</a></td>
<td align="left">Quantitative</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="odd">
<td>DESeq2</td>
<td align="left"><a href="https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8">ds2x</a></td>
<td align="left">Categorical</td>
<td align="left">Yes, as covariate</td>
<td align="left">Yes</td>
<td align="left">RLE</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="even">
<td>DESeq2 man. geoMeans</td>
<td align="left"><a href="https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8">ds2</a></td>
<td align="left">Categorical</td>
<td align="left">Yes, as covariate</td>
<td align="left">Yes</td>
<td align="left">RLE (5)</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="odd">
<td>EdgeR - Exact test</td>
<td align="left"><a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2796818/">ere</a></td>
<td align="left">Two-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">TMM</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="even">
<td>EdgeR - Exact test2</td>
<td align="left"><a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2796818/">ere2</a></td>
<td align="left">Two-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">RLE</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="odd">
<td>EdgeR - Quasi likelihood</td>
<td align="left"><a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2796818/">erq</a></td>
<td align="left">All</td>
<td align="left">Yes, as covariate</td>
<td align="left">Yes</td>
<td align="left">TMM</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="even">
<td>EdgeR - Quasi likelihood2</td>
<td align="left"><a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2796818/">erq2</a></td>
<td align="left">All</td>
<td align="left">Yes, as covariate</td>
<td align="left">Yes</td>
<td align="left">RLE</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="odd">
<td>Friedman Rank Sum test</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Friedman_test">fri</a></td>
<td align="left">Multi-class</td>
<td align="left">Exclusively</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="even">
<td>GLM - Negative binomial</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Negative_binomial_distribution">neb</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="odd">
<td>GLM - Poisson</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Poisson_distribution">poi</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Poisson</td>
</tr>
<tr class="even">
<td>GLM - Quasi-poisson</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Quasi-likelihood">qpo</a></td>
<td align="left">All</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Quasi-poisson</td>
</tr>
<tr class="odd">
<td>GLM - ZI Negative Binomial</td>
<td align="left"><a href="https://cran.r-project.org/web/packages/pscl/index.html">znb</a></td>
<td align="left">All</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Zero-inflated Negative binomial</td>
</tr>
<tr class="even">
<td>GLM - ZI Poisson</td>
<td align="left"><a href="https://cran.r-project.org/web/packages/pscl/index.html">zpo</a></td>
<td align="left">All</td>
<td align="left">No</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Zero-inflated Poisson</td>
</tr>
<tr class="odd">
<td>Kruskal-Wallis test</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Kruskal%E2%80%93Wallis_one-way_analysis_of_variance">kru</a></td>
<td align="left">Multi-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="even">
<td>LIMMA</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">lim</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>LIMMA - ALR</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">lim</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">ALR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>LIMMA - CLR</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">lim</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">CLR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>LIMMA log</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">lli</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left">Log (3)</td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>LIMMA log #2</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">lli2</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS</td>
<td align="left">Log</td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>LIMMA voom</td>
<td align="left"><a href="https://link.springer.com/chapter/10.1007%2F0-387-29362-0_23?LI=true">vli</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TMM</td>
<td align="left">Voom</td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Linear regression</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Linear_regression">lrm</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>Linear regression - ALR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Linear_regression">lrm</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">ALR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Linear regression - CLR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Linear_regression">lrm</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">CLR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>Linear regression log</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Linear_regression">llm</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS (2)</td>
<td align="left">Log (3)</td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Linear regression log #2</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Linear_regression">llm2</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">TSS</td>
<td align="left">Log</td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>MetagenomeSeq featuremodel</td>
<td align="left"><a href="https://bioconductor.org/packages/release/bioc/html/metagenomeSeq.html">msf</a></td>
<td align="left">Two-class</td>
<td align="left">No</td>
<td align="left">No</td>
<td align="left">CSS</td>
<td align="left"></td>
<td align="left">Zero-inflated Lognormal</td>
</tr>
<tr class="even">
<td>MetagenomeSeq ZIG</td>
<td align="left"><a href="https://www.nature.com/nmeth/journal/v10/n12/full/nmeth.2658.html">zig</a></td>
<td align="left">All</td>
<td align="left">Yes, as random effects</td>
<td align="left">Yes</td>
<td align="left">CSS</td>
<td align="left">Log</td>
<td align="left">Zero-inflated Gaussian</td>
</tr>
<tr class="odd">
<td>Mvabund</td>
<td align="left"><a href="http://onlinelibrary.wiley.com/doi/10.1111/j.2041-210X.2012.00190.x/full">mva</a></td>
<td align="left">All</td>
<td align="left">Yes, as covariate</td>
<td align="left">Yes</td>
<td align="left">None (1)</td>
<td align="left"></td>
<td align="left">Negative Binomial</td>
</tr>
<tr class="even">
<td>Permutation test</td>
<td align="left"><a href="https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-016-0208-8">per</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="odd">
<td>Quade test</td>
<td align="left"><a href="http://rcompanion.org/handbook/F_11.html">qua</a></td>
<td align="left">Multi-class</td>
<td align="left">Exclusively</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="even">
<td>SAMseq</td>
<td align="left"><a href="http://statweb.stanford.edu/~tibs/SAM/">sam</a></td>
<td align="left">All</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">Resampling</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
<tr class="odd">
<td>Welch t.test</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Welch%27s_t-test">ttt</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Welch t.test - ALR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Welch%27s_t-test">ttt</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">ALR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>Welch t.test - CLR</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Welch%27s_t-test">ttt</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">CLR</td>
<td align="left"></td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Welch t.test log</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Welch%27s_t-test">ltt</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left">Log (3)</td>
<td align="left">Gaussian</td>
</tr>
<tr class="odd">
<td>Welch t.test log #2</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Welch%27s_t-test">ltt2</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">TSS</td>
<td align="left">Log</td>
<td align="left">Gaussian</td>
</tr>
<tr class="even">
<td>Welch t.test Rank-normalization</td>
<td align="left"><a href="https://doi.org/10.1093/bib/bbab059">ttr</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">Rank</td>
<td align="left"></td>
<td align="left">(Gaussian)</td>
</tr>
<tr class="odd">
<td>Wilcoxon</td>
<td align="left"><a href="https://en.wikipedia.org/wiki/Mann%E2%80%93Whitney_U_test">wil</a></td>
<td align="left">Two-class</td>
<td align="left">Yes</td>
<td align="left">No</td>
<td align="left">TSS (2)</td>
<td align="left"></td>
<td align="left">Nonparametric</td>
</tr>
</tbody>
</table>

##### Table descriptions:

-   (1): Log of library sizes used as offset when `relative = TRUE`
-   (2): None when `relative = FALSE`
-   (3): Log transformation is done before normalization (as opposed to after)
-   (4): This can be be changed to TSS or TMM
-   (5): This version of DESeq2 uses manual geometric means which handle
    zeroes differently than the default. See more
    [here](https://github.com/joey711/phyloseq/issues/387)
-   TSS: Total Sum Scaling
-   TMM: Trimmed Mean by M-value
-   RLE: Relative Log Expression
-   CSS: Cumulative Sum Scaling
-   ILR: Isometric Log-Ratio
-   ALR: Additive Log-Ratio
-   CLR: Centered Log-Ratio

#### Paired permutation test

A paired permutation test is implemented specifically for this package.
The test is similar to the original, but with a different test statistic
and permutation scheme. The permutations are constrained in the paired
version such that the predictor is only permuted within each level of
the paired argument (e.g. subjects). The test statistic first finds the
log-ratio between the two predictor levels (e.g. case and control) for
each level of the paired argument and the final statistic is the mean of
these log-ratios.

### Is your favorite method missing?

Either add it yourself [(see under 'Extra features')](https://github.com/Russel88/DAtest/wiki/extra-features#adding-user-defined-methods),
or suggest it in a [GitHub issue](https://github.com/Russel88/DAtest/issues)

