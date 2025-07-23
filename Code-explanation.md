# Code explanation
## Data representation
### Graphs
In this project, a de Bruijn graph is stored as a list of unitigs. For a faster lookup, the *basegraph* is enhanced with two hash tables, which associate respectively the left/right most kmer of each node with its index $i$. The figures below show an example of the encoded graph, for a graph containing two sequences.

![graph](figures/graph.jpg)

![graph representation](figures/table.jpg)

### Paths
Each continuous DNA sequence (whose kmers are present in the graph) can be represented as a path, along with some offsets in case the extremities do not match the whole node.

For example in the above graph, the two sequences can be described as follows:

|              |    path | start offset | end offset |
|-------------:|--------:|-------------:|-----------:|
| **haplo 1:** | (0,1,3) |            0 |          2 |
| **haplo 2:** | (0,2,3) |            1 |          0 |
|              |         |              |            |

## Path encoding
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