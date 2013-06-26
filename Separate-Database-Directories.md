# Separate Database Directories

We currently put all of the factal tree files in the same data directory.  This can cause the data directory to become very large.  Although most recent file systems store directories in a tree, older file systems use a data structure that has bad performance when it gets large.  In addition, management of a large number of files in a single directory becomes cumbersome as the directory becomes large.

Many TokuDB users have complained about the single data directory and have suggested that we store files in sub directories of the data directory. In the TokuDB for MySQL product, we could store all of the TokuDB files for a table in the database directory that the table is defined in.

## Current Algorithm
* We use the tokudb directory dictionary to map database names (dname) to internal names (iname).
* The iname is a flattened file name obtained from the dname and the transaction id.
* The tokudb directory locks acquired when creating and renaming databases are used to serialize these operations.

### Create "a/b"
* generate an iname a_b from a/b.
* tokudb directory put a/b -> a_b.  this grabs a write lock on a/b.
* add an fcreate rollback log entry.
* add an fcreate recovery log entry.
* make sure that a_b does not exist.
* create fractal tree in file a_b.

### Rollback commit
* do nothing.

### Rollback abort
* unlink the iname a_b.

### Recovery 
* unlink iname a_b.
* create fractal tree in new file a_b.

### Rename "a/b" to "c/d"
* tokudb directory serializable get a/b.  this grabs a write lock on a/b.
* tokudb directory serializable get c/d.  check that c/d does not exist.
* tokudb directory delete a/b.
* tokudb directory put c/d -> iname a_b.
* note that no files are renamed; only the mapping in the tokudb directory is changed.

## New Algorithm

