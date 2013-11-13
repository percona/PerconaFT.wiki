# Current Lock Escalation

## Rules
All lock trees can use no more memory than the lock memory limit.

## Algorithm
Lock ranges are maintained in a memory resident data structure.

Each fractal tree has its own lock tree.

The lock manager maintains the sum of lock tree memory use.

The first thread that detects that lock memory has reached its limit runs lock escalation.   The lock manager mutex is held during lock escalation.  Other threads that try to acquire locks stall on the lock manager mutex until escalation completes.

The lock escalation algorithm escalates all of the lock trees.  Each lock tree escalation rebuilds its set of locks.  During this rebuild, the lock memory footprint oscillates wildly.

## Problems with current lock escalation
Escalating all of the lock trees can take tens of seconds.  Since the manager mutex is held during lock escalation, many small transactions can get stalled for a long time.

## Timed wait while escalation is running
The first thread that detects that the lock memory has reached its limit runs lock escalation.  Other threads do a timed wait on a condition variable.  When these other threads wakeup, they can continue if the lock memory is below its limit.  Otherwise, they wait again, up to 1 second.  Eventually, escalation finishes and all of the threads continue.

## Problems with the timed wait 
The client thread that runs escalation stalls until escalation is complete.  If this thread is running a small transaction, then that transaction gets stalled.  This is better than the current algorithm since only one of the small transactions can be stalled running lock escalation.

## Background escalation thread
When a client thread detects a full lock tree, it signals a background escalator thread to do the work.  The client thread then does a timed wait on a condition variable for 100 milliseconds.  When the condition variable is signal or when it times out, the client thread checks the memory state of the lock tree and returns an out of locks error if the lock tree is still full.

## Problems with the background escalation thread
A customer demonstrated that if the escalator thread is delayed, then the client thread returns out of locks before the escalator thread has a chance to run.  We also have a lock tree test case that demonstrates this.

# New Lock Escalation

## Rules
Each lock tree can use no more memory than 1/2 of the lock memory limit.

All of the lock trees locked by a big transaction can use no more than 1/2 of the lock memory limit.

All lock trees can use no more memory than the lock memory limit.

## Algorithm
Each lock tree maintains its lock memory use.

The lock manager maintains the sum of the lock tree memory use.

Each lock acquisition checks:

  1. If the target lock memory > 1/2 of the lock memory limit, then escalate the target lock tree.  If the target lock tree still uses too much memory, then return out of locks.

  2. If the total lock memory > 1/2 of the lock memory limit and we are a big transaction then compute the sum of the memory used by each lock tree touched by the transaction.  If the sum > 1/2 of the lock memory limit, then escalate the target lock tree.  If the sum is still > 1/2 of the limit, then return out of locks.

  3. If the total lock memory > the lock memory limit,  then escalate all lock trees in order of memory use.  Stop escalating when the total lock tree memory < 3/4 of the lock memory limit.  If the total is still > the limit, then return out of locks.

## A big transaction grabs locks in one lock tree while other transactions grab locks in other lock trees
The big transaction will detect that its lock tree memory > 1/2 of lock memory limit and will escalate its lock tree.  Since we are well below the limit, small transactions will continue to run while the big lock tree is being escalated.  Since the big transaction thread does the escalation, the small transaction threads are never stalled.

## Two big transactions grabbing locks in their own lock trees
Each transaction escalates its own lock tree independent of the other transaction.

## Two big transactions grabbing alternate key locks in the same lock tree
Out of locks is detected after escalating the lock tree.

## A big transaction writes 8 lock trees
None of the lock trees ever exceeds 1/2 of the memory limit.  However, the sum of the 8 trees does.  We detect this case and escalate one of them.  This should bring the sum below 1/2 of the limit.  Eventually, all of the 8 lock trees get escalated.

## Future optimizations
Stop escalating a lock tree when its memory use < 3/4 of its limit.
