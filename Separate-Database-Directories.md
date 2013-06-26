# Separate Database Directories

We currently put all of the factal tree files in the same data directory.  This can cause the data directory to become very large.  Although most recent file systems store directories in a tree, older file systems use a data structure that has bad performance when it gets large.  In addition, management of a large number of files in a single directory becomes cumbersome as the directory becomes large.

Many TokuDB users have complained about the single data directory and have suggested that we store files in sub directories of the data directory.

## Names

## Create

## Rename recovery log entry
