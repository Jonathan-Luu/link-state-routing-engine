# link-state-routing-engine  
A Java routing-control engine that computes and publishes forwarding tables as network topology changes.  
CSC 138 Project 3  
  
I implemented cpe.java with the following methods: handle(), and build().  
The rest of the files were provided by the project scaffolding.  
This project implements a link-state routing system that accepts topology initialization and link-change events over a TCP JSON interface. It models routers and weighted links, computes shortest paths with Dijkstra’s algorithm, derives next-hop forwarding entries, handles unreachable destinations, and publishes complete versioned forwarding snapshots. The Python simulator and Java tests verify route computation, link failures and recovery, generation updates, error handling, equal-cost paths, and coherent forwarding-table construction.  
  
__Terminal 1: from the directory containing the supplied files__  
`java --source 21 cpe.java 8080`  

__Terminal 2: after READY port=8080 appears__  
`python3 TopologySimulator.py --port 8080`  

__Focused Forwarding Tests__  
`javac --release 21 cpe.java ForwardingTests.java`  
`java ForwardingTests`  
