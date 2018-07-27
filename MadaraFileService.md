# The MADARA File Service

The MADARA File Service (MFS) is a tool included in MADARA that offers a request/response model for remote operators to retrieve files from an operational agent. The service includes features for compression, encryption, bandwidth monitoring, and other standard MADARA quality-of-service features, all available through command line options.

![MFS Overview](https://imgur.com/LhLNiu1.png)

---

# Sandboxes

The MFS does not allow retrieval of arbitrary files from the agent. Instead, it allows the user to designate sandboxes that are essentially walled-off gardens from the rest of the file system.

![Sandbox Overview](https://imgur.com/QB7BTwg.png)

Sandboxes are defined via command line options such as `-0f`, similar to the option in the `karl` command line tool. The following file is located in the repository at `$MADARA_ROOT/examples/settings/mfs_sandboxes.mf` and shows how to configure a sandbox on the filesystem.

```
.sandbox.projects=#expand_env ("$(HOME)/projects");
.sandbox.projects.name="Projects Repo";
.sandbox.projects.description="A collection of coding projects";
.sandbox.files=#expand_env ("$(HOME)/files");
.sandbox.files.recursive=true;
.sandbox.files.name="File Repo";
.sandbox.files.description="A collection of assorted files";
```

In the above, ids are specified as alphanumeric identifiers after `.sandbox`. The path is loaded from the variable referenced by `.sandbox.{s.id}`, where `s.id` is the sandbox id. Because this file is a KaRL script, there are lots of system calls such as `#expand_env` that can be used to be more expressive in the creation of these variables. `name` and `description` are strings that define these metadata characteristics of the sandbox. `recursive` is a flag that indicates whether or not the sandbox includes recursive file indexes that look inside of the directories within the sandbox `path`.

The sandboxes are loaded in initially and are scanned during runtime for changes in the number of files, their sizes, and their updated last_modified times.

---

# Requests and Responses

Requests are initiated through changes in knowledge over the network. The MFS has on-receive filters that respond to any knowledge sent by other applications with the same MADARA endpoints and with the same buffer filters (e.g., encryption and compression). The Requests are enqueued into buffer that exists between the on-receive filter and a response generator that handles these requests in the queue.

A request takes the form of `{a.prefix}.sync`