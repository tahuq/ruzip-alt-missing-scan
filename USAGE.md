# Using ruzip-alt-missing-scan

This usage guide shows how to run ruzip-alt-missing-scan on HTML pages, from a one-off alt missing scan check to a step in a CI job.

```sh
npx ruzip-alt-missing-scan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
