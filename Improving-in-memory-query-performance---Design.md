# Purpose:
The purpose of this document is to explain the design choices and decisions for improving in-memory query performance.

# Background:
See [[Improving-in-memory-performance]] for additional background.

## Description of (before) OMT usage in basement nodes.
* OMT is a self-balancing binary search tree.
 * OMT stores pointers to `KL_PAIR`s

