# Tricky Questions

- what are the java packages used for IO ? `java.io`, `java.nio`

- what is a buffer?
  - piece of memory used as a foothold for I/O data
  - reduce system calls & improve throughput

- can a stream act as a data source for another stream? yes
  - decorator/wrapper streams wrap streams as their underlying source (`BufferedInputStream`)

- how to know that `InputStream.read()` has finished ? when it returns `-1`

- can data be passed through the stream in both directions (input/output) ? No, only 1 direction

- what is the abstract super class for character input/output streams? `Reader`, and `Writer`

- how does java store characters ? 16-bit UTF-16 code units (different from files storage)

- can `INSERT` statement return an execution result value? it can return the ID of the newly created row `RETURNING id`

## Readings

- wrapper streams
