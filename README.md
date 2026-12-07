# Social Network Community Detection Explorer

An interactive research tool developed by Robyn Martin at the University of Arkansas at Little Rock, focusing on comparative algorithm evaluation, overlapping community detection, and enhanced visualization techniques.

## Access the Tool
- [Documentation website](https://rrmartin-rnds.github.io/Community-Detection-Explorer/)
- [Launch the interactive explorer](https://social-network-community-detection-explorer.streamlit.app)

## Overview

The explorer evaluates community detection algorithms against ground truth community memberships and provides enhanced bipartite network visualizations designed to identify specific strengths and weaknesses in algorithm performance. The visualization framework extends beyond traditional community structure visualization by distinguishing correctly assigned, incorrectly assigned, and missed community memberships, including overlapping memberships and unmatched predicted communities.

## Key Features

Comparative evaluation of community detection algorithms

Overlapping community membership visualization

Visual identification of false-positive and false-negative memberships

Identification of unmatched predicted communities

Precision, recall, F1 score, edit distance, and extended modularity

Ground truth network, relationship, and membership density measurements

Consistent network layouts across algorithm comparisons

Benchmark datasets and custom dataset uploads

Evaluation of externally generated community predictions

Interactive graph customization

## Research Objectives

Evaluate the effectiveness of existing community detection techniques.

Examine the relationship between modularity and ground truth membership recovery.

Explore opportunities for algorithm refinement through enhanced diagnostic visualization.

Support the evaluation of overlapping community detection methods.

## Citation

Martin, R. (2026). Social Network Community Detection Explorer [Computer software]. https://social-network-community-detection-explorer.streamlit.app

Research prototype; results are preliminary. No DOI or software license is asserted here. Dataset terms and institutional requirements should be reviewed before public distribution.
## References and Acknowledgments

The following references acknowledge the established community detection algorithms, evaluation metrics, and benchmark datasets supported by the explorer. Their inclusion does not imply that these publications informed the development of the enhanced diagnostic visualization framework.

### Supported Community Detection Algorithms

- **Girvan–Newman:** Girvan, M., & Newman, M. E. J. (2002). Community structure in social and biological networks. *Proceedings of the National Academy of Sciences, 99*(12), 7821–7826. https://doi.org/10.1073/pnas.122653799
- **Label Propagation:** Raghavan, U. N., Albert, R., & Kumara, S. (2007). Near linear time algorithm to detect community structures in large-scale networks. *Physical Review E, 76*(3), Article 036106. https://doi.org/10.1103/PhysRevE.76.036106
- **Louvain:** Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *Journal of Statistical Mechanics: Theory and Experiment, 2008*(10), Article P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008
- **K-Clique Percolation:** Palla, G., Derényi, I., Farkas, I., & Vicsek, T. (2005). Uncovering the overlapping community structure of complex networks in nature and society. *Nature, 435*, 814–818. https://doi.org/10.1038/nature03607
- **SLPA:** Xie, J., Szymanski, B. K., & Liu, X. (2011). SLPA: Uncovering overlapping communities in social networks via a speaker-listener interaction dynamic process. In *2011 IEEE 11th International Conference on Data Mining Workshops* (pp. 344–349). IEEE. https://doi.org/10.1109/ICDMW.2011.154
- **COPRA-inspired method:** Gregory, S. (2010). Finding overlapping communities in networks by label propagation. *New Journal of Physics, 12*(10), Article 103018. https://doi.org/10.1088/1367-2630/12/10/103018
- **DEMON:** Coscia, M., Rossetti, G., Giannotti, F., & Pedreschi, D. (2012). DEMON: A local-first discovery method for overlapping communities. In *Proceedings of the 18th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 615–623). Association for Computing Machinery. https://doi.org/10.1145/2339530.2339630
- **BigCLAM:** Yang, J., & Leskovec, J. (2013). Overlapping community detection at scale: A nonnegative matrix factorization approach. In *Proceedings of the Sixth ACM International Conference on Web Search and Data Mining* (pp. 587–596). Association for Computing Machinery. https://doi.org/10.1145/2433396.2433471
- **Greedy Modularity:** Clauset, A., Newman, M. E. J., & Moore, C. (2004). Finding community structure in very large networks. *Physical Review E, 70*(6), Article 066111. https://doi.org/10.1103/PhysRevE.70.066111
- **Leiden:** Traag, V. A., Waltman, L., & van Eck, N. J. (2019). From Louvain to Leiden: Guaranteeing well-connected communities. *Scientific Reports, 9*, Article 5233. https://doi.org/10.1038/s41598-019-41695-z
- **Infomap:** Rosvall, M., & Bergstrom, C. T. (2008). Maps of random walks on complex networks reveal community structure. *Proceedings of the National Academy of Sciences, 105*(4), 1118–1123. https://doi.org/10.1073/pnas.0706851105
- **Walktrap:** Pons, P., & Latapy, M. (2006). Computing communities in large networks using random walks. *Journal of Graph Algorithms and Applications, 10*(2), 191–218. https://doi.org/10.7155/jgaa.00124
- **Fluid Communities:** Parés, F., Garcia-Gasulla, D., Vilalta, A., Moreno, J., Ayguadé, E., Labarta, J., Cortés, U., & Suzumura, T. (2018). Fluid communities: A competitive, scalable and diverse community detection algorithm. In C. Cherifi, H. Cherifi, M. Karsai, & M. Musolesi (Eds.), *Complex networks & their applications VI* (pp. 229–240). Springer. https://doi.org/10.1007/978-3-319-72150-7_19

The COPRA-inspired implementation uses fixed-round propagation and is not an exact reproduction of the original COPRA algorithm. Traditional agglomerative clustering uses shortest-path distances and average linkage. The explorer also includes a preliminary research algorithm under development.

### Evaluation Metrics

- **Modularity:** Newman, M. E. J., & Girvan, M. (2004). Finding and evaluating community structure in networks. *Physical Review E, 69*(2), Article 026113. https://doi.org/10.1103/PhysRevE.69.026113
- **Extended modularity (EQ):** Shen, H., Cheng, X., Cai, K., & Hu, M.-B. (2009). Detect overlapping and hierarchical community structure in networks. *Physica A: Statistical Mechanics and its Applications, 388*(8), 1706–1712. https://doi.org/10.1016/j.physa.2008.12.021

### Benchmark Datasets

- **Learning Social Circles:** McAuley, J., & Leskovec, J. (2012). Learning to discover social circles in ego networks. *Advances in Neural Information Processing Systems, 25*. [Author dataset resources](https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html). [Kaggle competition dataset](https://www.kaggle.com/competitions/learning-social-circles/data).
- **Zachary's Karate Club:** Zachary, W. W. (1977). An information flow model for conflict and fission in small groups. *Journal of Anthropological Research, 33*(4), 452–473. https://doi.org/10.1086/jar.33.4.3629752
- **American College Football:** Girvan and Newman (2002), cited above under supported algorithms. [Original benchmark archive (football.zip)](https://public.websites.umich.edu/~mejn/netdata/football.zip).

### Software Libraries and Dependencies

The explorer uses established software libraries, including [NetworkX](https://networkx.org/), [SciPy](https://scipy.org/), [igraph](https://igraph.org/python/), and [CDlib](https://cdlib.readthedocs.io/), for network analysis and algorithm implementations. The interactive application and visualization use [Streamlit](https://streamlit.io/) and [Matplotlib](https://matplotlib.org/).

