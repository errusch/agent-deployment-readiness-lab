# Agent Deployment Readiness Lab

Northwind Health wants help sorting onboarding emails. The account has an owner, but nobody has said who on the client side can answer questions or when they want to start. Those are the two things I’d ask about before putting a date on a rollout.

I built this LangGraph example to see what an operations lead would need to review before approving a pilot. It reads a local request, checks the source of each answer and drafts a plan. The reviewer can send the request back.

## Compare two requests

These clients and messages are fictional. Both examples pause at the same review step.

| Request | What the client supplied | What I’d do |
| --- | --- | --- |
| [Northwind Health](examples/inbox/onboarding/missing_fields_request.json) | A goal, with no target date or client contact | Ask the account owner to get those answers. |
| [Acme Manufacturing](examples/inbox/onboarding/complete_request.json) | A goal, an April 15 pilot target and a named contact | Review the proposed handoff with the person who will do the work. |

[Follow a request through review](docs/public-proof.md) · [Read the sample plan](examples/sample_outputs/onboarding_plan.md) · [See how I’d evaluate a pilot](docs/pilot.md)

## One small error that changes the decision

If a client leaves “Timeline” blank and fills in “Primary contact” on the next line, the contact’s name used to count as a timeline. That was enough to make the request look complete. I changed the check so a value has to appear on the same line as its label. A later message can still supply the missing date.

The [test cases](tests/test_intake_adapter.py) check the evidence for that decision. The validator checks for a value. A person still has to decide whether “as soon as possible” is a date they can plan around.

## Run the example offline

Use Python 3.11 or newer and uv. Run these commands from the repository root. Demo mode uses fixed responses and needs no model key.

```sh
uv sync --frozen --extra dev --no-editable
source .venv/bin/activate
export AGENT_DEPLOYMENT_DEMO_MODE=true
export LANGSMITH_TRACING=false
export LANGCHAIN_TRACING_V2=false
python run_demo.py --request-file examples/inbox/onboarding/missing_fields_request.json --show-interrupt
```

Look for `needs_context`, `timeline` and `primary_contact`. The command prints the review request and exits. To see the other path, simulate approval for Acme and save the result locally.

```sh
python run_demo.py --request-file examples/inbox/onboarding/complete_request.json \
  --schema-file examples/schemas/onboarding_required_fields.json \
  --show-interrupt --auto-approve --output-file outputs/acme.md
python -m pytest -q
python tests/run_eval.py
```

The approval flag is a demo shortcut. It can override a recommendation to revise. Approval produces a document. The application has no connection to a client inbox or project scheduler.

## For developers

The [graph](src/agent_deployment_readiness_lab/graph.py) also accepts a [plain brief](examples/sample_briefs) through `--brief-file`. That route skips the packet checks. The [architecture notes](docs/architecture.md) cover Studio, optional live model calls and where the review decision is stored.

The [evaluation script](tests/run_eval.py) checks that the output includes the expected sections. It cannot tell you whether the plan would work. See the [current limitations](docs/limitations.md), [walkthrough](docs/demo-script.md) and [runtime records](docs/runtime-evidence.md).
