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
