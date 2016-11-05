# Pony-Raft

A pure-pony Raft implementation

## Philosophy and design choices

Pony-raft is modular and versatile. The main goal is to implement a
hierarchical, persistent, distributed KV store, ala etcd. However, I chose a
modular design so that any program that need a consensus can cherry-pick parts
of pony-raft and implement their own logic on top. I believe it's a better
approach than forcing the user to mess with the provided KV Store.

The main (read mandatory) part is Raft consensus implementation itself. From
this point the user can plug the transport layer and the "state machine" (as in
Raft terminology). Some more plugable layers may be added in the future, such
as the persistence layer or the authentication layers (authentication of the
client and of new raft nodes).

## Hacking

The core implementation of the Raft algorithm is in `raft/core` package.

TODO: class model schema

`core` is designed to abstract out the transport and the state-machine layers.

### Testing Architecture

`raft/core/_test.pony` implements a full raft cluster into a single program,
each node being an actor. There is no transport layer. At least none that I
implemented myself, because we rely on Pony messages. The state-machine is
minimal, it just implements `interface State` (pony-raft's state machine
protocol) and does nothing when asked to apply a command (thus, the client
can't really retrieve data).

[[images/test_process.png]]

The red lines represent raft consensus protocol, green lines is pony-raft
state-machine protocol. Those two protocols are defined as behaviours on
`interface Node` and `interface State`.

The blue lines represent user-defined protocol.

This setup is useless in a practical program, as there is no need to
synchronise data access amongst actors in Pony, the compiler takes care of
this. However, it challenges pony-raft and eases the test of Node API. I will
probably make fuzzing tests using the same kind of setup to validate Raft
consensus correctness.

### Distributed Key Value Store

Here's the planned architecture of the key value store. Note that within a
server process, the `MainNodes` actors communicate with `NodeProxies` the exact
same way they did with other `MainNodes` in the testing architecture. 

[[images/distributed.png]]

### Embedding

Suppose you're writing a distributed application and need a way to have a
reliable consensus. 

[[images/embed.png]]
