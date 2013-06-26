# Separate Database Directories

We currently put all of the factal tree files in the same data directory.  This can cause the data directory to become very large.  Although most recent file systems store directories in a tree, older file systems use a data structure that has bad performance when it gets large.  In addition, management of a large number of files in a single directory becomes cumbersome as the directory becomes large.

Many TokuDB users have complained about storing all of the TokuDB files in the same directory.  We could store the files that correspond to a MySQL table in a directory that corresponds with the database that the table is defined in.

## Current Algorithm
* We use the tokudb directory dictionary to map database names (dname) to internal names (iname).
* The iname is a flattened file name obtained from the dname and the transaction id.
* This causes all of the TokuDB files to be put in the same directory.
* The tokudb directory locks acquired when creating and renaming databases are used to serialize these operations.

### Create "a/b"
* generate an iname "a_b_tid" from "a/b".  note that the iname is a flattened mapping from the dname.
* tokudb directory put "a/b" -> "a_b_tid".  this grabs a write lock on "a/b".
* add an fcreate rollback log entry.
* add an fcreate recovery log entry.
* make sure that "a_b_tid" does not exist.
* why not unlink "a_b_tid"?
* create fractal tree in file "a_b_tid".

### Commit fcreate
* do nothing.

### Abort fcreate
* unlink "a_b_tid".

### Fcreate recovery
* unlink "a_b_tid".
* create fractal tree in new file "a_b_tid".

### Rename "a/b" to "c/d"
* tokudb directory serializable get "a/b".  this grabs a write lock on "a/b" and returns the current iname.
* tokudb directory serializable get "c/d".  check that "c/d" does not exist.
* tokudb directory delete "a/b".
* tokudb directory put "c/d" -> iname.
* note that no files are renamed; only the mapping in the tokudb directory is changed.

## New Algorithm
* We want to put the TokuDB database files in separate directories.
* One way to do this while maintaining the tokudb directory is to change the dname to iname mapping.
* We map the dname "a/b" to the iname "a/b_tid", and create the directory "a" when necessary.

### Create "a/b"
* generate an iname "a/b_tid" from "a/b".
* tokudb directory put "a/b" -> "a/b_tid".  this grabs a write lock on "a/b".
* tokudb directory put "a" -> null string.  this grabs a write lock on "a".
* add an fcreate rollback log entry.
* add an fcreate recovery log entry.
* make sure that "a/b_tid" does not exist.
* mkdir "a".  ok if it already exists.
* create fractal tree in file "a/b_tid".

### Commit fcreate
* do nothing.

### Abort fcreate
* unlink "a/b_tid".
* maybe rmdir "a"?

### Recover fcreate
* unlink "a/b_tid".
* maybe mkdir "a"
* create fractal tree in new file "a/b_tid".

### Rename "a/b" to "c/d"
* generate iname "a/b_tid" from "a/b".
* lock "a" and "a/b" in the tokudb directory.
* ensure that "c/d" does not exist in the tokudb directory.
* generate iname "c/d_tid" from "c/d".
* add a rename rollback log entry.
* add a rename recovery log entry.
* rename "a/b_tid" to "c/d_tid". this may create directory "c".
* maybe remove directory "a"?

### Commit rename
* do nothing.

### Abort rename
* rename "c/d_tid" to "a/b_tid".
* maybe remove directory "c"?

### Recover rename
* what is the state of "a/b_tid"?
* what is the state of "c/d_tid"?
* rename "a/b_tid" to "c/d_tid".

### remove "a/b"
TODO
