# Producer Consumer problem

Producer consumer problem is the classic example of multi-process synchronization problem. Where producer is producing the items and consumer is consuming the items. Both producer and consume accessing the same memory buffer for write and read respectively.

Java example:
```java
package com.rajkumar.ds.threads;

import java.util.LinkedList;
import java.util.Queue;

public class ProducerConsumer {
   
    private  Queue<Integer> queue = new LinkedList<>();
    private volatile int full = 5;
    private volatile int val = 0;

    public static void main(String[] args) {
        try {

            ProducerConsumer pc = new ProducerConsumer();

            Thread producer = new Thread(() -> {
                try {
                    pc.producer();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            });

            Thread consumer = new Thread(() -> {
                try {
                    pc.consumer();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            });

            producer.start();
            consumer.start();

            producer.join();
            consumer.join();
        } catch (InterruptedException ex) {

        } catch (Exception e) {

        }
    }

    private void producer() throws InterruptedException {

        while (true) {
            synchronized (this) {
                if (queue.size() == full)
                    wait();

                System.out.println("producer " + val);
                queue.add(val++);

                notifyAll();
            }
        }
    }

    private void consumer() throws InterruptedException {
        while (true) {
            synchronized (this) {
                if (queue.size() == 0)
                    wait();

                System.out.println("consumer " + queue.poll());
                notifyAll();
            }
        }
    }

}
```
# Using BlockingQueue

The Java BlockingQueue interface, `java.util.concurrent.BlockingQueue`, represents a queue which is thread safe to put elements into, and take elements out of from. In other words, multiple threads can be inserting and taking elements concurrently from a Java BlockingQueue, without any concurrency problem.

For more details I'll refer [BlockingQueue](http://tutorials.jenkov.com/java-util-concurrent/blockingqueue.html).

```java
package com.rajkumar.ds.threads;

import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public class ProducerConsumerBlockingQueue {

    private BlockingQueue<Integer> blockingQueue = new LinkedBlockingQueue<>(10);
    private int value = 0;

    public static void main(String[] args) {
        ProducerConsumerBlockingQueue pc = new ProducerConsumerBlockingQueue();
        try {
            Thread producer = new Thread(() -> {
                pc.producer();
            });
            Thread consumer = new Thread(() -> {
                pc.consumer();

            });

            producer.start();
            consumer.start();

            producer.join();
            consumer.join();
        } catch (InterruptedException ex) {
            ex.printStackTrace();
        }
    }

    private void producer() {
        while (true) {
            System.out.println("producer " + value++);
            //returns true if the insertion was successful, otherwise, it will throw an  IllegalStateException
            //blockingQueue.add(value);

            //Use put() method : inserts an element into the queue and waits for a free slot if necessary
            try {
                blockingQueue.put(value);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            //returns true if the insertion was successful, otherwise, it returns false
            blockingQueue.offer(value);
        }
    }

    private void consumer() {
        while (true) {
            System.out.println("Consume " + blockingQueue.poll());
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

}
```

