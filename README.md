# aimxen-pulse

A lightweight analytics dashboard with a tiny client, aggregated events, and no cookies. Built to answer a few useful questions and ignore the rest.

## Features

- Privacy-first tracking (no cookies, no PII)
- Tiny client (~5KB)
- Aggregated event data
- Customizable dashboards
- Simple API integration

## Installation

```bash
npm install aimxen-pulse-client
```

## Usage

```javascript
import { PulseClient } from 'aimxen-pulse-client';

const client = new PulseClient({
  apiKey: 'your-api-key',
  appId: 'your-app-id'
});

client.track('page_view', { page: '/dashboard' });
```

## Credits

Repository: [aimxen/pulse](https://github.com/aimxen/pulse)
