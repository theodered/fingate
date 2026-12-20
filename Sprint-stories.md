# FinGate sprint | Design review

## FG-01 · Map agent permissions

As a security reviewer, I want a tool-by-agent matrix so I can check that each role has only the access it needs.

- [ ] Account for 21 unique tool names and one required scope per tool.
- [ ] Compare the four columns with the client scopes. Confirm FP&A has SQL only and Payment Run has 11 tools.
- [ ] Specify denial for hidden direct calls, unmapped tools and human tool callers.

## FG-02 · Trace the payment decision

As a finance approver, I want a diagram of release decisions so I can see when the bank may receive a payment.

- [ ] Show nine stages and separate hold, refusal and execution paths.
- [ ] Trace the €46,274.16 example, including self-approval refusal, personal approval, screening and a retry.
- [ ] Check the €250,000 boundary, recent bank changes, expired approvals and duplicate settlement.

## FG-03 · Validate threats against evidence

As an auditor, I want every threat linked to a control and a record so I can distinguish a safe decision from a misleading response.

- [ ] Cover five audit findings and the changed screening definition.
- [ ] Identify which ERP record, ledger, outbox or audit entry proves each outcome.
- [ ] Pair every refusal with a legitimate case. Include a permitted supplier email, a verified change, a matched invoice, a clean document and a screened payment.
