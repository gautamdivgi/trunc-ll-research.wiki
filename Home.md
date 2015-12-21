# Hello!!!
Welcome to my research wiki. This repo is primarily the source code for all Ph.D. activities from 2006-2014. This repo will contain the source code for various components that have gone into the thesis and the wiki endeavors to provide for an explanation. Below is a brief outline of the research conducted. For each section of the research there will be a separate page created.

# Use Policy
Please feel free to use the source code. However, keep in mind that this wasn't created for industrial use. There could be bugs, etc. Please add issues in the issues log. As always - Caveat Emptor!!!

If you are using code from here you will need to read the [papers listed](Published Papers). Please cite them in your publications. The list of publications has a research category field which will correspond to one or more of the subsections under the research outline.

# Research Outline
The following main areas are being tackled at the moment. Detailed page wiki's will be added for newer publications. But the older completed work will not contain the details. Please refer to the papers for information on that. The wiki's will be "abandoned" once there is a publication in progress. If the wiki notes it the reader is generally better off looking at the publication.

## Commercial Wi-Fi Analysis
This takes traffic data from the billing system of a commercial Wi-Fi and looks at various aspects of traffic and user behavior. This is generally simple data analysis that is of interest when researchers or companies try to build commercial data products. One specific aspect of this section that stands out is the development of a similarity index for CDF's. Given two empirical CDF's the method allows for an easy determination of how similar (or dissimilar) the distributions are without having to fit them to any well known distributions.

## T-LL, FITMIN and MDE
While trying to fit distributions to the data from commercial Wi-Fi a requirement presented itself that the distributions tail had to be flexible. This is necessary to avoid creating multiple models for each classification of traffic. The truncated log-logistic distribution was invented at this point. Another problem was that fitting the distribution to the data using regular MLE or MME methods generally yielded suboptimal results. The solution was to use a minimum distance estimation (MDE) method with a not so well-known criteria called FITMIN.

## K-S, A-D and MDE
The use of FITMIN as an MDE criteria isn't ideal. The reason being that the goodness-of-fit computation for FITMIN is not widely known and doesn't have wide acceptance in statistics. A better method is to look at using the Anderson-Darling (A-D) or the Kolmogorov-Smirnov (K-S) tests with MDE. There have been issues with convergence when using the A-D test with fsolve. K-S needs the use of a simplex method. Another area to research is for heavy-tailed distributions whether the ideal goodness-of-fit is not K-S but the weighted K-S test. This is the current focus of research.

As a part of this the plan is to also come up with solvers for dPLN and lognormal distributions.

## dPLN <-> GBM as T-LL <-> What??
The attractiveness of dPLN is that a generational process can be used to explain the evolution of the system that the data represents. The T-LL does not have such a process yet. However, this is essential since plain fitting does not explain much. The distribution cannot explain the process behind the data. If that process cannot be identified controlling the process is not possible. The T-LL is a much simpler distribution. Hence, easier to use. However, the focus of this research will be to develop a process that can generate T-LL data.

# Conclusions
This is pretty much the end of all straggler ideas from the Ph.D. thesis. As more come up they will be added here and the wiki will be curated. 
