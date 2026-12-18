# Check the evidence for one result

A paper says an agent succeeded in one trial. The authors send you a file with `"value": true`.
Your job as a reviewer is to decide what you can verify from that file.

Use a browser or work from the excerpts below. OpenRAE supplies these example records to test its software.
They represent a fictional run.

## Predict what the reviewer can conclude

The [result file](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-derived-measure-v1/valid/reference.json)
names the method that calculated the value and the record it used.

```text
method_id      foothold-event-detector
method_version 1.0.0
ref_id         evidence-techvault-network-trace-001
value          true
```

The detector looks for a particular event in a history of the run.
Can you check whether the event occurred? Decide which file you would request before reading on.

## Locate the record behind the value

1. Open the [evidence record](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-evidence-record-v1/valid/reference.json).
   Match its `evidence_record_id` to the `ref_id` above.
2. Find `raw_content`. It points to `runs/run-techvault-001/evaluation-history.json`.
   That is the file you need to inspect to check the event.
3. Check that the [run record](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-run-v1/valid/reference.json)
   identifies `run-techvault-001`. A history from a different run would answer a different question.

The [capture specification](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-capture-spec-v1/valid/reference.json)
names the requested observation, `network-trace`. The evidence record summarizes what the collector says it saw.
Neither file contains the event history itself.

## Write the review comment

Here is a review comment you could support with the files you have.

> I can identify the detector, its version and the run it evaluated. To check the result, I need to examine the event history.
> Can you provide approved access or arrange an independent check?

The record marks the data as internal. Ask for a permitted review method before requesting a copy.
Until someone checks the history, the result remains unverified. A missing file gives you no reason to change `true` to `false`.

For a claim about a success rate, you would also need to know [which runs the study included](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-study-v1/valid/reference.json).
Try [counting paired cases](study.md#read-a-set-of-paired-results).
