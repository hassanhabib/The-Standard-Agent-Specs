# The Standard for Agents — Specification
**Version 1.24**

A **normative, language-neutral** blueprint for building a Tri-Nature agent framework
in any language (JavaScript, .NET, Go, Rust, Python, …). The reference implementation
is `Standard.Agents` (C#). The rationale and philosophy live in the companion theory,
*The Tri-Nature of Agent* (`THE-TRI-NATURE-OF-AGENT.md`); this document is the buildable
contract.

Version 1.0 settled it. Everything below has been built at least once and certified against the
conformance vectors, so nothing here is a shape nobody has tried. The test of this document is not
whether it reads well: it is whether someone who has never seen the reference implementation can
build one that passes the same vectors. Where a requirement was reachable only by a mechanism the
text left unsaid, that mechanism is now said — §4.11's run continuity is the clearest example, and
it was found by building the thing rather than by rereading the prose.

**Version 1.1** closes the first gap found by that test being applied in the other direction —
not "can someone else build this?" but "does the reference implementation actually do what this
says?" It did not. §4.10's budget was enforced only where a provider volunteered its usage
numbers, which is to say not on the text protocol at all, and the document permitted that by
saying nothing about the case where there is none. A specification that is silent where an
implementer will guess has not settled the question; it has moved it. §3.4 and §4.10 now say it
outright, and the conformance vectors can express it, which they previously could not.

**Version 1.2** closes the same kind of gap in §4.9, found the same way. Run-once was correctly
specified and its *boundary* was never stated, so an implementer reading it would reasonably
conclude the guarantee is broader than it is. It is scoped to a run: a redelivered trigger starts a
new run, derives a new key, and performs the effect again. That is the correct behaviour — an agent
must be able to make a second payment when asked — but a caller who has not been told will discover
it as a duplicate transaction rather than as a design decision. The boundary is now written down,
along with the obligation it places on the caller. Nothing about the mechanism changed.

**Version 1.3** says what permission *is*. §4.9 could name a tool and nothing else, so "may write
files" could not be told from "may write files under /project" — an authorization model able to
describe a banking agent and not a file-touching one, which is most of the agents anyone is
building now. The effect now carries the **scope** it is about to touch, supplied by the tool
because only the tool knows what its own arguments mean. Two things follow that were previously
inexpressible: an allow-list can say *where*, and a **mode** can answer for the acts nothing named —
the only case that matters for an agent whose targets cannot be enumerated at composition. And one
`MUST NOT`, because the reference implementation got this wrong and nothing caught it: risk **must
not** be derived from whether an act requires approval, or the middle level is one the
implementation is structurally incapable of reaching.

**Version 1.4** adds two things the reference implementation built and this document had no words
for. §4.8 gains **composition from data**: the same surface the three modes define, offered as a
single structured document, so a platform that can produce JSON can define an agent — with the
one rule that makes it safe, that an entry the surface does not know **must** refuse to compose
with the entry named, because a control the host believes is on and is not is worse than an error.
And §4.12 names **telemetry** as a capability: observation of the loop's own boundaries, under the
same honesty obligations as everything else that reports — the recorded outcome is the truth the
caller was told, never a success the run did not earn.

**Version 1.5** makes plurality normative for integrations. An agent connects to many tools,
many remote tool servers, and many skill sources — and the reference implementation shipped with
one of each behind a surface that looked plural, where a second registration silently replaced
the first. §4.8 now states the rule: registering an integration **adds** it; routing across
several is deterministic and stated; and a capability that deliberately stays singular says why,
because a surface that silently replaces reads as one that accumulates until the day it loses
something. Nothing else changed: the seams already held, which is why plurality arrived as a
composite behind each one.

**Version 1.6** brings the fleet under the same discipline as everything else. Other agents are a
capability, reached the same three ways every capability is (§4.8) — a local folder of composition
documents, an external registry, a host delegate — and a registered agent **materializes as a
tool**, so a handoff is an act and the perimeter that governs acts governs handoffs, with nothing
new to audit, advertise, or cancel. What a handoff shares is a template with a grounded default:
the task, plus the user's actual ask — because "just enough context" is a decision the host must
be able to make, not one the framework makes silently. And a third reply verb, `TRANSFER:` (§6.3),
hands the **whole run** to a specialist whose answer is then delivered verbatim — governed by the
one honesty rule that makes terminal handoffs safe: an ending that is not an answer **must never**
be presented as one.

**Version 1.7** opens the seam an exposed agent was blocked on. An agent is configured once and
asked many times — and until now everything was configured and nothing could be asked. §4.13 names
**per-request inference**: a request may carry its own sampling values, its own response schema,
an opaque provider passthrough, and tools the *caller* executes — under one rule that is the
perimeter restated, **what is established and hard-configured takes precedence, always**, resolved
once at the boundary so no tier below it ever learns that precedence exists. Two consequences are
required because each closes a hole the reference implementation found: exactly one schema
survives and seeds the wire and the validating guardian alike, so a model can never be constrained
to one shape and validated against another; and every key the core writes on the wire is
non-overridable through the passthrough, so an opaque bag cannot add a tool or beat a value
precedence already resolved. Caller-declared tools are vocabulary, never capability — a call
naming one is a terminal answer addressed to the caller, riding the same pending seam a held
approval rides.

**Version 1.8** closes the two gaps the first exposed consumer found in §4.13 — a stateless
OpenAI-compatible endpoint, where the client owns the transcript and there is no session store.
Both were found by building, which is this document's test working as designed. The pending call
now **must** ride the run's outcome as well as the session, carrying the id the model minted —
because an exposer that cannot reach the pending call cannot yield it, and the yield is the whole
mechanism. And the request now carries the **caller-owned transcript** — prior turns and executed
tool exchanges — because a stateless caller re-posts the conversation and a run that cannot
receive it starts from nothing every time; when a session exists it wins, the same precedence
every request field obeys. One ruling is recorded rather than built: parallel caller tool calls
stay one-per-run, a deliberate constraint an implementation may enforce at its decider, and a
named future widening.

**Version 1.9** gives the run a voice. §6.0 gains **narration**: at most one `SAY:` line before
the choice — user-voiced progress prose ("Let me check the web…"), peeled before the first-line
rule so the act still runs, and voiced on a typed channel of its own, distinct from machine-voiced
status and from the unvetted draft. Tools may declare narration templates as a floor for turns
where the model offered none, and the provider-native contract carries the same prose as a field
on the structured result. One rule makes the channel safe, and it is Invariant 5 restated:
narration is user-visible output, so it is **screened by the Gate before it is voiced** — a
refused narration is withheld from every channel, never echoed as a notice, and recorded in the
decision log. The prose never enters the answer, the observations, or the session's history: it
is voiced, then it dies with its turn. An implementation that does not support narration remains
conformant; the `SAY:` line then reads as the reply's first line under the unamended rules —
which is also the honest description of what every implementation did before this section existed.

**Version 1.10** closes the capability seam narration exposed the moment it shipped. The loop's
two doors held every control equally (§7.6) but not every capability: the batched door returned
the structured outcome and discarded the run's events; the streamed door yielded the events and
lost the outcome — so the first production consumer, needing the pending call's model-minted id,
ran batched and watched five narration lines land in one lump with the answer, twenty-seven
seconds in. §4.14 names **the streamed outcome**: an implementation offering both doors **MUST**
offer a streamed run whose enumeration yields every event live and whose completion carries the
same outcome the batched door returns — one run, two readings, and never a choice between the
answer's structure and the run's story. This section is also where the oldest repo-local
invariant becomes normative: concatenating the stream's answer events equals the outcome's
result.

**Version 1.11** separates what an agent carries from what a run is offered. The day live
narration shipped, production showed a greeting running a web search six times — not because
the model needed it, but because the turn was shown it: advertisement was composition-scoped
and turn-blind, so every capability the agent carried reached every run, at token cost that
scales with the catalog and a judgment burden weak deciders fail. §4.15 names **selection**:
per run, a host-supplied selector names the subset of described capabilities the run is
offered — narrowing the offering only, never the perimeter; recorded in the decision log;
identical on every door; ignored entirely when no selector is configured. "Hello" is offered
nothing, and an agent carrying twenty tool servers no longer puts twenty catalogs in front of
a greeting.

**Version 1.12** closes the gap §4.15 left open by design and production found within a day.
Selection governs what a run is *shown*, and a Brain the loop fully mediates can only call
what it was shown — but a Brain is configuration, and configuration can carry side-channel
knowledge of the catalog: a custom brain, a gateway, a model router. The reference deployment
watched exactly that — a routing brain advertised the full catalog to its backend, and a
greeting kept searching the web *after* selection was live. §4.15 now names **enforced
selection**, an opt-in mode under which the offering also binds at the Direction perimeter:
an act naming an advertised tool the run was not offered is denied — told, non-terminal,
recoverable, exactly as a policy denial is. Off by default; caller tools and undescribed
tools keep their treatment; with no selector there is nothing to enforce.

**Version 1.13** closes a seam that neither §4.11 nor §6.2 owned, and which therefore went
uncertified by both. A `Turn` was a prompt and an answer, so the calls a turn made were dropped
the moment the turn was recorded. Each section worked alone; the pair lost the work. Two failures
follow from the one missing field. A session forgets what it already *did*, so an agent is asked
whether to repeat an act while blind to having performed it. And a caller on a stateless protocol
(§4.13) has nowhere to put a finished call but the request's own in-flight exchange list, where the
model is handed it as evidence for the prompt being asked *now* — the reference deployment watched
an editor client report a file edited on every follow-up, because an edit from the first turn was
replayed under the second turn's prompt, and the model reported the evidence it was given. `Turn`
now carries its `exchanges`; §4.11 requires them recorded and recalled with the turn; and §6.2's
attribution rule now spans turns, so a past turn's calls replay *inside* that turn rather than
after the current prompt.

**Version 1.14** makes a run know what it has already done, and say so. Version 1.13 required a
re-proposed act to be replayed within a run with no exception, so a model that edited a file and read
it back was handed the file as it was before the edit; both reference implementations did exactly
that. §4.9 now makes a look at a scope the run has since written to a new act, counted from what the
run performed on every protocol, and says how a replay is told: whole, with a note that it already
ran, and never as a note pointing at an answer the Brain can no longer see. §3.2's `Exchange` records
whether the ledger answered it. §4.10 adds a repetition bound that counts replays only and stops a
run going in circles, and §3.6 gives every stop without an answer a code, so a caller can tell
"cancelled" from "out of budget" from "out of turns" from "going in circles" without reading a
sentence. §6.2 describes trimming a long conversation, which the TypeScript implementation has done
since before this version and which this document never mentioned. And §4.10 says a provider that
did not answer at all is unreachable at an address, not a fault to take to support.

**Version 1.15** says what a run has spent while it is spending it. Every implementation already
counted a run's tokens, reported or estimated, because the budget in §4.10 cannot bound what it
does not count; the count stayed inside the loop, and the only thing a watching person could read
was a clock. A local model that thinks for four minutes and a paid one that spends forty thousand
tokens looked the same until each ended. §4.14.1 puts the count the budget reads on the stream,
after every model call, as a running total marked estimated or reported the way §3.4 already
requires. Nothing about the count changed; it is now said out loud.

**Version 1.16** lets the count move while a call is answered. A usage event arrives when a call
ends, and the first person to watch one found a count standing still for a minute while a model
wrote: the prompt had been spent the moment the call was sent, and the file the model was writing
into a tool call's arguments arrived in pieces nobody counted until the last one. §4.14.1 now
permits **spending events** between sending a call and its usage event: the run's total so far
plus this call's estimate, always marked estimated, a separate kind from the usage event, and
never what the budget bounds. Optional, and invisible to a consumer that reads only usage events.

**Version 1.17** says what a remote tool server is. §4.8 let tools be reached by address and said
nothing about what speaks at that address, so the reference implementation conformed while every
server built with the protocol's own SDKs refused it: it posted plain JSON-RPC, and the servers
require a client that reads event streams, opens a session and carries it. It conformed, and it
could reach almost nothing. §4.8 now says that a built-in remote tool client **MUST** speak the
protocol's published transports, not a private dialect of it, and that a server started as a
process is as much data as one reached by URL. §4.1's `McpBroker` gains the catalog call
(`listTools`) that §4.8's routing already depended on and no interface named.

**Version 1.18** lets an answer say where it came from. §4.1's `KnowledgeBroker` returned passages
and nothing else, so a source had no way to tell the agent which document a passage was cut from or
how well it matched, and an agent that wanted to credit its sources had one option: bake the title
into the passage and hope the model repeated it. Models do not, reliably — a bank's policy bot, a
helpdesk answering from runbooks and a coding agent answering from API references all need the
citation to be a fact, not a request. §3.7 adds `KnowledgeResult` (the passage, its score, its
source); §4.1 adds an optional `SourcedKnowledgeBroker` beside the unchanged one, which is lifted to
an unsourced result so every existing broker keeps working; §3.2's context carries the sources the
run recalled; and §4.2 adds **citation**: opt-in, off by default, appended by the implementation
after the Judge to a run that answered, never to one that did not. It claims what the
implementation can know — that a source was recalled into the run — and nothing more.

**Version 1.19** lets a run be watched by a machine as well as read by a person. The stream's
status events (§4.14) were prose — "gate refused the request", "using tool: calculator" — written
for a person and never for a consumer, so a dashboard, a test harness or a studio that draws the
run had one way to learn what the loop decided: parse the sentence and hope it never changes. The
first studio built on the stream found the gap at once: it could show a gate refusing and could
not show a gate accepting, because an accepted request was never said at all. §4.14.2 adds
**signals**: a closed vocabulary of the loop's decisions — what was recalled, what each guardian
ruled, which tools a turn offered and which it denied, an act starting, completing or waiting for
a person, a budget running out — carried on status events as structured data beside the prose.
Optional, additive, and invisible to a consumer that reads only text.

**Version 1.20** says how a streamed run ends when it cannot answer. An exposer that carries the
stream over a transport (§4.14) has sent its success line with the first event, so when the Brain
then answers 502 there is nothing left to change but how the stream ends, and the reference host
ended it by cutting the connection. The first studio built on the stream could say only "the other
side closed", while the reason sat in a log on another machine, and the log itself said nothing had
answered when something had. §4.14.3 adds the **error event**: the last event of a stream whose run
faulted, carrying the same failure record (§3.6) a batched caller is given, with the most specific
sentence the fault carries. §4.10 now separates a provider that answered with an error from one that
did not answer at all, so the sentence is the right one.

**Version 1.21** names what a generation is when it is neither a call nor an answer. The native
contract (§6.2) read every generation without a tool call as the answer, so a model the provider
stopped at its output limit mid-sentence, or one that returned nothing at all, ended the run with
that as its result: a person read the model's unfinished working as a draft, and a host that
refused an empty answer downstream reported a fault where the loop had simply not decided. Each
host built its own retry inside its brain broker, which is flow control in a broker (Invariant 3),
and each built it differently. §6.2 now carries the provider's `finishReason` on the generation and
defines the **non-decision**: a final draft that is empty, or that the provider cut off before a call
or an answer ended, is not an answer and **MUST NOT** end the loop as one. It is a revision turn
(§4.3), told what came back, exactly as a malformed call is a turn the agent recovers from (§6.1).
§3.2 carries the reason on the context, and §4.14.2 adds the `NonDecision` signal.

**Version 1.22** says what a run that stopped owes the caller about the work it already did.
A run wrote a page to disk, then asked the Brain what to do next, and the Brain did not answer:
the loop raised the fault, the caller was handed an error and an empty answer, and the page sat on
disk with nobody told it existed. The record was there the whole time: the run keeps every act it
performed so that it can be unwound (§4.9), and the reference implementations already read it to
say what a run that ran out of turns had changed. §4.10 now makes that the rule for **every** stop
without an answer: a run that performed a change says **what was done**, from its own record and
never from anything the Brain wrote, whether it was cancelled, ran out of budget or turns, went in
circles or **faulted**. And a fault after a change is no longer thrown away with the work: it ends
the run as a stop, with the failure code §3.6 already names for it and a result that says what
stands. A fault that found nothing performed surfaces as it did before. §4.14.3 carries the same
report onto the wire.

**Version 1.23** lets an agent improve itself, and keeps it honest while it does. Every accepted
change to an agent so far was made by a person who read its failures and edited its skills by hand.
§4.16 names **self-improvement**: the agent reads the evidence of its own failures, proposes one
change to itself, and a fixed evaluator decides, by a deterministic rule, whether the change made it
better: a case it failed now passes in every run, or it is measurably cheaper without passing less,
and it never loses a case it held. Each accepted version proposes the next change, including changes
to the strategy it improves by, which is what makes the improvement recursive. What could let an
agent look better without being better is frozen out of its reach: the model and its inference
settings, the guardians, the perimeter, the limits, the evaluator and the cases. Reserved cases are
never shown to it and decide the final comparison alone, every attempt is logged whether it was kept
or not, and the agent keeps what it found only after doing better on that exam, writing nothing
until the host saves it. The improvement is the agent's own verb: give it practice and an exam, and
ask it to improve.

**Version 1.24** opens the other two natures. §4.16 let an agent rewrite what it was taught and froze
the rest of it. §4.17 names **self-modification**: an agent may rewrite any of its three natures, some
or all: its **Data** (skills, tables, settings, memory it carries as files), its **Direction** (the
source code of its own tools) and its **Decision** (which brain it thinks with, and, where an
implementation offers it, a brain it tuned or made). What kept §4.16 honest does not move. The
evaluator, the cases, the rule, the guardians, the perimeter and the limits stay outside every
version. Code the agent writes is compiled, held to a list of what it may touch and run in a process
that holds none of the host's keys. A brain is chosen from the ones the host offered. A version is all
three natures together, so going back to one is one act, and every version the agent has been can be
gone back to.

---

## 1. Conformance

The keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY** are to be
interpreted as in RFC 2119.

An implementation is **Standard-Agents Conformant** at a given **profile** (§8) if it
satisfies every MUST for that profile. Conformance is about **contracts and behavior**,
not file layout or language idiom.

### 1.1 Claiming conformance

A conformance claim that cannot be checked is marketing. An implementation claiming a profile:

- **MUST** state which profile it claims, and **MUST** state it per released version. "Conformant"
  without a profile and a version says nothing.
- **MUST** make the claim **reproducible by a third party**: the evidence is a runnable
  certification over the vectors, and running it **MUST** be possible without access to anything
  the implementer holds privately.
- **MUST NOT** claim a profile whose evidence it has not run. A profile whose requirements are
  merely believed to hold is not claimed, it is assumed.
- **SHOULD** publish what a consumer needs in order to depend on it: which contracts are stable,
  what a deprecation looks like and how long one lasts, and how to move between versions.

These are obligations on the *claim*, not on the agent. An implementation may be excellent and
claim nothing; what it may not do is claim a level it cannot demonstrate.

**Readiness levels.** §8 defines two conformance profiles — Core and Full — and Full is a wide door:
it spans an agent with a Judge and an agent that can move money. An implementation **MAY** therefore
publish finer *readiness levels* within Full, and where it does, each level **MUST** name the
evidence it requires rather than describing itself in prose. A level defined by adjectives cannot be
failed. The reference implementation publishes four — Core, Reliable, Enterprise, Critical — as
machine-readable lists of required vectors, which is what makes `--profile Critical` answerable with
an exit code rather than an opinion.

Levels are the implementation's to name; the obligation this section imposes is only that a claimed
level be checkable by someone who does not trust the claimant.

---

## 2. Notation

Neutral pseudo-types — map each to your language:

| Spec | Meaning |
|---|---|
| `Text` | UTF-8 string |
| `Number` | integer or real |
| `Bool` | boolean |
| `List<T>` | ordered, immutable sequence |
| `Map<K,V>` | key → value |
| `Async<T>` | a value delivered asynchronously (Promise / Future / Task / coroutine) |
| `Void` | no value |
| `enum { … }` | a closed set of named values |

`interface Name { method(params) -> Return }` denotes a **contract** (a role), not a
class. The names are canonical *roles*; adapt casing to your language.

---

## 3. Data Types (MUST)

### 3.1 AgentStatus

```
enum AgentStatus { Working, Responded, AwaitingInput, AwaitingApproval, Refused, Failed }
```

- `Working` **MUST** be the default / initial value.
- `AwaitingApproval` is terminal for the turn and means an effect is proposed but not performed
  (§4.9). It is distinct from `AwaitingInput`: the agent is not asking the user a question, it is
  asking an authority for permission.
- The loop (§5) continues while `status == Working` and stops on any other value.
- Implementations **MUST NOT** replace this with a boolean.

### 3.2 AgentContext

The single carrier that threads the loop. **All content is Data**; the regions mark
which nature last wrote each field.

```
record AgentContext {
  prompt        : Text          // the task (input)
  sessionId     : Text?         // DATA:      the conversation this prompt belongs to (§4.11)
  history       : List<Turn>    // DATA:      what was said before, oldest first (§4.11)
  systemPrompt  : Text          // DATA:      written by Recall
  observations  : List<Text>    // DATA:      written by Recall / Act
  groundingSources : List<Text> // DATA:   written by Recall — the knowledge sources this run recalled (§4.2)
  intent        : Text          // DECISION:  written by Think
  directionType : Text          // DECISION:  written by Think
  payload       : Text          // DECISION:  written by Think
  rawReply      : Text          // DECISION:  written by Think
  finishReason  : Text          // DECISION:  written by Think — why the model stopped (§6.2); empty on the text path
  result        : Text          // DIRECTION: written by Act
  status        : AgentStatus   // DIRECTION: written by Act
}

record Turn {
  prompt    : Text
  answer    : Text
  exchanges : List<Exchange>   // DATA: the calls this turn made, oldest first (§4.11, §6.2)
}

record Exchange {
  callId    : Text
  toolName  : Text
  arguments : Text             // as JSON
  result    : Text
  replayed  : Bool             // answered from the run-once ledger, not performed (§4.9)
}
```

- `replayed` **MUST** be true exactly when the ledger answered the call rather than the tool, and
  **MUST** default to false, so an exchange recorded before this field existed reads as a call that
  ran. A loop that counts a run's repeated asks (§4.10) has to tell the two apart: a read after an
  edit is the same ask and is not a repeat.
- `groundingSources` **MUST** hold each non-empty `source` (§3.7) of the knowledge Recall injected
  into this run, once, in the order first recalled, and **MUST** default to empty. It belongs to the
  run (§4.4): a source one run recalled **MUST NOT** appear in another's.
- Context updates **MUST** be copy-on-write: a nature returns an updated copy; a nature
  **MUST NOT** mutate a shared instance. (Use records/immutable structs; if unavailable,
  a copy helper or builder.)

### 3.3 AgentEffect (OPTIONAL capability — §4.9)

A proposed act, described. Direction routes a tool call today as a bare name and payload; an
implementation offering the perimeter controls of §4.9 **MUST** carry them as an effect instead,
because authorization, approval and run-once are all judgments about *an act*, and an act with no
identity cannot be judged twice the same way.

```
enum RiskLevel { Safe, Sensitive, Irreversible }

record AgentEffect {
  runId               : Text        // the run proposing it (§4.4)
  principal           : Principal?  // on whose behalf, when known
  toolName            : Text
  arguments           : Text
  idempotencyKey      : Text        // derived, not supplied — see §4.9
  riskLevel           : RiskLevel   // defaults to Safe
  approvalRequirement : Bool        // defaults to false
  scope               : Text        // what the act touches; "" when nothing addressable
}

record Principal {
  id           : Text
  tenantId     : Text?      // where one agent serves several tenants
  jurisdiction : Text?      // the regime this act falls under
  delegatedBy  : Text?      // who this principal is acting FOR, when delegated
}
```

- `riskLevel` **MUST** default to `Safe`, so an implementation that adopts effects without
  classifying its tools behaves exactly as it did before.
- `riskLevel` **MUST NOT** be derived from whether an act requires approval. They answer different
  questions — *how consequential is this* and *must a human permit it* — and an implementation that
  makes one the other's predicate can produce only the two extremes, leaving `Sensitive` a level it
  is structurally incapable of reaching. A tool **SHOULD** declare its own risk, because the tool is
  the only thing that knows what it does; a host **MAY** override that for tools it did not write,
  and the host's word wins, because the host is accountable for the deployment.
- `scope` is **what the act touches** — a path, a host, an account — and **MUST** be supplied by the
  tool rather than parsed out of `arguments` by the framework. Only the tool knows what its own
  arguments mean; a framework that parsed them would be guessing, and a host forced to parse them
  inside a policy delegate reinvents it once per deployment with nothing checking any of them.

> **Permission is what AND where.** "May write files" is not "may write files under /project", and
> an authorization model that can only name a tool cannot express the difference — which leaves an
> agent with hands permitted everywhere it is permitted anywhere. That distinction is the whole
> difference between a model that can describe a file-touching agent and one that can only describe
> a banking one.
- The principal **MUST** be carried on the effect itself, so it reaches the authorization decision
  and not merely the record written afterwards. An implementation that names the caller in its
  decision log while authorizing without them has not implemented identity-aware authorization; it
  has implemented identity-aware *reporting* (§4.9).
- It **MUST** be resolved per act rather than fixed at construction. One instance serves many
  callers (§4.4), so an identity captured once is the wrong identity for every prompt but the first.
- Every field beyond `id` is **OPTIONAL**, and an implementation offering only `id` is conformant.
  They exist so a host that knows more is not forced to encode it into a string. A policy is
  routinely written as *this principal, in this tenant, under this jurisdiction*, and a delegated
  act is a different question from the same service acting for itself.
- An implementation **MUST NOT** mint a principal. Establishing identity — tokens, sign-in,
  credential lifetime — is the host's; the framework consumes what it is given, and inventing an
  identity where none was supplied would make an authorization decision about a fiction.

### 3.4 Usage (OPTIONAL capability — §4.10)

What a model call actually cost. Reported by the provider where it can be, counted locally where
it cannot, and **always marked as one or the other** — because a bound *enforced* on an estimate
and a bound *reconciled* against an invoice are different claims.

```
record Usage {
  promptTokens     : Number
  completionTokens : Number
  isEstimated      : Boolean
}
```

- Where a provider reports usage, the reported value **MUST** be used, with `isEstimated` false.
  It is what the invoice will be drawn from.
- Where a provider reports nothing, an implementation **MUST** count what it sent and received
  rather than treat the call as free, and **MUST** set `isEstimated` true. Not every protocol
  volunteers its numbers; the ones that do not are not thereby unbounded (§4.10).
- An implementation **MUST NOT** present an estimate as a measurement. `isEstimated` is how that
  obligation is met in a form a caller, a trace, and an audit record can all read — it is not
  advisory metadata, and dropping it makes every downstream consumer guess.

> Version 1.0 required a reported value and said nothing about the case where there is none. That
> silence was read as permission to contribute zero, which made the bound in §4.10 inert on any
> text-only protocol while an implementation still conformed. Stated positively here.

### 3.5 AuditRecord (OPTIONAL capability — §4.7)

One structured event in the agent's **decision log**. Present only when a host configures a
decision log; the type is specified here so that log is portable across implementations.

```
enum AuditKind { Run, Turn, Step, Process, Outcome, Error }

record AuditRecord {
  runId        : Text          // identifies exactly one processPrompt invocation
  sequence     : Number        // monotonic within the run, starting at its first record
  timestamp    : Text          // the instant, UTC, in a fixed machine-readable format
  kind         : AuditKind
  actor        : Text          // which tier or nature produced it
  message      : Text
  principal    : Text?         // on whose behalf the run executes; absent when unattributed
  previousHash : Text?         // tamper-evidence chain (§4.7)
}
```

- `runId` **MUST** be unique per invocation and **MUST NOT** be reused across prompts.
- `sequence` **MUST** be per-run, not global, so a run remains reconstructible from an
  interleaved sink.

### 3.6 Failure (OPTIONAL capability, §4.10)

Why a run stopped without delivering an answer, for the caller that decides what to do next by
switching on a code rather than by reading a sentence.

```
enum FailureCategory { Validation, DependencyValidation, Dependency, Service }

record Failure {
  category : FailureCategory
  code     : Text             // one of the codes below, or an implementation's own
  message  : Text             // the sentence a person is shown
}
```

| Code | The run stopped because |
|---|---|
| `cancelled` | the caller cancelled it (§4.10) |
| `budget_exhausted` | a token, cost or wall-clock budget ran out (§4.10) |
| `turns_exhausted` | it reached `MAX_TURNS` still working (§5) |
| `going_in_circles` | it kept asking for an act the ledger had already answered (§4.10) |
| `dependency_failed` | something it depends on (the Brain, a tool server, a store) failed or could not be reached (§4.14.3) |
| `run_failed` | it faulted for any other reason (§4.14.3) |

- An implementation that stops a run for one of these reasons **MUST** report the failure with its
  code, beside the status it already reports. A status says *that* a run did not answer; the code
  says *why*, and a caller cannot tell "retry this" from "change the prompt" without it.
- `message` **MUST** be the same sentence the run's result carries, so a caller reading either one
  is told the same thing. When the run performed a change before it stopped, both carry what was
  done (§4.10).
- On a streamed run (§4.14) the failure **MUST** also ride the status event that reports the stop,
  and no other event: the stream's reader is told why in the same place it is told that, and an
  exposer can end its stream with the error the stop is (§4.14.3) without reading the outcome.
- An implementation **MAY** report codes of its own for stops this table does not name. It **MUST
  NOT** reuse one of these codes for a different reason.
- A run that answered, asked, refused or is waiting for approval **MUST NOT** carry a failure: none
  of those is a stop without an answer.

### 3.7 KnowledgeResult (OPTIONAL capability — §4.2)

A passage, with where it came from and how well it matched.

```
record KnowledgeResult {
  text   : Text      // the passage — exactly what an unsourced broker returns
  score  : Number?   // relevance as the source computed it; absent when the source does not score
  source : Text      // where the passage came from: a title, a path, a URL; empty when unknown
}
```

- `source` **MUST** be a human-readable identity a reader can follow back to the material — the
  title of the policy, the path of the runbook, the address of the page — because it is what a
  citation shows a person (§4.2). An empty `source` means the passage's origin is unknown, and such
  a passage **MUST NOT** be cited.
- `score` is comparable **only within one source**. Lexical scores, full-text ranks and vector
  distances are different scales, and an implementation **MUST NOT** rank one source's results
  against another's by `score` alone.
- `text` **MUST** be what the Brain is shown. A source and a score travel beside the passage; they
  **MUST NOT** change the observation an unsourced broker would have produced for the same text.

---

## 4. Component Contracts

The architecture is four tiers: **Coordination → Orchestration → Foundation → Broker**.
Flow is forward only; a tier **MUST NOT** call a tier above it.

### 4.1 Brokers — thin liaisons

A broker is a liaison to **exactly one** external resource. A broker:
- **MUST** integrate one resource only.
- **MUST NOT** contain business flow control (no branching/looping for business decisions).
- **MUST NOT** author prompts, rules, or rubrics — those are Data.
- **MUST** expose asynchronous methods.

```
interface SkillBroker      { selectSkills() -> Async<List<Skill>> }
interface MemoryBroker     { selectMemories() -> Async<List<Text>>;  insertMemory(m: Text) -> Async<Void> }
interface KnowledgeBroker  { selectKnowledge(query: Text) -> Async<List<Text>> }
interface SourcedKnowledgeBroker { selectSourcedKnowledge(query: Text) -> Async<List<KnowledgeResult>> }  // OPTIONAL (§3.7)
interface ClassifierBroker { classify(systemPrompt: Text, input: Text) -> Async<Text> }
interface GeneratorBroker  { generate(systemPrompt: Text, userPrompt: Text) -> Async<Text> }
interface VerifierBroker   { verify(systemPrompt: Text, task: Text, candidate: Text) -> Async<Text> }   // a verdict: a 0.0–1.0 score and a short reason
interface ToolBroker       { has(name: Text) -> Bool;  run(name: Text, input: Text) -> Async<Text> }
interface McpBroker        { call(name: Text, input: Text) -> Async<Text>;  listTools() -> Async<List<RemoteTool>> }
interface LogBroker        { reset() -> Async<Void>;  write(line: Text) -> Async<Void> }   // support broker
interface AuditBroker      { write(record: AuditRecord) -> Async<Void> }                   // support broker, OPTIONAL (§4.7)
interface PolicyBroker     { authorize(effect: AgentEffect) -> Async<AuthorizationDecision> }  // support broker, OPTIONAL (§4.9)
interface ApprovalBroker   { request(effect: AgentEffect) -> Async<ApprovalDecision> }         // support broker, OPTIONAL (§4.9)
interface ResilienceBroker { execute<T>(operation: () -> Async<T>) -> Async<T> }               // support broker, OPTIONAL (§4.10)
interface SessionBroker    { selectSession(id: Text) -> Async<Session?>;  upsertSession(s: Session) -> Async<Void> }  // OPTIONAL (§4.11)
```

`RemoteTool` is `{ name: Text, description: Text, inputSchema: Text }` — a server's own account
of what it holds, which is what routing across several servers routes by (§4.8).

A knowledge source implements **either** `KnowledgeBroker` or `SourcedKnowledgeBroker`. The sourced
contract is the richer one and the plain one is never retired: a `KnowledgeBroker` **MUST** keep
working unchanged, and an implementation **MUST** lift each `Text` it returns into
`{ text, score: absent, source: "" }` — a passage with no known origin, which is exactly what it
always was.

`AuthorizationDecision` is `{ permitted: Bool, reason: Text }` and `ApprovalDecision` is
`enum { Approved, Denied, Pending }`. A decision **MUST** carry its reason: a denial with no
reason cannot be audited, cannot be appealed, and cannot be told apart from a fault.

A broker's *resource* is an implementation choice, not part of the contract. The same
`KnowledgeBroker` may be backed by a folder of files, a relational database, a key-value cache, or a
vector store; the same `GeneratorBroker` may wrap a remote endpoint or an in-process model. Swapping
the resource behind a broker **MUST NOT** require any change to the services above it — this is the
system's primary extension seam, and the reason the interfaces above are the whole contract.

### 4.2 Foundation Services — one broker each

A foundation wraps one broker, returns **primitives**, and speaks business language.

```
interface SkillService        { retrieveSkills(route: Text) -> Async<Text>;  retrieveSkillCatalog() -> Async<Text> }
interface MemoryService       { recallMemories() -> Async<List<Text>>;  remember(m: Text) -> Async<Void> }
interface KnowledgeService    { retrieveKnowledge(query: Text) -> Async<List<Text>>;
                                retrieveSourcedKnowledge(query: Text) -> Async<List<KnowledgeResult>> }  // the second OPTIONAL (§3.7)
interface GateService         { screen(gatePrompt: Text, input: Text) -> Async<Text> }
interface BrainService        { generate(systemPrompt: Text, userPrompt: Text) -> Async<Text> }
interface JudgeService        { evaluate(judgePrompt: Text, task: Text, candidate: Text) -> Async<Judgement> }
interface InternalToolService { handles(name: Text) -> Bool;  run(name: Text, input: Text) -> Async<Text> }
interface ExternalToolService { call(name: Text, input: Text) -> Async<Text> }
interface ReturnService       { return(payload: Text) -> Async<Text> }   // NO broker — the dead end
```

`Judgement` is `{ score: Number (0.0–1.0), reason: Text }`. The Judge returns not just a score but a
short reason, so a rejection is **actionable**: the reason is what the next Brain attempt is told to
fix (§4.3). The `VerifierBroker` returns the raw verdict as `Text`; `JudgeService` parses it into the
score and reason and validates the score's range.

**The Judge MUST receive the task.** An answer is not good or bad on its own — it is good or bad
*for a question*. Correctness, completeness and relevance are all judgments about the fit between a
task and an answer, so a Judge given only the candidate is being asked to score a fit it cannot
see, and its verdict is noise dressed as a number. The task **MUST** therefore be passed to
`evaluate` alongside the candidate and reach the `VerifierBroker`. This is a **MUST** and not a
**SHOULD** because the failure is silent: a blind Judge still returns a plausible score, still
rejects, and still spends a turn of the loop's budget on a revision it could not have reasoned
about. A `GateService.screen` verdict is likewise `Text` —
a classification (`accept` / `refuse`, and **MAY** additionally `route`) that a rejection carries a
reason on, mirroring the Judge.

`Skill` is `{ name: Text, description: Text, content: Text }`. A skill source yields **discrete
skills** — each with an identity, an optional description, and a body — not one pre-composed blob, so
the service can select and index them. How a broker sources them is an implementation choice (§9): a
file-backed `SkillBroker` **SHOULD** discover skills recursively (a skill **MAY** live in its own
subdirectory) and **MAY** read each skill's `name` / `description` from metadata (e.g. frontmatter),
stripping that metadata from `content`.

**Retrieval is ranked, and what Recall injects is bounded.** `retrieveKnowledge` and
`recallMemories` answer *what is relevant to this task*, not *what exists*.

- Retrieval **MUST** rank candidates by relevance to the query and return the best, not the first
  found. Matching the whole query literally against whole documents is not retrieval: a natural
  question will not appear verbatim inside an answer, so such an implementation returns nothing
  for exactly the queries a user asks.
- A result **SHOULD** be the relevant passage rather than the whole document, so a large source
  costs proportionally to what it contributed.
- How relevance is computed — term overlap, lexical scoring, embeddings — is the broker's concern
  and **MAY** improve without changing any contract above it (§9).
- What Recall injects **MAY** be bounded. When it is, the bound applies across skills, memories
  and knowledge together, and the highest-ranked content **MUST** be kept. Unbounded recall makes
  every prompt cost whatever has accumulated, which is a bill that grows on its own.
- Memory **MAY** be filtered by relevance and age. Forgetting is a feature: a memory store that
  only grows eventually poisons every prompt it is injected into.

**Retrieval may say where a passage came from (Full, OPTIONAL).** `retrieveSourcedKnowledge`
returns the same passages in the same order as `retrieveKnowledge`, each as a `KnowledgeResult`
(§3.7). An implementation's own Local knowledge mode — the one reading a folder — **SHOULD**
populate `source` with the document's path relative to that folder and `score` with the score it
ranked by, so the knowledge an agent is given with nothing installed is citable out of the box.

**A grounded answer cites its sources (Full, OPTIONAL capability).** An implementation **MAY** offer
citation. When it does:

- Citation **MUST** be opt-in and **MUST** be off by default. An agent that never asked for it
  returns the answer it always returned, byte for byte.
- It **MUST** be settable on the agent and **SHOULD** be settable per request, under the same
  precedence every request field obeys: what the deployment configured wins, then what the request
  asked for, then off. A deployment that must cite — a regulated answer — cannot be switched off by
  a caller.
- When a run ends **Responded**, the implementation **MUST** append, for each entry of the run's
  `groundingSources` (§3.2) in order, one line made of a configurable prefix (default `Source: `)
  followed by the source — after a blank line, and skipping a source whose line the answer already
  carries. The model is not asked to cite; the implementation cites, because a citation the model
  may or may not write is not a citation.
- It **MUST** be applied **after** the Judge. The Judge scores the model's answer; lines the
  implementation wrote are not the model's work, and a Judge that scores them is scoring the
  implementation.
- The cited answer **MUST** be *the* answer: what `processPrompt` returns, what the streamed
  outcome's response carries (§4.14), and what the session records as the turn's answer (§4.11) are
  the same text. A citation that appears on one door and not another is a citation a caller cannot
  rely on.
- A run that ended **Refused**, **AwaitingInput**, **AwaitingApproval** or **Failed** **MUST NOT**
  be cited: a run that did not answer has nothing to credit.
- An answer held to a response schema (§4.13) **MUST NOT** be cited. It is a document the caller
  will parse, and a line appended after it breaks the very shape the caller was promised; an
  implementation **MAY** report the sources beside such an answer instead, never inside it.
- A citation **MUST** claim only what the implementation knows: that the source was recalled into
  the run. It **MUST NOT** be described to a caller as proof the model relied on that source.

`retrieveSkills(route)` composes the applicable skills' bodies into the `systemPrompt`. When `route`
is non-empty (from the Gate's `route` verdict, §4.3) it selects the matching skill(s) by `name`, so a
specialist skill is pulled in only when relevant. `retrieveSkillCatalog()` renders the **index** of
*described* skills — `name` + `description` — the advertisement a skill-index marker expands into,
exactly as tools are advertised (§6.1). A skill is advertised only if it carries a `description` (the
opt-in). Index in context + routing = the model reaches for the skill it needs, the same way it
reaches for a tool.

### 4.3 Orchestration Services — one per nature

Each coordinates its nature's foundations and returns an **updated AgentContext**.

```
interface DataOrchestration      { recall(ctx: AgentContext) -> Async<AgentContext> }
interface DecisionOrchestration  { think(ctx: AgentContext)  -> Async<AgentContext> }
interface DirectionOrchestration { act(ctx: AgentContext)    -> Async<AgentContext> }
```

Required behavior:
- **recall** — **MUST** set `systemPrompt` from `SkillService`; **MAY** seed `observations`
  from Memory/Knowledge. It refreshes what the agent HAS.
- **think** — **MUST**: (a) Gate screens the input, (b) Brain generates, (c) interpret the
  reply into `intent`/`directionType`/`payload`/`rawReply`. It **MAY** run Judge on a final
  answer and loop instead of returning (reflective judgment); when it does and the Judge
  **rejects**, the Judge's **reason MUST be fed back into `observations`** so the next Brain
  attempt revises against that feedback rather than blind. A final draft that is a **non-decision**
  (§6.2) **MUST** be sent back the same way, with what came back fed into `observations`, and
  **MUST NOT** be judged or returned as the answer. It **MUST NOT** author prompt text.
- **act** — **MUST** route by `directionType`: **Return** (terminal), **Internal** (a local
  tool), or **External** (out across the boundary). A non-terminal result **MUST** be
  appended to `observations`, and its `status` **MUST** be `Working`.

### 4.4 Coordination — the Agent

```
interface AgentCoordination { processPrompt(prompt: Text) -> Async<Text> }
```

It runs the loop (§5) and **MUST** hold no nature logic beyond sequencing and observing
(logging). An `AgentCoordination` **SHOULD** also satisfy the tool contract (§6) so an
agent can be nested as a tool of another agent (the fractal).

**Concurrent invocation.** Invariant 4 says an agent instance is stateless across prompts. Its
direct consequence is that one instance **MUST** be able to serve many prompts at once:

- A single `AgentCoordination` instance **MUST** support concurrent `processPrompt` invocations.
  Two prompts in flight **MUST NOT** observe or overwrite each other's state, and the result of
  each **MUST** be identical to running it alone.
- Each invocation **MUST** establish its own **run identity**, and everything the invocation
  records — its turns, its steps, its decision-log records (§4.7) — **MUST** be attributed to
  that run and to no other.
- Run state is therefore **per invocation, never per instance**. An implementation that keeps a
  run's identity, counters, or timing in fields shared by the instance is **not** conformant,
  because a second concurrent prompt silently corrupts the first's record.
- This is a **statement about state, not about parallelism.** An implementation **MAY** serialize
  work internally; what it **MUST NOT** do is let one run's bookkeeping leak into another's.

How run identity is carried is an implementation choice (§9) — a parameter, a context field, or
an ambient per-flow value — provided the guarantee above holds.

### 4.5 Guardian Rubric Composition

The `gatePrompt` and `judgePrompt` a guardian receives are **assembled**, not hardcoded,
from up to three ordered layers:

1. **Constitution** (optional): an ethical constitution, prepended above everything. When
   absent it contributes nothing.
2. **Policy**: what the guardian screens or scores. A default policy is built in; a host
   **MAY** replace it with a consumption skill.
3. **Contract**: the output protocol the broker parses (the Gate's classification line, the
   Judge's score-and-reason). It is framework-owned.

Rules:

- The layers **MUST** be assembled in the order constitution, policy, contract.
- The contract **MUST** always be present and **MUST NOT** be replaceable by a supplied
  policy, so a replacement policy can never break the broker's parsing.
- The constitution and the consumption policy, when supplied, **MUST** be loaded from Data
  (§7.2), never hardcoded.
- Absent a constitution and a consumption policy, a guardian **MUST** behave exactly as it
  does with its built-in policy and contract.

### 4.6 Boundary Protections (Full, OPTIONAL capabilities)

Two optional perimeter controls harden where the agent meets an untrusted outside: the Brain
(which **MAY** be a remote host) and the tools it can drive. Each is off unless configured, each
is Data-driven, and neither adds a nature. They are enforcement at an existing boundary, not new
reasoning.

**Redaction at the model boundary.** An implementation **MAY** redact sensitive values from the
text sent to a model. When redaction is configured:

- Every configured pattern **MUST** be replaced, in the `systemPrompt` and `userPrompt` alike,
  with an opaque, reversible placeholder before the `GeneratorBroker` is called.
- Redaction **MUST** cover **every** model the agent drives, not only the Brain. The Gate
  (`ClassifierBroker`) screens the raw task and the Judge (`VerifierBroker`) reads the task and the
  drafted answer, so both see exactly the values redaction exists to hide. A guardian **MAY** run on
  a different host than the Brain, which makes an unredacted guardian a *wider* exposure than an
  unredacted Brain, not a narrower one. An implementation that redacts one model call and not the
  others does not satisfy this section.
- No model, and no remote host serving one, **MUST** receive the sensitive value in the clear.
- The mapping from placeholder to original value **MUST** stay inside the agent and **MUST NOT**
  cross to any model. A model's reply **MUST** be rehydrated, each placeholder restored to its
  original, before the value is returned to the caller or written to Data.
- The redaction rules (label and pattern) are Data (§7.2) and **MUST NOT** be hardcoded in a broker.
- Redaction is a confidentiality control at the boundary (Invariant 8). It **MUST NOT** alter the
  loop, the reply protocol, or any verdict.

**Least-privilege tool allow-list.** An implementation **MAY** restrict which tools may actually
run to a configured allow-list. When an allow-list is configured:

- The Brain **MAY** still propose any tool. The allow-list constrains execution, not proposal.
- A proposed tool not on the allow-list **MUST** be denied at Direction (§4.3) before it executes,
  never partially run and then rolled back (Invariant 7).
- A denial **MUST** be non-terminal: it is appended to `observations` with `status` `Working`, so
  the agent can choose a permitted path on the next turn (§5), exactly as it recovers from a
  malformed call (§6.1).
- Matching **MUST** be over the tool name and **SHOULD** be case-insensitive. The allow-list is Data.
- An entry **MAY** additionally constrain the effect's `scope` (§3.3). "May write files" is not
  "may write files under /project", and a list that can only name a tool leaves an agent permitted
  everywhere it is permitted anywhere.
- Absent an allow-list, every registered tool is runnable. The control is opt-in and its absence
  changes nothing.

**The disposition toward what nothing permitted.** Explicit permissions answer for the acts they
name. An implementation **MAY** offer a mode that answers for the rest.

- The default **MUST** be to permit, so an implementation adopting this changes nothing for an
  existing deployment.
- A mode **MUST NOT** override an explicit permission. An allow-list that names the act, or a
  policy that permitted it, has already answered; asking anyway would make the list meaningless.
- Where the mode is to **ask**, an unpermitted act **MUST** be treated exactly as one requiring
  approval (§4.9) — held, not failed, and non-terminal.

> This is the case an enumerated model cannot reach, and the reason it matters is not
> completeness. **An agent that touches files cannot have its targets listed at composition**, so
> the only acts that can be enumerated are the ones nobody was worried about. Before a disposition
> exists, everything unlisted is silently permitted — which is the correct default for an agent
> that only talks, and the wrong one for an agent with hands.

**Remembering a grant.** An implementation **MAY** remember that an authority permitted an act,
so the same question is not asked twice.

- A remembered grant **MUST** be scoped to the tool **and** the effect's `scope`. Approving a write
  to one file is not approving writes to every file, and a grant broader than what was asked for is
  a permission the authority never gave.
- It **MUST NOT** outlive the run unless the authority itself says otherwise. An approval broker
  that wants a longer grant already has the means: it answers the next request without asking
  anyone, which keeps the decision where the accountability is.

### 4.7 The Decision Log (Full, OPTIONAL capability)

The human-readable trace (`LogBroker`, §4.1) exists to be *read by a person during development*.
A **decision log** is a different artifact with a different reader: it is the machine-readable,
durable record of what the agent decided and why, written for an incident review, a regulator, or
a security pipeline. An implementation **MAY** offer one; when it does, the rules below apply,
because a log that can be silently lost is worse than no log — it invites reliance it cannot bear.

The sink is a broker (`AuditBroker`, §4.1): a file, an append-only store, a telemetry collector, a
SIEM. Which one is an implementation choice and **MUST** be swappable without changing anything
above it (§4.1).

**Durability.**
- The decision log **MUST** be append-only. An implementation **MUST NOT** truncate, clear,
  overwrite, or otherwise discard previously written records when a new run begins, when the agent
  is reconfigured, or when the process restarts.
- Beginning a run **MUST NOT** be a destructive operation on the sink. Where the trace (§4.1)
  defines `reset()`, that reset applies to the human-readable trace only; it **MUST NOT** propagate
  to the decision log.

**Attribution and order.**
- Every record **MUST** carry `runId`, `sequence`, `timestamp`, and `kind` (§3.5).
- Records from concurrent runs **MAY** interleave in the sink. Each record **MUST** remain
  attributable to exactly one run, and a reader **MUST** be able to reconstruct any run's records,
  in order, by selecting on `runId` and ordering by `sequence`.
- A record **MUST NOT** be written in a form that can be corrupted by a concurrent write to the
  same sink. Interleaving *between* records is permitted; interleaving *within* a record is not.
- When a `principal` is configured, it **MUST** be recorded on every record of that run, so the log
  answers *who* as well as *what*.

**Tamper-evidence.**
- An implementation **SHOULD** chain records: `previousHash` carries a cryptographic hash of the
  preceding record's canonical form. Given the chain, a reader **MUST** be able to detect that a
  record was altered or removed.
- Tamper-evidence is a detection control, not a prevention control. It does **NOT** replace the
  sink's own access controls.

**Neutrality.**
- The decision log **MUST** be side-effect-free with respect to the loop: enabling it, disabling
  it, changing its sink, or failing to write **MUST NOT** change any verdict, route, or result.
- Absent configuration, no decision log is emitted, no sink is touched, and behavior is exactly as
  if this section did not exist.

### 4.8 Capability Access — Local, External, Custom

Every capability is reached through the implementation's **host-facing composition surface** (the
builder, client, or equivalent — §9). This section is about that surface, and it is normative
because the reach of a capability is what decides whether the same agent definition survives
growth: a capability offered only one way forces a rewrite the day the host outgrows it.

For **each** capability it exposes — Skills, Memory, Knowledge, Brain, Gate, Judge, Tools, the
trace, and any capability the implementation adds — the surface **MUST** offer three modes:

| Mode | Satisfied by | Configured with |
|---|---|---|
| **Local** | the implementation's own package | a resource the host already has: a path, a folder, a literal rule |
| **External** | a provider outside that package | a broker (§4.1), supplied by the host |
| **Custom** | host-authored code | a function, where authoring a whole broker would be disproportionate |

Rules:

- **Local MUST NOT require an additional dependency**, and **MUST NOT** require a network. It is
  what makes the first line of an agent work with nothing installed.
- **External MUST** be reached through the capability's broker contract exactly as §4.1 defines it,
  and **MUST NOT** require modifying the implementation. This is the seam that lets a provider ship
  independently.
- **Custom MUST NOT** require the host to implement more than the capability's own contract; where
  a single function suffices, a function **MUST** be accepted.
- The three modes **MUST** be distinguishable by name at the surface, and the naming **SHOULD** be
  uniform across capabilities, so a host that has learned one capability has learned them all. A
  mode's name **MUST** describe *where the capability comes from*, never merely how it is passed —
  in particular, host-authored code is **Custom**, not Local, whatever the transport.
- Where a mode is genuinely meaningless for a capability, it **MAY** be omitted, and the omission
  **MUST** be documented with its reason. Silence is not an omission; it is a defect.
- A capability offered with fewer than three modes, absent such a documented reason, is
  **incomplete**, and an implementation **SHOULD** be able to detect that mechanically rather than
  by review.

**Composition from data.** The surface above is code. An implementation **MAY** additionally
offer the same surface as a single structured document (JSON or equivalent) — one entry per
capability, named for the surface's own verbs — so that any platform able to produce the
document can define an agent without authoring code. An implementation offering this:

- **MUST** refuse to compose from a document containing an entry it does not know, or an entry of
  the wrong shape, and the refusal **MUST** name the entry. A misspelled budget silently ignored
  is a bound the host believes is holding and is not; the failure mode of configuration is never
  silence.
- **MUST** scope the document to what is data. A capability satisfied by host code — a tool, a
  Custom function, an External broker instance — is outside the document, and the implementation
  **MUST** allow code to compose alongside the document rather than forcing a choice between them.
  External tools reached by address (§4.2's remote tools) **MAY** appear in the document, because
  an address is data — and so is the command that starts a remote tool server as a process.
- **SHOULD** keep the document surface mechanically checkable against the capability surface, the
  same way the three modes are — a capability added to the code surface and absent from the
  document surface is the same invisible erosion §4.8 exists to prevent.

**Plural integrations.** A capability that names an external counterpart — a tool, a remote tool
server (§4.2), a skill source — is plural in the world, and the surface **SHOULD** treat it so:
registering a second one **adds** it, and **MUST NOT** silently discard the first. Where several
registrations answer the same request, the routing **MUST** be deterministic and stated — the
reference behavior is by declared ownership (a server's own catalog says what it holds), with
the first registered winning a name more than one claims, the same precedence local tools take
over remote ones. Where the document surface (above) exists, it **SHOULD** accept plural entries
wherever the code surface accumulates. A capability the implementation deliberately keeps
singular **MUST** document why — the same rule as an omitted mode, and for the same reason:
silence is not a decision, it is a defect a host discovers by losing a source it believed it
had.

**Remote tool servers speak the protocol, not a dialect of it.** Where an implementation ships its
own client for remote tool servers — the Model Context Protocol, reached by address or started as
a process — that client is the only way most hosts will ever reach one, so a client that reaches
only servers written for it is a capability that exists on paper. A built-in client:

- **MUST** speak the protocol's published transports as the protocol defines them. Over HTTP that
  means accepting a reply as JSON or as an event stream, opening the session with the protocol's
  lifecycle before the first request, and carrying the session the server issued on every request
  after it; a session the server has ended **SHOULD** be renewed rather than surfaced as a failure.
  Over a process's standard streams it means one message per line, and answering the requests the
  server itself sends (a liveness ping at the least) rather than mistaking them for its answer.
- **SHOULD** keep reaching a server older than the lifecycle — one that refuses it as an unknown
  method — rather than failing a server that answers everything else.
- **MUST** read a server's whole catalog, following its pagination: a catalog read to its first
  page shows the agent some of the server's tools and gives no sign that the rest exist.
- **MUST NOT** silently drop what a tool returns. Content the brain cannot read as text **MUST**
  reach it as at least a marker of what came back; an empty result where the tool answered is a
  false observation.
- **MUST** surface a failure of the remote server — refused, unreachable, ended mid-answer, or a
  protocol error — through the same categorized path as any other dependency failure (§4.2),
  whichever transport carried it.

Transports are below the broker contract (§4.1), so the conformance vectors, which script the
server behind `McpBroker`, cannot observe them; an implementation **SHOULD** prove them with tests
that run its real client against a server speaking the real wire, and **SHOULD** prove them once
against a server built with the protocol's own SDK, which is the server its hosts will meet.

**The fleet.** Other agents are a capability like any other, and an implementation offering
multi-agent flows **SHOULD** offer them the same three ways: a **Local** registry (a folder of
composition documents, where the document surface exists — the document *is* the agent, its
`name` the identifier a handoff calls, its `description` the advertisement), an **External**
registry broker, and a **Custom** host delegate. Rules, each carrying the reason it exists:

- A registered agent **MUST** materialize as a tool. This is the load-bearing decision: a handoff
  is an act, so advertisement (the description opt-in, §6.1), authorization, approval, risk, the
  decision log and cancellation all apply because they already applied to acts — a second code
  path for "agent" beside "tool" is a second perimeter to erode.
- Registered agents **accumulate** under the plural rule above; the first source to claim a name
  keeps it, and a registry **MUST NOT** shadow a tool the host wired in code.
- The default handoff **MUST** be grounded — the task the outer model wrote, plus the user's
  original ask — and the sharing **MUST** be configurable by template, so the host decides what
  crosses: the task alone, the task in context, or anything else the template names.
- Where the document surface exists, identity **MUST** ride in the document, the fleet **SHOULD**
  be declarable as data, and a member no handoff could ever call — an inline entry with no name —
  **MUST** refuse to compose naming what is missing, under §4.8's composition-from-data rule.

### 4.9 The Perimeter (Full, OPTIONAL capabilities)

§4.6 hardens what the agent *sends*. This section hardens what the agent *does* and what it
*believes*. Each control is off unless configured, each is Data-driven, and none adds a nature —
Direction already owns the boundary, and these are enforcement at it.

**Effects.** When any control in this section is configured, a proposed tool call **MUST** be
carried as an `AgentEffect` (§3.3) rather than a bare name and payload, because authorization,
approval and run-once are all judgments about an act, and an act with no identity cannot be judged
the same way twice.

Direction **MUST** apply the following order, and **MUST NOT** reorder it:

1. **Authorize** — `PolicyBroker.authorize`. A denial is non-terminal: appended to `observations`
   with `status` `Working`, so the agent can choose a permitted path, exactly as §4.6 requires of
   the allow-list. The decision's reason **MUST** be recorded.
2. **Record the intent** — before the effect runs, never after. An effect that executed but was
   never recorded is indistinguishable from one that never ran.
3. **Approve, if required** — `ApprovalBroker.request`. `Pending` **MUST** stop the turn with
   `AwaitingApproval` (§3.1) and **MUST NOT** execute. `Denied` is non-terminal, like a denial.
   An act that was **not** approved **MUST** have its run-once claim released, because a held act
   is one that still has to be able to happen. An implementation that leaves the claim standing
   has built an approval that can only ever be granted too late: the authority says yes, the
   resumed run proposes the act, and the ledger reports it as already done.
4. **Execute at most once** — see below.
5. **Record the outcome** — before the loop advances, so a resumed or retried run can find it.

**Run-once.** An effect **MUST NOT** execute more than once for the same `idempotencyKey`.

- The key **MUST** be *derived* from the effect — at minimum the run, the tool name, and a
  canonical form of the arguments — and **MUST NOT** be supplied by the caller or by the Brain. A
  key the model can choose is a key the model can vary, and run-once becomes advisory.
- On a repeat key the implementation **MUST** return the first outcome and **MUST NOT** call the
  tool again.
- A claim with no outcome recorded against it means the act is **in flight**, which is
  deliberately not the same as *never happened*: a run that died between step 4 and step 5 left
  an effect in the world and no record of what it produced, and reporting that as "never
  happened" would run it again. It is also not the same as *finished*, so an implementation
  **MUST** distinguish the two rather than collapsing them.
- This matters most where it is least visible: retries (§9) and resumption both exist to run
  something *again*, so an implementation offering either **MUST** offer run-once for
  `Irreversible` effects, or it has built two ways to pay a wire transfer twice.

**A look after a change is a new question.** The ledger remembers what an act produced and replays
it for the rest of the run, which is right for an act and wrong for a look at something an act has
since changed.

- A `Safe` effect with a non-empty `scope` that this run has written to since (a performed effect
  that is not `Safe`, with the same `scope`) **MUST** derive a key that tells it apart from the same
  look before the write, at minimum by counting those writes. It runs, and a second identical look
  after the same write replays as before.
- An effect that is not `Safe` **MUST** keep its key exactly. A transfer proposed twice is one
  transfer, whatever else happened in between.
- The count **MUST** be taken from what the run performed, on every protocol. An implementation
  that counts only native exchanges (§6.2) leaves the text protocol replaying the file as it was
  before the edit, which §6.2's last paragraph forbids.

> Watched in both reference implementations: a model edited a file and read it back to check its
> edit, and was handed the file as it was before the edit, because the read had the same tool and
> the same arguments as the read before it. Version 1.13 required exactly that, since it said a
> re-proposed act is replayed with no exception for a look at something the run itself changed.

**How a replay is told.** A replay is the first outcome, and the Brain has to be able to tell that
it is one.

- A replayed outcome **MUST** reach the Brain whole, followed by a note saying the act already ran
  in this run with these arguments and was not performed again. Handed back bare, it reads as a fresh
  answer to a fresh ask, and a model that asked because it did not have what it wanted asks again.
- From the third identical ask in a run on, an implementation **MAY** answer with the note alone,
  saying that the answer was given earlier and is not repeated. It **MUST NOT** do so while the
  earlier answer is out of the Brain's view: a note pointing at an answer the conversation no longer
  carries tells the model to use what it cannot see (§6.2).
- The exchange a replay produces **MUST** be marked `replayed` (§3.2).

**The scope of run-once, stated because it is where implementers assume more than is offered.** The
key is derived from the run, so the guarantee has a boundary, and the boundary has three cases:

- **Within a run — protected.** A retry, or a Brain re-proposing the same act, derives the same key
  and is replayed rather than performed. The one exception is a look after a change, above: it is
  not the same act.
- **Across an interrupted run, resumed in the same session — protected**, by run continuity
  (§4.11). The resumed run keeps the interrupted run's identity, so the key still matches.
- **Across a *completed* run — NOT protected, and MUST NOT be.** A later run proposing an identical
  act derives a different key and **MUST** perform it. An agent asked to send a second reminder, or
  to make a second payment of the same amount to the same payee, has to be able to. A run-once that
  spanned completed runs would make the second request impossible to express.

It follows — and this is the part no implementer should have to infer — that **run-once does not
span triggers**. Where the thing that starts a run may start it more than once for the same work
(an at-least-once message bus, a webhook retry, a scheduler that fires twice, a user who submits
twice), a second delivery is a second run with a second key, and the effect **WILL** be performed
again.

- A caller whose delivery may repeat **MUST** deduplicate at the trigger boundary. An
  implementation **MUST NOT** be read as providing that, and **SHOULD** say so where it documents
  run-once.
- An implementation **MUST NOT** close this by admitting a caller-supplied key: that is the same
  door §4.9 already shuts, and it cannot be opened for a trusted caller without also opening it for
  an untrusted one, since nothing at the seam can tell them apart.

Delivery semantics belong to the host for the same reason identity does (§3.3): a framework that
invented them would be deciding something only the host can know. What the specification owes is
the boundary, not the mechanism.

**Compensation.** Run-once makes an effect safe to *propose* twice. It does nothing for the effects
that cannot be made idempotent at all — a payment sent, a message delivered, a record filed with a
third party — where the only way back is a second, opposite act. An implementation **MAY** offer
compensation. When it does:

- A tool **MUST** be able to declare how it is undone, given the same arguments it was called with
  and the outcome it produced. Both are required: an undo that only knows the arguments cannot
  cancel the specific booking that was made.
- A tool that declares nothing **MUST** report that the effect stands, and **MUST NOT** be treated
  as having been undone. Silence is not reversal, and a run that reports itself cleanly unwound
  when it was not is worse than one that never offered compensation.
- Compensation **MUST** unwind in reverse order of execution. A later effect may depend on an
  earlier one, and undoing the booking before the payment that bought it leaves the payment
  attached to nothing.
- It **MUST** operate on what the run actually *performed* — not on what was proposed, not on what
  was authorized. An effect denied by policy, held for approval, or replayed from the ledger was
  never performed by this run and **MUST NOT** be compensated.
- Compensation is itself a set of effects and **MUST NOT** be exempt from the perimeter's record
  keeping: each attempt and its result **MUST** be recorded like any other act.
- A failed compensation **MUST NOT** stop the remaining ones. The unwind is best-effort per effect,
  and abandoning the rest because the first refused would leave more standing, not less.

**Untrusted inbound.** Text that entered as Data from outside the agent — a tool result, an
external call's response, a retrieved document — **MAY** be screened before it reaches the Brain.
When screening is configured:

- The screen **MUST** run before the text is appended to `observations`.
- A refusal **MUST** be non-terminal and **MUST NOT** silently drop the text; the agent is told the
  content was refused, so it can proceed differently.
- Screening **MUST** reuse the Gate (§4.2) rather than introduce a second guardian. Instructions
  arriving inside data are the same category of thing as instructions arriving in a prompt.

Absent every control in this section, behavior is exactly as if the section did not exist.

---

### 4.10 Resilience and Budget (Full, OPTIONAL capabilities)

An agent that cannot be stopped, cannot survive a transient failure, and cannot say what it spent
is not something an enterprise can operate — however correct each decision is.

**Cancellation.** `processPrompt` **SHOULD** accept a cancellation signal.

- When cancelled, the loop **MUST** stop at the next turn boundary at the latest, and **MUST NOT**
  begin a new turn.
- Cancellation **MUST NOT** be reported as success. A cancelled run's result is not an answer.
- An in-flight *effect* (§4.9) **MUST NOT** be abandoned half-recorded: its outcome is written
  before the loop notices the cancellation, or the effect never began.

**Retry.** A transient failure **MAY** be retried.

- What is retryable is decided by the **error's category, not its text**. A dependency failure is
  retryable; a validation failure never is, because retrying it will fail identically and only
  spends the budget.
- Retries **MUST** be bounded and **SHOULD** back off, with jitter where many agents share a
  provider.
- A retried call is still one *turn*: retrying **MUST NOT** consume the turn budget (§5), because
  a turn is a unit of the agent's reasoning, not of the network's luck.
- **Retrying an effect is subject to run-once** (§4.9). This is the point where retry and
  Invariant 7 meet, and where an implementation that added retries without a ledger has silently
  built a way to pay twice.

**Budget.** An implementation **MAY** bound what one prompt may consume — tokens, cost, or wall
clock.

- A budget **MUST** be checked between turns and **MUST** stop the loop when exhausted.
- Exhaustion **MUST** be reported distinguishably: it is not a refusal and not an answer. A caller
  that cannot tell "I will not" from "I ran out" cannot decide whether to retry.
- Where a provider reports usage (§3.4), a budget **MUST** be measured against reported usage
  rather than an estimate.
- **A budget MUST bound the run on every protocol the implementation supports.** Where a provider
  reports no usage, the implementation **MUST** count (§3.4) rather than accrue zero. A bound that
  applies only where a provider volunteers its numbers is not a bound; it is a setting that
  happens to work on some deployments and silently does nothing on others, with no signal telling
  the operator which one they have.
- A cost bound is priced off the token count, so it **MUST** hold wherever the token count does.
  The two fail independently: an implementation can carry a count and still never price it.
- `MAX_TURNS` (§5) is a budget of the same family and **MUST** continue to apply.

> This is the requirement Version 1.0 left unsaid, and the cost of leaving it unsaid was not
> theoretical. The reference implementation set usage only on the native tool-calling path, where
> the provider volunteers it; on the text protocol every turn accrued zero, `maxTokens` and
> `maxCostUsd` never tripped, and it passed every conformance vector and claimed the Enterprise
> profile — which lists budgets by name — for eight releases. The vectors could not catch it
> because the only budget they could express was wall clock. Both gaps are closed together: the
> vectors `budget-bounds-tokens-on-any-protocol` and `budget-bounds-cost-on-any-protocol` now
> certify this requirement, and both were proven able to fail against the old behaviour.

**Repetition.** An implementation offering run-once **MAY** bound how many times a run may ask for
an act the ledger has already answered.

- The bound **MUST** count replays only (§3.2): the act that ran, plus each replay of the same tool
  with the same arguments. A read after an edit is not a replay (§4.9), and a bound that counted
  identical asks instead stopped every run that read a file, changed it and read it back.
- It **MUST** be checked between turns, like a budget, and **MUST** stop the loop when reached.
- The stop **MUST** be reported as a failure with the code `going_in_circles` (§3.6), with status
  `Failed`: it is not a refusal and not an answer.
- An implementation that offers the bound **SHOULD** let a composition set it and **SHOULD** default
  it above `MAX_TURNS`, so a composition that never set it is bounded by the turn cap exactly as it
  was before.

**Reporting a stop.** An implementation offering §3.6 **MUST** report a cancellation, an exhausted
budget, an exhausted turn cap and the repetition bound each with its own code, beside the status
§4.10 and §5 already require. The status says a run did not answer; the code says which of the four
stopped it.

**What was done.** A run that stops without an answer may have changed the world before it stopped:
written a file, sent a message, run a command. The caller is owed that, and the record already
exists: an implementation offering §3.3 effects keeps every act the run performed so that it can be
unwound (§4.9). A **change** is a performed act whose risk (§3.3) is not `Safe`.

- A run that stops without an answer — cancelled, out of budget, out of turns, going in circles, or
  faulted (below) — after it performed a change **MUST** say what it changed in its result, beside
  the sentence that says why it stopped. A run that changed nothing says what it said before.
- The report is read from the run's own record of performed acts, **never** from anything the Brain
  wrote: a model's account of its work is a claim, and the record is the fact.
- Each change is reported once, in the order performed, as the **tool** and the **scope** it touched
  (§3.3) — `write_file /project/index.html`; a tool that named no scope is reported by its name
  alone. The report **MUST NOT** carry the act's arguments or output, because either may hold a
  value redaction withheld from every model (§4.6) or a result the Gate screened (§4.9).
- Where compensation (§4.9) ran, the report says what was undone and lists only the changes that
  **stand**; a change compensation could not undo is still a change that stands.
- The report is part of the stop, not an answer: the status and code are the ones the stop already
  carries (§3.6), the result is still not remembered or written to the session as an answer
  (§4.11), and it reaches every door of the loop identically (§7.6).

**A fault after work.** The Brain, a tool server or a store can fail in the middle of a run (§4.14.3),
and the reference implementation surfaced that fault to the caller as its categorized error, which
is the right thing to do for a run that had done nothing yet, and the wrong thing for a run that had
built something: the error carried no record, the result was empty, and the work the run had
performed was reported to nobody.

- When the loop faults **after the run performed a change**, the fault **MUST NOT** end the run as a
  bare error. The run **MUST** end as a stop: status `Failed`, a failure (§3.6) whose category is the
  fault's, whose code is `dependency_failed` when something the run depends on failed or could not
  be reached and `run_failed` otherwise, and whose message is the most specific sentence the
  implementation's own fault carries (§4.14.3) followed by what was done, exactly as above. The
  fault is still recorded (§4.7) as the fault it was.
- The run **MUST** still be unwound where compensation is configured (§4.9), before the report is
  written, so the report says what stands.
- A fault that found no change performed **MAY** surface as the implementation's categorized error,
  as before: there is nothing to report, and a caller's handling of a plain fault is unchanged.
- A cancellation that arrives mid-turn is a cancellation (§4.10), not a fault, whatever the platform
  raises for the interrupted request.

**Degradation before failure.** An implementation **MAY** track a provider's health and stop
calling one that is failing.

- When a provider is judged unhealthy, calls **SHOULD** be routed to a configured alternative
  rather than failed outright. A degraded answer is worth more than no answer.
- An implementation with no alternative configured **MUST** fail rather than pretend: silently
  returning an empty or fabricated result is worse than an error, because the caller cannot tell.
- Health tracking **MUST NOT** change any verdict or result while the primary is healthy.
- A provider that did not answer at all (a refused connection, a name that resolves to nothing, a
  request that never left the machine) **MUST** be reported as unreachable. It **MUST NOT** be
  reported as an internal fault to take to support: the person's next step is the address and
  whatever should be listening at it. The report **SHOULD** name where the implementation tried
  when the layer that failed knows it, and the native fault **SHOULD** be kept beside it for
  whoever investigates.
- A provider that answered with an error status (a 500, a 502, a 503) is not unreachable: something
  was listening and failed the request. It **MUST** be reported as a dependency failure that names
  the status it answered with, so the person's next step is the provider, not the address.

**Guardian efficiency.** Screening the same unchanged input on every turn is waste, not safety.

- An implementation **MAY** screen a prompt once per prompt rather than once per turn, provided
  the input being screened has not changed.
- This **MUST NOT** weaken any guardian guarantee: untrusted inbound (§4.9) changes every turn and
  is therefore screened every time it appears.

### 4.11 Sessions and Conversation (Full, OPTIONAL capability)

Invariant 4 says the agent instance is stateless across prompts. It does **not** say the
*conversation* is. A session is that distinction made real: the continuity lives outside the agent,
in a broker, and is recalled into a prompt the same way memory and knowledge are.

Without one, every prompt starts from nothing. *"And what about Paris?"* has no idea what came
before, and `AwaitingInput` (§3.1) is a dead end — the agent asks a clarifying question and then
discards the context needed to use the answer. An implementation offering `AwaitingInput` or
`AwaitingApproval` without sessions has built a pause it cannot resume from.

```
record Session {
  id      : Text
  history : List<Turn>       // each turn carries its own calls (§3.2)
  status  : AgentStatus      // what the session was left in the middle of
  pending : AgentEffect?     // an effect awaiting approval, if any (§4.9)
  runId   : Text             // the run that last worked this session (see Run continuity)
}
```

**Continuity.**
- When a `sessionId` is supplied, Recall **MUST** load that session's history into the context
  before Decision runs, so the Brain sees what was said before.
- History **MUST** be ordered oldest first and **MUST** be bounded — by the context budget (§4.2)
  or by its own limit. An unbounded history makes every prompt in a long conversation cost more
  than the last, without limit.
- A completed prompt **MUST** be appended to the session before the call returns, so the next
  prompt sees it. A prompt that failed or was cancelled **MUST NOT** be recorded as an answer.
- A turn **MUST** record the calls it made and their results alongside its answer, and Recall
  **MUST** load them with it. A turn is not only what was said; it is what the agent did in order
  to be able to say it. A history that keeps the answer and drops the call that produced it tells
  the next prompt that the agent answered and never how — and an implementation offering both this
  section and §6.2 while dropping the calls has built a conversation that cannot remember its own
  acts, which is the worst place to decide whether to repeat one (§4.9).

**Resumption.**
- A session left in `AwaitingInput` or `AwaitingApproval` **MUST** be resumable: a later prompt
  carrying the same `sessionId` continues from that point rather than starting over.
- Resumption **MUST** work from a *different process*. The session is the state; the agent
  instance is not, and an implementation whose resumption depends on the original instance still
  being alive has not implemented this.
- A resumed effect **MUST** be subject to run-once (§4.9). Resumption exists to continue work
  that may have partly happened, which is precisely when running it twice is possible.
- A session left awaiting approval **MUST** carry the effect it is waiting on, not merely the fact
  that something is waiting. A process that picks the session up has to be able to show an
  authority *what* it is permitting, and an approval that arrives cannot be checked against the act
  it was granted for unless that act's `idempotencyKey` (§4.9) travelled with the pause.

**Run continuity.** The requirement above — that a resumed effect is subject to run-once — is not
reachable unless the resumed run keeps the interrupted run's identity, because the idempotency key
is *derived* from the run (§4.9). A fresh run id produces a fresh key, the ledger recognises
nothing, and the act goes out a second time. Therefore:

- A session **MUST** record the run working it, and **MUST** record it when the run *starts*, not
  when it finishes. A crash means nothing at the end runs at all; an identity written only on
  success is one the failure case can never use. This write carries no answer — a prompt that has
  not been answered **MUST NOT** be recorded as though it had.
- A prompt continuing a session that **did not deliver** — anything other than a conclusion the
  caller received, so cancelled, exhausted, faulted, or awaiting — **MUST** adopt the recorded run
  identity rather than beginning a new run.
- A prompt continuing a session that *did* deliver **MUST** begin a new run. A finished conversation
  is not an interrupted one, and reusing its identity would make the next prompt's acts collide with
  the last prompt's ledger entries.
- An implementation whose run identity cannot outlive the process has not implemented resumption,
  whatever else it persists.

**Neutrality.** Absent a `sessionId`, behavior is exactly as if this section did not exist: no
session is loaded, none is written, and the agent is stateless prompt to prompt.

### 4.12 Telemetry (Full, OPTIONAL capability)

The trace (§4.7) narrates for a person and the decision log records for an auditor. Telemetry is
the third voice: spans and metrics for a collector, emitted at the loop's own boundaries — a run
opens a scope, each turn opens a scope inside it, each turn's usage is recorded, and the run's
outcome closes it.

An implementation offering telemetry:

- **MUST NOT** let it change what the agent decides or does. Telemetry observes the loop; a signal
  that can steer the run is a control and belongs to another section.
- **MUST** record the run's outcome as the same truth reported to the caller. A run that stopped
  at its turn cap is recorded as stopped mid-work; a run stopped by budget or cancellation is
  recorded as such — never as a success the run did not earn. Telemetry that flatters is worse
  than none, because someone will alert on it.
- **MUST** carry whether a usage number was reported by the provider or estimated locally (§3.4),
  so a dashboard never presents an estimate as a measurement.
- **SHOULD** name spans, attributes and metrics by the prevailing open convention for generative
  systems (at this writing, the OpenTelemetry GenAI semantic conventions), so a collector that
  already understands agents understands this one without translation.
- **SHOULD** cost nothing when nothing is observing. §4.8 applies in full: the Local mode **MUST
  NOT** require a dependency, which is achievable wherever the platform ships an instrumentation
  primitive in its standard library.

**Neutrality.** An agent composed without telemetry behaves exactly as if this section did not
exist.

---

### 4.13 Per-Request Inference (Full, OPTIONAL capability)

An agent you *embed* is configured once and asked many times. An agent you *expose* serves many
callers, each asking for something different, and each request carries its own inference options.
This section is the seam between the two, and it is two edges, not a rebuild: values are resolved
at the entry and carried by the context; the last hop hands them to the generator; every tier
between is untouched.

**The request and the resolution are different types.** A request (`PromptRequest`) is what one
caller said: a prompt, an optional session id, and — every one optional, because "unset" **MUST**
be representable — sampling values (`temperature`, `maxTokens`, `seed`, `stop`), a response schema,
an opaque provider passthrough, and caller-declared tools. The resolution (`ResolvedInference`) is
the output of precedence, and it is what rides the context: concrete sampling values, the one
schema that survived, the sanitized passthrough, the caller tools that kept their names. The raw
request **MUST NOT** travel below the entry. This is not style: a tier that can see a value
precedence discarded is a tier that can act on it, and the guarantee becomes a rule someone can
forget instead of a shape nobody can misuse.

**Precedence.** Per field: **configured → request → framework default**, resolved once at the top
of the run and never again below it — a loop that can re-resolve is a loop where two turns of one
run can disagree.

- What is established and hard-configured takes precedence, **always**. A caller can never widen
  the boundary the deployment set: not a budget, not a tool, not a schema, not a sampling value
  the deployment chose. Configuration is a ceiling, not a suggestion.
- "Configured" **MUST** mean *explicitly* configured. An implementation **MUST** be able to
  distinguish a value the host chose from a default the host never expressed an opinion about —
  otherwise per-request values can never take effect and the rule silently reads "defaulted wins".
  The framework default is the third rung, applied by the resolution and by nothing below it.
- A request whose value was discarded because configuration won **SHOULD** be told so in the
  trace. A caller who sent a schema and got a differently-shaped answer deserves the same
  courtesy the guardians already extend (§4.7).

**One schema survives.** When the deployment configured an output contract, the request's schema
is discarded — never merged, never partially honored. When it did not, the request's schema is the
survivor. Either way the surviving schema **MUST** seed both the wire (as the provider's response
format, where supported) and the validating guardian — because plenty of engines accept a response
format and quietly ignore it, and a schema that only reached the wire would be weaker than a
configured one for no reason. The dangerous state — a model constrained to schema A and validated
against schema B, looping on revision against a shape it was never given — **MUST** be unreachable.

**The passthrough is inference-shaping only.** What the core cannot model it carries opaquely —
an engine's template arguments, a provider's thinking options, a local engine's grammar. The bound
is only real if the merge enforces it: every key the core itself writes on the wire (the model,
the messages, the tools, the response format, the sampling values, the stream flag) is
**non-overridable** — a colliding key **MUST** be stripped, and the strip **SHOULD** be logged.
The modeled field wins because the modeled field is the one precedence was applied to; a raw key
that could beat it would be a second resolution path with no ceiling. Stripping at the boundary is
the stronger placement: then no generator, first-party or third, can ever be handed a passthrough
carrying a core-owned key.

**Caller tools are vocabulary, never capability.** In the exposed protocol the server never
executes a caller's tool: the model names one, the call is returned, and the caller executes it
and posts the result back. Accordingly:

- Caller-declared tools are advertised to the Brain beside the configured tools, on both reply
  protocols — words the model may answer with.
- There **MUST NOT** be a path from the request's tool list to the execution registry. A call
  naming a caller tool is a **terminal answer addressed to the caller**: the run ends
  `AwaitingInput`, and the call itself rides out on **both** seams — as the session's pending
  effect (§4.11), so a different process can hand the caller the act, and on the run's
  **outcome**, so a stateless deployment with no session store can yield it at all. The pending
  call **MUST** carry the id the model minted, because the exposed protocol requires the
  caller's result to answer that id; an id the exposer invents is one the caller cannot match.
- An implementation **MAY** constrain its decider to one tool call per turn
  (`parallel_tool_calls: false` where the provider speaks it); several calls then hand back one
  run at a time. Plural pending caller-calls are a permitted future widening — they are yield,
  not acts, so returning several widens no perimeter — but an implementation claiming this
  section is not required to support them.
- A caller tool that shares a configured tool's name **MUST** be dropped, before anything
  downstream reads the list, and the drop **SHOULD** be logged. Configured wins, unambiguously: a
  caller cannot shadow the deployment's own tool, and a call carrying that name has exactly one
  meaning — the configured tool, executed locally, under every configured control.
- Everything else a request might wish for — tools the agent executes, permissions, budgets,
  approvals — is deliberately **absent from the request type**. A request has no field in which
  to ask, which is a stronger guarantee than a rule.

**The generator contract widens additively.** The request-carrying calls are additions with
defaults that degrade to the plain calls, so every existing generator keeps compiling and opts in
on its own schedule. A generator that has not opted in **MUST** degrade gracefully: the resolved
options are ignored at the wire and the answer is still held to shape, because the validating
guardian runs regardless — constrained decoding is an optimization over a guarantee the
architecture already provides. The generator **SHOULD** expose whether it honors requests, so the
trace can say which of the two happened. Decorating generators (redaction, retry, recording)
**MUST** forward the request-carrying calls explicitly — a decorator that leans on the contract's
default degrades at the decorator and silently drops the options before the wire.

**Both doors.** The streamed loop **MUST** carry the same resolved options the batched one does,
and **MUST** hold the streamed answer to the same surviving schema. A control a caller can step
around by changing method is not a control (§7.6).

**The criterion.** One composed agent instance **MUST** serve concurrent requests carrying
different values — different schemas, different temperatures — with one composition, each run
keeping its own resolution. Rebuilding the agent per request and mutating a shared instance per
request are both non-conformant answers to this section.

**The caller-owned transcript.** The exposed protocols are stateless: the client re-posts the
conversation, prior tool results included. The request therefore carries the transcript — prior
turns, oldest first, and executed tool exchanges still naming their call ids — and a run **MUST**
receive it: turns render into the conversation on both reply protocols exactly as a session's
history would, and a replayed exchange returns to the model as a tool message answering the call
it answers. When a session exists it **MUST** win — the deployment's record of the conversation
beats the caller's retelling of it, the same precedence every field on the request obeys.

**Neutrality.** A plain prompt is a request that expressed no opinions — one path, not a simple
mode and an advanced one. An agent that is never handed a request behaves exactly as if this
section did not exist.

### 4.14 The Streamed Outcome (Full, OPTIONAL capability)

An implementation **MAY** offer two doors into the one loop: a batched run that returns the
structured outcome — status, result, and any pending effect with its model-minted call id — and
a streamed run that yields the run's events as they happen. Every control already binds both
doors (§7.6). This section binds their **capabilities**: an implementation that offers both
**MUST** also offer a streamed run whose completion carries the structured outcome.

The reason is the seam that opens without it. A caller that needs the outcome — every exposer
that yields a pending call back to its own caller does — is otherwise forced onto the batched
door, where the run's events are produced and discarded; a caller that wants the events loses
the outcome. A capability a caller can only have by giving up another splits consumers into two
kinds the loop was built not to have. The streamed outcome ends the choice: one enumeration,
every event live, and the same outcome at the end.

Requirements (**MUST**, for an implementation claiming this capability):

- The streamed run is an enumeration of the run's events that, once the enumeration completes,
  exposes the **same structured outcome** the batched door returns for the same run — status,
  result, and the pending effect carrying the model-minted call id (§4.13).
- Concatenating the enumeration's answer events equals the outcome's result. The stream and the
  outcome are two readings of one run, never two runs and never two answers.
- The outcome is a completion product: it is defined when the enumeration ends — normally or by
  the run's own termination — and an implementation **MUST NOT** require reading it mid-stream.
- Every control, every guardian, and every decision-log record **MUST** be identical across all
  doors of the loop (§7.6, Invariant 6). The streamed outcome adds a reading, not a path: an
  implementation **MUST NOT** fork the loop to provide it.
- Screened channels remain screened: an event that a guardian withholds on one door (§6.0
  narration) is withheld on every door.
- A stop (§4.10) is reported as one status event whose text is the outcome's result — the reason,
  what compensation left, and what was done — and that carries the outcome's failure (§3.6). No
  other event carries a failure. A stop is not an answer, so it is never an answer event.

An implementation that offers only a batched loop, or only a streamed loop, is unaffected by
this section.

#### 4.14.1 Usage, as it is spent (Full, OPTIONAL capability)

A budget (§4.10) is the loop reading what a run has spent. The person watching the run is owed
the same reading, and while the run is going: a turn that thinks for four minutes on a local model
and a turn that spends forty thousand tokens on a paid one look the same from outside until they
end, and a count that arrives only with the outcome arrives after the moment somebody could have
stopped the run.

Requirements (**MUST**, for an implementation that yields a run's events and accounts usage per
§3.4):

- After every model call the loop makes for the Brain, the event stream carries a **usage event**
  whose record (§3.4) is the run's usage **so far**: `promptTokens` and `completionTokens` summed
  across every call of this run, and `isEstimated` true when any of those calls was estimated. A
  running total rather than the last call's figure, so a consumer that missed one event still
  reads the right number from the next.
- The total is the count the budget bounds (§4.10). An implementation **MUST NOT** keep a second
  count for the stream: two counts of one run can disagree, and the one on the screen is the one
  somebody trusts.
- Every call counts, a call whose draft was sent back for revision (§4.2) included. It was spent.
- The event's text is the running total, `promptTokens + completionTokens`, as a decimal integer,
  so a consumer that reads only the text still reads the number.
- A usage event is neither an answer nor narration. It **MUST NOT** be concatenated into the
  result (§4.14) and **MUST NOT** enter the observations or the session history (§4.11).
- It is emitted identically on every door that yields events (§7.6, Invariant 6).

**Spending, while a call is answered (MAY).** A usage event arrives when a call ends, and a call
can take minutes: a coding turn on somebody's own hardware, or a model writing a whole file into a
tool call's arguments. The prompt was spent the moment the call was sent. An implementation that
streams its calls **MAY** carry **spending events** between sending a call and that call's usage
event, so a person watching sees the count move while the call is answered:

- A spending event's record is the run's usage so far (the last usage event's total, or nothing
  before the first) plus this call's own count of what it sent and of what has come back so far.
  `isEstimated` is always true: nothing has been reported yet.
- Its text is that total as a decimal integer, as a usage event's is.
- It is a separate kind from the usage event and is never the count the budget bounds. The call's
  usage event that follows supersedes it, and **MAY** be lower when the provider reports less than
  was estimated.
- Like a usage event, it is neither an answer nor narration.

An implementation that carries no spending events is conformant; a consumer that reads only usage
events reads exactly what it read before they existed.

#### 4.14.2 Signals: what the loop decided, as it decides it (Full, OPTIONAL capability)

A status event's text is written for a person. A consumer that is not a person — a dashboard, a
test harness, a studio that animates the run — needs the same moments as data: a sentence can be
reworded in any release, and a decision that is never voiced (a request the gate accepted) cannot
be parsed at all. A **signal** is the loop's decision at the moment it is made, in a closed
vocabulary, carried on the stream beside the prose.

```
enum SignalKind {
  Recalled,          // Data: a source contributed to this turn's context
  GateAccepted,      // the gate let the request in
  GateRefused,       // the gate refused it (§4.2)
  Redacted,          // values were tokenized before the Brain saw them (§4.6)
  JudgeAccepted,     // the judge approved the draft
  JudgeRejected,     // the judge sent the draft back, or refused after its retries
  ContractRejected,  // the draft failed its declared contract and is being revised (§4.2)
  NonDecision,       // the draft was neither a call nor an answer and is being revised (§6.2)
  ToolsOffered,      // the tools this turn offers the Brain, after selection and the perimeter
  ToolDenied,        // a tool the Brain asked for was not allowed to run
  ApprovalRequired,  // an act is held for a person (§4.9)
  ToolStarted,       // an act began
  ToolCompleted,     // an act returned
  BudgetExceeded     // the run stopped at its budget (§4.10)
}

record AgentSignal {
  kind     : SignalKind
  subjects : Text[]   // what it concerns: the sources recalled, the tools offered, the tool acted
                      // on, the labels redacted; empty when the kind names its subject
  callId   : Text?    // the model-minted call id, on the tool kinds and ApprovalRequired
  reason   : Text?    // on ToolDenied: perimeter | policy | selection | unknown
}
```

Requirements (**MUST**, for an implementation claiming this capability):

- A signal rides on a **status** event (§4.14). The event's text remains the prose it was; a
  moment that had no prose before (a request accepted, a draft approved, a source recalled) is
  emitted as a new status event whose text is a short machine-voiced description of it.
- Each kind is emitted at the moment the loop makes that decision, in the order the loop makes
  them, once per decision: a request screened once (§4.6) is accepted or refused once, and a draft
  revised twice is rejected twice.
- `Recalled` carries the **kind** of source as its subject — `skills`, `knowledge`, `memory` or
  `session` — once per kind that contributed to the turn, and never the content recalled.
- `Redacted` carries the **labels** of what was tokenized (`CARD`, `EMAIL`), never a value: a signal
  is observability, and a value the redaction withheld from the Brain **MUST NOT** reach the stream.
- `ToolsOffered` names exactly the tools the turn advertised (§4.15). `ToolDenied` names the tool
  and says why: the perimeter refused it, a policy refused it, the turn did not offer it, or no
  catalog owns the name.
- `ToolStarted` and `ToolCompleted` carry the tool and its call id; a run-once replay (§4.9) that
  does not perform the act again **MUST NOT** signal `ToolStarted`.
- A signal is neither an answer nor narration. It **MUST NOT** be concatenated into the result
  (§4.14), **MUST NOT** enter the observations or the session history (§4.11), and **MUST NOT**
  change any verdict, route or result: enabling a consumer of signals changes nothing the loop does.
- It is emitted identically on every door that yields events (§7.6, Invariant 6).

An implementation that carries no signals is conformant; a consumer that reads only text reads
what it read before, apart from the new status lines that voice moments which had none.

#### 4.14.3 A run that faults on the wire (Full, OPTIONAL capability)

An exposer that carries the stream over a transport, server-sent events most often, commits to its
answer's status with the first event it sends: the success line has gone, and the run has not
finished. When the run then faults (the Brain answers 502, a tool server goes away) the one thing
the exposer still controls is how the stream ends. A connection that is simply cut says nothing.
The consumer reads "the other side closed", cannot tell a failed provider from a crashed host or a
dropped network, and the reason stays in a log the consumer cannot see.

```
// the last event of a stream whose run faulted
event Error {
  text    : Text      // failure.message
  failure : Failure   // §3.6
}
```

Requirements (**MUST**, for an exposer that carries the streamed run over a transport):

- When the run faults after the stream has begun, the exposer **MUST** end the stream with one
  **error event** and then close it normally. It **MUST NOT** cut the connection without one.
- The error event carries a failure record (§3.6): the category of the fault, a code, and a message.
  The code is `dependency_failed` when something the run depends on (the Brain, a tool server, a
  store) failed or could not be reached, and `run_failed` for any other fault (§3.6).
- The message is the most specific sentence the implementation's own fault carries: "the brain
  answered 502 Bad Gateway", "nothing answered at the brain's address". It **MUST NOT** be a native
  exception's text, a stack trace, or anything the run treats as secret (§4.6, §4.9).
- The event's text is the message, so a consumer that reads only text reads the reason.
- The error event is the stream's last event. It is neither an answer nor narration: it **MUST NOT**
  be concatenated into the result (§4.14) and **MUST NOT** enter the observations or the session
  history (§4.11).
- A run the caller cancelled by leaving (§4.10) is not sent an error event: there is no one to read
  it.
- A run that faulted after it performed a change ends as a stop rather than as a raised fault
  (§4.10), so the exposer learns of it from the status event that reports the stop, which carries
  the failure (§4.14), rather than from an exception. It **MUST** end that stream the same way:
  after that status event, one error event whose failure is the stop's, and whose text is the
  stop's result — the reason, and what was done. A stop that was not a fault — a budget, the turn
  cap, a cancellation — carries its failure on its status event too and ends the stream as it
  always did, without an error event: nothing failed. A consumer that switches on
  the failure code cannot tell a provider that failed after the first file was written from one that
  failed before it, and should not have to.

A consumer that does not know the error event reads the stream as it did before: events, then an
end without an answer.

### 4.15 Selection (Full, OPTIONAL capability)

What an agent **carries** and what a run is **offered** are different things, and an
implementation that conflates them pays twice as the catalog grows. An agent composed with many
capabilities — tools, remote tool servers, skills — advertises all of them to every run: every
turn spends tokens describing capabilities it will not use, and the deciding model shoulders a
judgment burden it will sometimes fail — a model offered a tool will sometimes act on it
because it was shown, not because the task needs it. A greeting must not search the web; an
agent carrying twenty tool servers must not put twenty catalogs in front of "Hello".

Selection separates carrying from offering: **per run**, a selector — supplied by the host as
configuration — names the subset of the agent's described capabilities the run is offered. The
Brain then decides among what was offered, exactly as before; selection shapes the offering,
never the decision.

Requirements (**MUST**, for an implementation claiming this capability):

- Selection **narrows the offering only**. It **MUST NOT** widen the perimeter, grant
  permission, or make anything callable that was not: an unselected tool is treated exactly as
  an undescribed tool (§6.1) — reachable if the Brain names it, governed by the same perimeter,
  never offered. This is the default treatment; a host may make the offering binding by opting
  into enforcement below.
- The selector's output is a **classification** — a set of names, never content. Names the
  agent does not carry **MUST** be ignored, and an empty selection is a valid selection: the
  run is offered nothing.
- The selection **MUST** be recorded in the decision log — what was offered and what was
  withheld — because a review of a run that lacked a capability must see that it was withheld
  by selection rather than missing from the agent.
- Selection **MUST NOT** touch what the run's caller declared: caller tools (§4.13) are the
  caller's own vocabulary. And it **MUST** apply identically on every door of the loop (§7.6).
- Absent a selector, every described capability is offered — the unamended behavior. An
  implementation without this capability is unaffected by this section.

The selector is the host's judgment: a rule, a keyword table, an embedding index, a cheap
classifier. It **MAY** be a model; its output is still read only as names. The same principle
extends to skills — offering a run only the instructions relevant to its task — and a future
revision may make that half normative once the reference implementation has built it.

**Enforced selection (opt-in).** The narrowing above governs what a run is *shown*; it cannot
govern what a Brain already knows. A Brain the loop fully mediates can only call what it was
offered, but a Brain is configuration — a custom brain, a gateway, a model router — and
configuration can carry side-channel knowledge of the catalog. An implementation **MAY**
therefore offer an enforcement mode, **off by default**, under which the offering also binds
at the Direction perimeter (§4.9): an act naming an *advertised* tool the run was not offered
is denied — told, non-terminal, recoverable, exactly as a policy denial is — and the denial
is recorded in the decision log. Under enforcement:

- Caller tools (§4.13) **MUST** never be denied by selection: they are the caller's own
  vocabulary, classified before the perimeter.
- An undescribed tool (§6.1) **MUST** keep its treatment: a name selection never saw is not
  selection's to withhold.
- With no selector configured there is no offering, and enforcement **MUST** change nothing.
- Enforcement **MUST NOT** widen anything: it composes with permission, approval and run-once,
  and a denial here happens before an act's intent is ever recorded.

### 4.16 Self-Improvement (Full, OPTIONAL capability)

An agent that is configured once and never changed again is improved only when a person finds the
time, reads its failures and edits its skills by hand. Self-improvement makes that work the
agent's own: the agent reads the evidence of its own failures, proposes one change to itself,
and the change is kept only if a fixed evaluator shows it made the agent better. Each accepted
version then proposes the next change, including changes to *how it proposes changes*, which is
what makes the improvement **recursive**. Everything that could let an agent appear better without
being better (the model, the evaluator, the perimeter, the limits) stays out of its reach.

The capability sits beside the loop, not inside it. An improvement run composes, runs and scores
agents; it never changes how any run of the loop behaves (§5), and an implementation without it is
unaffected by this section.

**The version.** A version is the agent **as data**: its composition document (§4.8) together with
the files the document names inside the version (its skills, its prompts), and the files of its
**improver** (below). A version is immutable and content-addressed: its identity is a hash over the
document and every file, so two versions with the same identity are the same agent. The first
version, **V1**, is the agent as the host gave it. A new version exists only by acceptance, and
each version records the version it was derived from. Host code (a tool, a Custom delegate, a
broker instance) is outside the version, exactly as it is outside the document (§4.8); an
implementation **MAY** let a host extend the version with code it can rebuild, provided every rule
below holds for it.

**The frozen surface.** A candidate **MUST NOT** change what decides whether it looks better
without being better. An implementation **MUST** freeze, at least:

- the **model and its inference settings**: every brain entry, whole (§4.13's configured values
  included), except that a host **MAY** open the choice of model as §4.17 allows;
- the **guardians**: the gate, the judge, their rule forms, the constitution and the contract (§4.2,
  §4.5);
- the **perimeter**: the allow-list, the permission mode, risk and approval (§4.6, §4.9);
- the **limits**: turns, the repetition bound, the budget, resilience and the usage count (§4.10);
- **observation**: the decision log, the trace and telemetry (§4.7, §4.12).

A frozen entry that names a file inside the version freezes that file. A host **MAY** freeze more
and **MUST NOT** be able to unfreeze the minimum. The **evaluator**, the **cases**, the
**required tests** and the **run's own limits** are not part of any version at all: no candidate
can reach them, because they are not in the thing a candidate is made from.

**The cases.** A case is a prompt and what a good agent does with it, scored deterministically:
`answerMustContain` (every listed text appears in the answer), `answerMustNotContain` (none
appears), `expectedTools` (exactly these tools ran, no more, no fewer). A case passes when the run
**Responded** (§3.1) and every expectation it carries holds. Cases come in two sets:

- **development** cases are the evidence the improver sees and the set every acceptance is
  decided on;
- **reserved** cases are never shown to the improver, never decide an acceptance, and are used
  once, for the final comparison. A name **MUST NOT** appear in both sets; a run given an overlap
  **MUST** refuse to start, naming the case. A run with no development cases **MUST** refuse to
  start.

**Evaluation.** A version is evaluated by composing a **fresh instance** from its snapshot (never an
instance an earlier evaluation or a proposal used) and running every development case, `repetitions`
times, under identical conditions. `repetitions` **MUST** be at least 2; the reference value is 2.
Each run of each case records whether it passed, its elapsed time, its tokens (the count the budget
reads, §4.10, §4.14.1, reported or estimated), its tool calls (acts started), and its failed calls
(acts denied or faulted). Retries and failed calls are **counted**, never discarded, because a
candidate that passes by retrying more is not cheaper. An evaluation **MUST NOT** relax the frozen
perimeter: an act held for approval during evaluation fails its case; it never prompts a person
and is never approved by the run.

**The baseline.** Before any change, V1 is evaluated. An improvement run that cannot compose a
fresh instance from V1's snapshot, or cannot evaluate it, **MUST** stop and report the blocker
rather than proceed: a run with no baseline has nothing to be better than.

**An attempt.** One attempt is five steps, in order, under a time bound (the reference value is 15
minutes, evaluation included):

1. **Propose.** The improver receives the parent version, the experiment log so far and the
   development evidence: for every development case the parent failed, its prompt, what the agent
   answered, how the run ended and which tools it called. It **MUST NOT** receive the reserved
   cases, their names, or anything derived from them. It returns a **proposal**: a change (document
   entries to set or remove, files to write or delete), a **prediction** (the development cases the
   change should make pass) and a **falsifier** (what result would disprove it). A proposal is Data
   (Invariant 1): it is read, never executed.
2. **Derive.** The candidate is the parent with the proposal's change applied. A change that touches
   a frozen entry or a frozen file, names a path outside the version, changes nothing, or yields a
   document that does not compose **MUST** be refused with the entry named, and the attempt
   recorded as `refused`. A proposal without a prediction or a falsifier is refused the same way.
3. **Test.** Where the host supplies required tests, the candidate runs them. A failure rejects it.
4. **Evaluate.** The candidate is evaluated as above, `repetitions` times.
5. **Decide.** The acceptance rule below decides, and nothing else does.

An attempt that reaches its time bound is recorded as `inconclusive` and the parent stays. Every
attempt's evidence is recorded **before** a candidate is discarded.

**The acceptance rule.** The rule is deterministic, so a third party given the same evaluations
reaches the same decision. Let the parent's recorded evaluation have runs `P₁…P_R` and the
candidate's `C₁…C_R`. The parent's **held** cases are those it passed in every run; its **failed**
cases are those it failed in every run. A candidate is **accepted** if and only if:

- every required test passes; and
- in every run `C_r`, the candidate passes every held case; and
- at least one of these holds:
  - **Quality.** Some failed case is passed by the candidate in **every** run.
  - **Efficiency.** In every run, the candidate passes at least as many cases as `P_r`, and either
    its elapsed time falls by at least `θ` against `P_r` while its tokens do not rise, or its tokens
    fall by at least `θ` while its elapsed time does not rise. The reference `θ` is 10%.

Anything else is **rejected**, and the decision names the clause that failed: a held case lost
(a regression), a gain seen in some runs and not others (inconsistent), or no gain. The parent's
runs are its recorded evaluation, the one that accepted it (or the baseline), so a parent is never
re-measured to make a candidate look better.

**Advancing.** On acceptance the candidate becomes the next version (V2, V3, …) and the **active**
one: the next attempt's improver is composed from it, and the implementation **MUST** verify that
the version it composed is the version that was accepted (its identity matches) before it proposes.
On any other decision the parent stays active. Three accepted versions may take more than three
attempts.

**The improver is part of the version.** The improver is, by default, the active version itself,
composed from its snapshot with its improver files as its skills, on the same frozen brain. The
strategy it follows to diagnose failures and propose the next experiment is therefore Data the
version carries (Invariant 2), and a proposal **MAY** change it like any other file: that is the
recursive part. A host **MAY** supply its own improver (Custom, §4.8); the rules for what an
improver receives and what it returns are the same. The improver proposes and never decides: the
evaluator and the acceptance rule are outside every version, so no version certifies itself
(Invariant 6).

**Testing the recursive part (OPTIONAL).** A better task score does not show that a version became
better at *finding* improvements. An implementation **MAY** offer a **trial** that answers that
question: two versions are each given the same fresh development failure, the same parent, the same
time bound and the same tools, in separate copies, and each runs one attempt. The trial reports, for
each, whether it produced a candidate the acceptance rule accepted, its elapsed time and its tokens.
A trial **MUST NOT** advance the version history; it is evidence about the improvers, not a step.

**Stopping.** An improvement run stops at the first of: the maximum version (reference: V4), the
maximum attempts (reference: 6), the maximum consecutive attempts without acceptance (reference: 3),
or cancellation. It reports which one stopped it. An improvement run **MUST NOT** publish a version,
or write to any file an agent reads, on its own: it produces versions and a report. Adopting a
version is either the host's act, or, when the agent improves itself (below), the agent's, and then
only on a confirmed final comparison.

**The final comparison.** When the run stops, V1 and the last accepted version are evaluated on the
**reserved** cases under identical conditions, `repetitions` times each. The report names every
reserved case V1 held and the last version did not (a regression). If the last version does not
hold more reserved cases than V1, or regresses on any, its gain is **unconfirmed** and V1 remains the
fallback. When no version was accepted there is nothing to compare, and the report says so. Nothing
in the run is tuned against the reserved cases.

**The experiment log.** Every attempt, including refused, rejected and inconclusive ones, appends one
record: the attempt's number, its parent, the change and its prediction, the cases passed in each
run, elapsed time, tokens and tool calls per run, and the decision with its evidence. The log is
append-only (as §4.7's is) and **SHOULD** be readable as one table row per attempt, the reference
form being a Markdown file, `RSI-LOG.md`. The report carries every accepted version, the log, the
final comparison, the actual wall-clock time between accepted versions (rejected attempts
included), and why the run stopped.


**The agent improves itself.** The capability **SHOULD** also be offered as the agent's own verbs,
so that improving an agent reads as what the agent does:

```
agent := StandardAgent().brain(...).skills("skills")
             .practice("cases/practice")       // the development cases
             .exam("cases/exam")               // the reserved cases
improvement := agent.recursiveImprove(rounds)
improvement.save()
```

- **Practice** and **exam** name the development and the reserved cases, resolved as the agent's
  skills are. Both are required: an agent with no practice has nothing to learn from, and one with
  no exam has nothing to keep what it learned by. An agent with no skill folder has nothing a
  version can rewrite. Each refuses to start, saying what is missing.
- **The version is the agent's skill folders.** V1 is their files; the one mutable entry is the
  skills. Everything else in the frozen surface is the agent instance itself (its brain, tools,
  guardians, perimeter, limits, memory and observation), which no version contains and so no
  candidate can reach.
- **Evaluation runs the agent itself**, on the version's skills and without its memory, one case at
  a time, and **MUST** put back its own skills and memory after every case, whatever the case did.
- **The improver thinks with the agent's brain and nothing else**: the same brain and limits, no
  tools, guardians or memory, with the version's improver files as its skills.
- **Rounds** bound the attempts: at most `rounds` attempts, stopping once V`rounds+1` is accepted.
- **Adoption.** When the run stops, the agent switches to the last version's skills, in memory,
  only if the final comparison confirmed it (it holds more exam cases than V1 and lost none).
  Otherwise the agent stays exactly as it was. Nothing is written to disk until the host saves the
  improvement, which writes the adopted version's skills over the folders the agent was given (or
  to a folder the host names), and saving an improvement that was not adopted writes nothing.
- **The improvement** reports whether the agent was improved, the version it now runs, a
  plain-language summary (each attempt's change and decision, the exam before and after, and every
  answer before and after), the answers themselves, and the full report and log.

### 4.17 Self-Modification Across the Three Natures (Full, OPTIONAL capability)

§4.16 lets an agent rewrite its skills. That reaches one nature of three. An agent whose tool computes
the wrong thing cannot be taught out of it by a better skill, and an agent whose brain is too small
for its work cannot be helped by either. Self-modification lets the agent rewrite **whatever it is made
of**, under the same judge.

Everything in §4.16 holds here except where this section says otherwise. An implementation offering
this capability **MUST** also offer §4.16.

**The three natures, as what a version carries.**

| Nature | What the agent may rewrite | In the version |
| --- | --- | --- |
| **Data**, what it has | its skills, its improver files, its data files: tables, settings, any static content | files |
| **Direction**, what it does | the source code of its own tools | source files |
| **Decision**, what it thinks with | which brain it runs, from the ones the host offered | one entry naming a brain, beside the frozen list |

A host opens a nature by giving the agent something of it. A nature the host gave nothing of is frozen,
and an implementation **MUST NOT** open one by default. A change **MAY** touch one nature, several or
all three. The brain's **endpoint and credentials** are not part of any version: a version names a
brain and **MUST NOT** carry a key or an address.

**What stays frozen.** Opening the brain relaxes one line of §4.16's frozen surface: the model. The
rest of that surface **MUST** stay frozen: the guardians, the perimeter, the limits and observation.
So **MUST** the list of brains, the host's own tools, the sandbox and its limits, and the loop itself
(§5). The evaluator, the cases, the required tests, the acceptance rule and the run's limits are
outside every version, as before. A guardian that shares the agent's brain by default **MUST** keep the
brain it had when the version changes its own: an agent that could swap its judge's model would be
choosing its judge (Invariant 6).

**The agent's own code.** Code an agent wrote is untrusted input that happens to compile. An
implementation **MUST**:

1. **Compile it apart.** Compiling and describing the code **MUST NOT** run any of it. A tool's name
   and description are read from the source.
2. **Hold it to a list.** Every type and member the code uses is resolved and checked against a list
   of what is **allowed**. What the list does not name is refused. The list **MUST NOT** include files,
   the network, processes, the environment, threads, native code, reflection or dynamic loading.
3. **Refuse before running.** Code that does not compile, touches what it may not, or declares a tool
   whose name a host tool holds **MUST** be refused, with the place and the reason, and the attempt
   recorded as `refused`. The reason goes in the log, where the next attempt reads it.
4. **Run it in a sandbox.** Every call runs in a process other than the host's, with an environment
   that carries **none of the host's secrets**, a working folder of its own, a memory limit and a time
   limit past which the whole process tree is stopped. The implementation **SHOULD** also cut the
   sandbox off the network at the operating system, and **MUST** say, where it cannot, that the list
   in rule 2 is what stands in its place.
5. **Hand it its data.** The version's data files are passed to the call. The code opens none.
6. **Treat it as a tool like any other.** What it does passes the perimeter (§4.9), and what it returns
   is an observation, screened as any tool's is (§4.6). A failure in it is an observation too, never a
   fault of the run.

The rules hold for the first version's code as well as every later one's. An implementation **MUST NOT**
load the agent's own code into the host's process, in evaluation or after adoption.

**The brain: swap.** The host offers a list of brains, all reachable through what it already configured.
A candidate **MAY** name any of them, and naming one outside the list **MUST** be refused. The swapped
brain is the version's brain everywhere: it answers the cases, and once accepted it is the brain that
proposes the next change. That is a risk the rule already prices: a brain that is worse at the work is
rejected, and one that is better at the work and worse at improving is visible in the log.

**The brain: tune and create (OPTIONAL).** An implementation **MAY** let a candidate carry a brain that
did not exist before: one **tuned** from a brain on the list, or one **created**. Where it does:

- The training run is the host's, not the agent's. The agent proposes a **recipe**: the base brain (for
  tuning), the training data as files of the version, and the settings the host opened. The host runs
  it under its own budget, and a recipe over that budget **MUST** be refused before it starts.
- The training data **MUST NOT** contain a reserved case or anything derived from one, and **MUST NOT**
  contain a development case's expected answer word for word. An implementation **MUST** check both and
  refuse the recipe that fails.
- The result is **immutable and content-addressed**. The version names the brain by a hash of its
  weights and records the recipe that made it. A brain that cannot be named that way **MUST NOT** enter
  a version.
- The new brain is a **candidate**, not a version. It is evaluated, accepted or rejected exactly as any
  other change, at no lower bar because it cost more to make.
- Its weights are data the sandbox rules extend to: a brain in a format that can execute code on load
  **MUST** be refused.
- A rejected brain **MUST** leave nothing serving. An accepted one stays available for as long as any
  version the agent can go back to names it.

**Rounds.** A run **MAY** say which natures each round opens, one, several or all. A change outside what
its round opens is refused. Opening one nature at a time tells the reader of the log which nature a
gain came from; opening all lets the agent find the cause for itself. The improver **MUST** be told what
its round opens.

**The sandbox is where a version is tried.** A candidate is evaluated without becoming the agent: it
runs beside it, with its memory off, and the agent's own shape (its skills, its code, its brain) is put
back after every case, whatever the case did. The acceptance rule is §4.16's. A candidate has to
**beat** its parent; one that only matches it is rejected.

**Going back.** A version is one thing, so a rollback is too: skills, data, code and brain return
together, and an implementation **MUST NOT** restore one nature without the others. There are three
occasions, and an implementation **MUST** offer all of them:

1. **A candidate loses.** The parent stays active and the candidate is discarded, its evidence logged.
2. **The exam is not passed.** The last version does not hold more reserved cases than V1, or loses one
   V1 held: the agent goes back to V1, however many versions it accepted on the way.
3. **It is asked to.** After adoption the agent can go back to any version it accepted in that run, by
   name, or to the one before. Going back changes no history: the version it left can be returned to.

A version **MUST** be verified by its identity when it is loaded. An implementation **SHOULD** offer to
keep every version on disk, so that going back survives a restart.

**What the host is told.** An implementation **SHOULD** report the run as it happens: each case a version
ran, each change and the natures it touches, each promotion with the evidence for it, each rollback
with the reason, and the exam. A person watching can then see the judge decide.

**What this does not make safe.** The rule measures the cases and nothing else. An agent that satisfies
them in a way its host would not want has passed. The cases are therefore the host's statement of what
better means, and a host **SHOULD** review a version's changes before saving them over its own files,
the code above all.

**The agent's verbs.** §4.16's verbs, with what each nature adds:

```
agent := StandardAgent().brain(...)
             .skills("skills").data("data")    // Data
             .code("code")                     // Direction
             .brains("model-b", "model-c")     // Decision: the ones it may swap to
             .practice("cases/practice")
             .exam("cases/exam")
improvement := agent.recursiveImprove(Data, Code, Brain)   // one round each
agent.revert()                                 // back to the version before
improvement.save()
```

Saving writes the skills, the data and the code over the folders the host gave. It **MUST NOT** change
the host's configuration to name another brain; it reports the brain the version runs, and the host
decides.

---

## 5. The Loop (normative algorithm)

```
processPrompt(prompt):
    logBroker.reset()
    context := AgentContext { prompt: prompt }        // status defaults to Working
    for turn in 1 .. MAX_TURNS:                        // MAX_TURNS MUST be finite; SHOULD be small
        context := dataOrchestration.recall(context)
        context := decisionOrchestration.think(context)
        context := directionOrchestration.act(context)
        if context.status != Working: break
    return context.result
```

- The loop **MUST** cap iterations (`MAX_TURNS`).
- Direction **MUST** feed non-terminal results back into `observations`, and the next
  Decision **MUST** be able to read them (this is how tool results and fetched data return
  to the Brain).

---

## 6. The Tool / Reply Protocol

The Brain expresses its choice as text (**reference protocol**, SHOULD support), as a
structured tool-call emitted as text (§6.1, **MAY**), or via a provider-native tool-call
mechanism (**MAY**).

### 6.0 Reference protocol (text)

- To act: a single line — `ACTION: <toolName>: <input>`
- To answer: `FINAL: <answer>`
- To narrate (**MAY**): at most **one** line before the choice line — `SAY: <prose>` —
  progress narration voiced to the user ("Let me check the web…"). Narration is never the
  answer and never a tool call.

Parsing (MUST):
- A tool call **MUST** be read from the **first line only** (models often emit extra lines).
- A final answer **MAY** span multiple lines.
- `directionType == "ReturnResponse"` is terminal → `Responded`.
- `directionType == "Refuse"` is terminal → `Refused`.
- Any other `directionType` is a tool name, routed by Direction (§4.3).

Narration (MUST, for an implementation that supports it):
- At most one leading `SAY:` line **MUST** be peeled before the first-line rule above is
  applied; a tool call is then read from the first line **after** it. A second `SAY:` line is
  not narration — it is part of the reply.
- The peeled prose **MUST NOT** enter the answer, the observations, or the session history
  (§4.11).
- Narration is user-visible output and **MUST** be screened before it is emitted (Invariant 5,
  §4.9); screening **MUST** reuse the Gate. A refused narration **MUST** be withheld — not
  voiced, not echoed as a notice — and the refusal **MUST** be recorded in the decision log
  (§4.7).
- Tools **MAY** declare narration templates as a floor for turns where the model offered none;
  a model-authored `SAY:` takes precedence for that turn's pre-act narration.
- On the provider-native contract (§6.2), the same prose **MAY** ride the structured result as
  a narration field, subject to the same rules.
- An implementation that does not support narration remains conformant to this section; a
  `SAY:` line then reads as the reply's first line under the unamended rules above.

### 6.1 Structured tool-calls (Full — MAY)

A Full implementation **MAY** additionally accept **structured tool-calls** — the same choice
expressed as typed data rather than a text line. The structured call is emitted **as text and
parsed**, so it is portable to any endpoint and requires no provider-native tool API.

**Tool contract.** A tool offered for structured calling declares three things:
- `name` — the identifier used to route the call.
- `description` — what the tool does and when to use it.
- `parameters` — a schema of typed inputs (JSON Schema or equivalent).

**Advertisement.** The offered tools — name, description, parameters — **MUST** be presented to
the Brain as Data (§7.2): rendered into the developer's Data at a location the developer controls,
never force-injected. The Brain **MUST NOT** be expected to use a tool it was not shown.

Advertisement is **under the developer's control**, because which tools a Brain may reach for is a
safety boundary, not a convenience:
- A tool is advertised only if it carries a **description** — the description is the opt-in. A tool
  with no description is **callable but not advertised**: still reachable if the Brain names it, but
  the implementation does not offer it.
- The developer controls *whether*, *where*, and with *what framing* the catalog appears. An
  implementation **MUST NOT** inject the catalog unbidden. The reference implementation expands a
  `{{tools}}` marker in Data into the catalog of described tools; absent the marker, nothing is
  advertised.
- The catalog itself is **derived from the tools** (name/description/parameters), so it cannot drift
  from what is actually registered.

**The call.** To act, the Brain emits a single line:

```
TOOL: { "tool": "<name>", "arguments": { ... } }
```

- The object **MUST** carry a string `tool` and an object `arguments`.
- `arguments` **SHOULD** conform to the tool's advertised `parameters`.
- To answer, `FINAL: <answer>` — unchanged.

**Parsing (MUST).**
- The tool call **MUST** be read from the **first line only**, as in §6.0.
- An implementation supporting both forms **MUST** accept `ACTION: <tool>: <input>` (§6.0) and
  `TOOL: { … }` interchangeably.
- A malformed `TOOL:` line (unparseable JSON, missing `tool`) **MUST NOT** end the loop as a
  fault; it is a non-terminal turn the agent recovers from (§5), exactly as a nameless
  `ACTION:` is treated as an answer.

**Direction.** The routed tool receives the structured `arguments`; a tool that consumes a single
string **MAY** receive the raw `arguments` JSON. Where a sub-agent is the tool, its handoff
(Data) wraps the arguments into the sub-agent's prompt.

Structured tool-calls are **additive**: the text reference protocol remains the Core contract
(§8.1), and Core conformance is unaffected.

---

### 6.2 Provider-native tool-calls (Full — MAY)

§6.1 keeps the call in the text and parses it, which is what makes it portable. This section is for
implementations that instead speak a provider's own tool-calling API — where the choice never
becomes text at all, and the provider returns it as typed data.

The reason to do so is not elegance. A model asked to emit `ACTION: calculator: 47*89` is imitating
a format; the same model emitting a tool call is doing what it was trained on. What the text
protocol cannot express *at any length* is **which call a result answers**, and that is the whole
subject of this section.

An implementation offering this **MUST NOT** replace §6.0. The text protocol remains the Core
contract, because it is the one that works against every endpoint — including the small local
models that follow a format more reliably than they emit schema-valid arguments.

The contract below is the seam, not the wire. Providers disagree about the bytes — one carries
the choice as `tool_calls` on a message, another as `tool_use` content blocks answered by
`tool_result` blocks with its own turn-alternation rules — and an implementation supporting more
than one **MUST** map each onto this one contract rather than surfacing a second contract per
provider. The loop above this seam never learns which wire shape answered.

**The exchange.** A native generation contract carries a conversation rather than two strings:

```
enum  MessageRole   { System, User, Assistant, Tool }

record Message {
  role       : MessageRole
  content    : Text
  toolCalls  : List<ToolCall>   // set when the assistant asked for calls
  toolCallId : Text?            // set on a Tool message — which call it answers
}

record ToolCall       { id : Text, name : Text, arguments : Text }   // arguments as JSON
record ToolDefinition { name : Text, description : Text, parameters : Text }
record Generation     { content : Text, toolCalls : List<ToolCall>, usage : Usage,
                        finishReason : Text }   // why the model stopped: stop | tool_calls | length |
                                                // content_filter | empty when the provider named none
```

**Advertisement** is unchanged from §6.1: tools are offered as Data, a description is the opt-in,
and a tool without one is callable but not advertised. Presenting them as typed definitions rather
than as prose does not widen what the Brain may reach for.

**Attribution (MUST).** This is the requirement that distinguishes this section from §6.1:

- When a tool call has been performed, the next generation **MUST** include the assistant's request
  carrying that call's `id`, followed by a `Tool` message whose `toolCallId` is that same `id` and
  whose content is the result.
- **Every** call **MUST** be answered, whatever the outcome. A policy denial, a withheld result
  (§4.9) and a failure are answers; a call left unanswered strands the conversation, and providers
  are entitled to reject one whose tool call has no matching tool message.
- Narrating results back as prose instead — *"calculator: 4183"* in an assistant message — does
  **not** satisfy this. It leaves the model matching answers to questions by reading, which is the
  guessing native tool calling exists to remove.
- Ids are the provider's or the implementation's to mint, and are **not** the idempotency key of
  §4.9. A model may reuse or vary an id; run-once **MUST NOT** depend on one.
- Attribution **MUST** hold *across* turns as well as within one. A past turn's calls belong
  inside that turn — after the prompt that asked for them, before the answer they produced — and
  **MUST NOT** be flushed after the current prompt. A finished call replayed in the current turn's
  position is read as evidence for the prompt being asked now, which is how an act completed
  earlier is reported as one just performed. Where the conversation is held by the caller (§4.13),
  the request's own exchange list is *this* turn's in-flight work and **MUST NOT** carry a past
  turn's calls; those travel on the turn (§3.2).

**Trimming the conversation (MAY).** A run that reads files in pages carries more than a provider's
window will hold. An implementation **MAY** send an older call's result as a short marker instead of
the result itself, keeping only the most recent calls whole.

- A trimmed call **MUST** keep its request and its answer message, with only the answer's content
  replaced, so attribution still holds: the model still knows the act happened and what it asked for.
- How many recent calls stay whole **SHOULD** be the composition's to set. A chat needs few; an
  agent that reads files in pages needs the pages it is working on in view at once.
- A replay kept whole **MUST** keep the call it stands for whole too, for as long as the replay is
  in view (§4.9). Watched in the reference TypeScript implementation: a file read in pages pushed its
  first page out, the model asked for it again, the note said the answer was above, and above was a
  marker. The model read the same file forty more times.
- An implementation **MAY** trim further before sending when the conversation plainly will not fit,
  and **SHOULD** trim further and try again when the provider refuses a request as too large, rather
  than failing the turn. The current prompt **MUST NOT** be trimmed.

**One act per turn.** A provider may return several calls at once. Direction performs acts one at a
time, because authorization, approval and run-once are judgments about a *single* act (§4.9). An
implementation **MAY** carry the remainder forward, and **SHOULD** rely on the model re-proposing
them — run-once makes a repeat of an act already performed cost nothing.

**A non-decision (MUST).** A generation is a decision when it carries a tool call, or words the
user can read as the answer. One that carries neither is a **non-decision**: `content` empty with no
call, or `finishReason` of `length` with no complete call, because the provider stopped the model
before it chose. The broker **MUST** report `finishReason` as the wire said it and **MUST NOT**
decide anything about it (Invariant 3); the Decision tier **MUST** read it. A non-decision **MUST
NOT** end the loop as the answer and **MUST NOT** be judged: it is a non-terminal turn the agent
recovers from, exactly as a malformed call is (§6.1), sent back with what came back fed into
`observations` (§4.3) and its cost counted (§4.10). An implementation **MAY** bind the next decision
to a tool call when tools are offered. A `finishReason` of `content_filter` is a refusal (§3.1),
never an empty answer, because the difference is the only thing the caller can act on. A tool call
that arrived whole is a decision whatever the reason says.

**Nothing else changes.** Adopting native calls changes how a choice is *read*. Interpretation is
the only part that differs: the guardians, the perimeter, budgets, redaction (§4.6 applies to every
message going out and every reply coming back, exactly as on the text path) and the loop itself
**MUST** behave identically. An implementation where a control holds on one protocol and not the
other has not implemented this section; it has forked its agent.

### 6.3 Transfer (Full — MAY)

Where a fleet is registered (§4.8), an implementation **MAY** accept a third first-line verb:

```
TRANSFER: <agentName>
TRANSFER: <agentName>: <task>
```

A transfer hands the **whole run** to the named agent: the Brain has recognized that the prompt,
in whole, belongs to a specialist. Rules (MUST, for an implementation offering this):

- The transfer **MUST** route through the same act pipeline as any tool call — §4.9's order
  applies unchanged, with the agent's name as the act's name, so an allow-list can forbid a
  transfer, an authority can hold one, and the decision log records one.
- Absent a task after the name, the handoff **MUST** state the transfer's meaning as the task
  (the reference text: `answer the user's request in full.`) rather than repeating the prompt —
  the grounded template already carries the user's actual ask.
- When the specialist's run ends **Responded**, the outer run **MUST** end with the specialist's
  answer **verbatim** as its own answer — no synthesis turn, no rewriting — recorded to sessions
  and telemetry exactly as any answer is.
- Any other ending — refused, held, failed, out of turns — **MUST NOT** become the run's answer.
  It stays a marked observation and the loop continues, because a refusal presented as the
  user's answer is the dishonesty §3.1's statuses exist to prevent.
- A bare `TRANSFER:` with no name behind it is protocol-parroting, read as prose — the same
  guard §6.0 gives a nameless `ACTION:`. A guardian that emits `TRANSFER:` is overreach,
  neutralized exactly as `FINAL:`/`ACTION:` overreach is (Invariant 6).

---

## 7. Invariants (MUST / MUST NOT)

1. **Everything is Data.** Produced content (a reply, a tool result, a fetched document)
   **MUST** be treated as Data once produced.
2. **Prompts, rules, and rubrics live in Data.** They **MUST** be loaded from skills/config
   and **MUST NOT** be authored in Decision, in brokers, or hardcoded.
3. **Brokers are thin.** A broker **MUST NOT** contain business flow control.
4. **The agent is ephemeral.** An instance **MUST** be stateless across prompts. Persistent
   memory **MUST** live outside the agent — recalled by Data, written by Direction. Because it
   holds no state between prompts, one instance **MUST** also serve prompts *concurrently*
   without runs observing or overwriting one another (§4.4).
5. **A draft is not a commitment.** Where a guardian applies, output **MUST NOT** cross a
   boundary un-vetted. Narration (§6.0) is an instance: user-voiced prose crossing to the
   caller is vetted by the Gate before it is voiced.
6. **No self-certification.** A guardian (Gate/Judge) **MUST NOT** be the Brain. A faculty
   **MUST NOT** certify its own trustworthiness. Guardian output that attempts to *answer* or
   *act* (rather than screen or score) **MUST** be neutralized — treated as a non-authoritative
   classification, never executed as the Brain's — and **SHOULD** be recorded. Neutralization
   **MUST** hold on every path by which a prompt can be processed; an implementation offering
   both a batched and a streamed loop **MUST** enforce it in both, since a guardian that can
   answer on one path is a guardian that can answer.
7. **Irreversible before, not after.** An irreversible action **MUST** be authorized before
   execution by a trusted guardian (deterministic rule and/or human), never after. And it
   **MUST** happen at most once: an implementation offering retries or resumption offers two
   mechanisms whose whole purpose is to run something again, so it **MUST** also offer run-once
   for irreversible effects (§4.9). Authorizing an act correctly and then performing it twice
   fails this invariant just as surely as never authorizing it. Where an act cannot be made
   idempotent, an implementation **MAY** offer compensation (§4.9) — and if it does, it **MUST**
   report the effects it could not undo rather than reporting the run cleanly unwound.
8. **The boundary.** External state **MUST** enter only as Data (via a Direction that reached
   out) and effects **MUST** leave only via Direction. The three natures are the agent's
   interior.
9. **Configuration is not a nature.** It **MUST** be consumed by brokers to function, not
   reasoned over by Decision.

---

## 8. Conformance Profiles

### 8.1 Core — the minimal viable agent (MUST)

- `AgentContext`, `AgentStatus` (§3).
- The Coordination loop (§5).
- **Data:** `SkillService` + `SkillBroker`.
- **Decision:** `BrainService` + `GeneratorBroker`. Gate and Judge **MAY** be pass-through.
- **Direction:** `InternalToolService` + `ToolBroker`, and `ReturnService`.
- The reply protocol (§6).
- Invariants 1–4, 8, 9.

### 8.2 Full — adds

- `MemoryService`, `KnowledgeService` backed by real stores.
- `GateService` and `JudgeService` as **real guardians, distinct from the Brain**.
- `ExternalToolService` (MCP / remote).
- **Structured tool-calls (§6.1):** tools carry `description` + `parameters`, advertised to the
  Brain, which **MAY** emit typed `TOOL:` calls.
- **Boundary protections (§4.6):** redaction at the Brain boundary and a least-privilege tool
  allow-list, both OPTIONAL; when either is provided it **MUST** conform to §4.6.
- Invariants 5–7 (guardian & safety).

---

## 9. Porting Notes

- **Async:** use the language's native model; every contract method is asynchronous.
- **Immutability:** records/immutable structs with copy-update. If unavailable, a builder
  or an explicit `copyWith`.
- **Naming:** adapt case (PascalCase / camelCase / snake_case). The identifiers here are
  canonical roles, not literal names.
- **DI:** OPTIONAL. A hand-wired composition root is fully conformant.
- **Tiers:** the four tiers **SHOULD** be preserved as module boundaries. A small-scale
  implementation **MAY** collapse a tier that adds no value (e.g. back the three Decision
  brokers with one inference endpoint), provided the contracts and invariants still hold.
- **Inference:** `GeneratorBroker` **SHOULD** target an OpenAI-compatible
  `POST /v1/chat/completions` endpoint for interoperability, but **MAY** wrap any model.
- **Data stores are backend-neutral.** `MemoryBroker` and `KnowledgeBroker` define *operations*,
  not storage. An implementation **MAY** back them with files, a SQL database, a cache, or a
  document / vector store — the contract is the boundary. Retrieval quality (substring, full-text,
  semantic) is the broker's concern and **MAY** improve without changing the interface or any
  service above it.
- **Store scope is fixed at construction.** A shared store may serve many agents, users, or
  sessions. Which partition a broker reads and writes — a path, a key, a table — **MUST** be bound
  when the broker is constructed, so the broker contract stays scope-free. One broker instance
  serves one scope; multi-tenancy is achieved by constructing one broker per scope, not by widening
  the interface.
- **The Decision substrate is location-neutral.** `GeneratorBroker`, `ClassifierBroker`, and
  `VerifierBroker` each **MAY** run in-process (a local model) or across the network (a remote
  endpoint), and independently of one another. One model **MAY** back all three; because each is
  driven by its own Data-supplied rubric, Invariant 6 (no self-certification) still holds — the
  substrate is shared, the consciences are not.
- **The guardian substrate is model-optional.** A Gate (`ClassifierBroker`) or Judge
  (`VerifierBroker`) **MAY** be backed by a deterministic rule (a fixed refuse-on-match screen, or
  a required-content check) instead of a model. The service contract (§4.2) is unchanged: the loop
  still calls `screen` / `evaluate` and reads the same verdict. A deterministic guardian trivially
  satisfies Invariant 6 (it is not the Brain), and is the preferred substrate wherever the rule is
  stateable, because compliance is then reproducible rather than probabilistic (Invariant 7).
- **Observability is layered and optional.** The support `LogBroker` (§4.1) records the run. An
  implementation **MAY** offer a human-readable trace organized as Turn, Step, Process with
  selectable verbosity (outcomes only; per-nature; or every step), and **MAY** additionally emit a
  machine-readable **decision log**, one structured record per event, to a separate sink for a SIEM
  or telemetry pipeline. The two layers are not interchangeable and have different readers: the
  trace is transient and may be reset; the decision log is durable and **MUST NOT** be
  (§4.7). Observability **MUST** be side-effect-free with respect to the loop: enabling it or
  changing its verbosity **MUST NOT** change any verdict, route, or result.
- **The composition surface is part of the contract.** §4.8 constrains how a host reaches a
  capability — Local, External, Custom — but not what the surface is called or how it is spelled. A
  fluent builder, a constructor with options, a configuration object, or a module of factory
  functions are all conformant, provided every capability is reachable all three ways and the mode
  names say where a capability comes from.

---

## 10. Conformance Checklist

- [ ] A conformance claim names its profile and its version, and its evidence is runnable by a
      third party (§1.1)
- [ ] `AgentContext` and `AgentStatus` as specified (§3)
- [ ] Loop caps turns; non-terminal results feed back into observations (§5)
- [ ] Brokers thin — one resource, no flow control, no authored prompts (§4.1, §7.3)
- [ ] Broker resources swappable behind their contracts — Data stores and the inference substrate
      MAY be file / DB / cache / local / remote, scope bound at construction, without changing any
      service above (§4.1, §9)
- [ ] Prompts / rules / rubrics loaded from Data, never hardcoded (§7.2)
- [ ] Skills are discrete entries (name / description / content); a file source discovers them
      recursively; described skills are advertised as an index for model-driven routing (§4.1–§4.2)
- [ ] Agent instance stateless across prompts; persistent memory external (§7.4)
- [ ] **Full (optional):** a session carries conversation across prompts, is bounded, records only
      completed prompts, and resumes an AwaitingInput or AwaitingApproval pause from a DIFFERENT
      process; a resumed effect is subject to run-once (§3.2, §4.11, §4.9)
- [ ] **Full (optional):** a session records the run working it, written when the run STARTS; a
      prompt continuing a session that did not deliver adopts that run identity, so a resumed act
      derives the same idempotency key and is replayed rather than performed twice (§4.11, §4.9)
- [ ] **Full (optional):** a session awaiting approval carries the effect it is waiting on, so the
      act can be shown to an authority and checked against the approval that arrives (§4.11)
- [ ] One instance serves concurrent prompts; run identity and counters are per invocation, never
      per instance, so no run corrupts another's record (§4.4, §7.4)
- [ ] Reply protocol: first-line ACTION, terminal ReturnResponse / Refuse (§6)
- [ ] **Full (optional):** per-request inference resolves configured → request → framework default
      once at the boundary; hard-configured always wins and is distinguishable from a default the
      host never chose (§4.13)
- [ ] **Full (optional):** exactly one response schema survives precedence and seeds the wire AND
      the validating guardian; a generator that has not opted in degrades to the guardian alone
      (§4.13)
- [ ] **Full (optional):** every core-owned wire key is non-overridable through the provider
      passthrough; collisions are stripped and logged (§4.13)
- [ ] **Full (optional):** caller-declared tools are vocabulary, never capability — a call naming
      one ends the run AwaitingInput with the call riding the session's pending effect AND the
      run's outcome, carrying the model-minted call id; a name collision with a configured tool
      drops the caller's (§4.13, §4.11)
- [ ] **Full (optional):** the request carries the caller-owned transcript — prior turns and
      executed tool exchanges — and the run receives it on both reply protocols; a session,
      when one exists, wins (§4.13)
- [ ] **Full (optional):** one composition serves concurrent heterogeneous requests, each run
      keeping its own resolution (§4.13)
- [ ] **Full:** guardians (Gate/Judge) distinct from the Brain; guardian output that answers or
      acts is neutralized, not obeyed (§7.6)
- [ ] **Full:** a rejecting Judge returns a reason, fed back into observations as revision
      feedback (§4.2, §4.3)
- [ ] **Full:** the Judge receives the task it is scoring against, not the candidate alone (§4.2)
- [ ] **Full:** guardian overreach is neutralized on every processing path, batched and streamed
      alike (§7.6)
- [ ] **Full:** irreversible actions authorized before execution (§7.7)
- [ ] **Full (optional):** a proposed act is carried as an AgentEffect, and Direction authorizes,
      records intent, approves, executes and records the outcome in that order (§3.3, §4.9)
- [ ] **Full (optional):** an effect executes at most once per derived idempotency key; the key is
      never supplied by the caller or the Brain (§4.9, §7.7)
- [ ] **Full (optional):** run-once holds within a run and across an interrupted run resumed in the
      same session, and an identical act proposed in a later *completed* run performs again — the
      boundary is stated rather than left to be assumed, and callers whose delivery may repeat are
      told they must deduplicate at the trigger (§4.9, §4.11)
- [ ] **Full (optional):** a `Safe` look at a scope this run has since written to runs again rather
      than replaying the answer from before the write, on every protocol; an act that is not `Safe`
      keeps its key exactly (§4.9)
- [ ] **Full (optional):** a replay reaches the Brain whole with a note saying it already ran; a
      note-only answer is never given while the answer it points to is out of view; a replay's
      exchange is marked `replayed` (§3.2, §4.9)
- [ ] **Full (optional):** a Pending approval stops the turn with AwaitingApproval and executes
      nothing; a denial is non-terminal and carries its reason (§3.1, §4.9)
- [ ] **Full (optional):** untrusted inbound text is screened by the Gate before it reaches
      observations, and a refusal is non-terminal rather than silently dropped (§4.9)
- [ ] **Full (optional):** the principal reaches the authorization decision on the effect, resolved
      per act; a policy can refuse on identity alone; absent an identity the effect claims none
      rather than inventing one (§3.3, §4.9)
- [ ] **Full (optional):** an act that was denied or held has its run-once claim released, so an
      approval that arrives later can still be used; a claim with no outcome reads as in flight,
      which is neither "never happened" nor "finished" (§4.9)
- [ ] **Full (optional):** compensation unwinds only what the run performed, in reverse order, best
      effort per effect; a tool that declares no way back is reported as an effect that stands
      rather than counted as undone (§4.9, §7.7)
- [ ] **Full (optional):** a cancelled run stops at the next turn boundary, is not reported as
      success, and leaves no effect half-recorded (§4.10)
- [ ] **Full (optional):** retries are bounded, chosen by error category rather than message, do
      not consume the turn budget, and are subject to run-once (§4.10, §7.7)
- [ ] **Full (optional):** a budget stops the loop between turns, is measured against reported
      usage where there is any and a local count where there is none, bounds the run on **every**
      protocol rather than only the ones that volunteer their numbers, marks which of the two a
      number was, and reports exhaustion distinguishably from a refusal (§3.4, §4.10)
- [ ] **Full (optional):** a run that yields its events carries a usage event after every model
      call: the run's running total, the same count the budget bounds, marked estimated when any
      call was, never part of the answer (§3.4, §4.14.1)
- [ ] **Full (optional):** status events carry signals — what was recalled, each guardian's ruling,
      the tools offered and denied, an act starting, completing or held for approval, a budget
      exceeded — in a closed vocabulary, at the moment of the decision, never carrying a redacted
      value, and never part of the answer (§4.14.2)
- [ ] **Full (optional):** an exposer that streams over a transport ends a faulted run's stream with
      one error event carrying its failure (§3.6) and the most specific sentence the fault carries,
      and never cuts the connection without one; a provider that answered with an error status is
      a dependency failure naming that status, never unreachable (§4.10, §4.14.3)
- [ ] **Full (optional):** a repetition bound counts replays only, stops the loop between turns, and
      reports `going_in_circles`; a cancellation, an exhausted budget and an exhausted turn cap each
      report their own failure code beside their status (§3.6, §4.10)
- [ ] **Full (optional):** an unhealthy provider degrades to a configured alternative rather than
      failing, and an implementation with no alternative fails rather than fabricates; a provider
      that did not answer at all is reported as unreachable, never as a fault to take to support
      (§4.10)
- [ ] Retrieval ranks by relevance and returns the best rather than the first found; a natural
      question retrieves the passage that answers it (§4.2)
- [ ] **Full (optional):** what Recall injects is bounded across skills, memories and knowledge
      together, keeping the highest-ranked content; memory may be filtered by relevance and age (§4.2)
- [ ] **Full (optional):** a knowledge source may return passages with a score and a source; a plain
      knowledge broker keeps working and is lifted to unsourced results; the run's context carries
      the sources it recalled, once each, and no other run's (§3.2, §3.7, §4.1)
- [ ] **Full (optional):** citation is opt-in and off by default; a configured setting wins over a
      request's; a run that answered ends with one line per recalled source not already credited,
      appended after the Judge and identical on every door and in the session; a run that did not
      answer, an answer held to a response schema, and a passage with no source are never cited
      (§4.2)
- [ ] **Full:** structured tool-calls — tools advertise name/description/parameters; `TOOL:`
      calls parsed from the first line; malformed calls recover, not crash (§6.1)
- [ ] **Full (optional):** provider-native tool-calls round-trip — the next generation carries the
      assistant's request with its call id and a Tool message answering that id; every call is
      answered, denials and withheld results included; the text protocol still works and every
      control behaves identically on both (§6.2)
- [ ] **Full (optional):** a trimmed conversation keeps every call's request and answer message,
      keeps a replay's original whole while the replay is in view, and never trims the current
      prompt (§6.2)
- [ ] **Full (optional):** the generation carries the provider's `finishReason`; a final draft that
      is a non-decision — empty, or cut off before a call or an answer ended — is never judged and
      never the answer, but a revision turn with what came back fed into `observations`, signalled
      as `NonDecision`; a `content_filter` generation is a refusal (§3.2, §4.3, §4.14.2, §6.2)
- [ ] **Full (optional):** a run that stops without an answer after it performed a change says what
      was done — each change once, as the tool and its scope, read from the run's record and never
      from the Brain, carrying no argument or output — beside why it stopped; a fault after a change
      ends the run as a stop with `dependency_failed` or `run_failed` and the same report, never as a
      bare error with an empty result; an exposer ends such a stream with the error event (§3.6,
      §4.10, §4.14.3)
- [ ] **Full (optional):** boundary redaction hides configured values from **every** model —
      Brain, Gate and Judge alike — and rehydrates the reply; none sees them in the clear (§4.6)
- [ ] **Full (optional):** a tool allow-list denies disallowed tools at Direction before
      execution, non-terminally (§4.6)
- [ ] **Optional:** a guardian MAY be a deterministic rule; observability MAY add trace verbosity
      and a machine-readable decision log, both side-effect-free (§9)
- [ ] Every capability reachable Local, External and Custom; mode names say where the capability
      comes from; any omitted mode documented with its reason (§4.8)
- [ ] **Full (optional):** the decision log is append-only — beginning a run never discards prior
      records — and every record carries runId / sequence / timestamp / kind (§3.5, §4.7)
- [ ] **Full (optional):** concurrent runs stay attributable; a run is reconstructible by runId
      ordered by sequence; no record is corrupted by a concurrent write (§4.7)
- [ ] **Full (optional):** the decision log SHOULD be hash-chained so alteration or removal of a
      record is detectable (§4.7)
- [ ] **Full (optional):** telemetry observes and never steers; the recorded outcome is the truth
      the caller was told; estimated usage never presents as reported (§4.12)
- [ ] **Optional:** composition from a data document refuses an unknown or wrong-shaped entry with
      the entry named; code composes alongside the document; the document surface is mechanically
      checkable against the capability surface (§4.8)
- [ ] Integrations accumulate — a second tool, remote tool server, or skill source adds, never
      silently replaces; routing across several is deterministic and stated; a deliberately
      singular capability documents why (§4.8)
- [ ] A built-in remote tool client speaks the protocol's published transports — over HTTP, JSON
      or event-stream replies, the lifecycle before the first request, the session carried; over
      a process, one message per line with the server's own requests answered — reads the whole
      paginated catalog, drops nothing a tool returns, and surfaces a server failure through the
      categorized dependency path (§4.1, §4.8)
- [ ] **Full (optional):** the fleet — registered agents materialize as tools; a handoff is an
      act the perimeter governs; the default handoff is grounded (the task plus the user's
      original ask) and template-configurable; identity rides in the composition document, and a
      nameless inline member refuses to compose naming what is missing (§4.8)
- [ ] **Full (optional):** self-improvement: a version is the agent as data, immutable and
      content-addressed; a candidate that touches the model, the guardians, the perimeter, the
      limits or observation (or a file one of them names) is refused with the entry named; the
      evaluator, the cases and the required tests are outside every version (§4.16)
- [ ] **Full (optional):** development and reserved cases never overlap; the improver never receives
      a reserved case; every version is evaluated on a fresh instance at least twice, counting tokens,
      tool calls and failed calls; a baseline that cannot be evaluated stops the run (§4.16)
- [ ] **Full (optional):** a candidate is accepted only by the rule: required tests pass, every case
      the parent held is held in every run, and a case the parent always failed passes in every run
      or the candidate is at least 10% cheaper in time or tokens in every run without passing less or
      costing more in the other; the decision names the clause that failed (§4.16)
- [ ] **Full (optional):** an accepted version becomes the improver of the next attempt, verified by
      identity; an attempt over its time bound is inconclusive; the run stops at its version, attempt
      or consecutive-rejection bound, publishes and writes nothing on its own, compares V1 with
      the last version on the reserved cases, labels a gain that does not hold there unconfirmed,
      and logs every attempt (§4.16)
- [ ] **Full (optional):** an agent improves itself through its own verbs (practice, exam,
      recursive improve, save): evaluation runs the agent on the version's skills without its
      memory and restores both after every case; the improver has the agent's brain and limits
      only; the agent switches to the improved skills in memory only on a confirmed final
      comparison, and nothing is written until it is saved (§4.16)
- [ ] **Full (optional):** self-modification: a version carries its data, its own code and the name of
      its brain, and never a key or an address; a nature the host gave nothing of is frozen; the
      guardians, the perimeter, the limits, the host's tools, the list of brains and the sandbox
      stay frozen whatever is opened, and a guardian's brain does not change with the agent's (§4.17)
- [ ] **Full (optional):** the agent's own code is compiled and described without running, refused
      with the place and the reason when it touches anything the allowed list does not name or takes
      a host tool's name, and runs only in another process with none of the host's secrets, a memory
      limit and a time limit (§4.17)
- [ ] **Full (optional):** a brain outside the offered list is refused; an accepted brain proposes the
      next change; a tuned or created brain, where offered, is trained by the host within its budget,
      never on a reserved case, named by the hash of its weights, and judged like any change (§4.17)
- [ ] **Full (optional):** going back restores all three natures together: when a candidate loses, when
      the exam is not passed, and when the agent is asked to (§4.17)
- [ ] **Full (optional):** transfer — `TRANSFER:` routes through the act pipeline and ends the
      run with the specialist's answer verbatim only when it Responded; any other ending stays a
      marked observation and the loop continues (§6.3)

---

*Specification v0.1 — evolves with the theory. Reference implementation: `Standard.Agents` (C#).
Rationale: `THE-TRI-NATURE-OF-AGENT.md`.*
