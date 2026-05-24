# k6-foundation

> Hands-on load testing exercises using [k6](https://k6.io/) — a personal learning project exploring performance testing concepts with JavaScript.

---

## Overview

This repository documents a practical journey into load testing with k6. It covers core concepts such as virtual users (VUs), test lifecycle stages, HTTP checks, thresholds, and scenario configuration. The goal is to build a solid foundation in performance testing before applying these skills to production-grade projects.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Scripting language | JavaScript (ES6+) |
| Load testing tool | [k6](https://k6.io/) |
| Runtime | k6 binary (Go-based) |

---

## Topics Covered

- Virtual users and iteration control
- HTTP request testing with `http.get` / `http.post`
- Checks and thresholds
- Test lifecycle: `setup`, default function, `teardown`
- Stages and ramping patterns
- Output metrics and result interpretation

---

## Prerequisites

- [k6 installed](https://k6.io/docs/getting-started/installation/) on your machine
- Node.js is **not** required — k6 runs its own JavaScript runtime

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/DiegR02/k6-foundation.git
cd k6-foundation

# Run a test script (adjust path to match the actual file)
k6 run scripts/smoke-test.js
```

> **Note:** Review the available scripts in the repository and replace `scripts/smoke-test.js` with the correct entry point for each exercise.

---

## Example Test Structure

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,
  duration: '30s',
  thresholds: {
    http_req_duration: ['p(95)<500'],
  },
};

export default function () {
  const res = http.get('https://test.k6.io');
  check(res, {
    'status is 200': (r) => r.status === 200,
  });
  sleep(1);
}
```

---

## Repository Snapshot

| Field | Value |
|---|---|
| Main language | JavaScript |
| Category | Learning project |
| Portfolio status | Learning / Practice |
| Quality signals | Has license |

---

## Project Status

This is a **learning and practice repository**, not production software. It is actively used to experiment with k6 features and build familiarity with performance testing workflows.

---

## License

See [LICENSE](./LICENSE) for details.
