# Data representation
## Graphs
In this project, a de Bruijn graph is stored as a list of unitigs. For a faster lookup, the *basegraph* is enhanced with two hash tables, which associate respectively the left/right most kmer of each node with its index $i$. The figures below show an example of the encoded graph, for a graph containing two sequences.

![graph](figures/graph.jpg)

![graph representation](figures/table.jpg)

## Paths
Each continuous DNA sequence (whose kmers are present in the graph) can be represented as a path, along with some offsets in case the extremities do not match the whole node.

For example in the above graph, the two sequences can be described as follows:

|              |    path | start offset | end offset |
|-------------:|--------:|-------------:|-----------:|
| **haplo 1:** | (0,1,3) |            0 |          2 |
| **haplo 2:** | (0,2,3) |            1 |          0 |

## Extensions
Storing a complete list of node IDs is too costly. Instead, paths are encoded into a list of **extensions**, where each extension may code for several nodes. The encoding combines different types of extensions, trying to take advantage of various specificities, such as repetitions or particular graph structures.

For now, a path is described as a list of the following extensions:
- *Next nucleotide(n)*: Indicates the next nucleotide, and thus the next node thanks to their $k-1$ overlap.
- *Target node(x)*: Contains the ID of a node. It does not have to be adjacent to the previous one. In this case, the sequence follows the shortest path in the graph towards the target node.
- *Repetition(l, o)*: The $l$ next nodes are identical to the ones located at an offset of $o$ in a sliding window.

Starting from the first node, the full path is reconstructed by reading the extensions one by one and extending it with the corresponding nodes. The figure below shows one possible encoding, for a given sequence. 

![extensions](figures/extensions.png)

# Encoding
The encoding of a path into a list of extensions is not unique. Finding the most memory-compact representation is probably a NP-hard optimization problem. 

## Encoding efficiency

To solve this, a first heuristic is to look at the average **encoding efficiency** of the different extensions. Indeed, each type of extension has a cost, depending on the data it contains, and codes for a various number of nodes. This is summarized below.

|                 |                encoded data               |    encoding cost (bits)   | encoded nodes |
|:---------------:|:-----------------------------------------:|:-------------------------:|:-------------:|
| next nucleotide |           $`n \in \{A,C,G,T\}`$           |             2             |       1       |
|   target node   |             $1 \leq x \leq N$             |        $\log_2(N)$        |       ?       |
|    repetition   | $1 \leq l$<br>$1 \leq o \leq$ window_size | $\log_2$(window_size) + ? |      $l$      |

For a given extension, its **encoding efficiency** (in bits/node) is the encoding cost divided by the number of encoded nodes.

Extension of type *next nucleotide* always cost 2 bits per node. For the other, it depends on the length of the repetition or the distance to the target node. It also depends on the serialization format, i.e. on how the extension is converted into bits.

### Serialization
The encoding cost depends on the serialization format:
- without node reordering, $x$ is uniformly distributed in $[1,...N]$. This takes $\log_2(N)$ bits to encode with fixed-length encoding (which corresponds to the minimal according to the entropy in information theory).
- $l$ follows an exponential distribution. A variable-length encoding is thus better suited, as smaller, more frequent values take up less bits.

The above corresponds to the cost of the raw data, for a single extension type. To combine extensions of different types, each extension (or patch of consecutive extensions of a same type) needs a header between 1 and 3 indicating its type.

## Greedy encoding
This encoder transforms a path into a list of extensions, based on two thresholds: the minimum *repetition* length and the minimum distance for a *target node*.

The encoder goes through the sequence twice. During the first pass, it looks for repetitions within a sliding window. If they are long enough, they are kept in the encoding. On the second pass, the remaining parts are divided into as few target nodes as possible. If a target node is distant enough from the previous one, it is kept. Otherwise, everything in between is encoded using next nucleotides.

For this to work properly, the two thresholds should correspond to twice the encoding cost of the respective extensions (for example $2 \log_2(N)$ for the minimal distance of a *target node*). In that way, extensions which meet the threshold have an encoding efficiency lower than 2 bits/node.

![greedy-encoding](figures/greedy-encoding.png)
The above figure shows the result of a greedy encoding, for both thresholds at 2 and a window size of 4. First, the *repetitions* are detected, in blue. Then the remaining parts are described using *target nodes*, in green. Finally, all *target nodes* encoding less than 2 nodes are replaced by *next nucleotides*, in orange.

We can notice that the resulting encoding is not necessary the most efficient. In particular, the encoder favors repetitions, as they are faster to encode and decode. In this case, using *repeat(-4x2)* results in three extensions, when a single *target node* would have been enough.

Further, even in a compacted graph, maximal unitigs can have an in or out degree of one. That is for example the case of the node 3. This property was not exploited at all yet, so *nucleo(A)* was needlessly specified after *node(3)*. It will have an even greater importance in non compacted graphs, which will probably be used in cases of dynamic encoding enabling the addition of sequences to the graph.