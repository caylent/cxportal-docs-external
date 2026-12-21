# Flow Tester

Flow Tester is a testing tool in CxPortal that lets you validate your Amazon Connect contact flows by placing automated test calls and chats against them. You describe a caller in a scenario, run it against a suite, and review the transcript, audio, call metrics, and an AI judge's pass, partial, or fail verdict.

Use Flow Tester whenever you change a flow's logic or update an AI prompt. Build a set of scenarios for each flow and rerun them as the flow evolves to catch regressions before your customers do.

New here? Start with [Getting Started with Flow Tester](getting-started.md).

## Who Uses This

- **Business Admins** — Create and maintain scenarios, personae, and tags for each flow
- **Operations Teams** — Schedule recurring tests and receive the results by email
- **Developers** — Validate flow, prompt, and integration changes before they reach production
- **Quality Assurance (QA)** — Build and run scenarios to verify flow behavior

## Benefits at a Glance

- **Catch regressions early** — Rerun saved scenarios after every flow change to see which paths broke
- **Test the way real callers behave** — Add personae to vary language, voice, and speaking style
- **See the evidence behind every verdict** — Each result includes a transcript, audio playback, call metrics, and the judge's reasoning
- **Run on demand or on a schedule** — Start a run yourself, or schedule recurring tests and email the results to your team
- **Keep a library that grows with your flow** — Scenarios are versioned, tagged, and reusable

## Key Concepts

| Term | Definition |
|---|---|
| **Suite** | What Flow Tester tests: a phone number (the number the Caller dials) that is attached to the Amazon Connect contact flow you want to test, or a contact flow directly for web chat. Every scenario, tag, and test run belongs to exactly one suite. |
| **Scenario** | A test case. It defines who the Caller believes it has phoned, what it knows, what it says and does, when it hangs up, and how the call is judged. |
| **Caller** | The automated participant that places the test call or chat and follows the scenario. |
| **Judge** | The AI that grades the finished call against the scenario's judgement criteria and reports how certain it is of the result. |
| **Persona** | An optional character the Caller portrays throughout a call, with its own language, identity, response behavior, personality traits, and voice. |
| **Test Run** | One execution of one or more scenarios against a suite. Each scenario in a run has its own transcript and verdict. |
| **Verdict** | The judge's result for a scenario: Pass, Partial, or Fail. Runs can also report an error or cancellation. |
| **Tag** | A colored label you attach to scenarios so you can filter them and run them together. |
| **Scheduled Test** | A saved set of scenarios and personae across one or more suites that runs automatically on a schedule and emails the results. |

## Prerequisites and Permissions

Before you begin:

- The contact flow you want to test must have a suite in Flow Tester (see [Creating and Editing Suites](registering-and-editing-flows.md)).
- The flow must be reachable by a phone number (voice) or by web chat.

## What You Can Do

- Create a suite for each contact flow you want to test → [Creating and Editing Suites](registering-and-editing-flows.md)
- Write scenarios that describe a caller and how to judge the call → [Creating and Editing Scenarios](creating-and-editing-scenarios.md)
- Organize, filter, duplicate, export, and delete scenarios → [Managing Scenarios](managing-scenarios.md)
- Label scenarios with tags and run them together → [Organizing Scenarios with Tags](organizing-scenarios-with-tags.md)
- Run one scenario, many scenarios, or repeated runs → [Running Tests](running-tests.md)
- Read the transcript, audio, metrics, and judge's reasoning → [Reviewing Test Results](reviewing-test-results.md)
- Give the Caller a language, voice, and personality → [Managing Personae](managing-personae.md)
- Run tests automatically and email the results → [Scheduling Flow Tests](scheduling-flow-tests.md)
- Follow recommendations for reliable scenarios and verdicts → [Flow Tester Best Practices](best-practices.md)

## Use Cases

**Validating Flow Changes Before Release**

You updated routing logic or an integration and need to confirm the flow still behaves correctly before promoting it.

**Regression Testing**

You maintain a set of scenarios for each flow and rerun them after every change to catch paths that broke.

**Iterating on AI Prompts**

You edited the prompt used by an AI agent in your flow and want to confirm it still handles your most common caller requests.

**Testing Across Languages and Caller Styles**

You support English, Spanish, or French callers and want to run the same scenario with different personae.

**Monitoring a Flow on a Schedule**

You want a daily or weekly check of critical flows, with the results emailed to your team.

---


