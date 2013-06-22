# Open Files Limit

## User data
TokuDB stored user defined databases in files.  In the current design, there is a one to one correspondence between user defined databases and files.  One could store a user defined databases in multiple files, or multiple databases in a single file, or some other mapping of databases to files.  For this topic, the mapping is irrelevant.  What does matter is how TokuDB handles the case when a file can not be opened.  We currently abort.  We want to fail the database open instead.

## Meta data
TokuDB maintains some meta data file that describe the operational environment.  These meta data files are opened when the environment is opened.  TODO what happens when opens fail here?

## Recovery log
TokuDB uses a recovery log to contain transactional work that has occurred since the last checkpoint.  The recovery log is implemented as a sequence of files.  TokuDB usually has the most recent log file open.  When a log file gets too big, it gets closed and a new log file is created.  Since another thread can consume the last file descriptor before the new TokuDB log file is created, TokuDB's log file creation can fail.

## Directories
TokuDB fsync's directories.  TODO when and what happens if a directory fsync fails?

## Processor frequency
TokuDB reads files in /sys to get the processor frequency.  This can be done once on startup with the answer cached.

## Statistics

