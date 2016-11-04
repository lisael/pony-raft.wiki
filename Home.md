Welcome to the pony-raft wiki!

## Hacking
The core implementation of the Raft algorithm is in core package.

TODO: class model schema

It is designed to abstract out the transport and the persistence layers.

`raft/core/_test.pony` implements a full raft cluster into a single program, each node being an actor