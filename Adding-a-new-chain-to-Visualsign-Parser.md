# Adding a New Chain to VisualSign Parser

This guide walks you through adding a new blockchain to the VisualSign parser system, using the existing Ethereum implementation as a reference.

## Prerequisites

- Rust development environment
- Access to the `visualsign-parser` workspace
- Access to the `visualsign-display` workspace only for step 6 ( private repo as of 01/01/2026 )
- Understanding of the target blockchain's transaction format

## Step 1: Copy visualsign-unspecified as Starting Point

1. Navigate to the chain parsers directory:
   ```bash
   cd src/chain_parsers/
   ```

2. Copy the unspecified template:
   ```bash
   cp -r visualsign-unspecified visualsign-<your-chain>
   ```
   Replace `<your-chain>` with your blockchain name (e.g., `visualsign-bitcoin`, `visualsign-polygon`)

3. Update the new chain's `Cargo.toml`:
   ```toml
   [package]
   name = "visualsign-<your-chain>"
   version = "0.1.0"
   edition = "2021"

   [dependencies]
   visualsign = { path = "../../visualsign" }
   # Add your chain-specific dependencies here
   ```

4. Add your new chain to the workspace `Cargo.toml`:
   ```toml
   [workspace]
   members = [
     "codegen",
     "generated",
     # ...existing members...
     "chain_parsers/visualsign-<your-chain>",
   ]
   ```

## Step 2: Implement Required Traits

In your new chain's `src/lib.rs`, implement the required traits:

### Transaction Trait
The `Transaction` trait defines how to parse raw transaction data:

```rust
use visualsign::vsptrait::{Transaction, TransactionParseError};

#[derive(Debug, Clone)]
pub struct YourChainTransactionWrapper {
    raw_data: String,
    // Add parsed fields specific to your chain
}

impl Transaction for YourChainTransactionWrapper {
    fn from_string(data: &str) -> Result<Self, TransactionParseError> {
        // Parse your chain's transaction format
        // This could be hex-encoded bytes, JSON, base64, etc.
        Ok(Self {
            raw_data: data.to_string(),
        })
    }

    fn transaction_type(&self) -> String {
        "YourChainName".to_string()
    }
}
```

### VisualSignConverter Trait
The `VisualSignConverter` trait handles the conversion to human-readable format:

```rust
use visualsign::{
    SignablePayload,
    vsptrait::{VisualSignConverter, VisualSignError, VisualSignOptions}
};

pub struct YourChainVisualSignConverter;

impl VisualSignConverter<YourChainTransactionWrapper> for YourChainVisualSignConverter {
    fn convert(
        &self,
        transaction: &YourChainTransactionWrapper,
        options: VisualSignOptions,
    ) -> Result<SignablePayload, VisualSignError> {
        // Decode the transaction and create human-readable output
        let decoded_info = self.decode_transaction(transaction)?;

        // Create the visual representation
        let visual_content = format!(
            "Transaction Type: {}\n\
             From: {}\n\
             To: {}\n\
             Amount: {}\n\
             // Add more fields as needed",
            transaction.transaction_type(),
            decoded_info.from,
            decoded_info.to,
            decoded_info.amount
        );

        Ok(SignablePayload {
            signable_payload: visual_content,
        })
    }
}

impl YourChainVisualSignConverter {
    fn decode_transaction(&self, tx: &YourChainTransactionWrapper) -> Result<DecodedTransaction, VisualSignError> {
        // Implement your chain-specific decoding logic here
        // Use existing Rust libraries when available (recommended approach)
        todo!("Implement transaction decoding")
    }
}

struct DecodedTransaction {
    from: String,
    to: String,
    amount: String,
    // Add fields specific to your chain
}
```

## Step 3: Write Tests

