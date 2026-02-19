# Plan: Pure Arweave Native Specs Portal on HyperBEAM

**Goal:** Build specs portal using only HTML/CSS/JS + HyperBEAM GraphQL. No framework, no AO processes, no traditional backend.

---

## Architecture (Simple)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PERMAWEB FRONTEND                             │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  Static HTML/CSS/JS (Arweave + ArNS)                        ││
│  │  - Vanilla JS (no framework)                                ││
│  │  - GraphQL client (fetch API)                               ││
│  │  - Arweave wallet connection (Wander/wallet)                ││
│  └─────────────────────────────────────────────────────────────┘│
└───────────────────────────┬─────────────────────────────────────┘
                            │ GraphQL over HTTP
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     HYPERBEAM NODE                               │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  ~query@1.0/graphql Device                                  ││
│  │  - transactions(tags: [...]) → query specs by tags          ││
│  │  - transaction(id) → get spec by ID                         ││
│  │  - block/ingested_at pagination                             ││
│  └─────────────────────────────────────────────────────────────┘│
└───────────────────────────┬─────────────────────────────────────┘
                            │ Reads from
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     ARWEAVE LAYER 1                              │
│  - Spec transactions with standardized tags                     │
│  - Stamp transactions (data items)                              │
│  - Author vouching data                                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Model: Specs as Arweave Transactions

### Spec Transaction Tags
```json
{
  "Content-Type": "text/markdown",
  "App-Name": "Specs-Portal",
  "Spec-Version": "1.0.0",
  "Spec-Type": "spec",
  "Spec-Group": "my-protocol",
  "Spec-Title": "My Protocol Specification",
  "Spec-Variant": "1.0.0",
  "Spec-Authors": "wallet-address-1,wallet-address-2",
  "Spec-Topics": "protocol,defi,arweave",
  "Spec-Fork": "optional-parent-tx-id",
  "Timestamp": "1708300000"
}
```

### Stamp Transaction Tags
```json
{
  "Content-Type": "application/json",
  "App-Name": "Specs-Portal",
  "Spec-Type": "stamp",
  "Spec-Ref": "target-spec-tx-id",
  "Stamp-Version": "1.0.0"
}
```

### GraphQL Query Example
```graphql
query GetSpecs($first: Int, $after: String) {
  transactions(
    first: $first
    after: $after
    tags: [
      { name: "App-Name", values: ["Specs-Portal"] }
      { name: "Spec-Type", values: ["spec"] }
    ]
    sort: INGESTED_AT_DESC
  ) {
    pageInfo { hasNextPage }
    edges {
      cursor
      node {
        id
        tags { name value }
        block { timestamp height }
        owner { address }
      }
    }
  }
}
```

---

## Phase 1: Frontend Build (Week 1-2)

### 1.1 Project Structure
```
specs-hyperbeam/
├── index.html          # Main SPA entry
├── css/
│   └── styles.css      # Tailwind CDN or custom
├── js/
│   ├── app.js          # Main app logic
│   ├── gql.js          # GraphQL client
│   ├── wallet.js       # Arweave wallet integration
│   ├── components/
│   │   ├── spec-list.js
│   │   ├── spec-view.js
│   │   ├── spec-editor.js
│   │   └── stamp.js
│   └── utils/
│       ├── tags.js     # Tag parsing utilities
│       └── markdown.js # Markdown rendering
├── lib/
│   └── marked.min.js   # Markdown parser (or CDN)
└── manifest.json       # For Arweave deployment
```

### 1.2 Core Components

#### GraphQL Client (`js/gql.js`)
```javascript
const HYPERBEAM_URL = 'https://your-hyperbeam-node:10000/~query@1.0/graphql';

async function query(gql, variables = {}) {
  const res = await fetch(HYPERBEAM_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ query: gql, variables })
  });
  return res.json();
}

export async function getSpecs(first = 20, after = null) {
  return query(`
    query GetSpecs($first: Int, $after: String) {
      transactions(
        first: $first
        after: $after
        tags: [
          { name: "App-Name", values: ["Specs-Portal"] }
          { name: "Spec-Type", values: ["spec"] }
        ]
        sort: INGESTED_AT_DESC
      ) {
        pageInfo { hasNextPage }
        edges {
          cursor
          node {
            id
            tags { name value }
            block { timestamp height }
            owner { address }
          }
        }
      }
    }
  `, { first, after });
}

export async function getSpec(id) {
  return query(`
    query GetSpec($id: ID!) {
      transaction(id: $id) {
        id
        tags { name value }
        data { size type }
        owner { address }
        block { timestamp height }
      }
    }
  `, { id });
}
```

#### Wallet Integration (`js/wallet.js`)
```javascript
let wallet = null;

export async function connect() {
  if (window.arweaveWallet) {
    await window.arweaveWallet.connect(['ACCESS_ADDRESS', 'SIGN_TRANSACTION']);
    wallet = window.arweaveWallet;
    return await wallet.getActiveAddress();
  }
  throw new Error('No Arweave wallet found');
}

export async function createSpec(markdown, metadata) {
  const tx = await arweave.createTransaction({ data: markdown });
  
  // Add tags
  tx.addTag('Content-Type', 'text/markdown');
  tx.addTag('App-Name', 'Specs-Portal');
  tx.addTag('Spec-Type', 'spec');
  tx.addTag('Spec-Version', '1.0.0');
  Object.entries(metadata).forEach(([key, value]) => {
    tx.addTag(`Spec-${key}`, value);
  });
  
  await arweave.transactions.sign(tx);
  await arweave.transactions.post(tx);
  
  return tx.id;
}
```

