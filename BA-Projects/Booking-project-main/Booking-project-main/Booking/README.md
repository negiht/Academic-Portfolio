[Software projects](../../../) / C / POSIX threads

# Theater reservations

Simulate customers competing for operators, seats and cashiers while reservations are in progress.

## Follow a booking

[leitourgika.c](leitourgika.c) starts customer threads and coordinates access to shared resources. Look for the separate condition variables for the phone and payment queues. [leitourgika.h](leitourgika.h) contains the simulation settings.

## Local example

From this directory on a POSIX system with a C compiler, build the simulation and supply the customer count followed by a positive random seed.

```sh
cc -pthread leitourgika.c -o booking
./booking 10 42
```

Thread scheduling can change the order of events between runs.
