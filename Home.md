This github project describes my internship at the institut Pasteur, from the 10/02/2025 to the 31/06/2025.

This project assumes some familiarity with the concept of de Bruijn graphs. For a reminder, see [here](Basic-concepts.md).

# Introduction
The aim of the project is to apply the encoding of genomic paths used in variation graphs to de Bruijn graphs. This should allow to retain the advantages of both structures, which are:
- for the de Bruijn graphs:
  - a memory compact data format
  - an indexed structure allowing for fast kmer and/or sequence look-up
  - a dynamic structure enabling the addition of new genomes
- for the variation graphs:
  - a lossless pangenome representation storing whole haplotypes

The provided solutions can be evaluated on multiple aspects:
- memory size of the structure
- time complexity to encode/decode a haplotype
- possible operations and their complexity:
  - check if a kmer is present/absent
  - find in which genomes a kmer occurs (colored graph)
  - add/remove kmers (dynamicity)
  - ...

In order to do this, we reuse a (compacted) de Bruijn graphs, as produced by tools such as ggcat or bcalm. Haplotypes are then encoded in a custom format, which is appended to the graph.

