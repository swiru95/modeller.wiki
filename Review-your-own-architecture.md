A review is a folder with a `review.json` in it. Put private ones under `reviews/private/`, which git
ignores.

## A small example

Run **Threat Model: Create a Review…** for a starting file. It asks whether the system is private, and puts a private
one in `reviews/private/`. To write an architecture document and have a model draft the system from it, see the
[examples](https://github.com/swiru95/modeller/tree/main/examples). To write the file by hand, save this as
`reviews/my-app/review.json`.

```json
{
  "schema_version": "0.1.0",
  "review": {"id": "my-app", "name": "My web app", "private": false},
  "objectives": {"business_purpose": "Customers manage their orders."},
  "boundaries": [
    {"id": "internet", "type": "internet", "name": "Internet"},
    {"id": "aws", "type": "account", "name": "AWS account", "service": "aws:account"}
  ],
  "elements": [
    {"id": "customer", "class": "actor", "name": "Customer", "boundary": "internet"},
    {"id": "api", "class": "compute", "name": "Orders API", "boundary": "aws"},
    {"id": "db", "class": "data_store", "name": "Orders database", "boundary": "aws",
     "component_types": ["relational_db"], "service": "aws:rds"}
  ],
  "data_assets": [{"id": "orders", "name": "Customer orders"}],
  "flows": [
    {"id": "f-customer-api", "source": "customer", "target": "api", "label": "HTTPS",
     "data": ["orders"], "data_direction": "both",
     "facts": {"encryption_in_transit": {"value": "tls", "source": "user"}}},
    {"id": "f-api-db", "source": "api", "target": "db", "data": ["orders"], "data_direction": "both"}
  ],
  "relations": [{"type": "stores", "source": "db", "target": "orders"}]
}
```

It gives a few dozen threats and questions to start from.

## The parts

| Part | Holds |
|---|---|
| `objectives` | `business_purpose`, and optionally `criticality`, `threat_actors` (`external`, `insider`, `supplier`), `multi_tenant`, `processes`, `compliance` |
| `boundaries` | Trust zones, nested with `parent` |
| `elements` | Things: each has a `class` and sits in one `boundary` |
| `data_assets` | Kinds of data |
| `flows` | Connections, pointing from whoever starts the request |
| `relations` | `stores`, `processes`, `protected_by`, `logs_to`, `manages`, `authenticates_as` and others |

**Element classes:** `actor`, `identity`, `process`, `compute`, `data_store`, `integration`,
`network`, `security_service`, `external_system`.

**Boundary types:** `internet`, `partner`, `corporate`, `tenant`, `account`, `vpc`, `subnet`,
`cluster`, `namespace`, `managed_services`, `site`.

## Fields that switch rules on

| Field | Value | Effect |
|---|---|---|
| `component_types` | `container_platform` | Kubernetes rules for the workload |
| `component_types` | `load_balancer` | Firewall, TLS policy and access log rules |
| `component_types` | `private_endpoint` | Endpoint policy rule |
| `component_types` | `logging_monitoring` | Log access and log protection rules |
| `component_types` | `secrets_keys`, `identity` | Key access and multi-factor rules on a security service |
| `component_types` | `vpn`, `firewall` | Tunnel authentication and rule set rules on a network element |
| `component_types` | `k8s_service`, `private_endpoint`, `nat` | Traffic passes through: one connection, one encryption threat |
| `component_types` | `ci_cd`, `dns` | Answers the pipeline and DNS questions |
| `service` | `aws:rds`, `aws:sqs`, `aws:eks`, `aws:alb`, `aws:ec2`, `aws:account` | Links to AWS Security Hub controls |

`network` elements pass requests through: authentication is asked once, at the element behind them.
One that nothing calls is treated as an entry point with an unknown caller.

A subnet fact `internet_route` of `yes` exposes what is inside it, unless the element's
`network_restriction` is `callers_only`. Leaving an element out (`"in_scope": false`) or marking a fact
`not_applicable` needs a `reason`.

## Facts

```json
{"value": "tls", "source": "document", "evidence": {"file": "design.pdf", "page": 3, "quote": "HTTPS"}}
```

`source` is `user`, `document`, `parsed` or `ai_extracted`. Facts marked `document`, `parsed` or
`ai_extracted` need evidence, and until you confirm them they can raise a risk but not lower it.
Only `categories` takes a list. A `service` is written `provider:name`. The allowed values for each property are in
`framework/catalog/properties.json`, and the full format in `framework/schema/review.schema.json`.

## Check it

    data-schema/.venv/bin/python framework/tm.py validate reviews/my-app
