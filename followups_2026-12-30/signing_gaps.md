# Signed approvals: what is already settled, and what is still open

A short replacement for a lost draft that asked ten questions. Most have since been answered by code. This lists only
what is left. Read at SIGNET `08faac5`, HUMANITY `3694d48`, Enforcer `4f09c46`, ZTS `456f1ca`, Governance_Gateway
`70092f9`. Everything below is from reading code and READMEs (INSPECTED), not from running them. It is not an approval
to build anything, and not an outside review.

## Settled enough to stop asking

| Question | Answered by |
|---|---|
| Who issues approvals | Your earlier ruling: a human-operated issuer |
| Whether it needs outside review | Your earlier ruling: yes |
| Where private keys live; who may sign which bytes | SIGNET: a separate process, one purpose per key |
| Revoking, rotating and recovering keys | SIGNET's signed registry and key recovery runbook |
| How a person's approval is counted | SIGNET approval rules: at least 2 listed approvers over the exact bytes |
| Grant format and checker for Enforcer | ZTS `Ed25519GrantVerifier`, format `zts-grant-1` |
| Grant format and checker for the gateway | `signet_authority` adapter (tested against a stand-in only) |
| How long a grant lives | Enforcer defaults: 5 minutes, 5 seconds clock skew, status at most 30 seconds old |

## Not built (work, not a decision)

- **Nothing was found that issues `zts-grant-1` grants.** ZTS leaves the issuer to the operator. In the 30 repositories
  cloned here, only ZTS's own checker names the format outside tests. The other repositories were not searched: GitHub
  code search returned nothing even for that checker, so it proves nothing.
- **The gateway adapter has no caller** and has not run against a real SIGNET.
- **Two trust lists.** ZTS reads its own trust-root file; SIGNET has its own registry. Nothing links them.

## Your rulings on what was open

1. **Second approver: decided (owner, 2026-12-30).** Testing only for now. One person may hold both keys for practice,
   and nothing real is released until a second person joins. This is a ruling on use, not something any code here
   enforces.
2. **One trust list: decided (owner, 2026-12-30).** SIGNET's registry is the master and ZTS's trust root is to be
   generated from it, so a key is revoked in one place. The generator is not built. Until it is, both lists are still
   edited by hand.
3. **Outside reviewer and second account: decided (owner, 2026-12-30).** Both are found before real use, not now.
   Real releases wait on them. No person or account is named yet, and no date is set.

Enforcer's own rule still applies: no production verifier in that repository until the items above are specified and
independently reviewed. Until then the honest description is: the checks exist, and no one outside can vouch for who is
behind them.

## One correction to the earlier CLOSEOUT report

It said Enforcer has no production verifier. None ships in Enforcer itself, but ZTS provides one for Enforcer's slot.
What is missing is an issuer, a named reviewer and a deployment.
