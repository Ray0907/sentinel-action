# Sentinel Action

GitHub Action for web performance budget checks. Fails your CI if performance budgets are exceeded.

## Usage

```yaml
- uses: Ray0907/sentinel-action@v1
  with:
    url: "https://your-app.com"
    budget: "CLS<0.1,TTI<3000,errors=0,requests<50"
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | Yes | | URL to test |
| `budget` | Yes | | Budget rules (see below) |
| `duration` | No | `10` | Observation duration in seconds |
| `chrome-path` | No | `google-chrome` | Path to Chrome binary |

## Budget Metrics

| Metric | Description |
|--------|-------------|
| `CLS` | Cumulative Layout Shift |
| `TTI` | Time to Interactive (ms) |
| `errors` | JavaScript error count |
| `requests` | Total network request count |
| `dom_mutations` | DOM mutation count |
| `layout_shifts` | Layout shift event count |
| `console_messages` | Console message count |

Operators: `<`, `<=`, `=`, `>`

## Example

```yaml
name: Performance

on:
  pull_request:
    branches: [main]

jobs:
  perf-budget:
    runs-on: ubuntu-latest
    steps:
      - uses: Ray0907/sentinel-action@v1
        with:
          url: "https://staging.your-app.com"
          budget: "CLS<0.1,TTI<5000,errors=0"
          duration: "15"
```

## Output

```
=== Performance Budget Check ===

  PASS  errors=0                        actual: 0           budget: 0
  PASS  requests<50                     actual: 7           budget: 50
  PASS  cls<0.1                         actual: 0.0354      budget: 0.1000
! FAIL  tti<3000                        actual: 6860        budget: 3000

1 budget(s) exceeded.
```

## How It Works

1. Installs Chrome (if not present)
2. Builds Sentinel from source (cached after first run)
3. Opens headless Chrome, navigates to your URL
4. Monitors 40+ CDP event streams for the specified duration
5. Checks recorded metrics against your budget rules
6. Exits with code 1 if any budget is exceeded

Powered by [Sentinel](https://github.com/Ray0907/sentinel).
