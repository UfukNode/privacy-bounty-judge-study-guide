# Privacy-Preserving Bounty Judge Study Guide

Unofficial community study guide and local helper for the Ritual Academy privacy-preserving AI bounty judge assignment.

This repository helps learners understand the commit-reveal pattern, generate local commitment hashes, prepare test plans, and organize Proof of Building deliverables. It is not affiliated with, endorsed by, or maintained by the Ritual team.

Brand note: any Ritual names, logos, or marks belong to their respective owners and are used only to identify the workshop topic.

## What This Is

- A local `keccak256(abi.encode(answer, salt, msg.sender, bountyId))` helper
- A checklist for the required commit-reveal assignment flow
- Templates for README, test plan, and architecture notes
- A static site that works in GitHub Codespaces and on GitHub Pages

## What This Is Not

- Not an official Ritual resource
- Not a replacement for the official workshop repository
- Not a one-click assignment solver
- Not a tool that collects private keys, seed phrases, or wallet signatures

Official workshop repository:

```text
https://github.com/cozfuttu/ritual-chain-workshop
```

## Security Model

This helper is intentionally small and dependency-free.

- No private key input
- No wallet connection
- No backend
- No database
- No analytics
- No token approvals
- No signature requests
- Commitment calculation runs locally in the browser

Users should still verify their final Solidity implementation and deployment transactions independently.

## Run Locally

```bash
npm start
```

Then open:

```text
http://localhost:5173
```

## Run Tests

```bash
npm test
```

The tests cover:

- Keccak-256 known vectors
- Minimal Solidity ABI encoding for the commitment formula
- Static server routing and MIME behavior

## Run in GitHub Codespaces

1. Open this repository in Codespaces.
2. Run:

```bash
npm start
```

3. Open the forwarded `5173` port from the Codespaces Ports panel.

## Assignment Reminder

The required track is commit-reveal:

1. Participants submit only a commitment before the deadline.
2. Participants reveal the answer and salt after the deadline.
3. The contract verifies:

```solidity
keccak256(abi.encode(answer, salt, msg.sender, bountyId))
```

4. Only valid revealed submissions are eligible for AI judging.
5. The AI review is advisory; the bounty owner finalizes the winner.

## Suggested Sharing Note

If sharing this with a cohort, use language like:

```text
I made an unofficial community study guide for the privacy-preserving bounty judge assignment. It focuses on explaining commit-reveal, local commitment generation, test cases, and the submission checklist. It is not an official Ritual resource and does not replace the workshop repo.
```
