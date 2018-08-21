# The KaRL Interpreter

When you compile MADARA, you also compile a few useful tools that can help you with common operations such as debugging distributed applications. One such tool is called `karl` and you can find it at `$MADARA_ROOT/bin/karl`. This binary is so useful for debugging that many people add `$MADARA_ROOT/bin` to their PATH environment variable, so they can just call `karl` from the command line. In this wiki, we'll walk through some of the common usages of `karl` with examples so you can get started with debugging your MADARA applications.

---

# Main Features

The `karl` command-line interpreter is a full-featured process with interactive help (`-h` | `--help`), configurable transport, and built-in knowledge base. It includes the following capabilities:

1. Configurable transport (UDP Unicast, Multicast, Broadcast and ZMQ)
2. Built-In Knowledge Base
3. Interactive Knowledge and Reasoning Language Interpreter
4. Configurable save and load system for checkpointing
5. Encryption (AES 256 bit) and Compression (LZ4) if appropriate features are compiled
6. Printing variables in the Knowledge Base
7. Printing variables as they arrive from the transports

There are dozens of command-line options above-and-beyond those listed above. These are just some of the major ones that may help with debugging. See `-h` and `--help` for more options

---

# Connecting to other Agents

The main way to connect to other active agents is to add a transport with the appropriate endpoints. The easiest way to connect to other agents is with a Multicast or Broadcast transport. The harder transports are the unicast transports that must have each endpoint configured.

To listen for 30 seconds on a multicast IP address and print out all variables in the resulting knowledge base every 1 second, do the following:

```$MADARA_ROOT/bin/karl -y 1 -ky -t 15 -m 239.255.0.1:4150```

---

# Shaping what is Printed

There are three main options for printing in karl. These options are:

1. `-k`: printing knowledge at the end, when everything is finished (such as KaRL logic evaluations)
2. `-ky`: printing knowledge at a certain period. This must be used in conjunction with a period (`-y` and a wait period, in seconds--e.g., `-y 0.5` for a half-second period between evaluations/prints).
3. --debug`: higher level debugging which includes adding an on-receive filter that shows the full TransportContext information of sender, bandwidth usage, etc.

In addition, you can tailor what is printed out in `-k` and `-ky` by using the `-kp` option, which adds a knowledge variable prefix that you are interested in. To print out specific variables from a multicast ip every 1 second for 15 seconds, you can do the following:

```$MADARA_ROOT/bin/karl -kp 'agent.0' -kp 'agent.1' -y 1 -ky -t 15 -m 239.255.0.1:4150```

The above would print out any variable in the knowledge base that begins with `agent.0` or `agent.1`. In this way, you can shape what data you print and how often.

---

# Saving Data For Later

There are various command line arguments for saving data in text and binary formats. Text formats are human-readable but slower to save and load. Binary formats are fast but illegible to humans without loading the formats in karl or any MADARA application through the `KnowledgeBase::load_context` function.

To save data in binary formats, you have the following options:

1. `-sb`: save the full context to a file
2. `-sc`: save a diff to a file

To save data in text formats, you have the following options:

1. `-s`: save the knowledge base in the KaRL language
2. `-sj`: save the knowledge base in JSON

You can shape what data is saved by adding prefixes to the save function with the `-scp` option. For instance, if you'd like to save only `agent.0` and `agent.1` prefixes to a binary knowledge base, then you can do the following:

```$MADARA_ROOT/bin/karl -scp 'agent.0' -scp 'agent.1' -sb test.kb -k -t 15 -m 239.255.0.1:4150```

---

# Loading Initial Data

Data can be loaded from a text-based format or a binary format. Text formats are human-readable but slower to save and load. Binary formats are fast but illegible to humans.

There are several different modes of loading contexts. You can load files initially or you could repeatedly load files (e.g., to evaluate a KaRL script at a certain periodicity). In this section, we'll only discuss data loading.

There is only one text format for data currently supported by KaRL for loading. You can load KaRL in the following ways:









