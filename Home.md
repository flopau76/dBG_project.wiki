# Intro

## Graphs
### Reminder: basic concepts
**Kmers** are words of a fixed length $k$.  
In a (node-centric) **de Bruijn graph**, each unique kmer corresponds to a node. Edges are deduced from the $k-1$ overlap between two nodes. Note that multiplicity is not concerved: every kmer appears only a single time.  
To obtain a **compacted de Bruijn graph**, nodes which can be traversed without ambiguity are merged together into **unitigs**.

The following figure shows an example, for a set of two reads.
![de Bruijn graph](figures/graph.jpg)

### Data representation
In this project, a de Bruijn graph is stored as a list of unitigs. For a faster lookup, the *basegraph* is enhanced with two hash tables, which associate respectively the left/right most kmer of each node with its index $i$.
![data representation](figures/table.jpg)

### Paths
Each continuous DNA sequence (whose kmers are present in the graph) can be represented as a path, along with some offsets in case the extremities do not match the whole node.

For example in the above graph, the two sequences can be described as follows:

|              |    path | start offset | end offset |
|-------------:|--------:|-------------:|-----------:|
| **haplo 1:** | (0,1,3) |            0 |          2 |
| **haplo 2:** | (0,2,3) |            1 |          0 |
|              |         |              |            |

# Path encoding
The core of this project is to describe the paths in a memory-efficient manner. For this we tried to combine different methods, taking advantage of various specificities such as repetitions in the sequences or particular graph structures.

For now, a path is described as a list of the following extensions:
- *next nucleotide*: in {A, C, G, T}
- *target node*: given by its integer ID in $[1, \dots, N]$
- *repetition*: described by two integers, an offset $o$ and a length $l$

A path is decoded iteratively, by reading the extensions one by one and adding the corresponding nodes.

## Extensions
### *Next nucleotide*
As there is a $k-1$ overlap between two adjacent nodes, it is only necessary to specify one nucleotide to obtain the next kmer, and thus the following node.

### *Target node*
A node can be uniquely described by its integer ID, between 1 and N. When an extension refers to a node which is node directly adjacent to the current one, this means that the encoded sequence follows the shortest path in the graph between those two nodes.

### *Repetition*
Repetitions are detected using a sliding window along the path. A repetition $(o, l)$ means that the $l$ next nodes are identical to the ones located at an offset of $o$ in the sliding window.

## Encoding
To encode a sequence present in the path, we first transformed it into a list of nodes. Then we chose the suitable extensions in a hierarchic manner. First, repetitions are detected, and kept in the encoding if they are longer than a given size. Then we use graph traversal algorithm to look for interesting sequence chunks, which follow the shortest path in the graph. Finally, all remaining nodes are encoded using the next nucleotide.

For now, all sequences are encoded independently. To benefit from the pangenomes, encoding of multiple sequences with respect to each other is under work.

## Serialization
Once a path is encoded, the list of extensions is serialized into a binary format and saved to a file. For this, it is divided into patches composed of only one extension type. Each patch is stored as follows:
- the first byte describes the content of the path, with two bits for the type of extensions (*next nucleotide*, *target node* or *repetition*) and 6 bits for their number
- the following bytes describe the actual extensions:
  - *next nucleotide*: 2 bits per nucleotide, with padding if needed to fill the last byte
  - *target node*: variant integer encoding, using one byte if ID < $2^7$, 2 bytes if < $2^{14}$, 3 bytes if <$2^{21}$, ...
  - *repetition*: a byte for the offset and a variant integer encoding for the number of repeated nodes

# Experiments
## 1: Independent haplotype encoding
TODO: weight + efficiency of the different extensions, depending on the species, the kmer size and number of individuals in the graph

## 2: Multiple haplotype encoding
The combined encoding of multiple haplotypes is currently under work. To study this question, we used **g-node-mers** (gnomes), suites of $g$ consecutive nodes. We looked at the occurrence of those g-node-mers within the haplotypes, to evaluate if patches of consecutive nodes appeared multiple times and could be encoded together.

For each unique gnome, we looked at where and how often it appeared in the different haplotypes, depending on the value of $g$. The figure below shows the result for a pangenome built from 23 individuals, representing the diversity of the red-fruited clade of tomatoes. It was made for k=31, on a single chromosome.

On the right axis, the red line shows the percentage of g-node-mers appearing only once across the haplotypes. These are of no interest in the context of memory compaction.

On the left axis, the blue line shows the mean number of occurrences per gnome, while the green line shows the mean number of haplotypes, in which a gnome occurs. The dashed lines correspond to the same values, after filtering out all gnomes which appeared only once.

As expected, increasing $g$ makes it possible to differentiate between more gnomes, which results in a decrease of their average number of occurrences. It should finally tend to one, if the haplotypes are indeed distinct.

Encouragingly, the decrease is slowing down well before reaching the expected limit. For $g=50$, around 60\% of the gnomes appear only once. However, despite a median occurrence at 1, the mean occurrence is still above 5. Further, if we only look at the 40\% which appear more than once, the mean occurrence goes up to 15. This is very encouraging for our goal of data compaction.

![g-node-mer occurrence in tomato](figures/gnome_tomato.png)

When looking more in details at the distribution of the gnomes for a given g, we can note that those can be divided in roughly two categories: the "frequent" gnomes which appear in almost all haplotypes, and the "rare" gnomes which appear in only a few ones.

![g-node-mer occurrence in tomato](figures/gnome_tomato_2.png)