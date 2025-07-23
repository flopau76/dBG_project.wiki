## Basic concepts and formal definitions

**Kmers** are words of a fixed length $k$.  
In a (node-centric) **de Bruijn graph**, each unique kmer corresponds to a node. Edges are deduced from the $k-1$ overlap between two nodes. Note that multiplicity is not concerved: every kmer appears only a single time.  
To obtain a **compacted de Bruijn graph**, nodes which can be traversed without ambiguity are merged together into **unitigs**.

The following figure shows an example, for a set of two reads.
![de Bruijn graph](figures/graph.jpg)