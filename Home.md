This github project describes my internship at the institut Pasteur, from the 10/02/2025 to the 31/06/2025.

This project assumes some familiarity with the concept of de Bruijn graphs. For a reminder, see [here](Basic-concepts.md).

# Introduction
The aim of this project is to apply the encoding of genomic paths used in variation graphs to de Bruijn graphs. This should allow to retain the advantages of both structures, which are:
- for the de Bruijn graphs:
  - a memory compact data format
  - an indexed structure allowing for fast kmer and/or sequence look-up
  - a dynamic structure enabling the addition of new genomes
- for the variation graphs:
  - a lossless pangenome representation storing whole haplotypes

In order to do this, we reuse a (compacted) de Bruijn graphs, as produced by tools such as ggcat or bcalm. Haplotypes are then encoded in a custom format, which is appended to the graph.

The provided solutions can be evaluated on multiple aspects:
- memory size of the structure
- time complexity to encode/decode a haplotype
- possible operations and their complexity:
  - check if a kmer is present/absent
  - find in which genomes a kmer occurs (colored graph)
  - add/remove kmers (dynamism)
  - ...

# Summary
1. [**Code explanation**](https://github.com/flopau76/dBG_project/wiki/Code-explanation): to understand how the encoding currently works
2. [**Experiments**](https://github.com/flopau76/dBG_project/wiki/Experiments): to see the performances of the encoding in some tests

# Feedback
## Greedy encoding
It works, in a reasonable amount of time and results in an output reasonably small. But:
- It is impossible to decode only parts of a sequence -> Necessity to add an index.
- The result is not optimal: the selection of the extensions is based on the number of nodes they encode and on a fixed threshold -> Better to use the effective encoding efficiency (in bits/node) of each extension. That means a coupling of the encoding (node ID list -> extension list) and the serialization (extension list -> binary file). Or at least, fine tune the thresholds.
- The detection of optimal *target nodes* is quite tedious, takes some time (encoding and decoding) and does not result in a big memory gain.
- The current format of *repetition* is ill-suited: too small sliding window + will probably become redundant when looking at repetitions across genomes
- The encoding and decoding is directed from left to right. This is perfectly arbitrary.

## Multiple genomes encoding
This was not done yet. However, it is the whole purpose of doing pangenomics and should be developed actively. At least two solutions are imaginable.

### Reference to another genome
Similarly to the current *repetition* extension, which concerns only "intra-genome" repetitions, one can think of an "inter-genome" repetition, described by a tuple (genome index, genome position, repetition length).

**How to**: When encoding a sequence, look if it is already present in the available data. If yes, replace it with its reference.

Particularities:
- Might be hard to decode: 
  - Requires decoding parts of other sequences
  - Possibility to have nested references ?
  - How does it behave with the other extensions types ? For example, can the reference point to a segment in the middle of another extension ?
- Should there be an ordering of the genomes, such that a genome can only refer to ones encoded earlier ?
  - In this case, does the ordering really matter ? (A refers to B <=> B refers to A)
  - Otherwise: Harder to implement ? Is there really a memory gain ?
- Easy to formalize: compare the cost of the encoding vs the cost of a reference

### Reference to a dictionary of common sequences
Use a dictionary of common sequences. Replace all the occurrences of those sequences in the genomes by a reference to the dictionary.

Particularities:
- Requires an external structure -> harder to formalize and estimate the memory gain
- Easier to decode
- How to choose which sequences are stored in the dictionary ?
- May pose problems when trying a dynamic encoding: should the dictionary be dynamic as well ? In this case, adding an item to it could imply reiterating over all already encoded genomes to replace this item.

## Dynamic encoding
Having a dynamic de Bruijn graph –allowing to add new sequences without recomputing everything– is already a challenge per se. The adaptation of sequence-encoding paths will highly depend on the underlying kmer set.

First, the encoding will have to work on kmers instead of unitigs. Only necessary adaptation: when adding a node, check if it has more than one neighbor. If it has only one, no need to use an extension to specify the following node (this should already be done with compacted graphs, as some nodes still have only one neighbor).

In case adding new kmers to the set does not change the index of the old ones, we still have one problem: old kmers may gain new edges. As such, a path which was unambiguous (because going through a kmer with only one neighbor) may become ambiguous. How to solve this ?
- Add an extension specifying which edge to take -> needs to iterate through all already encoded paths to detect the ambiguities ?
- Identify the new kmers. Old paths are not allowed to use them. This can be done easily if the new kmers are "appended at the end" and have a greater index than the old ones.

In case the index of the old kmers changes, it is not possible to specify kmers by their index anymore.
- Drop the *target node* extension. Only encode paths by specifying the start node, which edges to take in case of ambiguity and some repetitions
- Specify a kmer directly instead of its index