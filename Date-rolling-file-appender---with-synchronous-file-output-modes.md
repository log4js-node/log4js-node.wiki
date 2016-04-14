
### This type will be applicable in versions > 0.6.33

This has the same attributes as [DateFile](Date rolling file appender), but with the added benefit of having a synchronous output ("flush") to the current target file.

The type will need to be stated as:
`"type": "dateFileSync",`

What is meant by this, is that once a write has occurred - via the underlying rolling file appender mechanism - an _fsyncSync_ (Or optional _fsync_) is called immediately after the write command.

_fsync_ will give the lowest delay - for the calling code - as it asynchronous, and can be enabled with the following option:

`"usefsync": true,`


please check the node.js documentation for the explanation of _fsync_ [Node.js docs](https://nodejs.org/api/fs.html#fs_fs_fsync_fd_callback) and explanation on [Linux man page](http://man7.org/linux/man-pages/man2/fsync.2.html) for the type of "flushing" that will occur with the file descriptor