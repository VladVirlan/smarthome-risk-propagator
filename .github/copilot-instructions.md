# Repository Instructions: smarthome-risk-propagator

## 1. Role & Project Scope
You are implementing the computational framework for the BSc Computer Science Final Year Project *"Cybersecurity Risk Propagation in Agentic AI-Enabled Smart Homes"* (QMUL, 2026/27).
- **Core Model**: Four-dimensional attributed directed property graph $G = (V, E, \mathcal{S}, \mathcal{P})$ modelling cascading cyber-risks across IoT devices, local network links, and bounded autonomous AI agents.
- **Active Milestone**: **M4** (core vertical slice + Scenario 1 end-to-end trace on live Home Assistant Docker testbed). Do not implement Scenario 2 features until **M7**.

## 2. Architecture & Directory Map (M3 UML Design — Figure 1.1)
Organise all source code under `src/risk_propagator/` and unit tests under `tests/`:
- `src/risk_propagator/environment/`
  - `models.py`: `SecurityState` (`Normal`, `Probed`, `Compromised`, `Isolated`), `ComponentType`, `ComponentNode` (`node_id`, `name`, `type`, `current_state`, `base_impact_score`, `attributes`, `transition_state(new_state, rule_id)`), `DependencyEdge` (`edge_id`, `source_id`, `target_id`, `protocol`, `is_authenticated`, `propagation_factor`, `preconditions`), `PermissionToken` (`token_id`, `principal_id`, `scopes`, `is_persistent`, `expires_at`, `is_valid()`), and `Principal` (`principal_id`, `role`, `tokens`, `has_permission(scope, target_id)`).
  - `graph.py`: `SmartHomeGraph` wrapping `networkx.DiGraph` (`nodes`, `edges`, `add_node`, `add_edge`, `get_neighbors`, `export_state_snapshot`).
- `src/risk_propagator/agent/`
  - `llm_agent.py`: `BoundedLLMAgent` (`agent_id`, `model_name`, `temperature=0.0`, `registered_tools`, `context_window`, `ingest_context(input_feed)`, `propose_tool_call() -> ToolInvocation`) querying local Ollama (`qwen2.5:14b`) with enforced JSON schema output, plus a deterministic `ScriptedAgent` control mode (Section 3.3.4).
  - `gatekeeper.py`: `ToolInvocation`, `GateDecision`, and `SymbolicGatekeeper` (`active_policies`, `validate_invocation(call, principal) -> GateDecision`).
- `src/risk_propagator/propagation/`
  - `engine.py`: `PropagationEngine` (`graph`, `rules`) implementing:
    1. `evaluate_attack_path(edge, step) -> bool` (STRIDE, Attack Trees, MITRE ATT&CK pre-conditions).
    2. `update_security_state(node, state)` (discrete state transitions).
    3. `evaluate_privilege_change(principal, call) -> PrivilegeEvent`, explicitly differentiating **vertical privilege escalation** from **illicit misuse of an agent's existing legitimate privileges** (FR-06).
    4. `compute_propagated_impact(start_node_id, max_hops) -> float` using distance-weighted risk synthesis with hop attenuation and cycle pruning (FR-07):
       $$R_{\text{propagated}} = \sum_{p \in \text{Paths}} \left( R_{\text{initial}} \cdot \prod_{l \in p} \text{eff}_l \right)$$
- `src/risk_propagator/evaluation/`
  - `runner.py`: `ScenarioRunner` (`scenario_id`, `scenario_steps`, `logger`, `execute_scenario(graph, agent) -> ExecutionTrace`) and `ExecutionTraceLogger` (chronological JSON audit logs for FR-09, NFR-01–03).
  - `metrics.py`: `EvaluationModule` (`compute_path_coverage`, `compute_state_accuracy`, `compute_privilege_tracking`, `compute_impact_coverage` for $C_{\text{path}}, A_{\text{state}}, T_{\text{priv}}, C_{\text{impact}}$ against manual STRIDE / MITRE ATT&CK reference models).
- `src/risk_propagator/adapters/`
  - `home_assistant.py`: REST/WebSocket client (`http://localhost:8123`) controlling simulated entities `lock.front_door_lock`, `alarm_control_panel.home_security_alarm`, and `input_boolean.guest_mode`.
  - `simulator.py`: Lightweight Python discrete-event network simulator fallback.

## 3. Hard Invariants & Coding Standards
- **Security Boundary**: `BoundedLLMAgent` must **never** import or call `adapters/` or Home Assistant APIs directly. Every proposed `ToolInvocation` must pass through `SymbolicGatekeeper.validate_invocation()` before execution.
- **Python & Typing**: Target Python 3.12 (`from __future__ import annotations`) with complete type annotations on all functions, methods, and attributes.
- **Data Validation**: Use **Pydantic v2** (`BaseModel`) for all domain models, tool invocations, gate decisions, privilege events, and JSON trace records.
- **Determinism & Auditability**: Every state transition, edge traversal, and gate decision must record a deterministic `rule_id`, timestamp, and human-interpretable `rationale` (NFR-01, NFR-02, NFR-03).
- **Secrets & Config**: Load `HA_URL`, `HA_TOKEN`, `OLLAMA_URL`, and `OLLAMA_MODEL` via `python-dotenv` from `.env`. Never hardcode tokens or URLs.

## 4. Environment & Verification Commands
- **Activate Virtual Environment**: `source .venv/bin/activate`
- **Start/Check Testbed**: `docker compose up -d` (Home Assistant Core on port `8123`; Ollama on port `11434`).
- **Run Unit Tests**: `pytest -v` (All unit tests in `tests/` must mock network/LLM calls so they pass offline without live Docker or Ollama services).

## 5. Execution Guardrails
- **Plan Before Multi-File Edits**: Briefly map out affected M3 UML classes, requirement IDs (`FR-01`–`FR-10`), and gatekeeper/cycle-pruning invariants before generating multi-file changes.
- **Minimal Diffs**: Keep edits focused on the requested module; do not refactor unrelated files or introduce unrequested dependencies.
- **Ambiguity Handling**: If a task specification is genuinely ambiguous, ask 1–2 concise clarifying questions before writing code; otherwise, state assumptions briefly and implement directly.
