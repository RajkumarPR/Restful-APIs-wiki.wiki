# CountDownLatch
CountDownLatch in Java is a kind of synchronizer which allows one thread to wait for one or more threads before it starts processing. This is class present in `java.util.concurrent` package.

# How CountDownLatch works?
CountDownLatch works by having a counter which is initialized with a number of threads, which is decremented each time a thread complete its execution. When count reaches to zero, it means all threads have completed their execution, and thread waiting on latch resume the execution.

```java
public CountDownLatch(int count) {...}
```
A counter here is basically number threads, for which latch should wait. There is no way we can reset the counter.
Application thread initialize the counter 