# fiscalclock for Go

This repository will hold the released copies of the Go package of [fiscalclock](https://github.com/Karthik-beta/fiscalclock), a fiscal calendar engine. **Nothing is published yet, so `go get` does not work yet.**

The code is developed and tested in [`bindings/go`](https://github.com/Karthik-beta/fiscalclock/tree/main/bindings/go) of the main repository, whose README says how to build it. At each release, the workflow in [`.github/workflows/publish.yml`](.github/workflows/publish.yml) checks the attestation of the release's Go package, copies its files here and tags them. The first release replaces this page with the package's README.

Report bugs and ask for changes in the [main repository](https://github.com/Karthik-beta/fiscalclock/issues).
