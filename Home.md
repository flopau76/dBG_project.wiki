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
1. [**Utilization**](Utilization.md): to use it yourself
2. [**Code explanation**](Code-explanation.md): to understand how the encoding currently works
3. [**Experiments**](Experiments.md): to see the performances of the encoding in some tests

# Feedback
## Greedy encoding
It works, in a reasonable amount of time and results in an output reasonably small. But:
- Selection of the extensions based on the number of nodes they encode and on a fixed threshold -> Better to use the effective encoding efficiency (in bits/ node) of the extensions. That means a coupling of the encoding (node ID list -> extension list) and the serialization (extension list -> binary file). Or at least, automatically fine tune the thresholds.
- The encoding and decoding directed only from left to right. This is perfectly arbitrary.
- Not possible to decode only part of a sequence -> Necessity to add an index (beware: only *target nodes* give an absolute position in the graph, and *repetitions* might cause problems)
- The detection of optimal *target nodes* is quite tedious, takes some time and does not result in a big memory gain.

## Multiple genomes encoding
This was not done yet. However, it is the whole purpose of doing pangenomics, and should lead to big memory improvements. Several solutions are imaginable.

### Reference to another genome
Similarly to the *repetition* extension, which concerns only "intra-genome" repetitions, one can think of an "inter-genome" repetition, described by a tuple (genome index, genome position, repetition length).

Advantages:
- bla
- bla

Drawbacks:
- bla
- bla

### Reference to a dictionary of common sequences
Description: blabla

Advantages:
- bla
- bla

Drawbacks:
- bla
- bla

### in both cases:
How to choose which sequences are stored directly and which are stored as a reference

## Dynamic encoding