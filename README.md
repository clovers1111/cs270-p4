# cs270-p4
Using identical process to communicate with each other using Unix pipe (`|`). Unix pipe `|` example: `a | b` takes the output of `a` and passes it into the input for `b`. This is roughly equivalent to the pipe() function, excluding the actual processes being passed. Rather, we pass in an array that has two integers; these integers are populated with what will correspond to the input and output for a given process. These are unique to the process and are separate from stdin and stdout and are just newly created pipes handled by the kernel.

Pipes can be created by any process - they take in a single array of two integers and correspond to a kernel-level function that has a directed input and output mapped by these integers. With this, we can wire a process to have an input-output mapping that is directly from these kernel-generated values.

The goal of this project is to create procesess whose inputs and outputs are tied together so as to create a ring-like structure.

The fd table tells processes what the potential pipe ends it can use are. The kernel knows which fd is open, so we need to close them to let the kernel know that no more writes will ocur. Additionally, reads work like a queue, where the first reader will get the bytes in the buffer. Additionally, opening a reader while a fd is open will result in a non-completed read and cause the process to hand until all open processes are closed.

SIGUSER1 is the corresponding constant that we use to kill programs by their PID.