# Implementation Plan: HyperBEAM Native Specs Portal

## Overview

Build a fully decentralized specs portal using:
- **Frontend:** Vanilla HTML/CSS/JS (no framework)
- **Backend:** HyperBEAM GraphQL (`~query@1.0/graphql`)
- **Data:** Specs stored as Arweave transactions with tags
- **Deployment:** Arweave permaweb + optional ArNS

---

## Week 1: Foundation

### Day 1-2: Project Setup

#### 1.1 Create Project Structure
```bash
mkdir specs-hyperbeam
cd specs-hyperbeam
mkdir -p css js/components js/utils lib
touch index.html css/styles.css js/app.js js/gql.js js/wallet.js
```

#### 1.2 Initialize Git
```bash
git init
echo "node_modules/\n.DS_Store" > .gitignore
git add . && git commit -m "Initial commit"
```

#### 1.3 Create index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Specs Portal</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/water.css@2/out/water.css">
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <nav id="navbar">
    <a href="#/" class="logo">Specs</a>
    <div class="nav-links">
      <a href="#/">Browse</a>
      <a href="#/create">Create</a>
      <button id="connect-btn" class="btn-primary">Connect Wallet</button>
    </div>
  </nav>
  <main id="app"></main>
  <script type="module" src="js/app.js"></script>
</body>
</html>
```

#### 1.4 Create GraphQL Client (`js/gql.js`)
```javascript
// Configuration
const HYPERBEAM_URL = 'http://localhost:10000/~query@1.0/graphql';
const GATEWAY_URL = 'https://arweave.net';

// Generic GraphQL query
export async function query(gql, variables = {}) {
  const res = await fetch(HYPERBEAM_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ query: gql, variables })
  });
  
  const json = await res.json();
  if (json.errors) throw new Error(json.errors[0].message);
  return json.data;
}

// Get paginated specs list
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

// Get single spec by ID
export async function getSpec(id) {
  return query(`
    query GetSpec($id: ID!) {
      transaction(id: $id) {
        id
        tags { name value }
        owner { address }
        block { timestamp height }
      }
    }
  `, { id });
}

// Get spec content (data)
export async function getSpecContent(id) {
  const res = await fetch(`${GATEWAY_URL}/${id}`);
  return res.text();
}

// Get stamp count for a spec
export async function getStampCount(specId) {
  const result = await query(`
    query Stamps($specId: String!) {
      transactions(
        first: 1000
        tags: [
          { name: "App-Name", values: ["Specs-Portal"] }
          { name: "Spec-Type", values: ["stamp"] }
          { name: "Spec-Ref", values: [$specId] }
        ]
      ) {
        edges { node { id } }
      }
    }
  `, { specId });
  
  return result.transactions.edges.length;
}
```

#### 1.5 Create Wallet Module (`js/wallet.js`)
```javascript
import Arweave from 'https://esm.sh/arweave';

const arweave = Arweave.init({});
let address = null;

export function isConnected() {
  return address !== null;
}

export function getAddress() {
  return address;
}

export async function connect() {
  if (!window.arweaveWallet) {
    throw new Error('Please install Wander wallet extension');
  }
  
  await window.arweaveWallet.connect(['ACCESS_ADDRESS', 'SIGN_TRANSACTION']);
  address = await window.arweaveWallet.getActiveAddress();
  
  return address;
}

export async function disconnect() {
  if (window.arweaveWallet) {
    await window.arweaveWallet.disconnect();
  }
  address = null;
}

