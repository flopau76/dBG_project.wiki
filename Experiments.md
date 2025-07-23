
# Experiments
## 1: Encoding of a single haplotype 
TODO: weight + efficiency of the different extensions, depending on the species, the kmer size and number of individuals in the graph

## 2: Encoding of a multiple haplotypes simultaneously
The combined encoding of multiple haplotypes is currently under work. To study this question, we used **g-node-mers** (gnomes), suites of $g$ consecutive nodes. We looked at the occurrence of those g-node-mers within the haplotypes, to evaluate if patches of consecutive nodes appeared multiple times and could be encoded together.

For each unique gnome, we looked at where and how often it appeared in the different haplotypes, depending on the value of $g$. The figure below shows the result for a pangenome built from 23 individuals, representing the diversity of the red-fruited clade of tomatoes. It was made for k=31, on a single chromosome.

On the right axis, the red line shows the percentage of g-node-mers appearing only once across the haplotypes. These are of no interest in the context of memory compaction.

On the left axis, the blue line shows the mean number of occurrences per gnome, while the green line shows the mean number of haplotypes, in which a gnome occurs. The dashed lines correspond to the same values, after filtering out all gnomes which appeared only once.

As expected, increasing $g$ makes it possible to differentiate between more gnomes, which results in a decrease of their average number of occurrences. It should finally tend to one, if the haplotypes are indeed distinct.

Encouragingly, the decrease is slowing down well before reaching the expected limit. For $g=50$, around 60\% of the gnomes appear only once. However, despite a median occurrence at 1, the mean occurrence is still above 5. Further, when looking only at the 40\% which appear more than once, the mean occurrence goes up to 15. This is very encouraging for our goal of data compaction.

![g-node-mer occurrence in tomato](figures/gnome_tomato.png)

When looking more in details at the distribution of the gnomes for a given g, we can note that those can be divided in roughly two categories: the "frequent" gnomes which appear in almost all haplotypes, and the "rare" gnomes which appear in only a few ones.

![g-node-mer occurrence in tomato](figures/gnome_tomato_2.png)