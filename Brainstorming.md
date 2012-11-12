## Text-based storage?

It has several advantages:
* it simplifies read/write operations
* it makes the database greatly portable and human-readable, even
* any standard diff tool can be used to compare versions

however, it might make the tool perform slowly, especially as the file grows
(which inevitably will happen, since tasks marked as done are hidden, not deleted, to provide an archive)

If such problems occur, we should look into alternatives:
* store two files, "todo" and "done"?
* use a proper database (e.g. sqlite)?

## Sync services to support?

An investigation into the most popular ones is needed (google docs, skydrive, etc...)