# Prerequisites
## Cassandra
You need to have a working Cassandra v3.0+ instance on your local development machine. You can download it [here](http://cassandra.apache.org/download/) and run it locally.

## Rocksdb
You need to install the correct version of `rocksdb`. Currently the version used is 5.0.2_1.

You can check out [homebrew-core](https://github.com/Homebrew/homebrew-core) repo, SHA `1b63a094470cb7a833f0adf319e589596c6e6abf`, and run `brew install rocksdb.rb`.

# Build and test
`make`