Create comprehensive tests in your chain parser:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use visualsign::vsptrait::{Transaction, VisualSignConverter, VisualSignOptions};

    #[test]
    fn test_transaction_parsing() {
        let raw_tx = "your_test_transaction_data";
        let tx = YourChainTransactionWrapper::from_string(raw_tx).unwrap();
        assert_eq!(tx.transaction_type(), "YourChainName");
    }

    #[test]
    fn test_visual_sign_conversion() {
        let raw_tx = "your_test_transaction_data";
        let tx = YourChainTransactionWrapper::from_string(raw_tx).unwrap();
        let converter = YourChainVisualSignConverter;
        let options = VisualSignOptions {
            decode_transfers: true,
            transaction_name: None,
        };

        let result = converter.convert(&tx, options).unwrap();
        assert!(result.signable_payload.contains("Transaction Type: YourChainName"));
    }
}
```

## Step 4: Add to Registry

1. Add your chain to the proto definition in `proto/parser/parser.proto`:
   ```protobuf
   enum Chain {
     CHAIN_UNSPECIFIED = 0;
     CHAIN_SOLANA = 1;
     CHAIN_ETHEREUM = 2;
     CHAIN_YOUR_CHAIN = 3;  // Add your chain here
   }
   ```

2. Regenerate proto code:
   ```bash
   make proto -C generated
   ```

3. Update `src/parser/app/src/chain_conversion.rs`:
   ```rust
   use generated::parser::Chain as ProtoChain;
   use visualsign::registry::Chain as VisualSignRegistryChain;

   pub fn proto_to_registry(proto_chain: ProtoChain) -> VisualSignRegistryChain {
       match proto_chain {
           ProtoChain::Unspecified => VisualSignRegistryChain::Unspecified,
           ProtoChain::Solana => VisualSignRegistryChain::Solana,
           ProtoChain::Ethereum => VisualSignRegistryChain::Ethereum,
           ProtoChain::YourChain => VisualSignRegistryChain::YourChain,  // Add this
       }
   }
   ```

4. Add your chain to the registry enum in `src/visualsign/src/registry.rs`:
   ```rust
   #[derive(Debug, Clone, PartialEq, Eq, Hash)]
   pub enum Chain {
       Unspecified,
       Solana,
       Ethereum,
       YourChain,  // Add your chain here
   }
   ```

5. Add your chain dependency to `src/parser/app/Cargo.toml`:
   ```toml
   [dependencies]
   # ...existing dependencies...
   visualsign-<your-chain> = { path = "../../chain_parsers/visualsign-<your-chain>"}
   ```

6. Register your converter in `src/parser/app/src/routes/parse.rs`:
   ```rust
   fn create_registry() -> visualsign::registry::TransactionConverterRegistry {
       let mut registry = visualsign::registry::TransactionConverterRegistry::new();

       // ...existing registrations...

       registry.register::<visualsign_your_chain::YourChainTransactionWrapper, _>(
           visualsign::registry::Chain::YourChain,
           visualsign_your_chain::YourChainVisualSignConverter,
       );

       registry
   }
   ```

## Step 5: Use grpcurl or parser_cli to Debug

You can test in two ways - either run the gRPC service for the app which requires building the whole stack, or call the parser_cli directly

### a. gRPC Parser

1. Build and run the parser service:
   ```bash
   cd src && make parser
   ```

2. Test your implementation with grpcurl:
   ```bash
   grpcurl -plaintext -d '{
     "chain": "CHAIN_<NAME>",
     "unsigned_payload": "your_test_transaction_hex"
   }' localhost:50051 parser.ParserService/Parse
   ```
### b. parser_cli

```
cd src && cargo run -p parser_cli -- --chain chain_name -o json -t "transaction hex"
```


## Step 6: Use visualsign-display to Render and View in UI

1. Navigate to the `visualsign-display` repository
2. Update the display service to handle your new chain type
3. Test the end-to-end flow by sending transactions through the display interface
4. Verify that your parsed transaction displays correctly in the UI with proper formatting and all relevant transaction details

## Using Existing Rust Libraries (Recommended)

When a well-established Rust library exists for your blockchain, use it directly in your implementation. For example:

```toml
[dependencies]
visualsign = { path = "../../visualsign" }
bitcoin = "0.30"  # Example for Bitcoin
web3 = "0.19"     # Example for Ethereum-compatible chains
```

### Advanced: FFI Integration (When No Rust Library Exists)

If no suitable Rust library exists and you need to use an implementation in another language (like Go), you can use FFI. The `visualsign-goethereum` implementation serves as an example:

1. Create a `build.rs` file that compiles your foreign library:
   ```rust
   // This is a simplified example - see visualsign-goethereum for full implementation
   use std::env;
   use std::path::PathBuf;
   use std::process::Command;

   fn main() {
       let out_dir = PathBuf::from(env::var("OUT_DIR").unwrap());

       // Build the Go library
       let status = Command::new("go")
           .args(&["build", "-buildmode=c-archive", "-o"])
           .arg(&out_dir.join("libgo_lib.a"))
           .arg("./go")
           .status()
           .expect("Failed to build Go library");

       // Link the library
       println!("cargo:rustc-link-search=native={}", out_dir.display());
       println!("cargo:rustc-link-lib=static=go_lib");
   }
   ```

2. Create bindings for the foreign functions:
   ```rust
   // Generated by build.rs
   extern "C" {
       pub fn DecodeEthereumTransactionToJSON(rawTxHex: *mut ::std::os::raw::c_char) -> *mut ::std::os::raw::c_char;
       pub fn FreeString(s: *mut ::std::os::raw::c_char);
   }
   ```

**Note:** FFI adds complexity and should only be used when no suitable Rust library exists.

## Testing Your Implementation

1. Run unit tests:
   ```bash
   cd src/chain_parsers/visualsign-<your-chain>
   cargo test
   ```

2. Run integration tests:
   ```bash
   cd src && cargo test
   ```

3. Test with real transaction data using the gRPC interface
4. Verify output formatting in the display UI

Your new chain should now be fully integrated into the VisualSign parser system!
