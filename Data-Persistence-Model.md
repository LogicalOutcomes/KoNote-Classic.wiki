Content
1. [Persist](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#persist)
2. [But why not just use a real database](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#but-why-not-just-use-a-real-database)
3. [Design overview](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#design-overview)
4. [Top-level API](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#top-level-API)
5. [Persistent Object API](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#persistent-object-API)
5. [Crypto API](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#crypto-API)
6. [Implementation Notes](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#implementation-notes)

# Persist
The data persistence module (a.k.a. "Persist") is essentially a self-contained library designed to store structured information in a folder shared across computers. It replicates the basic features of a document-oriented database.
The library provides three core pieces of functionality:
	• User account management
	• Persistent object storage (a "database")
	• Lock/mutex implementation for network drives

## Security and privacy
KoNote uses a multi-layer approach to securing data. First, all clinical information is stored in an encrypted form. KoNote uses 256-bit AES encryption, the same encryption technology used to secure online banking, to ensure that only users with the proper user name and password view patient information. Second, KoNote and the encrypted files can be installed on a network drive. This gives IT the ability to control access to the application in a familiar way, using the same access controls (file permissions) used to protect documents and files on the network drive. This also allows KoNote to leverage any existing backup solution that is in place.
Read more on [[Security and Privacy]]

# But why not just use a real database?

Ideally, we would.  In fact, it's very likely that we will at some point.
Right now, though, our deployment target is a Windows network drive, not a full
server, and this limits our options.

Popular databases such as PostgreSQL, MySQL, MongoDB, SQL Server, etc are
designed to run using a client-server architecture.  In other words, the
database runs on a single computer somewhere, and, any time an application wants
to read or write information in the database, the application sends a "request"
or "query" to the database over a network connection, and the database sends
back a "response".

## Where would it go?

This works great when there is a designated physical server (or cloud VM) for the
database to run on.  But how would this work in our case?  Where would the
database software actually run?

The first candidate would be the server providing the shared folder (i.e. the
network drive).  Unfortunately, running software on this server would require
special access from the org's IT department.  It's unlikely we would get that
access -- I doubt most IT departments would be eager to give us full access to
the server running their network file shares.  I bet they'd rather just give us
a separate server (VM).

A second possibility is that one of the user's computers acts as the "server"
and runs the database.  All other users' computers would connect to this
"server".  The first problem here would be that this computer must be running
at all times for the database to be accessible.  Second, IT departments
typically limit network communication between users' computers (i.e. P2P) --
that sort of network traffic is often indicative of malware.

## Everyone gets a database!

The most promising idea actually does away with the concept of a designated
"database server".  Databases need to store their underlying data somewhere.
There's a reason why a database doesn't lose its data when a server is
restarted.  Typically, databases are configured to store their data in a
directory or a raw disk partition.  Idea: what if we configured the database to
store its data at `X:\KoNode\data`?  In other words, instruct the database to
store its data on the network drive!

This sounds great, and could actually work in isolation.  However, problems
arise when multiple users wish to use the database simultaneously.  What if two
users simultaneously try to modify the same part of the database?  There would
need to be some way for their two computers to coordinate the change --
otherwise, one might accidentally write over the wrong part of a file and
corrupt the database.  This sort of conflict might happen weekly or even daily
in a large organization, due to the way databases are structured (indexes,
etc).

## We need more locks

Databases normally prevent these conflicts using "locks" ("mutex" or
"semaphore" in fancy CS speak).  Unfortunately, Windows network drives are
notoriously bad at providing reliable locking mechanisms (quote from the
[SQLite FAQ](https://www.sqlite.org/faq.html#q5): "file locking of network
files [on Windows] is very buggy and is not dependable").

OK, so suppose we design our own locking mechanism that works reasonably well
on Windows network drives (we did that).  Could we adapt this to make a
traditional database work?

Theoretically, we could modify the database software to use our locking
mechanisms instead of its own.  I suspect that would be a huge development
effort.  Modern databases are quite complex.  Also, I strongly suspect that we
would run into other complications (e.g. special file system operations that
are improperly or only partially implemented for Windows network drives).

What if we just had one "global" lock for the entire database?  In other words,
we could force every computer to wait their turn before running a database
query -- only one computer would be able to use the database at a time.

I suspect this would be way too slow in practice with even a moderate number of
users.  The process for performing each query would be:

-	Acquire the global database lock.  This would require at least one network
	round trip to the network drive.
-	Start/open the database.  At least one round trip.  Databases do fancy
	things with caching and background processing (e.g. garbage collection).  I
	suspect it would be unsafe to leave the database running while other
	computers are running queries.
-	Run the query.  Likely a round trip, unless cached.
-	Stop/close the database.
-	Release the global database lock.  At least one round trip.

With so many round trips, each query would be at least 100 ms.  In some cases,
it could even last for seconds!  This might not seem like a big deal, but don't
forget that it's not just one user waiting -- all users on the entire
system would need to wait, since queries are processed one at a time.

## But what about distributed databases?

Another possibility is to use database "replication".  This is a feature used
at companies who run medium- or large-scale internet services.  At some point,
a service might grow to the point where a single database server isn't able to
handle the volume of traffic.  Replication allows two or more servers to keep
their databases in sync.  "Read" queries to either server will return the same
data (pretty much), and "write" queries will affect the databases on both
servers.

OK, so what if we run a database on every user's computer and keep them in sync
using replication?  That would be pretty cool.  Unfortunately, we would have
the same problem with IT departments restricting P2P traffic.  Also, unless
every user's computer runs 24/7, we would run into problems with change
propagation.  Example:

-	User A makes a change at 8pm after everyone else has shut down their
	computer.
-	User A leaves on vacation.
-	User B makes a different change to the same file.
-	User A gets back and tries to sync up.  The application would now need to
	figure out how to handle the conflict between User A's change and User B's
	change.

Pretty soon, we're writing our own version of git.

## The Solution

It's not practical to use a full database, so we'll go with something simpler.
We'll assume that our customer maintains a network file share accessible to all
staff (or at least the staff who wish to use our products), and performs
regular backups.  Then, we'll build our own custom data persistence layer on
top of the network drive.  The persistence layer will manipulate files and
directories on the network share, and carefully avoid problems with concurrent
access.

This will all be invisible to application programmer.  The persistence library
will present an interface that makes it feel just like a server and database.
The programmer won't need to think in terms of files and directories; the
programmer will work with higher-level concepts like "prog note" objects and
client files.  At the same time, the library will be flexible enough for use
in other applications beyond KoNote.

---

Some relevant additional discussion (from email):

> I'm looking at the section "we need more locks", in which you identify some of the performance and technical problems involved.
>
> I'm still not quite clear on the following:
>
> Let's say we use a node-webkit-friendly database,
> with a global lock that gives read/write privileges to only one user at a time
> (like the lock process you have written. Users' DB requests go through our software to vet access).
>
> What are the big stoppers to using the database?
> Is it one or more of
> - opening and closing the database for each user's query, or
> - concerns about file system operations on Windows networks?
>
> Put another way,
> if dealing with concurrent access is the big problem (as you suggest in The Solution),
> haven't we already dealt with that by developing a global lock system?

Response:

> It depends on what kind of database.  Let's suppose we used MySQL or Postgres, which are standalone databases that we would need to install separately alongside the app (or package into the installer, I suppose).
>
> FS operations: It might be possible to run a database off of a network drive without crashes.  I'm really not sure.  It's possible that a database could rely on file system features that are not implemented for network drives.  That would depend on the database.
>
> Performance: On my brand new computer with top of the line specs (and SSD), a clean install of MySQL with no data takes 2s to start and 1s to stop.  That's a minimum of 3 seconds overhead every time we want to do something with the database (read or write).  Running it off a network drive will make things much slower.  Worse, during that time, the application running on other computers cannot safely access the database, even to read.  You could easily end up with situations where one slow computer blocks out everyone else for 20-30s at a time.  This is the main issue.
>
> Let's suppose we used WebSQL or IndexedDB, which are built into browsers (and NW.js).  These databases do not allow us to specify where to save the data: the data is just saved where the browser keeps history, cookies, cache, etc.
>
> We could tell NW.js to store cookies, history, etc on the network drive so that all KoNote instances point to the same folder.  I'm pretty sure NW.js would blow up, since it doesn't expect multiple instances to be running off the same cookies, cache, etc at once.
>
> We could extract data from WebSQL/IndexedDB every time we want to make a change, and somehow synchronize it with what's on the network drive.  There might be something here, and it's worth considering for future development.  I suspect it would be more complicated than the existing solution, but it could have some nice features like the ability to work offline.

# Design overview

The persistence library was written with a number of design goals in mind:

-	**Stand-alone**: Obviously, this library was originally designed
	for use in KoNote.  However, as much as possible, the code has been written
	to be generic and configurable so that the library can be used to create
	other KoNode apps.
-	**Node.js only**: NW.js is not needed to use this library.
-	**Object-centric**: The JSON-able JavaScript object is the basic unit of
	storage.  Objects are automatically assigned unique IDs so that they can
	refer to one another.
-	**Type safe**: All objects are validated against a schema on both read and
	write to ensure that they contain the correct fields with values of the
	correct type.  This helps catch bugs that might otherwise go unnoticed due
	to JavaScript's dynamic typing.
-	**Append-only**: Data should never be deleted or overwritten.  Complete,
	accurate record-keeping is important for both medical and legal reasons.
	All mutable objects have a revision history.  Whenever an object is
	updated, a new revision is added to its history.  The old versions of the
	object are never lost.
-	**Acceptably performant at scale**: This library won't set any records for
	performance, but it should operate acceptably with hundreds of concurrent
	users.
-	**Reliable at scale**: The library should not corrupt or lose data, even if
	there are hundreds of concurrent users.  Performance should be sacrificed
	before user data.

## Data persistence

The [Persistent Object API](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#persistent-object-API) provides a MongoDB-like interface for reading and writing data.

Collections are the basic unit of the API.  A collection is a set of objects of
the same type (e.g. progress notes or metric definitions).  An object can be
any valid JSON object.  This is roughly analogous to traditional table-based
databases: collections are tables, objects are rows in a table, and an
individual object's fields are cells in that table.

There are two types of collections: mutable and immutable.  Immutable
collections allow new objects to be created, but do not allow old objects to be
changed or removed.  Mutable collections, on the other hand, maintain a
revision history for each object.  This allows the objects to be changed, but
the old versions of each object is kept forever.

Persistent objects can, themselves, contain collections.  For example: KoNote
maintains a collection of client files.  Each client file contains a collection
of progress notes.  Collections can be nested to arbitrary depth, because,
well, how could I resist?

Read more on [Persistent Object API](https://github.com/LogicalOutcomes/KoNote/wiki/Data-Persistence-Model#persistent-object-API)

# Top-level API

The persist module can be imported as a normal Node.js module:
`var Persist = require('./persist')`.  Note that it should never be necessary for code
*outside* the persist module to import any of persist's submodules.
`require('./persist/something')` == BAD.

Three core Persist modules are exposed:

## Persist.Users

Provides logic related to directly accessing and manipulating user account
information.

More documentation will be written when the API has become more stable.

## Persist.Session

Provides a mechanism for beginning a login session.

All operations on persistent objects (both read and write) must be done in the
context of a login session.  The actual persistent object API is therefore
exposed as a field in every `Session` object.

`Persist.Session` provides a single method:

-	**`login(string dataDirectoryPath, string userName, string password,
	function cb(Error err, Session s))`**

	Attempt to start a login session under the specified credentials.  If the
	operation succeeds, a `Session` object will be provided to the callback.

	Errors:
	-	`Persist.IOError`: typically indicates a network connectivity problem
	-	`Persist.Session.UnknownUserNameError`: no account exists with the specified user name
	-	`Persist.Session.IncorrectPasswordError`: an account exists with the specified user
		name, but the password was incorrect

`Session` objects expose an object called `persist`.  This is an instance of
the [[Persistent Object API]].

More documentation for the `Session` class will be written once the API has
become more stable.

## Persist.Lock

Provides a locking mechanism that works (fairly) reliably on network drives.

In many cases, it is important that only one user be allowed to work on a
document at a time.  Since this varies greatly depending on the application,
the API user is responsible for using locks as needed.

Note: this locking mechanism is may not work reliably with network drives using
Microsoft DFS.

### API

Usage:

```
var Persist = require('./persist');
var Lock = Persist.Lock;
```

-	**`Lock.acquire(ActiveSession, string lockId, function cb(Error err, Lock lock))`**

	Attempt to acquire mutually exclusive lock on the ID `lockId`.  `lockId`
	should be a valid file name on all relevant platforms.

	It is the responsibility of the API user to decide how lock IDs should be
	chosen.

	The lock will be held until the lock object's `release` method is called.
	The lock mechanism is designed to withstand crashes: if the application
	dies, the lock will automatically "expire" after a configurable amount of
	time (usually a few minutes).

	Errors:
	-	`Persist.IOError`
	-	`Lock.LockInUseError`: indicates that the lock is currently held
		elsewhere.

-	**`Lock.acquireWhenFree(ActiveSession, string lockId, *optional number intervalMins, function cb(Error err, Lock lock))`**

	Runs `Lock.acquire(...)` every specified time interval (default is 30s) to try and retrieve a lock.

	This loop runs in the background until either:
	- The lock has become available, and has been retrieved
	- The operation has been cancelled (must be done as part of `deinit()` cleanup)

	To cancel the operation:
	1. Save the operation to a variable (or state): `lockOperation = Lock.acquireWhenFree(...)`
	2. Use the its public cancel() method: `lockOperation.cancel(function cb)

	Currently it won't spit out any errors, since its single purpose is to keep retrying even after failure. Instead, an informative console.warn() message is provided when the given attempt fails. Prepare to handle an `Error err` object anyway, since we may introduce this in the future.

-	**`Lock.prototype.release(function cb(Error err))`**

	Release this lock object, allowing others to obtain the lock.

	As soon as this method is called, the application should assume that it no
	longer holds the lock, even if the callback receives an error.

	Errors:
	-	`Persist.IOError`

