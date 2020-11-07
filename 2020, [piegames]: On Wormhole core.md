*You may want to read the previous design notes first because I'm referring to the code they describe.*

## What I think an API should look like to the user

The event-driven API design with state machines, as is used in the `core` module, did not turn out to work very well in my opinion. The public API that resulted from this involved a lot of code to invoke, with a lot of variants to uphold. (Look at the Python API for how to use its `Transit` object for an example of what I mean).

The API style I aim for (and I think is more idiomatic Rust) can be seen in [async-tungstenite](https://docs.rs/async-tungstenite/0.10.0/async_tungstenite/async_std/index.html) as an example:

- There is code to set up a connection
- Once a connection is established, it is represented as a struct (`WebsocketStream`) to interact with
- Drop it to close the connection, maybe there's an optional explicit `close` method

The key benefit of this separation is that no setup or teardown things need to be handled during the connection.

## Changes made to the Wormhole "core" and the API/IO layer

For Wormhole, this means that events like `GotCode` or `GotWelcome` need not be handled after the connection has been made. Sadly, the connection setup is not as simple as a method to call. Instead, it is split into two parts. The `connect_to_server` method will give you the response of the handshake and a struct on which you can call the second part. The `transit` API is built in a similar way.

In `core`, I kept the existing state machine / events system mostly intact, but with major modifications to the "outer world communication". First of all, there is no blocking/async/tokio abstraction anymore. At the moment, everything is `async_std` down the line. I separated the API and the IO layer (which befire where both combined in the `WormholeWrapper` I think) and moved the IO layer into the Wormhole. The API of core is still getting `ApiEvent`s and firing `ApiAction`s. But instead of making this methods of a struct, it simply exposes a Sender and Reveiver, respectively.

The "sane wrapper" around `core` is in the root module itself. Basically, the stream and sink to the API are used to handle all handshake-related events. After this, it wraps both in a layer that only exposes `Vec<u8>` – message events. The user can only send and receive messages to the other client and none of the other event types. They are all hidden by the API.

As before, the `Wormhole` gets events from the outside and responds with actions to perform. The asynchronicity comes from the IO layer: it may receive messages (and thus produce events) at any time. I see two possible solution to this: either give both the library caller and the IO a `Arc<Mutex<Wormhole>>` or the like, so that both can take turns at processing their events. Or to put the `Wormhole` in an own task and communicate with both via channels. I chose the former solution because the first one wouldn't solve the problem of the produced actions (API events may produce IO actions and vice versa). Therefore, we run the Wormhole in what is called the "event loop".

## Changes yet to come (or not)

I'll leave out the obvious: error handling, failure handling, etc. That's a story for another time. It is pretty clear that my current take on the things is functional (and perhaps even promising), but far from finished or polished.

I'm a bit undecided about how much of core state/event system should be changed or even rewritten. On the one hand, there are a lot of things to be improved, on the other hand it (mostly) works and there is little pressure to change things.

- There are a lot of syntactic refactorings that could be done, without changing much to the greater structure. For example, don't wrap each state machine's state in an `Option` or use a library to generate most of the state machine boilerplate.
- Get rid of the `input` state machine. If I understand it correctly, it only serves the purpose of providing tab-completion for user input. This does not fit our current style of API anymore. The code for it belongs somewhere else. Same in the list, is the `lister` machine. Can we somehow inline it perhaps?
- What I'd also really like is some encapsulation. In theory, the client-server protocol does nothing with the other client. Therefore, we should be able to encapsulate that code. The idea is to create a `server` state machine that is a product state machine of all those involved. It has its own events and actions that are exposed to the outside and simply forwards them to the correct sub-state machine.
- At the moment, the Wormhole state machines gracefully handle any connection loss by reconnecting. I'm not sure about the value this provides.
	- The price to pay seems rathe high to me. If you look at the documentation of the state machines (look for dot files in the Python repository, there's a Makefile too), about 20%-50% of some state machines is duplicated state due to connection loss handling. Not to mention all additional events and code paths that are needed due to this.
	- The value is that the users of a wormhole can work across connection interruptions. At the moment, Wormhole is exclusively used for file transfer. The only part where a reconnect would help out is during the handshake, which is a rather short period of time. This may be different for other protocols/applications though.
	- Maybe moving reconnect handling to an outer level (e.g. both clients try to reconnect with the same code or to the same mailbox; automatic file transfer resume) would be a better solution to this?
	- Anyway, my approach to remove this would be to first remove all disconnect events (by exposing disonnect to the public API instead) and then try to remove dead states and code paths from there.
- There are a lot of weird state machines that I don't really understand. `order` and `terminator` are maybe the most interesting ones in that regard. What do they do? Can we get rid of them?
	- The boss state machine and its "mood" is pretty weird too. I probably won't touch that part of the code for a while …

I've spent quite some time staring at the code and had many attempts at changing something to it. But it is so entangled and the code paths are so convoluted that I haven't managed to get anything done in this area.

I can't even tell if this is good code or not. I've never seen anything like this before, and I can't really figure out what it does and how and why. My gut reaction to things I can't understand is to rewrite them and replace them with something I do understand. However, a lot of work went into this so a) I don't want to unnecessarily destroy/replace/redo it and b) I don't have the knowledge or capacity to rewrite it on my own.
