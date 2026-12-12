# minitalk

A client sends a string to a server, and the only channel between them is two Unix signals, `SIGUSR1` and `SIGUSR2`. Each character goes over as 8 signals, one per bit. 42 project.

```sh
make
./server            # prints its PID
./client <PID> "hello there"
```

The server prints the message as it arrives and keeps running, so you can send again.

## Bonus

```sh
make bonus
./server_bonus
./client_bonus <PID> "hello again"
```

The bonus server uses `sigaction` with `SA_SIGINFO`, so it knows which process sent the signal. When a message is complete it sends a signal back, and the client prints a confirmation.

The client waits a few microseconds after each bit (`usleep`). Without that, signals arrive faster than the server can handle them and get merged, and characters go missing.
