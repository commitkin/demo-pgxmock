# pgx BatchResults.Tx and pgxmock v6.0.0-beta

[Commitkin](https://www.commitkin.com) ran [this demo PR](https://github.com/commitkin/demo-pgx/pull/1) with the original pgxmock tests. This historical comparison measures compilation and test results. It makes no claim about live PostgreSQL traffic.

| Input | Source | Demo |
| --- | --- | --- |
| Parent | [pgx 5e583fa7aabf](https://github.com/jackc/pgx/commit/5e583fa7aabfa88b796292f849fc9d7d75ac159d) | [5468aa878521](https://github.com/commitkin/demo-pgx/commit/5468aa8785219fbf6e75b1475bc6ca2d2a21eae5) |
| Change | [pgx 20e85610511f](https://github.com/jackc/pgx/commit/20e85610511f58d91e1ab4f7eb2712464f4f716e) | [f1593088dfac](https://github.com/commitkin/demo-pgx/commit/f1593088dfacb7164bf62f2a7c1a84b17bcdbcac) |
| Consumer | [pgxmock 0a30a2e5bfb0](https://github.com/pashagolub/pgxmock/tree/0a30a2e5bfb009612c816ad01111ac43b663c2dc) | [ab18e64ab7d6](https://github.com/commitkin/demo-pgxmock/tree/ab18e64ab7d64e44fc476cb7b87b5694d5e41fa4) |

[pgx #2649](https://github.com/jackc/pgx/pull/2649) merged September 12, 2026. We replayed its one commit against its sole parent. The seven-file patch matches upstream. Both demo snapshots omit upstream GitHub automation. The consumer adds Commitkin's workflow and 15 checksum lines from `go mod download all`. Its original `go.mod` and all test files are unchanged.

The [v5.12.0 notes](https://github.com/jackc/pgx/blob/v5.12.0/CHANGELOG.md) documented the new method required of mocks. [pgxmock #341](https://github.com/pashagolub/pgxmock/issues/341) reported four errors on November 2. [#342](https://github.com/pashagolub/pgxmock/pull/342) changed only go.mod and go.sum. [#343](https://github.com/pashagolub/pgxmock/pull/343) included those dependency updates and added the implementation on November 4.

## How to read the logs

- `commitkin.log` records the production comparison. The runner executes `go test -race ./...` with JSON results, read-only module resolution and a fresh test run. The same four errors recur for packages that depend on the failed build.
- `local.log` records the independent replay with the Commitkin Go suite in isolated Linux/amd64 containers. `control.log` is the separate fourth run. Both use Go 1.27.5, the same offline module cache, and the same command. The unnamed checksum is the SHA-256 of the sorted root test file checksum listing (`sha256sum *_test.go | sha256sum`).
- Go lists v5.11.0 as required by the beta. Each attempt replaces that module with a fresh extraction of the corresponding source ZIP. The suite checks the selected directory and hashes its contents against the ZIP. Compare the artifact and installed SHA-256 values and the fingerprint of all other selected modules and checksums across attempts.
- For the control, apply [only the two implementation files](pgxmock-343.patch) from [d4dc5e86](https://github.com/pashagolub/pgxmock/commit/d4dc5e867fd45b84e7e26f1d31fcae21cee7c659) to the frozen consumer and rerun against the exact same candidate ZIP. The added tests, documentation and dependency changes from #343 are excluded.