export async function createSpec(markdown, metadata) {
  if (!address) throw new Error('Wallet not connected');
  
  const tx = await arweave.createTransaction({ data: markdown });
  
  // Required tags
  tx.addTag('Content-Type', 'text/markdown');
  tx.addTag('App-Name', 'Specs-Portal');
  tx.addTag('Spec-Type', 'spec');
  tx.addTag('Spec-Version', '1.0.0');
  tx.addTag('Timestamp', Date.now().toString());
  
  // Metadata tags
  if (metadata.group) tx.addTag('Spec-Group', metadata.group);
  if (metadata.title) tx.addTag('Spec-Title', metadata.title);
  if (metadata.variant) tx.addTag('Spec-Variant', metadata.variant);
  if (metadata.description) tx.addTag('Spec-Description', metadata.description);
  if (metadata.topics) tx.addTag('Spec-Topics', metadata.topics.join(','));
  if (metadata.authors) tx.addTag('Spec-Authors', metadata.authors.join(','));
  if (metadata.fork) tx.addTag('Spec-Fork', metadata.fork);
  
  await arweave.transactions.sign(tx);
  const response = await arweave.transactions.post(tx);
  
  if (response.status !== 200) {
    throw new Error('Failed to post transaction');
  }
  
  return tx.id;
}

export async function stampSpec(specId) {
  if (!address) throw new Error('Wallet not connected');
  
  const data = JSON.stringify({ specId, timestamp: Date.now() });
  const tx = await arweave.createTransaction({ data });
  
  tx.addTag('Content-Type', 'application/json');
  tx.addTag('App-Name', 'Specs-Portal');
  tx.addTag('Spec-Type', 'stamp');
  tx.addTag('Spec-Ref', specId);
  tx.addTag('Timestamp', Date.now().toString());
  
  await arweave.transactions.sign(tx);
  await arweave.transactions.post(tx);
  
  return tx.id;
}
```

### Day 3-4: Core Components

#### 1.6 Create Router (`js/utils/router.js`)
```javascript
const routes = {};
let currentRoute = null;

export function route(path, handler) {
  routes[path] = handler;
}

export function navigate(path) {
  window.location.hash = path;
}

export function init() {
  window.addEventListener('hashchange', handleRoute);
  handleRoute();
}

function handleRoute() {
  const hash = window.location.hash.slice(1) || '/';
  const [path, ...params] = hash.split('/').filter(Boolean);
  
  const handler = routes['/' + path] || routes['/'];
  currentRoute = handler(params);
}
```

#### 1.7 Create Spec List Component (`js/components/spec-list.js`)
```javascript
import { getSpecs, getStampCount } from '../gql.js';
import { parseTags } from '../utils/tags.js';

export async function render(container) {
  container.innerHTML = '<div class="loading">Loading specs...</div>';
  
  try {
    const result = await getSpecs(20);
    const specs = result.transactions.edges;
    
    container.innerHTML = `
      <div class="spec-list">
        ${specs.map(edge => renderSpecCard(edge.node)).join('')}
      </div>
      ${result.transactions.pageInfo.hasNextPage ? 
        '<button class="load-more">Load More</button>' : ''}
    `;
    
    // Add click handlers
    container.querySelectorAll('.spec-card').forEach(card => {
      card.addEventListener('click', () => {
        window.location.hash = `/spec/${card.dataset.id}`;
      });
    });
    
  } catch (err) {
    container.innerHTML = `<div class="error">Failed to load: ${err.message}</div>`;
  }
}

function renderSpecCard(node) {
  const tags = parseTags(node.tags);
  const date = node.block?.timestamp 
    ? new Date(node.block.timestamp * 1000).toLocaleDateString()
    : 'Pending';
  
  return `
    <article class="spec-card" data-id="${node.id}">
      <h3>${tags.Title || 'Untitled'}</h3>
      <div class="spec-meta">
        <span class="group">${tags.Group || '-'}</span>
        <span class="variant">${tags.Variant || '1.0'}</span>
        <span class="date">${date}</span>
      </div>
      <p class="description">${tags.Description || ''}</p>
      <div class="topics">
        ${(tags.Topics || []).map(t => `<span class="topic">${t}</span>`).join('')}
      </div>
    </article>
  `;
}
```

#### 1.8 Create Tag Parser (`js/utils/tags.js`)
```javascript
export function parseTags(tags) {
  const result = {};
  
  for (const tag of tags) {
    let value = tag.value;
    
    // Parse arrays
    if (tag.name === 'Spec-Topics' || tag.name === 'Spec-Authors') {
      value = value.split(',').map(s => s.trim()).filter(Boolean);
    }
    
    // Strip Spec- prefix
    const key = tag.name.replace('Spec-', '');
    result[key] = value;
  }
  
  return result;
}

