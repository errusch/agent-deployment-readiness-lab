# How the review works

The [graph](../src/agent_deployment_readiness_lab/graph.py) starts with a file or a brief. For a JSON packet, the [intake adapter](../src/agent_deployment_readiness_lab/intake_adapter.py) looks for the [required fields](../examples/schemas/onboarding_required_fields.json) in metadata first, then in labeled lines of the message thread. It records a source snippet for each value it finds. A plain brief skips this check.

The workflow analyzes the request and drafts a plan even when details are missing. Demo mode uses fixed responses. Live mode uses the configured model. The review step pauses both routes and shows the recommendation. For packets it also shows the readiness verdict and any missing fields. The validation report holds the source snippets.

The reviewer has the last word. A positive decision finalizes the document even if the recommendation was to revise. A negative decision returns a request for more information. The graph uses an in-memory checkpointer. Ending the process loses that session.

## Inspect a decision in Studio

With the virtual environment active and demo mode set, run `langgraph dev` from the repository root. Choose the graph from [langgraph.json](../langgraph.json). For a plain brief, use this input.

```json
{"brief": "Help operations read onboarding emails and prepare a handoff."}
```

When the workflow pauses, resume the same thread with a decision.

```json
{"approved": false, "notes": "Ask the client who owns follow-up and when they expect to start."}
```

## Optional model and tracing settings

For a live model run, copy the example environment file to a local .env, supply the provider key and set AGENT_DEPLOYMENT_DEMO_MODE=false. AGENT_DEPLOYMENT_MODEL selects the model. AGENT_DEPLOYMENT_REASONING_EFFORT applies to supported models. Live calls may incur costs and transmit sample content to the provider.

LangSmith tracing is optional. Configure LANGSMITH_API_KEY, LANGSMITH_PROJECT and LANGSMITH_TRACING=true only when the sample can be shared with that workspace. Use synthetic inputs. Keep keys and local configuration out of Git.
