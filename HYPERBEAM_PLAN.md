# Plan: Pure Arweave Native Specs Portal on HyperBEAM

**Goal:** Rebuild the specs.g8way.io portal as a fully decentralized application running natively on HyperBEAM/AO, with no traditional backend dependencies.

---

## Overview

### Current Architecture (specs.g8way.io)
- **Frontend:** Preact app on traditional web hosting
- **Backend:** Centralized services (Arweave SDK, GraphQL gateways)
- **Data:** Stored on Arweave, but queried through gateways
- **State:** Client-side only (Robot3 state machines)

### Target Architecture (HyperBEAM Native)
- **Frontend:** Static HTML served from Arweave (permaweb)
- **Backend:** AO processes running on HyperBEAM nodes
- **Data:** Permanent storage on Arweave, referenced by transactions
- **State:** Actor model state in AO processes

---

## Phase 1: Foundation & Research (Week 1-2)

### 1.1 HyperBEAM Setup
- [ ] Install HyperBEAM node locally for development
- [ ] Understand AO-Core concepts: Messages, Devices, Paths
- [ ] Learn Erlang/OTP basics (HyperBEAM is Erlang-based)
- [ ] Set up local AO network for testing

### 1.2 AO Process Architecture
- [ ] Design actor model for specs portal
- [ ] Define message types and process interactions
- [ ] Map current services to AO processes:
  ```
  Current Service     →  AO Process
  ─────────────────────  ────────────
  arweave.ts          →  Arweave Device (built-in)
  ao.ts               →  AO Process (native)
  stamps.ts           →  Stamp Process
  wallet.ts           →  Wallet Device (built-in)
  lib/index.ts        →  Main Spec Registry Process
  ```

### 1.3 Data Model Migration
- [ ] Define AO-compatible data structures
- [ ] Design tag schema for specs on Arweave
- [ ] Plan migration of existing specs data

---

## Phase 2: AO Process Development (Week 3-4)

### 2.1 Core Processes

#### Spec Registry Process
```
Purpose: Main coordinator for specs CRUD operations
Messages:
  - List: Query specs with filters
  - Get: Retrieve single spec by ID
  - Create: Publish new spec
  - Update: Modify existing spec
  - Stamp: Add stamp to spec
  - Vouch: Verify author vouching
State:
  - Index of spec IDs
  - Author registry
  - Stamp counts
```

#### Stamp Process
```
Purpose: Manage stamp/voting system
Messages:
  - Stamp: Record stamp from user
  - GetCount: Get stamp count for spec
  - GetStamps: List stamps by user
State:
  - Stamp ledger
  - Count cache
```

#### Vouch Process
```
Purpose: Author verification
Messages:
  - CheckVouch: Verify user is vouched
  - GetVouchers: List vouchers
State:
  - Vouched addresses
```

### 2.2 Device Development (Erlang Modules)
- [ ] `spec_processor.erl` - Parse and validate spec markdown
- [ ] `search_index.erl` - Full-text search indexing
- [ ] `notification_relay.erl` - Push notifications via AO

### 2.3 Message Protocol
```lua
-- Example AO message for creating a spec
{
  Target = "SPEC_REGISTRY_PROCESS",
  Action = "Create",
  Tags = {
    ["Content-Type"] = "text/markdown",
    ["Spec-Title"] = "My Protocol Spec",
    ["Spec-Group"] = "my-protocol",
    ["Spec-Variant"] = "1.0.0",
    ["Spec-Authors"] = "wallet1,wallet2",
    ["Spec-Topics"] = "protocol,defi,arweave"
  },
  Data = "# My Protocol Spec\n\nContent here..."
}
```

---

## Phase 3: Frontend Migration (Week 5-6)

### 3.1 Permaweb Deployment
- [ ] Convert Preact app to static HTML/JS bundle
- [ ] Deploy to Arweave via `permaweb-deploy` or ArNS
- [ ] Set up ArNS domain (e.g., specs.arweave.dev)

### 3.2 AO Client Integration
Replace service layer with AO client:
```typescript
// Current: services/index.ts
import Arweave from 'arweave'
import { connect } from '@permaweb/aoconnect'

// New: ao-client
import { createDataItemSigner, connect } from '@permaweb/aoconnect'

const { message, spawn, result } = connect()

// List specs
const specs = await message({
  process: SPEC_REGISTRY_PROCESS,
  tags: [{ name: 'Action', value: 'List' }],
  signer: createDataItemSigner(wallet)
})
```

### 3.3 State Management
- [ ] Keep Robot3 for UI state (local)
- [ ] Move business logic state to AO processes (global)
- [ ] Implement optimistic updates with AO confirmation

