# Code support backend
This project aims to be a backend supporting common source code operations as requested by a separate frontend (typically a text editor)

* Support code completion
* Support going to definitions/implementations
* Support going to the documentation
* Support linting
* Support other operations that we didn't think of at first

# Editor agnostic
The backend should not be written for a specific editor, and it should be as easy as possible to enable support in another editor.

# Run as a separate process
This to try and prevent the main editor from crashing should this backend crash.

# Written in Go
There are many reasons to use [Go](http://golang.org). While I (@quarnster) was initially put off due to the forced use of egyptian brackets, I finally gave up my shallow reason for rejecting it and I've been continually impressed by its expressiveness and elegance. It's the language I feel the most productive in and I think the language specification encourages writing bug free code, with many of them being caught at compile time.

# Interfaces should be as Language agnostic as possible
A complete operation is a complete operation, a goto documentation operation is a goto documentation operation, etc. In other words clients shouldn't *have* to do anything specific when requesting a complete operation in a java file compared to a C++ file, or even know that the operation is handled by different "intent handlers/drivers/whatever you want to call it".

# Support "Session" settings
In practice a complete operation inside of a java file as compared to a C++ file need different information to be able to successfully complete. This information should be provided by executing a "create session" operation providing all settings needed, which creates a session token that can be used in future operation requests.

Operations should be able to override the session settings should that be needed for specific files.
