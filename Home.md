# Maekawa on a Budget
by Jacob Hochstetler, Sampson Akwafuo and Robert Podschwadt

***


## Background

We choose [GO](https://golang.org/) to for our implementation. The main reasons for this decision are: 
1. Easy to read elegant code in GO
2. Lots of inbuilt support for all sorts of things like TCP sockets, state monitoring (exposing variables, but more on that later) and many more.
3. Very easy to write and manage multi threaded code
4. It is always fun to learn a new language

The main focus of our work is not so much simulating a mutual exclusion environment based on Maekawa's Algorithm but rather have a functioning implementation of it. Therefore we did not focus on the generation of Maekawa sets and rather used precomputed sets depending on the node number. 


## Architecture

On of our main concerns was the entering and leaving of nodes. To handle this we have created a client server based system. Each system has a central node here called the _orchestrator_. The _orchestrator_ itself is not involved in the mutual exclusion algorithm. Its function is to facilitate the connection between nodes, handle the entering and leaving nodes and assign nodes to quorum sets. Additionally the _orchestrator_ runs heartbeat protocol with every _node_ and automatically drops _nodes_ that are unresponsive for a certain amount of time.  

The actual _nodes_ are processes trying to achieve distributed mutual exclusion. When a _node_ comes online it connects to the _orchestrator_. The _orchestrator_ builds new quorum sets for every _node_ and distributes the sets. This enables nodes to join the group without needing to know any of the other _nodes_ involved other than the _orchestrator_.

Each _node_ and the _orchestrator_ run in their process. Communication is realized using TCP/IP. The messages transmitted are being wire encoded and decoded by the GO binary en/decoder [gop](https://golang.org/pkg/encoding/gob/)

### Program flow
Once the _orchestrator_ is started and awaits connection from _nodes_. When a _node_ is started it automatically connects to the _orchestrator_ and a new distribution of quorum sets is triggered. Each _node_ has the option to deregister  with the _orchestrator_  or attempt mutual exclusion. If mutual exclusion is attempted all _nodes_ in this _node's_ quorum set will run Maekawa's algorithm. 

### Message Format

Our message format is very simply. A message contains threw pieces of information:
* The sending _node_
* What type of message is being sent
* And the timestamp of the message (according to Lesslie)

      // Messages used for communication with the orchestrator 
      msgRegister
      msgDeregister
      msgMembershipUpdate
 
      // Maekawa inter-node communication messages
      msgREQUEST
      msgGRANT
      msgFAILED
      msgINQUIRE
      msgRELEASE
      msgYIELD

### Threading model

As mentioned earlier each _node_ is running in it's own process. Internally it opens a TCP port and registers itself with the _orchestrator_. After that it listens for new incoming connections on the opened port and handles it in a new thread. This allows the node receive new messages while a message is being handled.

    func (n *Node) StartNode(port int) {
        listener, err := net.Listen("tcp", n.Address)
        if err != nil {
            log.Fatalf("could not establish listener: %v", err)
        }
        log.Printf("[%v] Started listening\n", n.Address)
        defer listener.Close()

        // register with orchastrator
        n.Register()

        for {
            conn, err := listener.Accept()
            if err != nil {
                log.Fatalln(err)
                continue
            }
            // handle connection in new thread cause go is cool like that
            go n.nodeHandler(conn)
        }
    }
