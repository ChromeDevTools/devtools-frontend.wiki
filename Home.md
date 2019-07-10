## Welcome to the DevTools wiki!

### Overview

Developer Tools consist of 4 main parts:

* The [[protocol|Protocol]] (usually referred to as Remote Debugging Protocol) defines the debugging (inspection) capabilities. [[Backend|Chromium-Backend]] and [[frontend|Frontend]] talk to each other using this protocol. It's divided into **domains** which represent semantical aspects of the inspected entity. Each domain defines types, commands (messages sent from frontend to backend) and events (messages sent from backend to frontend). The protocol operates over [json rpc 2.0](http://www.jsonrpc.org/specification).

* The backend is an inspectable entity implementing the [[protocol|Protocol]] (or parts of it). [[Chromium Backend|Chromium-Backend]] supports JS and Browser protocols. There are other backends like standalone V8 or Node.js.

* The [[frontend|Frontend]] usually connects to a backend and uses [[protocol|Protocol]] to do useful work. It could be showing UI to the user (as Developers Tools do) or perform automation testing or audit the page or do something completely different.

* The [[message channel|Message-Channels]] is a way to send [[protocol|Protocol]] messages between backend and frontend.


### More topics

* [[inspector_protocol|inspector_protocol]]
* [[Localization|Localization]]
