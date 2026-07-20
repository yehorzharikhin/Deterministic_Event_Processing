# ReplayRT

ReplayRT is a Linux/C++ deterministic event log and replay runtime.

## First milestone

1. Generate deterministic Increment events.
2. Append them to a binary log.
3. Apply them to an in-memory state machine.
4. Reopen the log in a new process.
5. Replay every event.
6. Verify that the live and replayed state hashes are identical.

## Non-goals for the first milestone

- Networking
- Threads
- Lock-free queues
- mmap
- Snapshots
- Replication
- Raft
- io_uring
- AF_XDP
- Dashboard