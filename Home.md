## VanillaBP adapter for Operaton

This wiki describes the Operaton adapter of VanillaBP 2.0, the current major version. There is no
version of this adapter for VanillaBP 1.

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to
[Operaton](https://operaton.org), the **embedded** workflow engine. Operaton is the open source successor of
Camunda 7: same API, same database tables, new package names. This adapter is the
[Camunda 7 adapter](https://github.com/vanillabp/camunda7-adapter/wiki) with Operaton as the
engine, so most of what this wiki says holds for both. The engine runs inside your application's JVM
and uses your application's database. The adapter calls your code for a task inside the engine's own transaction,
unless you give the engine a datasource of its own. Operations which move a workflow forward run right after your
transaction has committed. So they can be repeated when they lose a conflict with a concurrent change. See
[Transactional behavior](Transactional-behavior).

The **[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)** describes everything which
is not special to Operaton: workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS migration,
and the setup on Spring Boot and Quarkus. Read it first. This wiki only adds what a user of THIS adapter has to
know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and the smallest configuration which runs.
1. [Transactional behavior](Transactional-behavior)<br>
   Which operations run after your transaction committed, and what still answers inside it.
1. [Configuration](Configuration)<br>
   The adapter's keys, what your BPMN model has to look like and what reaches the engine.
1. [What becomes of a shared value](What-becomes-of-a-shared-value)<br>
   What this engine stores as itself, the serialization format the rest needs, and what it costs to configure none.
1. [Cockpit, Tasklist and Admin](Cockpit-Tasklist-and-Admin)<br>
   Operaton's web applications at `/operaton`, on Spring Boot.
1. [A suspended workflow](A-suspended-workflow)<br>
   What your call and the outbox do while a process instance is suspended.
1. [Deviations](Deviations)<br>
   Where this adapter does not deliver what VanillaBP promises.
1. [What the adapter changes in the BPMN it deploys](#what-the-adapter-changes-in-the-bpmn-it-deploys)<br>
   The listeners, the rewritten identifiers, the transaction boundaries and the business key a call activity passes on.
1. [Both BPMN namespaces work](#both-bpmn-namespaces-work)<br>
   Models drawn with the Operaton Modeler, models written for Camunda 7, and models which mix them.
1. [Migrating from Camunda 7](#migrating-from-camunda-7)<br>
   Both engines side by side in one application, or one database switched over.
1. [Supported Operaton version](#supported-operaton-version)<br>
   Which Operaton this adapter pins, and why your application must not change the minor.
1. [Extending the adapter](Extending-the-adapter)<br>
   For an extension running inside the engine: where its hooks go and what the adapter answers.

**Coming from VanillaBP 1 on Camunda 7?** There was no Operaton adapter in version 1. Move to the Camunda 7 adapter
of version 2 first, see
[Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1),
then to Operaton as described [below](#migrating-from-camunda-7).

## Getting started

Import the BOM of your platform (Spring Boot or Quarkus) first and then `io.vanillabp:vanillabp-bom`, as
[Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first) in the VanillaBP wiki explains.
The adapter is not part of that BOM, so its dependency below keeps a version of its own.

### Spring Boot

You need one dependency. It brings the platform-neutral core of the adapter and the VanillaBP Spring Boot
integration with it:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>operaton-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
</dependency>
```

### Quarkus

VanillaBP and the adapter are both Quarkus extensions, so you add both of them:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0</version>
</dependency>
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>operaton-adapter-quarkus</artifactId>
  <version>2.0.0</version>
</dependency>
```

On Quarkus the adapter runs in JVM mode and without Operaton's web applications, see [Deviations](Deviations).

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `operaton`. If Operaton is the only BPMS of your application,
**adding the dependency is all the configuration you need**. You set no `vanillabp.*` property at all. VanillaBP
finds the adapter on the classpath, and its id is the type `operaton`. It finds your workflow modules by their
descriptors. It reads their BPMN from the
[usual location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/operaton`.

The engine uses the application's datasource, so you do not have to point it at a database either. The exception is
an application with SEVERAL datasources, see [Configuration](Configuration#choosing-the-datasource).

Anything else you may want to configure goes into the adapter's own section:

```yaml
vanillabp:
  adapters:
    operaton:
      history-time-to-live: P30D
```

Give the adapter instance a **custom id** when the id should not be the type, for example to run two Operaton
engines side by side. Then you have to set the type and the priority list:

```yaml
vanillabp:
  prioritized-adapters:
    - c7
  adapters:
    c7:
      type: operaton
```

That is all. The adapter builds the embedded engine on the application's `DataSource` and transaction manager. It
creates the engine's schema at boot and deploys the BPMN files of every workflow module. All other keys are optional.
The [Configuration](Configuration) page describes them.

The application must have a `DataSource` and a transaction manager, because an Operaton application always needs a
database.

## What the adapter changes in the BPMN it deploys

The engine does not get the BPMN files exactly as you wrote them. The adapter prepares them while it deploys them.
None of this changes the model in your repository. [(why)](https://github.com/vanillabp/camunda7-adapter/blob/main/DECISIONS.md#5-the-adapter-changes-the-bpmn-it-deploys-and-only-in-ways-the-models-author-can-predict)

- **Listeners** are added where VanillaBP needs to hear from the engine: the lifecycle of a task, every start event of
  a process, and the end of a workflow. A called process, declared in `secondaryBpmnProcesses`, gets no end listener.
  The listener on its start event only passes the caller's name on. A called process is a step of its caller's
  workflow, so its start and its end are not reported.
- **Identifiers are rewritten** when name-clash avoidance is set to `use-prefix`. This covers process ids and the
  names of messages, signals, errors and escalations. It covers the `calledElement` of a call activity, so that it
  still points at the renamed process. And it covers decision ids together with the `decisionRef` of a business rule
  task, so that the task still finds the renamed decision, also where the `decisionRef` is an expression (see
  [Configuration](Configuration)).
  [(why)](https://github.com/vanillabp/camunda7-adapter/blob/main/DECISIONS.md#33-a-decision-named-by-an-expression-gets-the-prefix-in-front-of-the-expression)
- **Transaction boundaries are set** while the engine parses the model, so the deployed XML does not show them.
  Service, send, business rule and script tasks get `asyncBefore` and `asyncAfter`. So each of them runs in a job and
  a transaction of its own. User tasks and receive tasks get `asyncAfter` only, and the `asyncBefore` of a user task
  is switched off. If you set one of these flags yourself on such an element, the adapter replaces it. The engine
  ignores the flags on a compensation handler. So all handlers of one compensation run in one transaction, and the
  deployment warns about it.
  [(why)](https://github.com/vanillabp/camunda7-adapter/blob/main/DECISIONS.md#35-a-compensation-runs-in-one-transaction-and-the-deployment-says-so)
- **A call activity passes the business key** on to the called process, where both processes work on the same
  [workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates). Operaton
  does not do that on its own. This adapter keeps the aggregate's id in the business key. Without it, the first task
  of the called process cannot find the aggregate. A call activity which names its process by an expression gets
  nothing written onto it, because the model does not say which process will be called. Instead, the adapter asks
  about the called process while it runs. So the caller's name still reaches it where both work on one aggregate
  (see decision 32). A called process with an aggregate of its own keeps its own identity. A
  `camunda:in businessKey` you modelled yourself always wins.
- **A call activity says whether it continues the caller's business case.** The adapter writes this as a
  `camunda:property` named `vanillabp:sameWorkflowAggregate`, wherever it passes the business key on. This property
  tells a running workflow how far the multi-instance context of a caller reaches, see
  [The iteration a called process runs in](Configuration#the-iteration-a-called-process-runs-in).

All of this, and the transaction boundaries of [Transactional behavior](Transactional-behavior), applies to a process
which one of your `@WorkflowService` classes claims. A process may also just sit in your file, marked with
`vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.implemented-externally: true`. Such a process is deployed as
you modelled it, except for the renamed identifiers of `use-prefix`. A process somebody else deployed into the same
engine is not changed at all, and neither are its `asyncBefore` and `asyncAfter`
([a process nobody claims](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves)).

## Both BPMN namespaces work

Operaton has a BPMN namespace of its own, `http://operaton.org/schema/1.0/bpmn`, and the Operaton Modeler writes
`operaton:` attributes. A model written for Camunda 7 uses `camunda:`, and Operaton reads that, too. Keep your
models as they are. A new model may use either namespace, and one model may even mix them: one task with
`camunda:expression`, the next with `operaton:delegateExpression`.

Where this wiki shows `camunda:expression`, `camunda:formKey` and so on, `operaton:expression` and
`operaton:formKey` work just the same. The messages of the adapter name the `camunda:` attribute, too.

The adapter adds a few elements to your model while it deploys it, for example the `in` element which passes the
business key to a called process. It writes them in the namespace your model already uses at that place. This
matters: the engine ignores your `camunda:in` mappings as soon as one `operaton:in` sits next to them.
[(why)](https://github.com/vanillabp/operaton-adapter/blob/main/DECISIONS.md#2-both-namespaces-are-read-and-a-new-extension-element-goes-into-the-namespace-of-its-siblings)

## Migrating from Camunda 7

Your BPMN models, your workflow services and your configuration keys stay as they are. Two ways lead from the
Camunda 7 adapter to this one.

**Side by side.** Both adapters run in one application, each with an engine of its own. Workflows which run on
Camunda 7 finish there, and new workflows start on Operaton. This is VanillaBP's
[BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration):

```yaml
vanillabp:
  prioritized-adapters:
    - op
    - c7
  adapters:
    op:
      type: operaton
      data-source-name: operatonDataSource
    c7:
      type: camunda7
```

The two engines must not share their tables. Give one of them a datasource of its own (`data-source-name`) or a
`table-prefix`. Otherwise the start stops and says so.

Every application which runs both engines needs the next step, even one without **decision tables**. Camunda 7.24
and Operaton 2.2 both bring the FEEL engine library, in two versions which cannot share a classpath. Without the
step, the Camunda 7 engine does not start. Exclude `org.camunda.feel:feel-engine` from the Camunda 7
adapter, and let the Camunda 7 engine use its older FEEL implementation with a `Camunda7EngineCustomizer` which
calls `setDmnFeelEnableLegacyBehavior(true)`. That implementation understands comparisons, ranges and lists of
values. The
[README](https://github.com/vanillabp/operaton-adapter#side-by-side)
shows both steps.
[(why)](https://github.com/vanillabp/operaton-adapter/blob/main/DECISIONS.md#8-next-to-operaton-22-the-camunda-7-engine-evaluates-decisions-without-the-scala-feel-engine)

**In place.** Operaton runs on the tables of Camunda 7.24 as they are. Stop the application, replace the
dependency of the Camunda 7 adapter by the one of this adapter, change the `type` of your adapter id from
`camunda7` to `operaton`, and start again. Keep the adapter id, `data-source-name` and `table-prefix`. Replace the
Camunda class names in your configuration, for example the plugin class
`org.camunda.spin.plugin.impl.SpinProcessEnginePlugin` by `org.operaton.spin.plugin.impl.SpinProcessEnginePlugin`.

The first start deploys nothing new. Both adapters mark a deployment the same way, so the engine finds the
deployments of the Camunda 7 adapter unchanged. Running workflows go on and finish there. The adapter knows the
old deployments as its own.
[(why)](https://github.com/vanillabp/operaton-adapter/blob/main/DECISIONS.md#6-a-deployment-of-the-camunda-7-adapter-counts-as-one-of-this-adapters-own)
Operaton 2.2 also writes the schema version 7.25 into its schema log, which is one row and no change of a table.
With `database-schema-update: false`, run Operaton's script for the step from 7.24 to 7.25 before the first start.

## Supported Operaton version

| Adapter version | Operaton version it was built and tested with |
|-----------------|-----------------------------------------------|
| 2.0             | 2.2                                           |

The adapter pins one Operaton minor and follows the newest one. Operaton releases a minor every April and October
and fixes only the newest minor. The engine runs inside your application, so you get an engine fix by updating
the adapter.

**Do not set another Operaton minor in your application.** The adapter uses engine classes which Operaton may
change in any minor. A patch release of the same minor is fine.
[(why)](https://github.com/vanillabp/operaton-adapter/blob/main/DECISIONS.md#4-one-operaton-minor-is-pinned-and-the-adapter-follows-the-newest-one)

Operaton 2.x needs Spring Boot 4, like VanillaBP 2. The Operaton 1.x line, for Spring Boot 3, is not supported.
