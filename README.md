# Rep Tools

Focused customer-support workflow tools for review collection, reporting, ticket operations, and evidence review.

Rep Tools is the catalog for Robert Bradley's Rep projects. Each application remains independently maintained in its own repository, with its own deployment and development history.

## The Toolset

| Tool | Purpose | Status | Links |
| --- | --- | --- | --- |
| **RepSuite** | A polished launcher and front door for the Rep ecosystem. | MVP launcher | [Repository](https://github.com/robertbradley-oss/RepSuite) · [Live demo](https://repsuite.vercel.app) |
| **RepStack** | Collects review cards and tracks pay periods, promises, missing information, and bonus estimates. | Active internal tool | [Repository](https://github.com/robertbradley-oss/RepStack) · [Live demo](https://rep-stack-gilt.vercel.app) |
| **RepReport** | Turns collected review notes into consistent, report-ready output. | Active internal tool | [Repository](https://github.com/robertbradley-oss/RepReport) · [Live demo](https://repreport-beige.vercel.app) |
| **RepOS** | Explores cleaner ticket workflows, customer context, routing, and support-team visibility. | Active prototype | [Repository](https://github.com/robertbradley-oss/RepOS) · [Live demo](https://repos-robbybradley-oss-projects.vercel.app) |
| **RepGuard** | Organizes support cases, uploaded evidence, and review signals for careful manual review. | Active prototype | [Repository](https://github.com/robertbradley-oss/RepGuard) · [Live demo](https://claimguard-taupe.vercel.app) |

## How They Fit

```mermaid
flowchart LR
    Suite["RepSuite<br/>Launcher"] -. opens .-> Stack["RepStack<br/>Review collection"]
    Suite -. opens .-> Report["RepReport<br/>Report preparation"]
    Suite -. opens .-> OS["RepOS<br/>Ticket operations"]
    Suite -. opens .-> Guard["RepGuard<br/>Evidence review"]
    Stack -->|"review-ready data"| Report
```

RepSuite is the shared front door. RepStack and RepReport form a practical collection-to-reporting workflow. RepOS and RepGuard explore adjacent support operations and evidence-review needs.

The projects are presented as a family, but they are not a monorepo and do not imply automatic integrations between applications.

## Shared Principles

- Start with a real support workflow.
- Keep each tool focused and understandable.
- Make prototype status and limitations visible.
- Support human judgment instead of hiding it.
- Maintain each application independently.

## Repository Scope

This repository contains the catalog only. It does not duplicate application source, shared backlogs, or archived planning material. Product-specific development belongs in the individual repositories linked above.

## License

MIT. See [LICENSE](LICENSE).
