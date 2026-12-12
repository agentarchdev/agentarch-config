# Verify a platform change

Use this checklist before you push a change to `agentarchdev/agentarch`.

1. Run `make verify` from the repository root and fix every failure. It runs
   `gofmt` and `go vet`, the tests, the OpenAPI parse and its invariant checks,
   `factoryctl validate` on the example tree, and Helm lint and template.
2. If you changed `api/openapi/control-plane.yaml`, run `make openapi` on its
   own and read the finding. The check asserts nine invariant groups, including
   that the create response carries `key` and reads never do, that
   `Run.status` lists exactly the seven public states, that `ExternalRef` is
   closed and required, and that read-only fields such as `config_source`,
   `approved_by` and `timeout_seconds` never become create inputs.
3. If you changed the loader or the schema under `internal/factory`, add or
   update the tests beside it and check that a valid tree still versions to the
   same digest when the change is not meant to move it.
4. If you changed behaviour, update the documentation that describes it. A
   statement in `docs/` or `README.md` that no longer matches the code is a
   defect in the change.
5. Re-read the diff before pushing. Confirm it contains no credentials, no
   local paths, and no files from `ledger/` or `.agents/`.
6. Push the branch, open the pull request with what changed and how you
   verified it, and wait for the checks to finish.
