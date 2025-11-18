### Lab Assignment 5


## Lab1

This one was basically warming up to TensorBoard — just getting a feel for what it shows and how everything updates in real time. Watching the loss and accuracy move while the model trains actually makes things way clearer, so it was a good intro.

## Lab2

Here we looked at the computation graph and the autographed functions. The last trace/profiler cell failed because newer TensorFlow versions on macOS don’t support that specific profiling call anymore, but the important parts (training, visualizing graphs, seeing how operations connect) all worked fine.

## Lab3 

This lab was about profiling performance during training. The “trace_export” step also complained on my machine for the same reason as Lab2 — the profiler isn’t supported under the Metal backedn but I could still run the model, see the GPU get used, and view the training-time performance breakdown in TensorBoard.

## Lab4 


This lab was about profiling performance during training. The “trace_export” step also complained on my machine for the same reason as Lab2 — the profiler isn’t supported under the Metal backedn but I could still run the model, see the GPU get used, and view the training-time performance breakdown in TensorBoard.
