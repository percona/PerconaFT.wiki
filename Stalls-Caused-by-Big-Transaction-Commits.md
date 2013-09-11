# Stalls Caused by Big Transaction Commits

Big transactions build a big rollback log.  The entire rollback log must be processed when the transaction commits.  This takes time proportional to the number of operations performed by the transaction.  The commit of a big transaction can stall other unrelated transactions until the big transaction completes. This can take an arbitrary length of time.  We discuss when this stall happens and how we fixed it.  In addition, we discuss the tradeoffs of this bug fix.

## Checkpoint Locking

TokuDB periodically checkpoints the state of the the open fractal trees.  A reader writer lock is used to serialize transaction commits and checkpoints.  Transaction commits take a read lock.  Checkpoints take a write lock.  Usually, the time that the checkpoint that holds the write lock is very short.  In addition, the reader write lock is fair: write lock requests are given precedence over read lock requests.  The lock fairness leads to read lock outs, which can cause very long transaction commit stalls.

## The Bug

A big transaction would grab a read lock on the checkpoint lock.  Other transactions could still grab a read lock on the checkpoint lock and commit.  So far, so good.  When a checkpoint starts, a write lock is attempted to be grabbed.  Since there is a read lock active, the write lock attempt is blocked.  When other transactions try to grab a read lock on the checkpoint lock, they are blocked because there is a write lock pending.  So, all transaction commits are serialized until the big transaction completes.

## The Fix

We split transactions into two classes:  big transactions and small transactions.  A big transaction is a transaction with a rollback log that was too big to fix in memory and had to be spilled to a file.  A small transaction's rollback log fits in memory.  We split the checkpoint lock into two reader writer locks:  a low priority lock and a high priority lock.  The checkpoint first grabs a write lock on the low priority lock and then write lock on the high priority lock.  Big transactions grab a read lock on the low priority lock.  Small transactions grab a read lock on the high priority lock.

## Consequences

Suppose that the checkpoint is blocked on the low priority lock waiting for a big transaction to complete.  Small transactions continue to complete since they use the high priority lock.  Other big transactions are serialized on the low priority lock. The situation is improved since commits of small transactions are not blocked.

## Summary

The fix is on the github ft-index master.  It was shipped in TokuDB 7.0.3 and TokuMX X.Y.Z.

## Problems not solved

1. Since the checkpoint thread is suspended behind one or more big transactions, the time between checkpoints is proportional to the size of the big transaction.  Since this can be arbitrarily large, the recovery log can get very large and so can the crash recovery time.
2. Any fractal tree operation that needs a checkpoint can be delayed arbitrarily long by a big transaction.  For example, hot indexing checkpoints.

## MySQL test case
1. set global tokudb_checkpoint_on_flush_logs=true.
2. abort a big transaction.
3. flush logs (should block).
4. insert a row into the same table that the big transaction was writing to.  this should succeed.
5. when the big txn finally completes, the flush logs should do a checkpoint and complete.

