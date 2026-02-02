# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-02-03

### Fixed
- **DELETE requests now work correctly** - Fixed Content-Type header handling that caused `cancel()` and `cancel_all()` to fail with "Content type 'application/json' not supported" error
- Removed hardcoded Content-Type from auth headers, now set appropriately per request method

### Added
- **`withdraw()`** - Withdraw USDC to on-chain wallet with EIP-712 signature
- **`withdraw_all()`** - Withdraw all available USDC (free collateral)
- **`settle_pnl()`** - Settle unrealized PnL to available balance
- **`free_collateral()`** - Get withdrawable balance after margin requirements
- Optional `eth-account` dependency for withdrawal functionality

### Changed
- Content-Type is now set based on HTTP method:
  - POST/PUT/PATCH with body: `application/json`
  - DELETE: `application/x-www-form-urlencoded`
  - GET: no Content-Type

## [0.2.0] - 2026-01-31

### Added
- Market making module (`MarketMaker`)
- Strategy runner with signals
- CLI tool (`arthur`)
- `set_leverage()` method
- `set_stop_loss()` method
- More symbol mappings

### Changed
- Improved error messages
- Better position tracking

## [0.1.0] - 2026-01-15

### Added
- Initial release
- Basic trading: `buy()`, `sell()`, `close()`, `close_all()`
- Limit orders: `limit_buy()`, `limit_sell()`
- Account info: `balance()`, `equity()`, `positions()`, `orders()`
- Market data: `price()`, `prices()`, `orderbook()`
- Order management: `cancel()`, `cancel_all()`
- Credentials file support
- Testnet support