### 1.3 UI Components (Vanilla JS)

#### Spec List Component
```javascript
export async function renderSpecList(container, cursor = null) {
  const { data } = await getSpecs(20, cursor);
  const specs = data.transactions.edges;
  
  container.innerHTML = specs.map(edge => {
    const spec = parseSpecTags(edge.node);
    return `
      <article class="spec-card" data-id="${edge.node.id}">
        <h2>${spec.Title}</h2>
        <div class="meta">
          <span class="group">${spec.Group}</span>
          <span class="variant">${spec.Variant}</span>
          <span class="stamps">${spec.Stamps || 0} stamps</span>
        </div>
        <p class="description">${spec.Description}</p>
        <div class="topics">
          ${spec.Topics.map(t => `<span class="topic">${t}</span>`).join('')}
        </div>
      </article>
    `;
  }).join('');
  
  return data.transactions.pageInfo.hasNextPage;
}
```

---

## Phase 2: HyperBEAM Setup (Week 2)

### 2.1 Install & Configure
```bash
# Clone and build
git clone https://github.com/permaweb/HyperBEAM.git
cd HyperBEAM
rebar3 compile

# Start with default config
rebar3 shell
```

### 2.2 Configure for Specs Portal
```erlang
%% in hb_opts.erl or config
#{
  %% Enable GraphQL query device
  devices => #{
    <<"~query@1.0/graphql">> => dev_query_graphql
  },
  %% Point to Arweave gateway for data
  gateway => <<"https://arweave.net">>,
  %% Port
  port => 10000
}
```

### 2.3 Test GraphQL Endpoint
```bash
curl -X POST http://localhost:10000/~query@1.0/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ transactions(first: 5) { edges { node { id } } } }"}'
```

---

## Phase 3: Deployment (Week 3)

### 3.1 Deploy Frontend to Arweave
```bash
# Using permaweb-deploy or arweave CLI
npx permaweb-deploy ./specs-hyperbeam \
  --wallet-keyfile ~/path/to/wallet.json \
  --index index.html
```

### 3.2 Set up ArNS (Optional)
```bash
# Register specs.arweave.dev via ar.io
# Maps to the deployed transaction ID
```

### 3.3 HyperBEAM Node Options

**Option A: Run own node**
- Full control
- Can customize devices
- Need to maintain uptime

**Option B: Use public HyperBEAM network**
- No maintenance
- Less control
- May have rate limits

---

## Phase 4: Stamps & Social Features (Week 4)

### 4.1 Stamp Implementation
```javascript
// Users create stamp transactions
export async function stampSpec(specId) {
  const tx = await arweave.createTransaction({ 
    data: JSON.stringify({ specId, timestamp: Date.now() })
  });
  
  tx.addTag('Content-Type', 'application/json');
  tx.addTag('App-Name', 'Specs-Portal');
  tx.addTag('Spec-Type', 'stamp');
  tx.addTag('Spec-Ref', specId);
  
  await arweave.transactions.sign(tx);
  await arweave.transactions.post(tx);
  
  return tx.id;
}

// Query stamp count
export async function getStampCount(specId) {
  const { data } = await query(`
    query Stamps($specId: String!) {
      transactions(
        first: 1000
        tags: [
          { name: "App-Name", values: ["Specs-Portal"] }
          { name: "Spec-Type", values: ["stamp"] }
          { name: "Spec-Ref", values: [$specId] }
        ]
      ) {
        edges { node { owner { address } } }
      }
    }
  `, { specId });
  
  return data.transactions.edges.length;
}
```

### 4.2 Vouching Integration
- Check wallet is vouched via existing vouch service
- Or implement vouch checks on frontend via AO vouch process

---

## Key Differences from Current System

| Aspect | Current (specs.g8way.io) | HyperBEAM Native |
|--------|-------------------------|------------------|
| Frontend | Preact + Robot3 | Vanilla HTML/CSS/JS |
| State | Robot3 state machines | URL params + localStorage |
| Backend | Node.js services | HyperBEAM GraphQL |
| Auth | ArweaveWebWallet | Wander/wallet API |
| Data query | arweave.net GraphQL | HyperBEAM GraphQL |
| Deployment | Traditional hosting | Arweave permaweb |
| Uptime | Depends on server | 100% (Arweave + nodes) |

---

## Success Metrics

| Metric | Current | Target (HyperBEAM) |
|--------|---------|-------------------|
| Bundle size | ~500KB (Preact) | ~50KB (vanilla) |
| Backend dependency | Yes | No |
| Censorship resistance | Partial | Full |
| Uptime | ~99% | 100% |
| Query latency | ~500ms | ~200ms (cached) |

---

## Timeline

| Week | Deliverable |
|------|-------------|
| 1 | Frontend structure, GraphQL client, spec list view |
| 2 | Spec view, editor, HyperBEAM setup |
| 3 | Wallet integration, publish flow, Arweave deployment |
| 4 | Stamps, social features, polish |

---

## Next Steps

1. **Create frontend skeleton** - `index.html` with vanilla JS
2. **Set up local HyperBEAM** - for development testing
3. **Define exact tag schema** - finalize spec transaction tags
4. **Build spec list query** - first working GraphQL call

---

*Plan updated: 2026-02-18*
*Architecture: HTML/CSS/JS + HyperBEAM GraphQL*
*Status: Ready to start*