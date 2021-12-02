So many packages depends on `readable-stream`. but, the problem is that those packages depends to `readable-stream` 1.x, 2.x and 3.x respectively.

This messes up the `node_modules` tree and creates unexpected errors.

// TODO