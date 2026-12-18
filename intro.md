# OpenRAE in two minutes

A library asks two teams to measure how quickly an AI agent can restore its online catalog after an outage.
One team reports three minutes. The other reports eight. Did one team really see a faster recovery?

Both teams send you the same log.

## A five-minute difference

| Time | What happened |
| --- | --- |
| 09:00 | The catalog stopped answering requests. |
| 09:03 | The server restarted. |
| 09:08 | A reader searched for a book and got the correct result. |

**The teams stopped their clocks at different events.** One measured how long it took the server to restart.
The other measured how long readers had to wait to find a book.

For the next trial, the library sets a specific objective. A reader must be able to find a particular book within ten minutes.

OpenRAE is an open-source toolkit for describing and running exercises. You can put the starting conditions and the objective in a **scenario** file.
Another team can use it to set up the same exercise and measure recovery the same way.

## What goes in the file

OpenRAE’s **Scenario Definition Language (SDL)** lets you write the scenario in a text file.
Here is the part that describes the catalog server.

```yaml
nodes:
  catalog:
    type: compute
    resources:
      cpu: 1
      ram: 2 GiB
```

A colleague reading this knows how much memory to request. They still need to know what data to load and which search should work.
For a recovery study, specify the same starting data, task and expected search result for both teams.
Record when the test began and when that search first succeeded.

## What you need to run it

If you already deploy servers from configuration files, you can keep that process.
Use SDL when you also need to share the exercise that takes place on those servers.
An [environment pack](pack.md) keeps the scenario with its instructions and supporting files.

A [cyber range](ranges.md) provides the running lab. Use LilRAE on a dedicated host or BigRAE in a shared workspace.
You can read, change and check the file before you arrange either.

[Try the library example](scenario.md){ .md-button .md-button--primary }
[See how a score can change](lineage.md#why-the-scenario-and-the-score-are-separate){ .md-button }
