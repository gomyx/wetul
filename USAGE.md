# Using wetul

This usage guide shows how to run wetul on YAML documents, from a one-off bool fix check to a step in a CI job.

```sh
npx wetul sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