export function createTags(metadata) {
  const tags = [
    { name: 'Content-Type', value: 'text/markdown' },
    { name: 'App-Name', value: 'Specs-Portal' },
    { name: 'Spec-Type', value: 'spec' },
    { name: 'Spec-Version', value: '1.0.0' },
    { name: 'Timestamp', value: Date.now().toString() }
  ];
  
  Object.entries(metadata).forEach(([key, value]) => {
    if (value !== null && value !== undefined) {
      tags.push({
        name: `Spec-${key}`,
        value: Array.isArray(value) ? value.join(',') : value.toString()
      });
    }
  });
  
  return tags;
}
```

### Day 5: Spec View & Editor

#### 1.9 Create Spec View Component (`js/components/spec-view.js`)
```javascript
import { getSpec, getSpecContent, getStampCount } from '../gql.js';
import { stampSpec } from '../wallet.js';
import { parseTags } from '../utils/tags.js';

export async function render(container, specId) {
  container.innerHTML = '<div class="loading">Loading spec...</div>';
  
  try {
    const [spec, content, stampCount] = await Promise.all([
      getSpec(specId),
      getSpecContent(specId),
      getStampCount(specId)
    ]);
    
    const tags = parseTags(spec.transaction.tags);
    
    container.innerHTML = `
      <article class="spec-view">
        <header>
          <h1>${tags.Title}</h1>
          <div class="spec-meta">
            <span class="group">${tags.Group}</span>
            <span class="variant">${tags.Variant}</span>
            <span class="stamps">${stampCount} stamps</span>
          </div>
        </header>
        
        <div class="spec-info">
          <div class="authors">
            <strong>Authors:</strong>
            ${(tags.Authors || []).map(a => `<code>${a}</code>`).join(', ')}
          </div>
          <div class="topics">
            <strong>Topics:</strong>
            ${(tags.Topics || []).map(t => `<span class="topic">${t}</span>`).join(' ')}
          </div>
        </div>
        
        <div class="spec-content">
          ${await renderMarkdown(content)}
        </div>
        
        <footer>
          <button id="stamp-btn" class="btn-primary">Stamp</button>
          <a href="#/remix/${specId}" class="btn-secondary">Remix</a>
          <a href="https://arweave.net/${specId}" target="_blank" class="btn-link">View on Arweave</a>
        </footer>
      </article>
    `;
    
    // Stamp handler
    document.getElementById('stamp-btn').addEventListener('click', async () => {
      try {
        await stampSpec(specId);
        alert('Stamped!');
        render(container, specId); // Refresh
      } catch (err) {
        alert(`Failed to stamp: ${err.message}`);
      }
    });
    
  } catch (err) {
    container.innerHTML = `<div class="error">Failed to load: ${err.message}</div>`;
  }
}

async function renderMarkdown(content) {
  // Use marked.js or simple rendering
  if (window.marked) {
    return window.marked.parse(content);
  }
  return `<pre>${content}</pre>`;
}
```

---

## Week 2: HyperBEAM & Editor

### Day 6-7: Editor Component

#### 2.1 Create Editor (`js/components/spec-editor.js`)
```javascript
import { createSpec } from '../wallet.js';
import { navigate } from '../utils/router.js';

let editor = null;

