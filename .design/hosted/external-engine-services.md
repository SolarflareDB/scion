# External Engine Services for Scion Agents

**Status:** Draft proposal for review; no implementation or new CLI is included.
**Updated:** 2026-12-09
**Baseline:** `b0d3b104a26d7b4ed7fc3d79fdf6fbdae3fac7eb`

## 1. Problem and scope

An agent may need a stateful application outside its container: a game engine,
renderer, simulator, CAD application, or hardware test service. Such applications
may require a GPU, a desktop session, a different operating system, or exclusive
access to a project. Registering compute with Scion does not establish access to
those applications or make their state recoverable.

This proposal defines a reusable integration boundary. Scion continues to manage
agent identity and lifecycle. An external engine service owns application state,
and a deployment-owned adapter connects the agent's tools to that service.
Aether is one motivating example, not a new built-in Scion runtime or policy.

The first implementation should use existing Templates, Harness-configs,
Profiles, Skills, environment configuration, and Secret delivery. Any missing
generic Scion mechanism requires a separate design decision and implementation.
No engine registry, scheduler, Windows Runtime Broker, or new configuration key
is introduced by this document.

## 2. Existing behavior to preserve

- The Hub owns identity, project registration, authorization, agent state, and
  dispatch. A Runtime Broker provisions workspaces and executes container
  operations through a Runtime. See the [Glossary](../../GLOSSARY.md).
- Workstation mode is a Combo server on loopback. A controller reached from other
  machines uses Hosted mode, even when all machines are in one building.
- Standalone Runtime Brokers establish outbound persistent WebSocket control
  channels to the Hub. This channel carries Scion lifecycle operations and
  terminal traffic; it is not automatically an MCP or application RPC route.
- Runtime Broker registration and authorization to provide a project are
  separate operations. Engine-service authorization is an additional boundary.
- Agent placement uses an explicit Runtime Broker or the documented default
  selection cascade. Scion does not balance load across Runtime Brokers.
  `maxAgents` limits concurrency; it does not choose a GPU machine.
- Workspaces follow the project's workspace sharing mode. Container isolation
  alone does not guarantee an isolated project checkout or engine session.
- The native Windows Scion build is a Hub client. It does not run the server,
  a Runtime Broker, or local container lifecycle commands.

These statements are grounded in the current [multi-machine guide][multi],
[Runtime Broker guide][runtime], [installation guide][install], and
[workspace guide][workspace]. Older design documents may describe retired modes.

## 3. Roles and machine placement

The reference deployment has a controller, one or more Linux execution hosts,
and an application host. These are logical boundaries; compatible roles may
share a machine. Their combination is a deployment choice, not a Scion feature.

| Role | Owns | Does not acquire through this proposal |
| --- | --- | --- |
| Hub | Scion identity, project policy, agent state and dispatch | Engine session state or application mutations |
| Runtime Broker | Agent provisioning and Runtime lifecycle | A general remote application scheduler |
| Agent and Harness | Reasoning and permitted tool requests | Authority over every engine project |
| External workflow controller | Task attempts, placement choices, deadlines and result acceptance | Hub authority outside its granted scope |
| Engine service and adapter | Application process, session isolation, workspace staging and tool execution | Runtime Broker identity or Hub credentials |
| Optional tool gateway | Authenticated tool routing and policy for its supported protocols | Scion lifecycle control or implicit file sharing |

```mermaid
flowchart TD
    subgraph Controller["Controller machine"]
        Workflow["External workflow controller"] -->|"Scion API"| Hub["Scion Hub"]
        Gateway["Optional tool gateway"]
    end
    subgraph Execution["Linux execution host"]
        RuntimeBroker["Runtime Broker"] --> Agent["Agent container"]
    end
    subgraph Application["Application host, Linux or Windows"]
        Adapter["Service adapter"] --> Engine["Engine process and workspace"]
    end
    RuntimeBroker <-->|"Outbound-initiated control channel"| Hub
    Agent -->|"Tool protocol"| Gateway
    Gateway -->|"Authenticated service connection"| Adapter
    Workflow -->|"Attempt and service allocation"| Adapter
    Adapter -->|"Evidence publication"| Evidence["Durable result storage"]
```

The diagram is a proposed integration, not a deployed topology. A one-machine
pilot can use Workstation mode and local engine processes. A multi-machine lab
can use Single-node hosted on the controller and Node-Bound Brokers on Linux.
The Windows application host runs its engine service independently; it is not
represented as a native Windows Runtime Broker. A WSL arrangement would require
its own qualification rather than being assumed equivalent to native Windows.

A workflow controller such as Temporal may coordinate attempts outside Scion.
Model traffic may also traverse a gateway, but model routing, tool routing, and
Scion dispatch remain separate operations with separate authorization.

## 4. Explicit placement and service allocation

The deployment maintains a small inventory of qualified application services.
An entry describes the service identity, endpoint and transport, engine version,
operating system, required hardware, supported operations, workspace staging
method, and maximum concurrent sessions. Credentials are referenced, not stored
in this inventory. This is an external deployment record, not a proposed Scion
settings schema or a claim that those fields already exist in the Hub API.

Capability labels such as `os=windows`, `gpu=required`, or `engine=aether` may help
an operator choose a service. They are descriptive metadata in that inventory;
they neither grant access nor make Scion perform automatic capability matching.
The controller explicitly chooses both the Runtime Broker for the agent and the
engine service for the attempt. These choices can identify different machines.

Before launch, the controller confirms that the Runtime Broker provides the
Scion project and that the engine service permits the corresponding application
project. It checks the actual agent-to-service network path, service health,
engine version, and available session capacity. A healthy Runtime Broker does
not prove that an external GPU, desktop session, or application is available.

