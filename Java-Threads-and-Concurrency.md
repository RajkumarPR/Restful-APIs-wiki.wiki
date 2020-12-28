# Threads
A thread is a thread of execution in a program. The JVM allows an application to have multiple threads of execution running concurrently.

Every thread has a priority. Threads with higher priority are executed in preference to threads with lower priority. 
Each thread may or may not also be marked as a daemon. When code running in some thread creates a new Thread object, the new thread has its priority initially set equal to the priority of the creating thread, and is a daemon thread if and only if the creating thread is a daemon.

When a Java Virtual Machine starts up, there is usually a single non-daemon thread (which typically calls the method named main of some designated class). The JVM continues to execute threads until either of the following occurs:

The exit method of class Runtime has been called and the security manager has permitted the exit operation to take place.
All threads that are not daemon threads have died, either by returning from the call to the run method or by throwing an exception that propagates beyond the run method.

There are two ways to create a new thread of execution. 
1. By extending `Thread` class. This extended or subclass should override the run method of class Thread.
`package com.rajkumar.ds.threads;

public class FirstWay extends Thread {

    @Override
    public void run(){
        System.out.println("Hello World");
    }

    public static void main(String[] args) {
        FirstWay firstWay = new FirstWay();
        firstWay.start();
    }
}`

2. A class implements the `Runnable `interface
`package com.rajkumar.ds.threads;

public class SecondWay implements Runnable {

    @Override
    public void run() {

        for (int i = 0; i < 5; i++) {
            System.out.println("Hello Thread Runnable Ways "+i);
        }

    }

    public static void main(String[] args) {
        SecondWay secondWay = new SecondWay();
        Thread thread = new Thread(secondWay);
        thread.start();
    }

}`


