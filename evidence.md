# Trace a result

Use five small JSON examples to answer one question. **What supports the value `true`?**
You need only a browser. These are contract fixtures, or example records for testing tools.
They illustrate a chain of references, without establishing an experimental finding.

## Follow the references backwards

Open the files in order. Search for the identifiers in the right column.

| Record | What to find |
| --- | --- |
| [Study](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-study-v1/valid/reference.json) | Find the baseline member and the run it includes. |
| [Run](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-run-v1/valid/reference.json) | Locate `run-techvault-001` and its recorded measures. |
| [Derived measure](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-derived-measure-v1/valid/reference.json) | Find `measure-techvault-foothold-001`. Read its Boolean value and input reference. |
| [Evidence](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-evidence-record-v1/valid/reference.json) | Match `evidence-techvault-network-trace-001` and inspect the origin of the observation. |
| [Capture specification](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/experiment-core/experiment-capture-spec-v1/valid/reference.json) | Find `network-trace`. What did the study ask the apparatus to collect? |

## Test the conclusion

Cover the evidence row. Can you still defend the measure?
You can read the stored value. You cannot independently check its basis.
Record the missing observation as unknown. Counting the absence as a failed task changes the result.

Now imagine the backend could never collect that signal. Record the capability as unsupported.
To compare treatments, pick an observation available to both or report the gap alongside the result.

You should now be able to give the run ID, the measure, its input and one reason to withhold judgment.
Use them in a [study handoff](study.md) or inspect the [formal experiment model](https://github.com/OpenRAE/rae/blob/main/specs/formal/experiment-core/README.md).