---

## Phase 4: Data Migration (Week 7)

### 4.1 Existing Specs Migration
- [ ] Query all existing specs from current GraphQL
- [ ] Resubmit to new AO registry process
- [ ] Verify data integrity post-migration
- [ ] Update any references/links

### 4.2 Stamp Migration
- [ ] Export existing stamp data
- [ ] Import to new Stamp Process
- [ ] Verify counts match

---

## Phase 5: Testing & Deployment (Week 8)

### 5.1 Testing
- [ ] Unit tests for AO processes (Lua)
- [ ] Integration tests for message flows
- [ ] Load testing on HyperBEAM network
- [ ] Security audit of process logic

### 5.2 Deployment
- [ ] Deploy processes to mainnet AO
- [ ] Set up monitoring/alerts
- [ ] Deploy frontend to Arweave
- [ ] Configure ArNS domain
- [ ] Update documentation

---

## Architecture Diagram: Target State

```
┌─────────────────────────────────────────────────────────────────┐
│                        PERMAWEB FRONTEND                         │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  Static HTML/CSS/JS (Arweave + ArNS)                        ││
│  │  - Preact + Robot3 (UI + local state)                       ││
│  │  - AO Connect SDK (process communication)                   ││
│  │  - Arweave Wallet Integration                               ││
│  └─────────────────────────────────────────────────────────────┘│
└───────────────────────────┬─────────────────────────────────────┘
                            │ AO Messages
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     HYPERBEAM NETWORK                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Spec        │  │  Stamp       │  │  Vouch               │  │
│  │  Registry    │◄─┤  Process     │◄─┤  Process             │  │
│  │  Process     │  │              │  │                      │  │
│  │  (Lua/AO)    │  │  (Lua/AO)    │  │  (Lua/AO)            │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│         └────────────────┬┴──────────────────────┘              │
│                          │                                      │
│  ┌───────────────────────▼─────────────────────────────────────┐│
│  │                    ARWEAVE LAYER 1                          ││
│  │  - Permanent spec storage (transactions)                    ││
│  │  - Process state snapshots                                  ││
│  │  - Message logs (audit trail)                               ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Decisions & Trade-offs

### 1. Process Granularity
**Option A:** Single monolithic process (simpler, but less parallel)
**Option B:** Multiple specialized processes (more complex, better parallelism)
**Decision:** Option B - Separates concerns, enables independent scaling

### 2. Data Storage
**Option A:** All data in process state (fast, but grows memory)
**Option B:** Index in state, content on Arweave (slower, unlimited scale)
**Decision:** Option B - Indexes (ID, tags, counts) in process, markdown on Arweave

### 3. Search
**Option A:** Full-text search in process (resource intensive)
**Option B:** External indexer (centralized dependency)
**Option C:** Tag-based filtering only (limited but decentralized)
**Decision:** Start with C, add optional indexer later

### 4. Real-time Updates
**Option A:** Polling (simple, higher latency)
**Option B:** WebSocket relay via AO (complex, real-time)
**Decision:** Start with A, add B as enhancement

---

## Dependencies

### Required
- HyperBEAM node (local for dev, network for prod)
- AO Connect SDK (`@permaweb/aoconnect`)
- Arweave wallet for signing
- ArNS for domain (optional but recommended)

### Recommended
- Lua language knowledge (for AO processes)
- Erlang basics (if custom devices needed)
- Test tokens (AR) for mainnet deployment

---

## Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Uptime | ~99% (centralized) | 100% (permaweb) |
| Censorship resistance | Partial | Full (no backend) |
| Response time (list) | ~500ms | ~200ms (AO query) |
| Cost per spec | $0.01 (gas) | ~$0.10 (Arweave upload) |
| Cost per stamp | $0.01 | ~$0.001 (AO message) |

---

## Timeline

| Week | Phase | Deliverable |
|------|-------|-------------|
| 1-2 | Foundation | Local HyperBEAM, process design |
| 3-4 | Development | Core AO processes working |
| 5-6 | Frontend | Permaweb deployment with AO client |
| 7 | Migration | Existing data migrated |
| 8 | Launch | Mainnet deployment |

---

## Next Steps

1. **Set up HyperBEAM dev environment** - Install and run local node
2. **Create first AO process** - Simple counter or echo to test workflow
3. **Prototype spec registry** - Minimal Create/List operations
4. **Evaluate aoconnect SDK** - Test integration patterns

---

*Plan created: 2026-02-18*
*Status: Ready for review and prioritization*