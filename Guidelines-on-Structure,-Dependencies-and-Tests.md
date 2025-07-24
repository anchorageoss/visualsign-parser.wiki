Visualsign-Parser is intended to improve security of the ecosystem, and as such we have to hold ourselves to a higher bar for adopting any dependencies whether it's Blockchain specific or not. This means we sometimes may not be able to use some really nice to have features in the interest of keeping the dependency tree minimal and compatible. 

# Monolithic binary with workspace

We are currently deploying a monolithic binary with many different chain_parsers that implement specific dependencies - Rust is a bit forgiving here than many other languages like Go but with enough chains with overlapping dependencies and conditions, we will inevitably run into cases where one large library will not be supported, or can only be supported with significant changes.

`TODO: Diagram of Hub and Spokes`

## Strategies for importing dependencies

* Do not add blockchain-specific dependencies in `parser` create itself. These should go into the crates in the `chain_parsers` crates. This is both to keep a locality of context and also to ensure that dependencies are clear.
* Is the library truly essential for the core functionality or parsing or can it be replicated and imported as a "dev-dependency" in Cargo.toml?
* Any chain should have at least one high level integration test  that validates that baseline functionality of decoding a native token for the chain works. `TODO: Examples to Solana and Ethereum Tests`
* Chain specific dependencies should be in the particular chain itself. Here too, please try to keep really big dependencies to minimum and only add them with minimal set of `features` enabled that you need. There's a tendency to make projects ever more bloated with features, we should limit that.

## Structure

We've found that putting everything in a `lib.rs` works upto a point and then it gets very unwieldy pretty fast. This is going to be very chain dependent but so far here's the overall thesis we're approaching with

* Layer dependencies and context - try to solve for the most basic constructs in the language first that all transactions will have to support
* Create modules that are clearly named and grouped in a file or directory if each file gets to over ~2000 lines of code (this is pretty arbitrarily picked but many modern refactoring tools slow down over large files)
* it should always go from most general to specific - while one may start with specific Dapps or programs

### Retaining backwards compatibility

* We should ensure that between versions the display values, order, etc is retained. Currently this is in flux but once we fully integrate the toolchain into production wallets, changing any outputs should be very thoroughly examined.


## Good Tests

Coverage within the chains is a great model to aim for here. And more incrementally you can build it, better it is.
