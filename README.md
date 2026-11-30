# model-authority

Model Management Authority for Spec-444 §2.2 `model_bindings`. Record contract is canonical in
[agent-bootstrap-management/spec/annexes/model-authority-record.schema.json](https://github.com/Agentic-Operation/agent-bootstrap-management/blob/main/spec/annexes/model-authority-record.schema.json).

Endpoints: POST /v1/models (schema-validated), GET /v1/models/{id}[/versions/{v}],
POST /v1/resolve {"model_ref": "id@version"} → pinned id+version+CID+risk_class (CID equality with
bootstrap model_bindings enforced, cross-check C19), POST /v1/models/{id}/{v}/deprecate →
re-certification webhooks (agent re-validation + autonomy re-certification).

- Run: `python src/model_authority/model_authority.py --port 8090 --store models.json`
  (set `SPEC444_ANNEXES` to the bootstrap repo's `spec/annexes` for the schema, or rely on built-in structural checks)
- Tests: `pytest tests`
- License: Apache-2.0

## Trust model alignment

Trust in Agentic Operations is a contextual, time-bounded, evidence-dependent and revocable decision — not a permanent property of an agent. This authority implements the **Capability and Policy** and **Identity and Provenance** aspects of the [Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md): model records carry provenance, licence, evaluation evidence and risk class, and resolve to a pinned `id+version+CID` (cross-check C19). A resolved model binding is a bounded dependency, not standing trust: deprecation triggers agent re-validation and autonomy re-certification, because a dependency change invalidates inherited trust. Binding invariant: **Bounded Lifetime**.

Org-level definition: the [trust model section of the organization profile](https://github.com/Agentic-Operation#the-agentic-operations-trust-model) · [AO-TM-001](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md).
