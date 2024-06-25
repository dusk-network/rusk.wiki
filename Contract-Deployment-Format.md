The binary sent in a transaction should comply with the [Rusk binary format](https://github.com/dusk-network/rusk/wiki/Binary-File-Format), and should contain the following as payload:

In the transaction used to deploy a contract, the following needs to be included:

- Constructor arguments
- Owner information
- Bytecode

The bytecode should likely be compressed using a lossless compression algorithm such as [zstd](https://github.com/facebook/zstd).

A contract should be deployed using the following manifest:

```json
{
    "name": "test",
    "authors": ["Dusk Network <dev@dusk.network>"],
    "repository": "https://github.com/dusk-network/rusk",
}
```



