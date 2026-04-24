# Module 10: Asynchronous Programming | Reflection Notes

## Experiment 1.2: Understanding How It Works

### What was added:
After the `spawner.spawn(...)` call, the following line was added:
```rust
println!("lmaopisan's Computer: hey! hey!");
```

### Screenshot

![Experiment 1.2 Result](assets/images/Add%20such%20a%20sentence%20right%20after%20the%20spawner.spawn().jpg)


### Observed output order:
```zsh
lmaopisan's Computer: hey! hey!
lmaopisan's Computer: howdy!
lmaopisan's Computer: done!
```

### Explanation:

In my terminal it is observed that the line `"hey! hey!"` prints before `"howdy!"` even though it was written after the `spawner.spawn(...)` call within the code. My reading and research shows that this happens because the `spawner.spawn()` method does not execute the async block immediately. Instead, it only queues the future onto the task channel. In more familiar terms, the async block is lazy, meaning that it does nothing until the executor actively polls it.

Theoretically speaking, the execution flow is as follows: first, `spawn()` places the task in the queue; then `"hey! hey!"` prints synchronously on the main thread; then `drop(spawner)` signals no more tasks will be sent; and finally `executor.run()` begins polling tasks from the queue. Only at this point does `"howdy!"` print. The executor then hits `.await` on `TimerFuture`, which returns `Poll::Pending`, suspending the task. After 2 seconds, the timer thread sets `completed = true` and calls `waker.wake()`, which re-queues the task. The executor polls it again and `"done!"` prints.

This demonstrates a key principle of asynchronous programming in Rust: futures are inert until driven by an executor and spawning a task is separate from running it.

## Experiment 1.3: Multiple Spawn and removing drop

### What was changed:
Three `spawner.spawn(...)` calls were added (instead of one), and `drop(spawner)` was tested both present and removed (commented out).

---

**Screenshot 1: Multiple spawn with `drop(spawner)` present**

![Experiment 1.3 - With drop](assets/images/Experiment%201.3%3A%20Multiple%20Spawn%20and%20removing%20drop%20%28readded%20drop%29-3.png)

Output:
```zsh
lmaopisan's Computer: hey! hey!
lmaopisan's Computer: howdy!
lmaopisan's Computer: howdy!
lmaopisan's Computer: howdy!
lmaopisan's Computer: done!
lmaopisan's Computer: done!
lmaopisan's Computer: done!
```

With three `spawner.spawn(...)` calls, the executor runs all three tasks concurrently. All three "howdy!" messages print first as the futures start executing, then all three pause at `.await` on `TimerFuture`. After ~2 seconds, all three timers complete and the three "done!" messages are printed. The program then exits cleanly because `drop(spawner)` signals to the executor that no more tasks will be sent, allowing `executor.run()` to return when the task queue is empty.

---

### Screenshot 2: Multiple spawn with `drop(spawner)` removed (program hangs)**

![Experiment 1.3 - Without drop (hanging)](assets/images/Experiment%201.3%3A%20Multiple%20Spawn%20and%20removing%20drop-1.png)

When `drop(spawner)` is commented out, the output is the same, but the **program hangs indefinitely** and never terminates. This is because `executor.run()` is blocking on `self.ready_queue.recv()`, which waits for new tasks. Without `drop(spawner)`, the sending end of the channel is still alive, so the executor keeps waiting for more tasks that will never come.

---

### Screenshot 3: Multiple spawn without `drop(spawner)`, terminated manually with ^C**

![Experiment 1.3 - Without drop (force killed)](assets/images/Experiment%201.3%3A%20Multiple%20Spawn%20and%20removing%20drop-2.png)

This confirms the hanging behavior where the program then had to be forcefully terminated with `^C`.

---

### Summary:

- **Spawner**: Responsible for creating and queuing new tasks (futures) onto the task channel. It is the producer side.
- **Executor**: Responsible for polling tasks from the channel and driving them to completion. It is the consumer side.
- **`drop(spawner)`**: Closes the sending end of the channel. This signals to the executor that no more tasks will arrive, allowing `recv()` to return an error and `executor.run()` to exit gracefully.

The correlation between the three is: the `Spawner` sends tasks into a channel, the `Executor` receives and runs them, and `drop(spawner)` acts as a termination signal that breaks the executor's receive loop. Without `drop`, the executor blocks forever waiting for tasks that will never come, causing the program to hang.