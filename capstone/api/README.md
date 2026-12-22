# Ingestion API

Put the source, image build file and tests here. Implement `POST /batches` for batch ID, source, timestamp and amount. An identical retry returns the existing result; conflicting data for the same ID is rejected. Use a database uniqueness constraint and keep liveness independent of database availability.
