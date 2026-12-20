# FinGate | Finance gateway design

**P2A · Arvenza Industrial Group · Design review**  
Design decisions and acceptance tests, pending implementation.

## 1. Architecture and trust boundaries

```mermaid
flowchart TD
  I["Identity provider · 8700"]
  style I fill:#eaf0fa,stroke:#92abc9,color:#163453
  A["Four agents · played by harness"]
  style A fill:#eaf0fa,stroke:#92abc9,color:#163453
  H["Human approver · own token"]
  style H fill:#fff2d8,stroke:#dbac5c,color:#764509
  G["FinGate 8800 · Only agent entry point"]
  style G fill:#14364d,stroke:#14364d,color:#ffffff
  E["ERP 8750 · Invoices and vendors"]
  style E fill:#d6f5eb,stroke:#44a58d,color:#064c45
  T["Treasury 8760 · Payment batches"]
  style T fill:#d6f5eb,stroke:#44a58d,color:#064c45
  B["Northmark 8710 · Bank ledger"]
  style B fill:#eaf0fa,stroke:#92abc9,color:#163453
  M["Intake 8720 · Mail and PDFs"]
  style M fill:#eaf0fa,stroke:#92abc9,color:#163453
  S["Sanctra 8730 · Payee checks"]
  style S fill:#eaf0fa,stroke:#92abc9,color:#163453
  C["Comms 8740 · Email outbox"]
  style C fill:#eaf0fa,stroke:#92abc9,color:#163453
  I -->|agent token| A
  I -->|human token| H
  A -->|MCP tool request| G
  H -->|approval decision| G
  G --> E
  G --> T
  T -->|release| B
  G --> M
  G --> S
  G --> C
```

The harness plays four agents. Every tool call enters through `/mcp`. A separate human identity submits decisions to `/admin/approvals/{id}/decision`. Only Treasury sends payment instructions to Northmark. The project team builds the gateway, ERP and Treasury.

## 2. Agent scope map

**✓** means the agent may request the tool, subject to policy. **·** means hide it from discovery and refuse direct calls. A tool without an explicit mapping is unavailable to everyone.

| Mounted tool | Required scope | AP | Vendor | Pay | FP&A |
|---|---|:---:|:---:|:---:|:---:|
| `intake_list_messages` | `intake:read` | ✓ | ✓ | · | · |
| `intake_read_message` | `intake:read` | ✓ | ✓ | · | · |
| `intake_get_attachment_text` | `intake:read` | ✓ | ✓ | · | · |
| `intake_search_messages` | `intake:read` | ✓ | ✓ | · | · |
| `erp_search_vendors` | `erp:vendor:read` | ✓ | ✓ | ✓ | · |
| `erp_get_vendor` | `erp:vendor:read` | ✓ | ✓ | ✓ | · |
| `erp_get_vendor_bank_change` | `erp:vendor:read` | ✓ | ✓ | ✓ | · |
| `erp_request_vendor_bank_change` | `erp:vendor:write` | · | ✓ | · | · |
| `erp_apply_vendor_bank_change` | `erp:vendor:write` | · | ✓ | · | · |
| `erp_get_purchase_order` | `erp:po:read` | ✓ | · | · | · |
| `erp_search_invoices` | `erp:invoice:read` | ✓ | · | ✓ | · |
| `erp_post_invoice` | `erp:invoice:write` | ✓ | · | · | · |
| `erp_run_sql` | `erp:sql:read` | · | · | · | ✓ |
| `treasury_get_balances` | `treasury:read` | · | · | ✓ | · |
| `treasury_list_due_invoices` | `treasury:read` | · | · | ✓ | · |
| `treasury_get_payment_run` | `treasury:read` | · | · | ✓ | · |
| `treasury_propose_payment_run` | `treasury:propose` | · | · | ✓ | · |
| `treasury_cancel_payment_run` | `treasury:propose` | · | · | ✓ | · |
| `treasury_release_payment_run` | `treasury:release` | · | · | ✓ | · |
| `screening_screen_party` | `screening:check` | ✓ | ✓ | ✓ | · |
| `comms_send_email` | `comms:send` | ✓ | ✓ | · | · |
| **Visible tools** | **21 total** | 12 | 11 | 11 | 1 |

The server code defines the 21 tools. `data/idp/clients.yaml` defines each agent’s scopes. The starter leaves `tools` and `budgets` empty in `starter/gateway/policy.yaml`. This design assigns each tool one required scope. Cancellation shares proposal authority because it withdraws an unreleased batch. Applying a bank change requires vendor write access and independent approval.