export async function render(container, forkId = null) {
  let initialContent = '';
  let forkTags = {};
  
  if (forkId) {
    // Load fork source
    const { getSpec, getSpecContent } = await import('../gql.js');
    const { parseTags } = await import('../utils/tags.js');
    
    const [spec, content] = await Promise.all([
      getSpec(forkId),
      getSpecContent(forkId)
    ]);
    
    initialContent = content;
    forkTags = parseTags(spec.transaction.tags);
  }
  
  container.innerHTML = `
    <div class="editor">
      <form id="spec-form">
        <div class="form-group">
          <label>Title *</label>
          <input type="text" name="title" required value="${forkTags.Title || ''}">
        </div>
        
        <div class="form-row">
          <div class="form-group">
            <label>Group *</label>
            <input type="text" name="group" required value="${forkTags.Group || ''}">
          </div>
          <div class="form-group">
            <label>Variant *</label>
            <input type="text" name="variant" required value="${forkTags.Variant || '1.0.0'}">
          </div>
        </div>
        
        <div class="form-group">
          <label>Description</label>
          <textarea name="description" rows="2">${forkTags.Description || ''}</textarea>
        </div>
        
        <div class="form-group">
          <label>Topics (comma-separated)</label>
          <input type="text" name="topics" value="${(forkTags.Topics || []).join(', ')}">
        </div>
        
        <div class="form-group">
          <label>Content (Markdown) *</label>
          <textarea name="content" id="editor-content" rows="20" required>${initialContent}</textarea>
        </div>
        
        ${forkId ? `<input type="hidden" name="fork" value="${forkId}">` : ''}
        
        <div class="form-actions">
          <button type="submit" class="btn-primary">Publish</button>
          <button type="button" class="btn-secondary" onclick="history.back()">Cancel</button>
        </div>
      </form>
    </div>
  `;
  
  // Form submit
  document.getElementById('spec-form').addEventListener('submit', handleSubmit);
}

async function handleSubmit(e) {
  e.preventDefault();
  
  const form = e.target;
  const data = new FormData(form);
  
  try {
    const specId = await createSpec(
      data.get('content'),
      {
        title: data.get('title'),
        group: data.get('group'),
        variant: data.get('variant'),
        description: data.get('description'),
        topics: data.get('topics').split(',').map(t => t.trim()).filter(Boolean),
        fork: data.get('fork') || null
      }
    );
    
    alert(`Published! Transaction ID: ${specId}`);
    navigate(`/spec/${specId}`);
    
  } catch (err) {
    alert(`Failed to publish: ${err.message}`);
  }
}
```

### Day 8-9: HyperBEAM Setup

#### 2.2 Install HyperBEAM
```bash
# Prerequisites
brew install erlang rebar3  # macOS
# or
apt install erlang rebar3   # Ubuntu

# Clone and build
git clone https://github.com/permaweb/HyperBEAM.git
cd HyperBEAM
rebar3 compile
```

#### 2.3 Start HyperBEAM
```bash
rebar3 shell

# In the shell, verify GraphQL:
# http://localhost:10000/~query@1.0/graphql
```

#### 2.4 Test GraphQL
```bash
curl -X POST http://localhost:10000/~query@1.0/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ transactions(first: 5) { edges { node { id } } } }"}'
```

### Day 10: Styling & Polish

#### 2.5 Create Styles (`css/styles.css`)
```css
:root {
  --primary: #0066cc;
  --bg: #0a0a0a;
  --card-bg: #1a1a1a;
  --text: #e0e0e0;
  --muted: #888;
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, sans-serif;
  margin: 0;
  padding: 0;
}

