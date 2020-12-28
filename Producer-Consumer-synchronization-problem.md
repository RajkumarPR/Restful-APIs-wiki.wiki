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
