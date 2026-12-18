# likeredis-cpp

A Redis-style key-value server in C++17. **Work in progress.**

## What exists

- `EventLoop/`: an **epoll**-based event loop that multiplexes the listening socket and client connections without a thread per client.
- `DataStructures/Trees/Avl/`: a self-balancing **AVL tree**, the ordered store for keys.
- `Networking/TCP/`: TCP client and server classes with their own exception types.
- `Client/`, `Common/`: the client and the helpers shared by client and server.

## What's next

Connect the protocol layer so the server answers `GET`, `SET` and `DEL` from the AVL store, then add key expiry.

## Building

```sh
cmake -B build && cmake --build build
```
