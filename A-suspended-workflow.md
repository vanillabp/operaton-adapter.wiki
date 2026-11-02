Operaton can suspend a process instance, in [Cockpit](Cockpit-Tasklist-and-Admin) or through the engine's API. While it is suspended, the engine
refuses every answer to one of its tasks. This page says what your application sees then and what it has to do.

The short version: a call of `completeTask`, `cancelTask`, `completeUserTask` or `cancelUserTask` on a task of a
suspended instance throws `io.vanillabp.spi.process.WorkflowSuspendedException`. Your transaction rolls back and the
task stays open. Catch the exception where your user can be told, and make the same call again once somebody
activated the instance. An answer which was already on its way after your commit waits until the activation and then
goes through. You do not have to do anything for it.

1. [What your call sees](#what-your-call-sees)<br>
   The exception, the calls which throw it and what to do with it.
1. [An answer which was already on its way](#an-answer-which-was-already-on-its-way)<br>
   The outbox entry waits, uses no attempt, and goes through after the activation.
1. [What counts as suspended](#what-counts-as-suspended)<br>
   A called process instance and a suspended process definition.
1. [Coming from Camunda 7](#coming-from-camunda-7)<br>
   The same behaviour, with Operaton's exception.

## What your call sees

| You call | On a task of a suspended instance |
|---|---|
| `completeTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `completeUserTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelUserTask` | throws `WorkflowSuspendedException`, your transaction rolls back |

The exception is part of the VanillaBP SPI, not of the engine. Every adapter of a BPMS which can suspend a workflow
throws the same type, so code which catches it keeps working after a move to another BPMS.

The check costs nothing extra. Your call already asks the engine whether the task exists, see
[Transactional behavior](Transactional-behavior#what-happens-when-you-call-vanillabp). The same query says whether
the task is suspended.

## An answer which was already on its way

VanillaBP answers a task in two steps: the check above runs inside your transaction, and the command to the engine
runs after your commit, through the
[phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).
If somebody suspends the instance between the two, the engine would refuse the command.

So the adapter asks again before it sends the command. If the instance is suspended, the outbox entry waits. It asks
again every 30 seconds, for as long as the instance is suspended, and none of these attempts counts against its
retries. Once the instance is activated, the next attempt goes through. So the answer is at most 30 seconds late
after the activation.

The wait has no time limit. `vanillabp.outbox.wait-for-visibility-at-most` does not block such an entry, even over a
weekend. If the instance is deleted while it is suspended, the wait ends as well: the next attempt finds the task
gone.

Somebody can still suspend the instance in the moment between that question and the command. The engine then throws
its `SuspendedEntityInteractionException`, and the adapter treats it the same way: the entry waits.

## What counts as suspended

The engine decides, and the adapter adds no rule of its own:

- A process instance started by a call activity has an id of its own. It is not suspended with its caller, and its
  tasks can be answered as usual.
- A process definition suspended without `includeProcessInstances(true)` stops new starts and leaves its running
  instances alone. Their tasks can be answered.

## Coming from Camunda 7

The Camunda 7 adapter behaves the same way. Only the engine's exception has another package:
`org.operaton.bpm.engine.SuspendedEntityInteractionException` instead of
`org.camunda.bpm.engine.SuspendedEntityInteractionException`. Code which catches `WorkflowSuspendedException` needs
no change when it moves to Operaton.
