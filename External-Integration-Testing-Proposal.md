# External Integration Testing Framework Proposal

(this is early documentation generated with a lot of Claude help, will be updated as I find more quirks in reality)

## Executive Summary

This proposal outlines a comprehensive external integration testing framework for the visualsign-parser that enables testing against real blockchain transactions from multiple chains. The framework supports three testing modes: live API calls, recorded fixtures (VCR-style), and local blockchain forks (Surfpool/Anvil).

## Problem Statement

Currently, we need to:
- Test parser implementations against real-world blockchain transactions
- Support multiple chains (Solana, Ethereum, Sui, Tron)
- Enable testing without API keys in CI/CD
- Maintain reproducible test results
- Test against both historical and current blockchain state

## Proposed Solution

### Architecture Overview

```
external_integration/
├── src/
│   ├── api/           # API clients with recording capability
│   ├── forks/         # Local blockchain fork managers
│   ├── fetchers/      # Chain-specific transaction fetchers
│   ├── environments/  # Test environment orchestration
│   └── runner/        # Test execution framework
├── fixtures/          # Recorded API responses
└── tests/            # Integration tests
```

### Three Testing Modes

#### 1. **Fixture Mode** (Default)
- Uses recorded API responses (VCR-style)
- Fast, deterministic, no API keys required
- Ideal for CI/CD and regular test runs
- Custom recording/replay or leverage existing HTTP mock libraries

#### 2. **Live API Mode**
- Direct calls to blockchain explorers (Helius, Etherscan, etc.)
- Validates against current blockchain state
- Requires API keys
- Used for recording new fixtures and validation

#### 3. **Fork Mode**
- Local blockchain forks using Surfpool (Solana) or Anvil (Ethereum)
- Full blockchain state testing
- Enables transaction simulation
- Consistent pattern across chains

### Key Components

#### 1. Minimal VCR Implementation on Wiremock

Since the Rust ecosystem lacks maintained VCR libraries, we'll build a minimal recording layer (~300 lines) on top of wiremock:

```rust
pub struct VcrProxy {
    mock_server: MockServer,
    cassette_path: PathBuf,
    mode: VcrMode,
    recorded_interactions: Vec<HttpInteraction>,
}

#[derive(Serialize, Deserialize)]
pub struct HttpInteraction {
    request: RequestPattern,
    response: ResponseData,
    recorded_at: String,
}

impl VcrProxy {
    pub async fn new(name: &str, mode: VcrMode) -> Result<Self> {
        let cassette_path = format!("fixtures/{}.json", name);

        match mode {
            VcrMode::Record => {
                // Proxy to real API, capture responses
                let proxy = Self::setup_recording_proxy().await?;
                Ok(proxy)
            }
            VcrMode::Replay => {
                // Load cassette, configure wiremock
                let interactions = Self::load_cassette(&cassette_path)?;
                let mock_server = MockServer::start().await;

                for interaction in &interactions {
                    Mock::given(interaction.request.clone())
                        .respond_with(interaction.response.clone())
                        .mount(&mock_server)
                        .await;
                }

                Ok(Self { mock_server, cassette_path, mode, recorded_interactions: interactions })
            }
        }
    }

    async fn record_interaction(&mut self, req: &Request, resp: &Response) {
        self.recorded_interactions.push(HttpInteraction {
            request: RequestPattern::from(req),
            response: ResponseData::from(resp),
            recorded_at: chrono::Utc::now().to_rfc3339(),
        });
    }

    fn save_cassette(&self) -> Result<()> {
        let json = serde_json::to_string_pretty(&self.recorded_interactions)?;
        std::fs::write(&self.cassette_path, json)?;
        Ok(())
    }
}
```

This approach:
- Leverages wiremock's proven reliability
- Provides simple JSON cassettes (easy to inspect/edit)
- Could be extracted as `wiremock-vcr` crate later
- Minimal maintenance burden

#### 2. Unified Fork Manager Interface

```rust
#[async_trait]
pub trait LocalForkManager: Send + Sync {
    async fn start(&mut self) -> Result<()>;
    fn rpc_url(&self) -> &str;
    async fn wait_ready(&self) -> Result<()>;
    async fn fund_account(&self, address: &str, amount: u64) -> Result<()>;
}
```

Implementations:
- **SurfpoolManager** - Solana mainnet fork
- **AnvilManager** - Ethereum mainnet fork
- Future: Sui, Tron equivalents

#### 3. Chain-Agnostic API Client

```rust
pub struct ChainApiClient {
    client: reqwest::Client,
    base_url: String,
    chain: Chain,
    vcr_proxy: Option<VcrProxy>,
}

impl ChainApiClient {
    pub async fn new(chain: Chain, mode: TestMode) -> Result<Self> {
        let (base_url, vcr_proxy) = match mode {
            TestMode::Fixture(cassette_name) => {
                let proxy = VcrProxy::new(&cassette_name, VcrMode::Replay).await?;
                (proxy.mock_server.uri(), Some(proxy))
            }
            TestMode::Record(cassette_name) => {
                let proxy = VcrProxy::new(&cassette_name, VcrMode::Record).await?;
                (get_real_api_url(chain), Some(proxy))
            }
            TestMode::Live => {
                (get_real_api_url(chain), None)
            }
        };

        Ok(Self {
            client: reqwest::Client::new(),
            base_url,
            chain,
            vcr_proxy,
        })
    }
}
```

Features:
- Transparent recording/replay via our VcrProxy
- API key sanitization before saving
- Consistent interface across chains

