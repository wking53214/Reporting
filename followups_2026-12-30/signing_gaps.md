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

## Still yours to decide

1. **Who is the second approver?** SIGNET's floor is two, and it cannot tell whether two keys belong to one person. With
   one founder, an approval rule is either unusable or only looks like two people. Options: recruit a second person;
   let one person hold both keys for testing only, with nothing real released until a second person joins; or let one
   person approve real releases and say so in writing. *Recommended: testing only until a second person joins.*
2. **One trust list or two?** Options: SIGNET's registry is the source and ZTS's trust root is generated from it; or
   keep two and update both by hand. *Recommended: SIGNET as the source.* A grant issuer then becomes one more SIGNET
   purpose instead of a new program.
3. **Who is the outside reviewer?** Enforcer forbids a production verifier in its own repository until issuer authority,
   trust roots, identity binding, revocation, rotation and configuration changes are specified and independently
   reviewed. You have ruled that review is needed; no person was found named for it.
4. **A second account for the outside anchor.** SIGNET's anchor is built but protects nothing while one account controls
   it and nothing is published.

Items 1, 3 and 4 each need another person or account. Until then the honest description is: the checks exist, and no one
outside can vouch for who is behind them.

## One correction to the earlier CLOSEOUT report

It said Enforcer has no production verifier. None ships in Enforcer itself, but ZTS provides one for Enforcer's slot.
What is missing is an issuer, a named reviewer and a deployment.
