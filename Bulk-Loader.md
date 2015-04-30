Here is how the loader works.

There are 2 phases: the extract phase and the merge phase.

The extract phase runs on 2 threads.  The client thread feeds rows into the loader from mysql, and the extractor thread generates rows for all of the indexes and sorts the rows for each index into small loader temporary files.  You may have seen tokuldXYZ files when the loader is running.  At the end of the extract stage, all of the rows have been stored in these temporary files.

The merge phase runs on 2 threads.  The client thread runs a multi-stage merge sort of all of the tokuld files.  The last stage of the merge feeds a sequence of sorted rows to a background thread that writes them out into a fractal tree file.

There are some additional threads to double buffer the file I/O.

A long time ago, cilk parallelized these two phases quite extensively.  The two sorts were parallel, and cilk would schedule all of the index builds in parallel.  The loader is no longer as parallel as in version 5.0.  We had to remove cilk (the parallelization software) from the loader because it did not live up to its promise.  No cilk means that this parallelism is gone.  Today, each index is handled sequentially.

We do have 2 threads running during the extract phase (for each client), and have 2 threads during the merge phase.  In addition, the last stage of writing out fractal tree files can run on several threads which do all of the block serialization and compression in parallel.