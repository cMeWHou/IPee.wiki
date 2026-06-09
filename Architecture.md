# Architecture

IPee is a small C library of loosely-coupled modules built on top of the C
standard library and POSIX threads. This page describes the internal
structure and the typical runtime interactions through three views:

1. **Component diagram** — internal structure: how the modules depend on each
   other and on the main C standard library components.
2. **Sequence diagrams** — the typical usage flow of the library as a whole and
   of its individual modules.
3. **C4 diagrams** — the system in its environment: the library, the calling
   code, and the called code.

> All diagrams are written in [Mermaid](https://mermaid.js.org/) and are
> rendered natively by the GitHub wiki.

---

## 1. Component diagram

The library consists of six public modules plus a header-only `macro.h` utility.
`Dictionary` is the central data structure that `Container`, `Event` and
`Threadpool` build upon. `Bitset` and `Hashmap` are standalone. Every module
also relies on the C standard library and, where concurrency is involved, on
POSIX threads (`pthread`).

```mermaid
flowchart TB
    subgraph IPee["IPee library"]
        direction TB
        macro["macro.h<br/><i>(header-only)</i>"]
        dict["Dictionary"]
        bitset["Bitset"]
        hashmap["Hashmap"]
        container["Container"]
        event["Event"]
        threadpool["Threadpool"]
    end

    subgraph STD["C standard library / POSIX"]
        direction TB
        stdlib["stdlib.h"]
        string["string.h"]
        stdio["stdio.h"]
        stdint["stdint.h"]
        stddef["stddef.h"]
        timeh["time.h"]
        errnoh["errno.h"]
        pthread["pthread.h"]
    end

    %% inter-module dependencies
    container --> dict
    event --> dict
    threadpool --> dict
    threadpool --> bitset
    threadpool --> event

    %% shared header-only utility (used by every module)
    dict -.-> macro
    bitset -.-> macro
    hashmap -.-> macro
    container -.-> macro
    event -.-> macro
    threadpool -.-> macro

    %% standard library dependencies
    dict --> stdlib & string
    bitset --> stdlib & string & stdint & stddef
    hashmap --> stdlib & string & stdint
    container --> stdlib & pthread
    event --> stdlib & string & stdio & stdint
    threadpool --> stdlib & string & stdio & timeh & errnoh & pthread

    classDef mod fill:#dceefb,stroke:#2b6cb0,color:#1a365d;
    classDef std fill:#f0f0f0,stroke:#999,color:#333;
    class dict,bitset,hashmap,container,event,threadpool,macro mod;
    class stdlib,string,stdio,stdint,stddef,timeh,errnoh,pthread std;
```

**Dependency summary**

| Module      | Depends on modules            | Main STD / POSIX headers                          |
| ----------- | ----------------------------- | ------------------------------------------------- |
| Dictionary  | —                             | `stdlib.h`, `string.h`                            |
| Bitset      | —                             | `stdlib.h`, `string.h`, `stdint.h`, `stddef.h`   |
| Hashmap     | —                             | `stdlib.h`, `string.h`, `stdint.h`               |
| Container   | Dictionary                    | `stdlib.h`, `pthread.h`                           |
| Event       | Dictionary                    | `stdlib.h`, `string.h`, `stdio.h`, `stdint.h`    |
| Threadpool  | Dictionary, Bitset, Event     | `stdlib.h`, `string.h`, `stdio.h`, `time.h`, `errno.h`, `pthread.h` |

> `macro.h` is a header-only helper (`stringify` / `name_of`) included by every
> module; it has no dependencies of its own.

---

## 2. Sequence diagrams

### 2.1 Typical end-to-end usage of the library

A representative application wires up a service container, subscribes to events,
and offloads work to the thread pool, then tears everything down on shutdown.

```mermaid
sequenceDiagram
    autonumber
    actor App as Application code
    participant C as Container
    participant E as Event
    participant T as Threadpool
    participant CB as User callbacks

    Note over App: Startup
    App->>C: init_container("app")
    App->>C: add_singleton_to_container(key, init_cb, release_cb)
    App->>T: set_threadpool_size(n)
    App->>T: init_thread_pool()
    App->>E: subscribe(context, event, handler)

    Note over App: Runtime
    App->>C: get_service_from_container(key)
    C->>CB: init_cb(args)  %% lazy creation
    CB-->>C: instance
    C-->>App: service instance

    App->>T: start_task(task_cb, args)
    T->>CB: task_cb(args)  %% on a pool thread
    App->>T: await_task(task)
    T-->>App: result

    App->>E: notify(context, event, args)
    E->>CB: handler(args)

    Note over App: Shutdown
    App->>T: destroy_thread_pool()
    App->>C: release_container() / release_all_containers()
    C->>CB: release_cb(instance)
```

### 2.2 Container — service resolution (with nested dependency)

Resolution is guarded by a **recursive mutex**, so a singleton's initialization
callback may resolve its own dependencies on the same thread without
dead-locking.

```mermaid
sequenceDiagram
    autonumber
    actor App as Caller
    participant C as Container
    participant M as Recursive mutex
    participant D as Dictionary
    participant CB as init_callback

    App->>C: get_service_from_container("A")
    C->>M: lock()
    C->>D: lookup ref for "A"
    D-->>C: NULL (not created yet)
    C->>CB: init_callback_A(args)
    Note right of CB: A depends on B
    CB->>C: get_service_from_container("B")
    C->>M: lock() again (same thread — OK, recursive)
    C->>D: lookup ref for "B"
    D-->>C: NULL
    C->>CB: init_callback_B(args)
    CB-->>C: instance B
    C->>D: store ref "B"
    C->>M: unlock()
    C-->>CB: instance B
    CB-->>C: instance A
    C->>D: store ref "A"
    C->>M: unlock()
    C-->>App: instance A
```

### 2.3 Event — subscribe and notify

```mermaid
sequenceDiagram
    autonumber
    actor Pub as Publisher
    actor Sub as Subscriber
    participant E as Event
    participant D as Dictionary

    Sub->>E: subscribe(context, event, callback)
    E->>D: store callback under context/event
    Pub->>E: notify(context, event, args)
    E->>D: get subscribers for context/event
    D-->>E: subscriber list
    loop each subscriber
        E->>Sub: callback(args)
    end
    E-->>Pub: handled count
```

### 2.4 Threadpool — asynchronous task

```mermaid
sequenceDiagram
    autonumber
    actor App as Caller
    participant T as Threadpool
    participant Q as Worker thread
    participant CB as task_callback

    App->>T: start_task(task_cb, args)
    T->>Q: enqueue + signal worker
    T-->>App: task handle
    Q->>CB: task_cb(args)
    CB-->>Q: result
    Q->>Q: on_complete / on_final callbacks
    App->>T: await_task(task)
    T-->>App: result
```

---

## 3. C4 diagrams

### 3.1 System context

IPee sits between the **calling code** (the host application) and the **called
code** (user-supplied callbacks) and relies on the operating system's threading
facilities.

```mermaid
C4Context
    title System Context — IPee

    Person(dev, "Application developer", "Writes the host application")
    System_Boundary(host, "Host application process") {
        System(app, "Calling code", "Application logic that uses IPee to manage services, events and async work")
        System(ipee, "IPee library", "DI container, event bus, thread pool, and data-structure modules")
        System(callbacks, "Called code", "User-supplied service init/release, event handlers and task callbacks")
    }
    System_Ext(os, "Operating system", "POSIX threads (pthread) and C standard library")

    Rel(dev, app, "Builds & links")
    Rel(app, ipee, "Calls public API", "C function calls")
    Rel(ipee, callbacks, "Invokes", "function pointers")
    Rel(ipee, os, "Uses", "pthread, libc")
    UpdateRelStyle(app, ipee, $offsetY="-10")
```

### 3.2 Container (building blocks) view

A zoom-in on the library's internal containers (modules) and how the calling
code interacts with them.

```mermaid
C4Container
    title Container View — IPee modules

    System_Boundary(host, "Host application") {
        Container(app, "Calling code", "C", "Application logic")

        Container_Boundary(ipee, "IPee library") {
            Container(container, "Container", "C module", "Service registry with singleton/transient/glblvalue lifetimes; recursive-mutex guarded resolution")
            Container(event, "Event", "C module", "Context-scoped and global publish/subscribe")
            Container(threadpool, "Threadpool", "C module", "Worker pool for asynchronous tasks")
            Container(dict, "Dictionary", "C module", "Ordered key/value collection — core data structure")
            Container(bitset, "Bitset", "C module", "Fixed-size bit set")
            Container(hashmap, "Hashmap", "C module", "Hash-based key/value map")
        }

        Container(callbacks, "Called code", "C", "User callbacks: service init/release, handlers, tasks")
    }
    System_Ext(os, "OS / libc", "pthread, C standard library")

    Rel(app, container, "Registers & resolves services")
    Rel(app, event, "Subscribes / notifies")
    Rel(app, threadpool, "Submits tasks")

    Rel(container, dict, "Stores services in")
    Rel(event, dict, "Stores subscriptions in")
    Rel(threadpool, dict, "Tracks tasks in")
    Rel(threadpool, event, "Signals completion via")
    Rel(threadpool, bitset, "Allocates task slots with")

    Rel(container, callbacks, "Invokes init/release")
    Rel(event, callbacks, "Invokes handlers")
    Rel(threadpool, callbacks, "Runs task callbacks")

    Rel(container, os, "Recursive mutex")
    Rel(threadpool, os, "Threads & sync")
```

---

## See also

- [Modules](Modules) — per-function reference for every module.
