# symphony-dbcli e2e fixture

Disposable repository used by `symphony-dbcli` end-to-end orchestration tests.

The project intentionally starts with a small bug in `fixture_calc.add()` so a
test run can create a GitHub issue, dispatch a worker, produce a code change,
and open a draft pull request.
