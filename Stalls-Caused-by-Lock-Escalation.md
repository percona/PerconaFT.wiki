# Stalls Caused by Lock Escalation

## The problem

## Range locking in the Fractal Tree

## Improve the speed of lock escalation

The current lock escalation algorithm seems to run at about 1M locks per second.  A faster algorithm may be used to speed lock escalation up; however, we did not pursue this approach.

## Choose one client thread to run lock escalation

## Run lock escalation on a background thread