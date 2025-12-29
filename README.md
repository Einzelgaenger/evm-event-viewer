# EVM Event Viewer

A simple, browser-based tool to view **past and live events** from any EVM smart contract using **only a contract address and ABI**.

No backend. No build step.

---

## How to Use

### 1. Open the app
Open `index.html` in your browser.

---

### 2. Provide contract info
- **Contract Address** → paste the smart contract address  
- **ABI** → paste the full ABI (JSON array)

Click **“Load ABI + Events”**.

---

### 3. Select an event
- Choose an event from the dropdown  
- The app automatically detects which parameters are **indexed**

---

### 4. (Optional) Set filters
- Filters are shown only for **indexed event parameters**
- Enable a filter and enter an exact value (e.g. address, number)

> Note: Non-indexed parameters cannot be filtered.

---

### 5. Load past events
- Set `fromBlock` (start block)
- Optionally set `toBlock` (end block)
- Click **“Fetch Past Events”**

---

### 6. Listen to live events
- Click **“Subscribe Live”**
- New events will appear as they are emitted

> For best reliability with live events, provide a WebSocket (WSS) RPC URL.

---

## Notes

- Smaller block ranges are faster and more reliable
- `fromBlock = 0` may be slow for large contracts
- Live events work best with a WebSocket provider

---

## Tech

- Vanilla HTML / CSS / JavaScript
- Ethers.js v5
- MetaMask or custom RPC providers

---

## Purpose

This project was built to better understand:
- Ethereum event logs
- ABI-driven interfaces
- Indexed event filtering
- Past vs live event queries
