# Rep Tools

Catalog of five focused customer-support tools for review collection, reporting, ticket operations, and evidence review. Each app has its own repository, deployment, and development history.

## Tools

| Tool | Purpose | Status | Demo |
| --- | --- | --- | --- |
| [RepSuite](https://github.com/robertbradley-oss/RepSuite) | Launcher and front door for the Rep tools. | MVP launcher | [Open](https://repsuite.vercel.app) |
| [RepStack](https://github.com/robertbradley-oss/RepStack) | Collects review cards and tracks pay periods, promises, missing information, and bonus estimates. | Active internal tool | [Open](https://rep-stack-gilt.vercel.app) |
| [RepReport](https://github.com/robertbradley-oss/RepReport) | Turns collected review notes into consistent, report-ready output. | Active internal tool | [Open](https://repreport-beige.vercel.app) |
| [RepOS](https://github.com/robertbradley-oss/RepOS) | Explores cleaner ticket workflows, customer context, routing, and support-team visibility. | Active prototype | [Open](https://repos-robbybradley-oss-projects.vercel.app) |
| [RepGuard](https://github.com/robertbradley-oss/RepGuard) | Organizes support cases, uploaded evidence, and review signals for careful manual review. | Active prototype | [Open](https://claimguard-taupe.vercel.app) |

## How they fit

```mermaid
flowchart LR
    Suite["RepSuite<br/>Launcher"] -. opens .-> Stack["RepStack<br/>Review collection"]
    Suite -. opens .-> Report["RepReport<br/>Report preparation"]
    Suite -. opens .-> OS["RepOS<br/>Ticket operations"]
    Suite -. opens .-> Guard["RepGuard<br/>Evidence review"]
    Stack -->|"review-ready data"| Report
```

RepSuite is the shared front door. RepStack and RepReport cover collection through report preparation. RepOS and RepGuard cover ticket operations and evidence review. Each app is maintained in its own repository; the diagram does not imply automatic integrations.

## License

MIT. See [LICENSE](LICENSE).