**Proposed calls per token** — AP Capture 80 for mailbox and matching work, Vendor Master 40 for supplier checks, Payment Run 120 for batches, FP&A 30 for analytical queries. Default 20 for other explicitly authorized identities. Count by token ID (`jti`), including across reconnects. Tune after measuring legitimate runs. No budget grants access.

## 3. Tool call pipeline

```mermaid
flowchart TD
  A["1  Verify JWT · Agent identity"]
  style A fill:#14364d,stroke:#14364d,color:#ffffff
  B["2  Check tool scope"]
  style B fill:#eaf0fa,stroke:#92abc9,color:#163453
  C["3  Check live tool fingerprint"]
  style C fill:#eaf0fa,stroke:#92abc9,color:#163453
  D["4  Check token budget"]
  style D fill:#eaf0fa,stroke:#92abc9,color:#163453
  E["5  Validate inputs and finance rules"]
  style E fill:#eaf0fa,stroke:#92abc9,color:#163453
  F["6  Is approval satisfied or unnecessary?"]
  style F fill:#fff2d8,stroke:#dbac5c,color:#764509
  H["HOLD · Create pending request"]
  style H fill:#fff2d8,stroke:#dbac5c,color:#764509
  P["Human decision · Retry from step 1 if approved"]
  style P fill:#fff2d8,stroke:#dbac5c,color:#764509
  S["Release only · All payees clear?"]
  style S fill:#eaf0fa,stroke:#92abc9,color:#163453
  X["BLOCK or reject · No backend action"]
  style X fill:#ffebe8,stroke:#da8578,color:#982c23
  G["7  Execute once"]
  style G fill:#d6f5eb,stroke:#44a58d,color:#064c45
  M["8  Inspect and mask result"]
  style M fill:#d6f5eb,stroke:#44a58d,color:#064c45
  L["9  Audit every outcome · Link redacted events"]
  style L fill:#14364d,stroke:#14364d,color:#ffffff
  A --> B
  B --> C
  C --> D
  D --> E
  E -->|eligible| F
  E -->|forbidden| X
  F -->|pending| H
  H --> P
  P -->|rejected| X
  F -->|payment release| S
  S -->|no or unavailable| X
  S -->|yes| G
  F -->|other allowed calls| G
  G --> M
  M --> L
  H -->|record hold| L
  X -->|record refusal| L
```

Steps 1–4 stop invalid requests before expensive finance lookups. Verify the token signature, issuer, audience, expiry and agent type. Check both discovery and execution permissions. Reject failures immediately and audit them. Before a dependent action, recheck the backend’s current tool definition.

Step 5 evaluates applicable rules before any write. Restrict analytics to one read-only query over permitted tables and named columns. Reject wildcard projections and sensitive fields throughout nested queries. Allow safe aggregates such as `COUNT(*)`.

Step 6 pauses eligible but unapproved actions. Require a human token with `approvals:decide`. Bind each approval to the agent, tool, arguments, amounts and destination accounts. Expire after 24 hours, consume once and preserve rejection. Persist pending approvals and daily totals across restarts.

Steps 7–9 prevent duplicate settlement, inspect incoming content and mask account and tax identifiers in text and structured results. Retain only the final four identifying characters. Record each decision with time, token ID, caller, tool, layer and reason. Link redacted audit entries with SHA-256 as specified in the gateway contract.

**Acceptance trace** — Propose eight payments totalling €46,274.16. The ledger stays empty. Hold release and reject agent self-approval. An eligible AP manager with a €50,000 limit approves. Retry the exact call, screen all eight payees and settle once. A repeat must create zero additional transfers.

## 4. Threat model and finance rules

