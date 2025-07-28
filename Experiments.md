
# Experiments
## 1a: Performances of the greedy encoder
Used data:
- red-fruited tomato
- available on Zenodo at https://zenodo.org/records/7937947
- 22 haplotypes of chromosome 2 (around 55 M base-pairs each)

Compacted de Bruijn graph, built with [ggcat](https://github.com/algbio/ggcat):
- k = 31
- canonical
- 2 543 814 nodes
- nb edges ?
- average unitig size ?

Greedy encoding (see [Code explanation](Code-explanation.md#greedy-encoding)) of the 22 haplotypes separately, with default thresholds:
- for repetition: 
    - window size: 256
    - minimum repetition length: 10
- for target nodes:
    - minimum distance: 10
    - maximum distance: 100

Results:  
The following table shows, for each type of encoding (*Target node*, *Next nucleotide* and *Repetition*), what percentage of the nodes it encodes and at which cost.

| Type  | Encoded nodes (%) | Cost (%) | Efficiency (bits / node) |
|:-----:|:-----------------:|:--------:|:------------------------:|
| TN    | 65.58             | 57.72    | 1.69                     |
| NN    | 32.29             | 40.33    | 2.39                     |
| R     | 2.13              | 0.71     | 0.64                     |
| total | 100               | 98.77    | 1.89                     |

On average, the efficiency is hardly better when mixing multiple extension types then when encoding each node separately, with two bits per node.

## 1b: Detailed results per extensions
### Target node
We encoded the haplotypes using only *target nodes*. Each target node is chosen to be as far as possible from the previous one, while still allowing an exact reconstruction of the input haplotype when taking the shortest path in between the two target.

The figure below shows the resulting distribution of the distances between two targets. The red bar indicates the threshold of 10 used when combining the different types of extensions. The extensions above this threshold are not so numerous, but they still make up for a consequent part of the encoding, as each extension codes for a larger amount of node. This is shown by the black line, which depicts the cumulative percentage of encoded node : nodes below the threshold code for around 35% of the total sequence.
![Cumulative sum of covered nodes, using target nodes](figures/experiments/cumsum_TN.png)

### Repetition
Below is the same figure, using repetitions. This time, the cumulative percentage does not go up to 100%. Indeed, only 3% of the nodes are repeated within a sliding window of size 256. This window is probably too small, and no further experiments were made with a larger window. Anyway, this kind of intra-genome repetitions will probably be abandoned, to the profit of inter-genome repetitions suited to encoded multiple genomes with respect to each other.
![cumulative sum of covered nodes, using repetitions](figures/experiments/cumsum_R.png)

## 2: Encoding of multiple haplotypes simultaneously
The combined encoding of multiple haplotypes is currently under work. To study this question, we used **g-node-mers** (gnomes), suites of $g$ consecutive nodes. We looked at the occurrence of those g-node-mers within the haplotypes, to evaluate if patches of consecutive nodes appeared multiple times and could be encoded together.

For each unique gnome, we looked at where and how often it appeared in the different haplotypes, depending on the value of $g$. The figure below shows the result for a pangenome built from 23 individuals, representing the diversity of the red-fruited clade of tomatoes. It was made for k=31, on a single chromosome.

On the right axis, the red line shows the percentage of g-node-mers appearing only once across the haplotypes. These are of no interest in the context of memory compaction.

On the left axis, the blue line shows the mean number of occurrences per gnome, while the green line shows the mean number of haplotypes, in which a gnome occurs. The dashed lines correspond to the same values, after filtering out all gnomes which appeared only once.

As expected, increasing $g$ makes it possible to differentiate between more gnomes, which results in a decrease of their average number of occurrences. It should finally tend to one, if the haplotypes are indeed distinct.

Encouragingly, the decrease is slowing down well before reaching the expected limit. For $g=50$, around 60\% of the gnomes appear only once. However, despite a median occurrence at 1, the mean occurrence is still above 5. Further, when looking only at the 40\% which appear more than once, the mean occurrence goes up to 15. This is very encouraging for our goal of data compaction.

![g-node-mer stats](figures/experiments/gnome.png)

When looking more in details at the distribution of the gnomes for a given g, we can note that those can be divided in roughly two categories: the "frequent" gnomes which appear in almost all haplotypes, and the "rare" gnomes which appear in only a few ones.

![g-node-mer rarity](figures/experiments/gnome_2.png)