# swarm-adapter-omnet {#mainpage}

The OMNeT++/INET adapter of swarm-core's ports
(swarm-routing/.github#672, layer 2): the in-process simulator adapter a
protocol's simulator-free `core/` runs on inside OMNeT++, as
[swarm-adapter-ns3](https://github.com/swarm-routing/swarm-adapter-ns3) is for
ns-3.

It gives a protocol's core the clock, randomness, timers, neighbours and link
state, the deferred packet queue and the control-packet send path on
OMNeT++/INET, and carries out the core's decisions. It holds no routing logic.

**Status: set up, no code yet.** The class reference below is empty until the
first code PR; the adapter's public headers join this build then.

- [Install guide and supported OMNeT++/INET versions](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/docs/install.md)
- [Developer guide](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/docs/development.md)
- [Roadmap](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/docs/roadmap.md)
- [Golden rules (AGENTS.md)](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/AGENTS.md)
- [Licensing: GPL-2.0-only](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/LICENSING.md)
- [Repository README](https://github.com/swarm-routing/swarm-adapter-omnet/blob/main/README.md)
