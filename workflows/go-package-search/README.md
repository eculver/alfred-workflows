# Go Package Search

Search [pkg.go.dev](https://pkg.go.dev) for Go packages and modules from Alfred.

```
go errgroup
```

## Installation

Download `go-package-search.alfredworkflow` from the
[latest release](../../../../releases/latest) and double-click it, or build from
source:

```sh
./build.sh go-package-search
open dist/go-package-search.alfredworkflow
```

Requires Alfred with the Powerpack. There is nothing else to install.

## Usage

```
go <query>
```

Enter opens `https://pkg.go.dev/search?q=<query>` in your default browser. The
query is required; Alfred shows nothing until you type one.

### Examples

| Input | Result |
| --- | --- |
| `go errgroup` | Search results for "errgroup". |
| `go golang.org/x/sync` | Usually the package page itself, since pkg.go.dev redirects an exact import path match to it. |

## Configuration

None. The workflow has no settings.

## Behaviour and edge cases

- **No network calls.** The workflow only builds a URL, so it is instant. All
  searching happens on pkg.go.dev.
- **Keyword clash.** `go` is a common keyword (for example, go-links
  workflows also use it). If another installed workflow claims `go`, change the
  keyword in Alfred Preferences.

## Development

```sh
./scripts/check.py              # plist integrity
./build.sh go-package-search    # package
```

There is no embedded script, so there are no behavioural tests: the workflow is
a keyword wired to an Open URL action.