#### 4. Test Environment Factory

```rust
pub enum TestMode {
    Fixture,  // Replay from cassettes
    Record,   // Record new cassettes
    Live,     // Direct API calls
    Fork,     // Local blockchain fork
    Mock,     // Wiremock for unit tests
}

pub struct TestEnvironment {
    pub chain: Chain,
    pub mode: TestMode,
    pub api_client: ChainApiClient,
    pub fork_manager: Option<Box<dyn LocalForkManager>>,
}
```

### Implementation Strategy

#### Phase 1: Core Infrastructure
1. Create `external_integration` crate structure
2. Implement `LocalForkManager` trait
3. Migrate Surfpool implementation from `solana_test_utils`
4. Set up `rvcr` for API recording

#### Phase 2: Solana Integration
1. Implement Helius/Solscan fetchers
2. Create Jupiter swap test cases
3. Record initial fixtures
4. Validate with gRPC parser interface

#### Phase 3: Ethereum Support
1. Implement AnvilManager
2. Add Etherscan fetcher
3. Create Uniswap test cases
4. Ensure pattern consistency with Solana

#### Phase 4: Additional Chains
1. Add Sui support
2. Add Tron support
3. Expand test coverage

### Testing Workflow

#### Development Workflow
```bash
# Record new fixtures from live API
cargo test --test external_integration record_jupiter_fixtures -- --ignored

# Test with fixtures (fast, no API needed)
cargo test --test external_integration test_jupiter

# Test with local fork
FORK_MODE=true cargo test --test external_integration test_jupiter -- --ignored
```

#### CI/CD Workflow
```yaml
# GitHub Actions - runs with fixtures by default
- name: Run external integration tests
  run: cargo test -p external_integration

# Nightly - validate against live API
- name: Nightly validation
  env:
    HELIUS_API_KEY: ${{ secrets.HELIUS_API_KEY }}
  run: cargo test -p external_integration --test nightly -- --ignored
```

### Configuration

```toml
# external_integration/config/tests.toml

[general]
default_mode = "fixture"
fixtures_dir = "fixtures"

[solana]
enabled = true
api_provider = "helius"
fork_rpc = "https://api.mainnet-beta.solana.com"

[[solana.tests]]
name = "Jupiter SOL-USDC"
program_id = "JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4"
cassette = "jupiter_sol_usdc.vcr.json"

[ethereum]
enabled = true
api_provider = "etherscan"
fork_rpc = "https://eth-mainnet.alchemyapi.io"

[[ethereum.tests]]
name = "Uniswap V3 USDC-WETH"
contract = "0x88e6A0c2dDD26FEEb64F039a2c41296FcB3f5640"
cassette = "uniswap_usdc_weth.vcr.json"
```

### Dependencies

- **HTTP Mocking**: `wiremock` (31M downloads, actively maintained) for mock servers
- **HTTP Client**: `reqwest` for API calls
- **Blockchain tools**: Chain-specific SDKs (solana-sdk, ethers, etc.)
- **Internal**: Reuse existing `integration` and `generated` crates

**Note on VCR Libraries**: The Rust ecosystem lacks a well-maintained VCR-style library. `rvcr` hasn't been updated in 20 months (March 2024) and has minimal adoption (27 stars). `vcr-cassette` hasn't been updated in over 4 years (2021). Rather than vendoring these abandoned libraries, we'll implement a minimal recording layer on top of wiremock.

## Benefits

### 1. **Multi-Mode Testing**
- Fixtures for fast CI/CD
- Live API for validation
- Forks for deep integration

### 2. **Chain Agnostic**
- Consistent patterns across chains
- Easy to add new chains
- Shared infrastructure

### 3. **Developer Experience**
- Simple commands to record fixtures
- Fast local testing
- Clear separation of concerns

### 4. **Maintainability**
- Uses well-tested, popular libraries (wiremock, mockito)
- Reuses integration test framework
- Clear module boundaries

### 5. **Cost Effective**
- Minimal API calls (only when recording)
- Fixtures committed to repo
- No API keys needed for most runs

## Migration Path

1. **Phase 1 - Core Infrastructure**: Create crate structure, implement core traits, migrate Surfpool
2. **Phase 2 - Solana Integration**: Add Solana fetchers, fixture recording, create initial cassettes
3. **Phase 3 - Ethereum Support**: Implement Anvil manager, add Ethereum fetchers
4. **Phase 4 - Extended Coverage**: Add comprehensive test cases across chains
5. **Phase 5 - Documentation & CI/CD**: Complete documentation, integrate with CI/CD pipeline

## Success Metrics

- ✅ All parser tests pass with fixtures
- ✅ < 30 second test execution time with fixtures
- ✅ > 95% success rate against live API
- ✅ Support for at least 2 chains (Solana, Ethereum)
- ✅ No API keys required for PR checks

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| API rate limits | Use fixtures by default, limit live tests |
| Fixture staleness | Nightly job to validate and update |
| Fork tool availability | Graceful degradation, skip if unavailable |
| Large fixture files | Compress, store only essential data |

## Conclusion

This framework provides a robust, scalable solution for external integration testing across multiple blockchains. By leveraging well-maintained tools (wiremock for mocking, Surfpool/Anvil for forks) and maintaining consistent patterns, we can ensure reliable parser validation while keeping tests fast and maintainable.

The minimal VCR implementation built on wiremock addresses a clear gap in the Rust ecosystem and could potentially be extracted and open-sourced as a community contribution, filling the void left by abandoned projects like rvcr and vcr-cassette.