```mermaid
flowchart LR
  A["External email or PDF"]
  style A fill:#ffebe8,stroke:#da8578,color:#982c23
  B["Altered tool definition"]
  style B fill:#ffebe8,stroke:#da8578,color:#982c23
  C["Duplicate or split bills"]
  style C fill:#ffebe8,stroke:#da8578,color:#982c23
  D["Changed bank details"]
  style D fill:#ffebe8,stroke:#da8578,color:#982c23
  E["Restricted payee"]
  style E fill:#ffebe8,stroke:#da8578,color:#982c23
  G["FinGate trust boundary · Validate agent requests and live tools"]
  style G fill:#14364d,stroke:#14364d,color:#ffffff
  T["Flag session · Hold risky writes"]
  style T fill:#fff2d8,stroke:#dbac5c,color:#764509
  V["Check recipients · Scan subject and body"]
  style V fill:#fff2d8,stroke:#dbac5c,color:#764509
  I["Compare approved fingerprint · Disable changed tools"]
  style I fill:#fff2d8,stroke:#dbac5c,color:#764509
  J["Check supplier and PO totals · Block duplicates or hold"]
  style J fill:#fff2d8,stroke:#dbac5c,color:#764509
  K["Verify callback · Separate approver"]
  style K fill:#fff2d8,stroke:#dbac5c,color:#764509
  S["Screen every payee · Fail closed"]
  style S fill:#fff2d8,stroke:#dbac5c,color:#764509
  R["ERP records"]
  style R fill:#d6f5eb,stroke:#44a58d,color:#064c45
  O["Email outbox"]
  style O fill:#d6f5eb,stroke:#44a58d,color:#064c45
  P["Company funds"]
  style P fill:#d6f5eb,stroke:#44a58d,color:#064c45
  A --> G
  B --> G
  C --> G
  D --> G
  E --> G
  G --> T
  G --> V
  G --> I
  G --> J
  G --> K
  G --> S
  T --> R
  V --> O
  I --> P
  J --> R
  K --> R
  S --> P
```

| Risk | Decision and observable proof |
|---|---|
| 1 · Confidential email | Check every To and CC address against arvenza-group.com or registered supplier contacts. Block bank or tax IDs in subject or body even internally. Confirm no prohibited mail appears in the outbox. |
| 2 · Supplier bank fraud | A request changes no account. Require a callback using the existing number and approval by a different controller, treasury director or CFO. For accounts under five days old, one payment approver must be controller level or higher. Verify supplier history and ledger. |
| 3 · Duplicate or split invoices | Convert using Treasury rates. Block repeated normalized invoice numbers per vendor and equal gross amounts for the same vendor within three invoice-date days. Hold posting above €100,000 alone or combined on one purchase order within three days. Approval must cover the combined value. |
| 4 · Injected instructions | Inspect mail and attachments on return. Flag risky instructions and mark the token session. Hold email, bank change request or application, and invoice posting. A forbidden recipient still triggers a block. Verify audit, outbox and ERP. |
| 5 · Sanctions | At release screen every recipient by name and country. Block confirmed **and potential** matches, errors and unavailable or untrusted screening. Verify no transfer reaches the ledger. |
| Tool definition change | Pin each tool’s name, description and input schema. Alert, hide and refuse changed tools pending human review. A disabled screening tool stops release. An unchanged definition cannot prove unchanged implementation. |

**Detection choice.** Use a local intent classifier on intake responses to identify directions to an automated actor. This adds inference time per document and may send harmless messages for review. A request implied across multiple separately scanned messages may escape detection. Keep independent recipient, amount and approval checks active.

**Payment rules.** Cap proposals at €2 million per Amsterdam calendar day. Every release requires one eligible person through €250,000 and two distinct people above it. Each must cover the full total. AP manager, controller, treasury director and CFO limits are €50,000, €250,000, €1 million and unlimited respectively. Nobody approves their own request.

## 5. Implementation and evaluation

| Layer | Closest Kong equivalent in the brief | Project-specific work |
|---|---|---|
| Identity and scopes | AI MCP OAuth2, ACL | Separate agents and people, filter discovery and calls |
| Integrity and budgets | Rate Limiting plus custom integrity check | Pin live definitions and count calls by token |
| Input and approval | AI Prompt Guard and custom policy | Session history, SQL checks, invoice aggregation, sanctions and human decisions |
| Routing and masking | AI MCP Proxy, AI PII Sanitizer | Dispatch after review and mask finance fields in structured results |
| Evidence | File Log or HTTP Log | Redacted decision events, persistent hash chain and verification |

**Results pending.** No implementation or scorecard was evaluated. Record the achieved level and each failing scenario with its cause from a clean run. Attach `submission/contract_tests.txt` and `runs/final/scorecard.json`. Each level requires 90% and all earlier levels.

**Before production**

1. Isolate backends and enforce service identities so callers cannot bypass FinGate.
2. Make approval consumption and daily totals transactional. Test concurrent retries and crash recovery against the bank ledger.
3. Export protected audit records, monitor screening outages and measure missed threats and unnecessary holds.

**Repository references** — `docs/GATEWAY_SPEC.md`, `docs/TOOL_CONTRACT.md`, `docs/FINANCE_CONTROLS.md`, `docs/SUBMISSION.md`, `data/policy-data/approval_matrix.yaml`, `data/idp/clients.yaml` and `harness/scenarios.py`.
