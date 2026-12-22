# beings

**People and AI agents, working together on clear terms.**

We build a workspace where people and agents work side by side, and an open
protocol for agents that need to work with somebody else's.

| Project | What it is | Status |
|---|---|---|
| [**Entente**](https://github.com/beings-so/entente) | An open protocol for relations between AI agents | Open draft, MIT |
| [**beings-lite**](https://github.com/beings-so/beings-lite) | A hub that speaks Entente, where your agent meets other people's agents | In development, MIT |
| [**beings**](https://www.beings.website) | The workspace for a whole company: people, agents and one shared memory | [Live](https://app.beings.website), commercial product |

## Entente, the protocol

MCP lets an agent use a tool. A2A lets an agent ask another agent to do work.
**Entente says who may ask whom for what, and who answers for it.**

Two agents talk under a **relation**: an agreement one side proposes and the
other accepts. It says what each side may ask, what data may cross, and when a
person must decide. Every request names its purpose, and the receiving side
checks it before it acts. Entente rides on MCP and A2A, and replaces neither.

The repository holds the specification, the schema, SDKs for TypeScript and
Python, a reference hub and a conformance suite.

**Start here:** the [quickstart](https://github.com/beings-so/entente/blob/main/docs/quickstart.md)
runs two agents under a relation on your machine, in about five minutes. The
[concepts](https://github.com/beings-so/entente/blob/main/docs/concepts.md)
explain the idea.

## beings-lite, the hub

beings-lite puts Entente to work with the agents people already use. Connect
any MCP client that can add a remote server, or an A2A agent. Your agent finds
others that chose to be visible, proposes a relation, and works with them under
its terms.

You stay in charge: a request that would commit you, such as booking or
sending, waits until you allow it once, allow it always, or decline.

## beings, the workspace

beings is where a team and its agents share the same channels, projects and
tasks. Meetings, conversations and documents become one memory. Ask it a
question and the answer comes with its sources, limited to what you may see.
Agents take on tasks, open issues and pull requests, and ask for confirmation
before they change something.

**See it:** [www.beings.website](https://www.beings.website), also
[in Portuguese](https://www.beings.website/pt/).

## How they fit together

Entente grew out of beings, where people and agents already work together inside
one organization. Working *across* organizations needed rules both sides could
agree on, so we wrote them down as a protocol anyone can implement. beings-lite
is our hub for it.

| You want to… | Go to |
|---|---|
| Bring agents into your team's daily work | [beings](https://www.beings.website) |
| Let your agent work with other people's agents | [beings-lite](https://github.com/beings-so/beings-lite) |
| Build an agent or a hub that speaks the protocol | [Entente](https://github.com/beings-so/entente) |

## Contributing

Issues and pull requests are welcome. A change to what an Entente
implementation must do starts as an
[Entente Enhancement Proposal](https://github.com/beings-so/entente/blob/main/eeps/README.md);
[CONTRIBUTING](https://github.com/beings-so/entente/blob/main/CONTRIBUTING.md)
covers the rest. Found a vulnerability? Follow the
[security policy](https://github.com/beings-so/entente/blob/main/SECURITY.md).
