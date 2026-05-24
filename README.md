# k6-foundation

A personal learning repository for exploring [k6](https://k6.io/) — an open-source load-testing tool. The scripts cover core k6 concepts organised into focused topic directories.

---

## Project Structure

```
k6-foundation/
├── browser-testing/
│   ├── browser.js                  # Browser-based test script
│   └── screenshots/                # Captured screenshots from browser runs
├── k6-cloud/
│   ├── first-script.js             # First script run on k6 Cloud
│   ├── k6-test-api.js              # API test executed via k6 Cloud
│   └── img/                        # Reference screenshots from cloud runs
├── test-scripts/
│   ├── custom-metrics.js           # Defining and tracking custom metrics
│   ├── custom-tags.js              # Applying custom tags to requests
│   ├── groups.js                   # Organising checks with groups
│   ├── http-delete.js              # HTTP DELETE request example
│   ├── http-get.js                 # HTTP GET request example
│   ├── http-post.js                # HTTP POST request example
│   ├── scenario.js                 # Scenario-based execution config
│   └── system-tags.js              # Working with k6 system tags
├── test-types/
│   ├── breakpoint-test.js          # Breakpoint test
│   ├── first-script.js             # Introductory script
│   ├── load-test.js                # Load test
│   ├── smoke-test.js               # Smoke test
│   ├── soak-test.js                # Soak test
│   ├── spike-test.js               # Spike test
│   └── stress-test.js              # Stress test
├── test-using-parameters/
│   ├── data/
│   │   ├── users.csv               # CSV data file for parameterised tests
│   │   └── users.json              # JSON data file for parameterised tests
│   ├── env-var.js                  # Reading environment variables
│   ├── external-csv.js             # Loading parameters from CSV
│   ├── external-json.js            # Loading parameters from JSON
│   ├── random-item.js              # Selecting a random item from a list
│   ├── random-sleep.js             # Using randomised sleep durations
│   └── random-string.js            # Generating random strings
├── LICENSE
└── README.md
```

---

## Topics Covered

| Directory | What it explores |
|---|---|
| `test-types/` | Smoke, load, stress, soak, spike and breakpoint test patterns |
| `test-scripts/` | HTTP methods, groups, scenarios, custom metrics and tags |
| `test-using-parameters/` | Environment variables, CSV/JSON data files, random helpers |
| `browser-testing/` | Browser-mode scripting with screenshot capture |
| `k6-cloud/` | Running and visualising tests on k6 Cloud |

---

## Prerequisites

Pending review — confirm the required k6 version and any additional dependencies before running scripts.

---

## Usage

Pending review — add exact `k6 run` commands after validating each script's entrypoint and options.

---

## License

This project is licensed under the terms found in the [LICENSE](LICENSE) file.

---

> **Note:** This is a personal learning project, not production software.
