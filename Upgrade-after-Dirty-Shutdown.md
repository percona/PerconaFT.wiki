When TokuDB's recovery log does not end with a clean shutdown log entry, TokuDB will run recovery.  Unfortunately, the version of the recovery log MUST be the same as the version of the recovery software.  When these versions are different, TokuDB recovery does not run and the database is not usable by the software.  Many MySQL users expect that new MySQL versions can recover the old database files. We discuss how we can make the recovery software support several recovery log versions instead of just one.  This will allow upgrade after dirty shutdowns.