nav {
  background: var(--card-bg);
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.spec-card {
  background: var(--card-bg);
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 1rem;
  cursor: pointer;
  transition: transform 0.2s;
}

.spec-card:hover {
  transform: translateX(4px);
}

.spec-card h3 {
  margin: 0 0 0.5rem;
}

.spec-meta {
  display: flex;
  gap: 1rem;
  color: var(--muted);
  font-size: 0.875rem;
}

.topic {
  background: var(--primary);
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.75rem;
}

.btn-primary {
  background: var(--primary);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
}

.loading, .error {
  text-align: center;
  padding: 2rem;
}

.error { color: #ff4444; }
```

---

## Week 3: Integration & Testing

### Day 11-12: Main App Assembly

#### 3.1 Create Main App (`js/app.js`)
```javascript
import { init, navigate } from './utils/router.js';
import { connect, disconnect, isConnected, getAddress } from './wallet.js';
import * as specList from './components/spec-list.js';
import * as specView from './components/spec-view.js';
import * as specEditor from './components/spec-editor.js';

const app = document.getElementById('app');
const connectBtn = document.getElementById('connect-btn');

// Routes
route('/', () => specList.render(app));
route('/spec', (params) => specView.render(app, params[0]));
route('/create', () => specEditor.render(app));
route('/remix', (params) => specEditor.render(app, params[0]));

// Wallet connection
connectBtn.addEventListener('click', async () => {
  if (isConnected()) {
    await disconnect();
    connectBtn.textContent = 'Connect Wallet';
  } else {
    try {
      const addr = await connect();
      connectBtn.textContent = `${addr.slice(0,6)}...${addr.slice(-4)}`;
    } catch (err) {
      alert(err.message);
    }
  }
});

// Initialize router
init();
```

### Day 13-14: Testing

#### 3.2 Manual Testing Checklist
```
[ ] Wallet connects (Wander)
[ ] Spec list loads
[ ] Pagination works
[ ] Spec view displays markdown
[ ] Stamp creates transaction
[ ] Create spec form works
[ ] Remix loads original content
[ ] HyperBEAM GraphQL responds
[ ] Transactions post to Arweave
```

### Day 15: Bug Fixes & Refinement

---

## Week 4: Deployment

### Day 16-17: Prepare for Deployment

#### 4.1 Optimize Bundle
```bash
# No build step needed for vanilla JS
# Just ensure all files are present
ls -la specs-hyperbeam/
```

#### 4.2 Create Deployment Script
```bash
#!/bin/bash
# deploy.sh

WALLET=~/rakis-agent.json
BUNDLE_DIR=./specs-hyperbeam

# Deploy to Arweave
npx permaweb-deploy $BUNDLE_DIR \
  --wallet-keyfile $WALLET \
  --index index.html
```

### Day 18: Deploy to Arweave

```bash
chmod +x deploy.sh
./deploy.sh

# Note the transaction ID
# TX_ID=xxxxx
```

### Day 19: ArNS Setup (Optional)

```bash
# Register domain via ar.io
# Point specs.ar.io to TX_ID
```

### Day 20: Documentation

#### 4.3 Create README.md
```markdown
# Specs Portal - HyperBEAM Native

A fully decentralized specs portal built on:
- **Frontend:** Vanilla HTML/CSS/JS
- **Backend:** HyperBEAM GraphQL
- **Storage:** Arweave

## Quick Start

## Development

1. Start HyperBEAM node
2. Open index.html in browser
3. Connect Wander wallet

## Architecture

See HYPERBEAM_NATIVE_PLAN.md
```

---

## Deliverables Checklist

### Week 1
- [ ] Project structure created
- [ ] GraphQL client working
- [ ] Wallet integration working
- [ ] Spec list renders

### Week 2
- [ ] Spec view renders
- [ ] Editor creates specs
- [ ] HyperBEAM running locally
- [ ] Basic styling done

### Week 3
- [ ] All routes working
- [ ] Stamps working
- [ ] Tested with real wallet
- [ ] Bugs fixed

### Week 4
- [ ] Deployed to Arweave
- [ ] ArNS configured (optional)
- [ ] Documentation complete
- [ ] Code committed

---

*Plan created: 2026-02-18*
*Estimated completion: 4 weeks*