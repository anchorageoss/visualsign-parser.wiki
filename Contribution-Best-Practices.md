This document outlines some of the reasonings and best practices to adopt for contributions. At the time of writing, `visualsign-parser` is very much in active development and some of the specifics may change in future.

# What is Visualsign-parser

Visualsign Parser is a platform for decoding various blockchains in rust, it is deployed as a single binary and needs to work with various different potentially conflicting dependencies with their own ecosystem. The project is split into various packages with `visualsign` package serving as a common 'core' that `chain_parsers` use. 

## Principles for visualsign-parser

These are some relatively common-sense guidelines for enabling support for various chains

### Minimize Dependencies Aggressively for Release Builds

Every dependency is an opportunity for new supply chain risk as well as for build times to increase. This can be mitigated over time by splitting the deployments into different binaries, but the fundamental problem never goes away, you need to remove dependencies or replicate simpler functionalities that a library might provide for better developer ergonomics. However, for development and test builds, we can be more liberal and use packages with higher dependency to make sure tests are clean. While adding more dependencies to `[dev-depencies]` isn't risk free from a security perspective, this can be crucial to validate correctness against public dependencies.

Strategies for checking dependencies

`cargo tree`

`cargo depgraph` - you can filter sub packages in the workspace using `--root` to set the root package for creating the subgraph, this can help zero in on dependencies

What follows are following

* if the complexity and transitive dependency count is too high, consider re-implementing in a simple way in the repo itself and pull the external dependency as a dev-dependency to use in tests for validity - we want the outputs of the dependency we'd like to use, not the runtime/buildtime cost.

### Test Thoroughly
- Ensure any changes and refactors are tested thoroughly. You can use tools like `cargo-tarpaulin` for getting test coverage data. We don't have CI integrations and restrictions yet, but as the project grows these will be essential.

### Pragmatic choices that respect the conventions of blockchains

Our experience working with dozens of blockchains with many different encoding mechanisms has informed us that there's really no one size fits all in encoding any numbers, so instead of forcing one particular default everywhere like base64, we make pragmatic defaults that don't conflict as much as possible and let the blockchains themselves set the conventions that make sense for them. This also applies to giving wallets more power. If there's no established convention, the pragmatic thing to do is to suggest one, but we will always lean towards keeping `visualsign` core itself very lean and minimally opinionated. We want this library to work with as diverse chains like Ethereum that uses RLP and hex, Solana that uses Base58 or Base64 and many others in future that use different encodings, which themselves may change out of our control.

