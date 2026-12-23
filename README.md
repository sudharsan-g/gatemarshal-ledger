# GateMarshal business rule ledger

Written only by the GateMarshal app, through normal commits. Do not edit by hand:
every change here should trace back to a pull request, a story and an approver.

```
services/<service>.md                one node per service: baseline, current rules, accepted drifts, story history
stories/<year>/<sprint>/<STORY>.md   one node per merged story: rules, plan summary, drift results, release note
rules/<rule-name>.md                 one node per business rule: current value, where it lives in code, full timeline
ledger.json                          index of all nodes, read by the dashboard
```

Links between nodes use `[[name]]`; the dashboard draws them as the graph.
Node templates arrive in task T10.