The adapter grants a bounded session allocation for one attempt. A service with
one mutable world admits one writer at a time. Concurrent writers require
separate engine processes and separate writable project roots, or a verified
application-level concurrency mechanism. A Scion agent quota is not an engine
session quota.

## 5. Tool transport and authorization

The deployment selects a transport that both the Harness and the service
actually support. A local MCP stdio service requires a process launcher near
the engine. A remotely exposed MCP service requires a compatible network MCP
transport and authenticated endpoint. An application's custom HTTP API requires
an adapter; JSON over HTTP alone does not establish MCP compatibility.

An optional gateway may implement that adapter or route to it. The Scion control
channel is not repurposed for arbitrary application traffic. Existing Port
Forwarding or Conduit features must be evaluated under their own documented
protocol and authentication constraints before being used in a deployment.

The service receives an identity scoped to the application project, attempt,
permitted operations, and expiry. Hub tokens and Runtime Broker credentials
must not be reused as general engine-service credentials. Secret delivery can
provide a deployment-selected credential to an agent without granting that
agent permission to administer the engine host.

The adapter checks authorization on every operation, including reads, session
creation, file staging, mutations, and evidence retrieval. A tool list or a
capability label is discovery information, not an access-control decision.
The service owner chooses the allowed operation set; engine-specific commands
and application permission rules remain outside Scion core.

## 6. Workspace staging and evidence

A Linux agent path and a Windows application path do not refer to the same
files merely because they belong to the same Scion project. The adapter stages
an explicit input version into a service-owned project root before opening it.
Inputs include an immutable source revision, required assets and dependencies,
and a manifest of any uncommitted changes accepted by the workflow controller.

Choose and qualify one transfer method per deployment: a fresh checkout plus
content-addressed assets, an authenticated archive transfer, or explicitly
configured shared storage. Local Shared directories do not span Runtime Brokers
automatically. A service resolves logical project identifiers to allowed roots;
callers do not supply unrestricted host filesystem paths.

For each attempt, retain the Scion project and agent IDs, Scion Run ID when
available, external attempt ID, service/session identity, input revision and
manifest hash, engine version, operation log, and output manifest. Scion Run ID
identifies an agent run; it is not substituted for an engine session identifier.

Screenshots, render outputs, test results, and logs are evidence files until
published to durable storage. A returned local pathname is not a durable result.
The workflow controller verifies retrieval and content hashes before accepting
completion, and records storage retention separately. Scion Artifact publication
is optional and subject to the existing `hub.artifacts` experiment and policy.

## 7. Failure and recovery contract

| Event | Required integration behavior |
| --- | --- |
| Service unreachable before launch | Fail or wait within the attempt deadline; do not claim engine readiness from a Runtime Broker heartbeat. |
| Tool request times out | Record an unknown outcome; query operation state before repeating a mutation. |
| Duplicate request | Use an operation key and service-side result record, or explicitly reject replay when the engine cannot deduplicate. |
| Agent is stopped or deleted | The controller also cancels its external allocation; Scion lifecycle actions do not imply engine cleanup. |
| Allocation expires or controller restarts | Fence the prior writer, reconcile the session, and require a fresh allocation before further mutations. |
| Engine crashes | Preserve diagnostic evidence; restart only under the engine's documented recovery policy. |
| Output upload fails | Keep the attempt incomplete until evidence is retrievable or the deadline fails. |

Read-only operations may be retried when their semantics permit it. Mutations
must not be blindly replayed after an ambiguous response. Engine undo, snapshots,
and application hashes can support recovery, but none is assumed to be a durable
transaction or to restore external side effects. Cancellation, process exit,
workspace cleanup, and evidence retention are separate acknowledgments.

## 8. Qualification and implementation boundary

The first qualification should use one agent, an explicit Runtime Broker, one
engine session, and an isolated input project. It should demonstrate:

1. Correct project authorization and rejection of a different project's input.
2. Tool discovery and one real read, mutation, and evidence-producing operation.
3. The exact staged input version and retrievable evidence with recorded hashes.
4. A timeout with an unknown mutation outcome, duplicate delivery, and cancellation.
5. Cleanup after agent exit, expired allocation, engine restart, and controller restart.
6. A rejected competing writer, then independent operation in isolated sessions.

For Aether, separately qualify its Windows service process, current MCP/custom
HTTP transport, GPU and desktop requirements, session ownership, tool permission
enforcement, and supported evidence outputs. Do not infer these from Scion's
Windows client support or from an engine's inventory of tool names.

Reusable gaps should be demonstrated with another application, such as a
renderer or simulator, before proposing new Scion APIs. Maintainer review should
decide whether a gap belongs in Scion, a Harness-config, a Skill, the external
controller, or the service adapter. User-facing Scion features require their own
experiment and implementation review under [AGENTS.md](../../AGENTS.md).

## 9. Review questions

- Is an external service inventory sufficient, or is a generic Scion resource
  needed after two integrations demonstrate the same discovery problem?
- Which existing Secret delivery and project authorization mechanisms are
  sufficient for the adapter identity, and which checks remain service-owned?
- Can lifecycle reconciliation remain entirely in the external controller?
- What isolation and evidence requirements should be common across applications,
  while keeping engine-specific behavior outside the Hub and Runtime Broker?

[multi]: ../../docs-site/src/content/docs/hosted/ha/multi-broker.md
[runtime]: ../../docs-site/src/content/docs/hosted/ha/runtime-broker.md
[install]: ../../docs-site/src/content/docs/getting-started/install.md
[workspace]: ../../docs-site/src/content/docs/local/workspace.md
