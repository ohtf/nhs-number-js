# Conformance fixture

`nhs_number_cases.json` is a byte-for-byte copy of the shared fixture from [ohtf/nhs-number-py at `97d6500`](https://github.com/ohtf/nhs-number-py/blob/97d650089c3ba8de09c0f89a9869dc2799e748e0/tests/vectors/nhs_number_cases.json). It is MIT licensed; see the upstream notice in [LICENSE](../../LICENSE). Vendoring keeps tests reproducible and runnable without the Python checkout or network access.

`s/test` runs all 73 cases against the built package, including rejection of full-width and Arabic-Indic digits. The cases cover standardisation, both checksum algorithms, validity with and without a region constraint, region lookup and inclusive boundaries. The harness translates snake_case fixture keys to the corresponding JavaScript calls without changing the inputs or expected results.

To update, copy the complete file from a reviewed upstream commit, update the permalink here, inspect the expected-result diff and run `s/test`. Fix incorrect expectations in the Python reference first; do not edit the vendored file by hand.
