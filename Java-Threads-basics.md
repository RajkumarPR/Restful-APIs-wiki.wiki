# Threads
A thread is a thread of execution in a program. The JVM allows an application to have multiple threads of execution running concurrently.

Every thread has a priority. Threads with higher priority are executed in preference to threads with lower priority. 
Each thread may or may not also be marked as a daemon. When code running in some thread creates a new Thread object, the new thread has its priority initially set equal to the priority of the creating thread, and is a daemon thread if and only if the creating thread is a daemon.

When a Java Virtual Machine starts up, there is usually a single non-daemon thread (which typically calls the method named main of some designated class). The JVM continues to execute threads until either of the following occurs:

The exit method of class Runtime has been called and the security manager has permitted the exit operation to take place.
All threads that are not daemon threads have died, either by returning from the call to the run method or by throwing an exception that propagates beyond the run method.

There are two ways to create a new thread of execution. 
1. By extending `Thread` class. This extended or subclass should override the run method of class Thread.
```java
package com.rajkumar.threads;

public class FirstWay extends Thread {
    @Override
    public void run(){
        System.out.println("Hello World");
    }

    public static void main(String[] args) {
        FirstWay firstWay = new FirstWay();
        firstWay.start();
    }
}
```
2. A class implements the `Runnable` interface
```java
package com.rajkumar.threads;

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
}
```

Thread class constructors.
```java
1. Thread()
2. Thread(String name)
3. Thread(Runnable)
4. Thread(Runnable, String name)
```
The commonly used thread class methods

`public synchronized void start()` :  is to create a separate call stack for the thread and starts the execution of the thread. JVM calls the run() method on the thread.

`public void run()` : Responsible for executing the task

`public static native void sleep(long millis) throws InterruptedException` : Halts the execution of thread for specified time.

`public final void join() throws InterruptedException` : Wait for the current thread to die or complete the execution.

`public final int getPriority()` : Returns the priority of thread

`public final void setPriority(int newPriority)` : Changes the priority of this thread

`public final String getName()` :  Returns thread's name.

`public final synchronized void setName(String name)` : Changes the name of the thread based on passed argument.

`public final void setDaemon(boolean val)` : If true mark current thread as daemon thread.

`public long getId()` : Returns the identifier of this Thread.  The thread ID is a positive long number generated when this thread was created. The thread ID is unique and remains unchanged during its lifetime. When a thread is terminated, this thread ID may be reused.

`public State getState()` :  Returns the state of this thread.

`public final native boolean isAlive()` : Tests if this thread is alive. A thread is alive if it has been started and has not yet died.

`public final boolean isDaemon()`: Checks is this thread is daemon or not

`public void interrupt()` : interrupts the thread.

`public boolean isInterrupted()` : tests if the thread has been interrupted.

`public static boolean interrupted()` : tests if the current thread has been interrupted.
