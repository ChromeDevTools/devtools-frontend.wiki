# Developer Tools

Developer Tools consist of four main parts:

* The **protocol** (usually referred to as Remote Debugging Protocol)
defines the debugging (inspection) capabilities. **Backend** and **frontend**
talk to each other using this protocol. It's divided into **domains** which
represent semantical aspects of the inspected entity. Each domain defines
types, commands (messages sent from **frontend** to **backend**)
and events (messages sent from **backend** to **frontend**). The protocol
operates over [json rpc 2.0](http://www.jsonrpc.org/specification).
The definition of protocol supported by V8 can be found
[here](https://chromium.googlesource.com/v8/v8/+/master/src/inspector/js_protocol.json).
Chromium supports [this one](https://chromium.googlesource.com/chromium/src/+/master/third_party/WebKit/Source/core/inspector/browser_protocol.json)
in addition to V8's protocol.

* The **backend** is an inspectable entity implementing the **protocol**
(or parts of it). This document talks about Chromium backend which supports
JS and Browser protocols. There are other backends like standalone V8 or Node.js.

* The **frontend** usually connects to a **backend** and uses **protocol** to
do useful work. It could be showing UI to the user (as Developers Tools do) or
perform automation testing or audit the page or do something completely different.
We'll mostly talk about Developer Tools frontend.

* The **message channel** is a way to send **protocol** messages between
**backend** and **frontend**.


## Chromium backend

Chromium backend is implemented by `content` layer. It allows a `client`
(**frontend** in our terminology) to attach, detach and send/receive messages.
The inspectable entities are:
* web page with all local frames it contains;
* cross-process subframe with all local frames it contains;
* service worker;
* shared worker;
* special browser target.

### Public API
`content/public` exposes:
* `DevToolsAgentHost` represents an inspectable entity, which `client` can inspect;
* `DevToolsAgentHostClient` is an interface implemented by `client`;
* `DevToolsAgentHostObserver` allows to observe different events related to
inspectable entities;
* `DevToolsManagerDelegate` allows embedder of `content` to provide more
inspectable entities as well as provide embedder-specific information about
existing ones.
* `DevToolsExternalAgentProxy[Delegate]` allows embedder to implement an
inspectable entity outside of `content`.

### Browser process

#### Architecture overview
`DevToolsAgentHostImpl` is a central class which encapsulates logic about
attaching/detaching a client, manages the lifetime, observers, ids and
provides utility methods. It creates `DevToolsSession` object for each
attached client which handles communication between `client` and `target`.

There are multiple subclasses of `DevToolsAgentHostImpl` for different types
of `targets`. Their main responsibility is to dispatch protocol messages
(or forward them to correct entity in render process). When `client` attaches,
they create domain handlers for supported domains (for example, page targets
support much more than service workers, while browser target has a completely
different set of domains).

Each domain handler is a subclass of `DevToolsDomainHandler` and is registered
in `DevToolsSession` instance, which uses `inspector_protocol` library to
actually dispatch JSON protocol messages into C++ method calls on handlers.

#### Page/frame target

`RenderFrameDevToolsAgentHost` implements a page or cross-process subframe
target. It has two `RenderFrameHostImpl` instances, `pending` and `current`,
manages navigation between them and holds messages/responses until the
navigation is decided.

#### Worker target

`WorkerDevToolsAgentHost` implements a (service or shared) worker target.
It survives worker destruction and recreation, handles a couple of domains
and forwards most of the messages to worker's process.

#### Browser target
 
TODO

### Render process

#### Architecture overview

`DevToolsAgent`, `SharedWorkerDevToolsAgent` and `EmbeddedWorkerDevToolsAgent`
classes receive IPCs from respective hosts in browser process and pass them to
`blink` interfaces. They also provide a nested message loop implementation
(using `base::RunLoop`) required to handle debugging messages while paused on
breakpoint. `DevToolsAgentFilter` handles messages which can interrupt long-running
JS to force the pause.

In `blink`, `WebDevToolsAgentImpl` is the main class which holds an
`InspectorSession` object while client is attached, creates domain handlers
(called `agents` in `blink`, inheriting from `InspectorAgent`) and is sematically
very similar to `DevToolsAgentHostImpl` and subclasses. 

#### Instrumentation

Various instrumenting signals are coming from any place in `core` to different
`agents` (based on domain of the instrumenting signal). This usually happens
when the respective domain is enabled - `agent` adds itself to
`InstrumentingAgents` collection, which can be resolved from many `core` types
like `Node` or `LocalFrame`.

See `InspectorInstrumentation.idl` for signal definitions, and
`CodeGeneratorInstrumentation.py` for implementation.

### inspector_protocol library

This library generates dispatching code which turns messages into C++ method
calls.

## Developer Tools frontend

#### Web app

#### Embedder

#### Channel

## Message channels

There are multiple message channels Chromium knows about. 

#### Embedder channel

#### WebSocket channel

#### Chrome extensions channel

#### USB/ADB channel
