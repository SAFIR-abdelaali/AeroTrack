<div align="center">

# ✈️ AeroTrack

### Blockchain-Secured Aerospace Parts Provenance
### *Built on Ethereum · Solidity ^0.8.19 · EVM Compatible*

[![Solidity](https://img.shields.io/badge/Solidity-^0.8.19-363636?style=for-the-badge&logo=solidity)](https://soliditylang.org/)
[![Ethereum](https://img.shields.io/badge/Ethereum-EVM%20Compatible-3C3C3D?style=for-the-badge&logo=ethereum)](https://ethereum.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Tested on Remix](https://img.shields.io/badge/Tested%20on-Remix%20IDE-blue?style=for-the-badge)](https://remix.ethereum.org/)

*A Blockchain Engineering Laboratory Project — ENSEM, May 2026*
*Author: Abdelaali Safir · Supervisor: Prof. Khalid Boukhdir*

</div>

---

## The Problem

The global aerospace spare parts market exceeds **$50 billion annually**, yet its supply chain remains one of the most fraud-vulnerable in any safety-critical industry. A single counterfeit turbine blade or poorly maintained landing gear can cause catastrophic failure.

Traditional tracking relies on:
- Paper-based certificates (EASA Form 1, FAA 8130-3) — prone to forgery and loss
- Centralized databases — single points of failure and manipulation
- Manual verification — slow, expensive, and error-prone

**AeroTrack** replaces this with an immutable, decentralized ledger on Ethereum. Every manufacturing event, ownership transfer, maintenance log, and IoT sensor reading is cryptographically recorded on-chain — auditable by any stakeholder, falsifiable by none.

---

## Architecture

AeroTrack is structured in three enforced layers:

```
┌──────────────────────────────────────────────────────────────┐
│                    REGULATORY AUTHORITY                       │
│          (FAA / EASA equivalent — the deployer address)      │
│                  verifyManufacturer()                         │
└───────────────────────────┬──────────────────────────────────┘
                            │ whitelist
              ┌─────────────▼──────────────┐
              │    SUPPLY CHAIN LAYER       │
              │  manufacturePart()          │
              │  transferPart()             │
              │  logMaintenance()           │
              └─────────────┬──────────────┘
                            │ ownership
              ┌─────────────▼──────────────┐
              │    IOT ORACLE LAYER         │
              │  authorizePartSensor()      │
              │  logSensorTelemetry()       │
              └────────────────────────────┘
```

**Role-Based Access Control (RBAC)** enforces that each layer is only accessible to its designated role — regulatory authority, verified manufacturer, part owner, or authorized IoT sensor. All roles are verified on-chain via `msg.sender`; there are no off-chain trust assumptions.

---

## Features

**Identity & Access Control**
- Regulatory authority whitelists manufacturers before any part can be registered — anonymous addresses cannot mint parts
- Four distinct RBAC roles enforced by Solidity modifiers with no privileged backdoor

**Supply Chain**
- Full chain-of-custody recorded immutably on-chain via events
- Part lifecycle progresses through `Manufactured → InTransit → Installed → Retired`
- Serial number uniqueness enforced at registration — re-registration of any serial number reverts
- Zero-address guard blocks accidental permanent loss of ownership

**IoT Oracle & Predictive Maintenance**
- Per-asset sensor authorization — sensors are bound to a specific serial number by its current owner, not granted global access
- On-chain telemetry logging with sensor identity, serial number, and block timestamp
- Ownership transfer invalidates sensor access — the new owner must re-authorize their own sensor fleet
- Enables off-chain ML pipelines to subscribe to `SensorDataLogged` events and detect component fatigue before failure

---

## Contract

**File:** [`AeroTrack.sol`](./AeroTrack.sol) · **126 lines** · **Solidity ^0.8.19**

### Data Structures

**`PartStatus` enum** — lifecycle stages

| Value | Meaning |
|-------|---------|
| `Manufactured` | Newly registered by a verified manufacturer |
| `InTransit` | Transferred to a new owner, in transit |
| `Installed` | Updated after maintenance or telemetry logging |
| `Retired` | Permanently decommissioned |

**`Part` struct**

| Field | Type | Description |
|-------|------|-------------|
| `serialNumber` | `uint256` | Unique on-chain identifier |
| `partName` | `string` | Human-readable part description |
| `manufacturer` | `address` | Address of the original registrant |
| `currentOwner` | `address` | Address of the current holder |
| `status` | `PartStatus` | Current lifecycle stage |
| `exists` | `bool` | Duplicate registration guard — critical because Solidity mappings return zero-value structs for non-existent keys, which would otherwise silently report any unregistered serial as `Manufactured` |

**`ManufacturerIdentity` struct**

| Field | Type | Description |
|-------|------|-------------|
| `companyName` | `string` | Human-readable manufacturer name |
| `isVerified` | `bool` | Whether the authority has approved this address |

### State Variables

| Variable | Purpose |
|----------|---------|
| `address regulatoryAuthority` | Set at deployment; the only address that can verify manufacturers |
| `mapping(uint256 => Part) parts` | Primary part registry, keyed by serial number |
| `mapping(address => ManufacturerIdentity) manufacturers` | Manufacturer whitelist and identity store |
| `mapping(uint256 => address) partSensors` | Per-asset authorized IoT sensor address |

### Access Control Modifiers

| Modifier | Reverts Unless... |
|----------|------------------|
| `onlyAuthority` | `msg.sender == regulatoryAuthority` |
| `onlyVerifiedManufacturer` | `manufacturers[msg.sender].isVerified == true` |
| `partExists(uint256)` | `parts[serialNumber].exists == true` |
| `onlyPartOwner(uint256)` | `parts[serialNumber].currentOwner == msg.sender` |

### Functions

#### `verifyManufacturer(address _manufacturer, string memory _companyName)`
Whitelists a manufacturer address, enabling it to register parts.
- `onlyAuthority`
- Stores company name, sets `isVerified = true`
- Emits `ManufacturerVerified`

#### `manufacturePart(uint256 _serialNumber, string memory _partName)`
Registers a new part on-chain. Caller becomes both `manufacturer` and `currentOwner`.
- `onlyVerifiedManufacturer`
- Reverts if `_serialNumber` already exists
- Sets initial status to `Manufactured`, emits `PartManufactured`

#### `transferPart(uint256 _serialNumber, address _newOwner)`
Transfers ownership to a new address.
- `partExists` + `onlyPartOwner`
- Reverts on `address(0)`
- Updates status to `InTransit`, emits `OwnershipTransferred`

#### `logMaintenance(uint256 _serialNumber, string memory _report)`
Attaches an inspection or repair report to a part.
- `partExists` + `onlyPartOwner`
- Updates status to `Installed`, emits `MaintenanceLogged`

#### `authorizePartSensor(uint256 _serialNumber, address _sensorAddress)`
Binds a specific IoT sensor to a specific serial number. Only the **current owner** can call this — a sensor authorized under a previous owner is automatically invalidated when the part changes hands.
- `partExists` + `onlyPartOwner`
- Reverts on `address(0)` sensor address

#### `logSensorTelemetry(uint256 _serialNumber, string memory _telemetryData)`
Accepts a telemetry payload (vibration, temperature, stress, etc.) from an authorized sensor.
- `partExists`
- Reverts if `msg.sender != partSensors[_serialNumber]`
- Updates status to `Installed`, emits `SensorDataLogged`

### Events

| Event | Trigger | Parameters |
|-------|---------|------------|
| `ManufacturerVerified` | Authority whitelists a manufacturer | `manufacturerAddress` *(indexed)*, `companyName` |
| `PartManufactured` | New part registered | `serialNumber` *(indexed)*, `partName`, `manufacturer` |
| `OwnershipTransferred` | Part changes hands | `serialNumber` *(indexed)*, `oldOwner`, `newOwner` |
| `MaintenanceLogged` | Maintenance report submitted | `serialNumber` *(indexed)*, `mechanic`, `report` |
| `SensorDataLogged` | Telemetry reading recorded | `serialNumber` *(indexed)*, `sensorAddress` *(indexed)*, `telemetry` |

> The `indexed` keyword on `serialNumber` enables efficient log filtering. Frontends and ML pipelines can retrieve the complete history of any part without scanning the full blockchain.

---

## Usage

### Full lifecycle walkthrough

```solidity
// ── Step 1: Authority whitelists a manufacturer ──────────────────────────────
aeroTrack.verifyManufacturer(0xManufacturerAddr, "AeroCorp Inc.");

// ── Step 2: Verified manufacturer registers a new part ───────────────────────
aeroTrack.manufacturePart(100123, "Boeing 737 Landing Gear");
// → status: Manufactured

// ── Step 3: Manufacturer ships to a maintenance facility ─────────────────────
aeroTrack.transferPart(100123, 0xAirlineAddr);
// → status: InTransit

// ── Step 4: Airline binds an IoT sensor to the part ──────────────────────────
aeroTrack.authorizePartSensor(100123, 0xSensorAddr);

// ── Step 5: Sensor streams operational telemetry ─────────────────────────────
// (called from 0xSensorAddr)
aeroTrack.logSensorTelemetry(100123, "Vibration: 1.8G, Temp: 69C - Nominal");
// → status: Installed, SensorDataLogged event emitted

// ── Step 6: Maintenance facility logs an inspection report ───────────────────
aeroTrack.logMaintenance(100123, "10,000hr inspection passed. No fatigue detected.");
// → status: Installed, MaintenanceLogged event emitted
```

---

## Deployment

The deploying wallet automatically becomes `regulatoryAuthority`. No constructor arguments required.

```bash
# Remix IDE
# Compile with Solidity ^0.8.19 → Deploy & Run tab → Deploy
# The active account becomes the regulatory authority.

# Hardhat
npx hardhat compile
npx hardhat run scripts/deploy.js --network <network>

# Foundry
forge build
forge create src/AeroTrack.sol:AeroTrack --rpc-url <rpc_url> --private-key <key>
```

**Post-deployment checklist:**

1. `verifyManufacturer(addr, "Company Name")` — whitelist at least one manufacturer; no parts can be registered until this is done
2. Verified manufacturer calls `manufacturePart(serialNo, "Part Name")`
3. Current owner calls `transferPart(serialNo, newOwnerAddr)` to ship
4. New owner calls `authorizePartSensor(serialNo, sensorAddr)` to enable telemetry
5. Authorized sensor calls `logSensorTelemetry(serialNo, data)` to stream readings

---

## Testing

Tested in **Remix IDE** using the JavaScript VM (10 accounts × 100 ETH each). Five scenarios were validated:

| # | Scenario | What Was Tested | Result |
|---|----------|-----------------|--------|
| A | DID Registration & Manufacturer Verification | `verifyManufacturer` — 72,570 gas consumed, `ManufacturerVerified` emitted | ✅ Pass |
| B | Part Manufacturing | `manufacturePart(999, "Boeing 737 Landing Gear")` — state confirmed: `status=0`, `exists=true` | ✅ Pass |
| C | Security — Unauthorized Transfer Attempt | Account 3 ("Hacker") calls `transferPart(999, ...)` on a part it doesn't own | ✅ Reverted: *"You do not own this part."* |
| D | Legitimate Transfer & Maintenance | Transfer to airline → 10,000-hour inspection logged | ✅ Both events emitted |
| E | IoT Oracle — Turbine Monitoring | Authorize sensor → stream `"Vibration: 1.8G, Temp: 69C"` → unauthorized sensor attempt | ✅ Authorized logged, unauthorized reverted |

---

## Security

**Serial number uniqueness via `exists` flag** — without this boolean, querying an unregistered serial number would silently return a zero-value struct with `status = Manufactured`, creating a security hole where non-existent parts appear valid.

**Per-asset sensor authorization** — sensors are not globally trusted. The `partSensors` mapping stores exactly one authorized address per serial number. This prevents rogue sensors from polluting the telemetry ledger with false readings, and automatically revokes sensor access when a part changes owners.

**RBAC via modifiers** — all four state-changing function groups are gated by their respective modifier. The `_` placement in modifiers ensures function bodies only execute after all `require` conditions are satisfied; failed conditions revert the entire transaction, consuming no state changes.

**Zero-address guards** — both `transferPart` and `authorizePartSensor` explicitly revert on `address(0)`, preventing accidental permanent loss of part ownership or sensor authorization.

**Immutable event log** — on-chain events cannot be modified or deleted after the fact. The full audit trail — manufacturing, transfers, maintenance, and telemetry — is permanently etched into the Ethereum ledger.

---

## Compatibility

| Network | Notes |
|---------|-------|
| Ethereum Mainnet | Production deployments |
| Polygon / Arbitrum | Lower gas costs — recommended for high-frequency telemetry logging |
| Sepolia / Holesky | Recommended testnets |
| Any EVM chain | No chain-specific opcodes or dependencies |

---

## Repository Structure

```
AeroTrack/
├── AeroTrack.sol         # Main smart contract (126 lines)
├── remix.config.json     # Remix IDE configuration
├── .prettierrc.json      # Solidity code formatting rules
└── README.md
```

---

## Academic Context

This project was developed as part of a **Blockchain Engineering Laboratory** course at:

> **ENSEM — National School of Electricity and Mechanics**
> Author: **Abdelaali Safir**
> Supervisor: **Prof. Khalid Boukhdir**
> May 2026

The full lab report covering theoretical framework, contract architecture, and annotated testing results is available as [`AeroTrack_Safir.pdf`](./AeroTrack_Safir.pdf).

---

## License

MIT © 2026 Abdelaali Safir
