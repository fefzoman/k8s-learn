# Ingestion API

Put the source, image build file and tests here. Implement the [batch request contract](../README.md#batch-contract) for `POST /batches`. Test a new request, an identical retry, a conflicting retry and invalid input. Use a database uniqueness constraint and keep liveness independent of database availability.
