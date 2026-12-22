# Batch worker

Put the source, image build file and tests here. Claim pending rows, normalize amounts and write one output per batch ID. Commit the output and completion update atomically. Verify that restarting mid-batch preserves the input and does not duplicate output.
