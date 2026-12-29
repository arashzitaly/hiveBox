# Learning gaps

Policy: read the learning sequence and gap policy in AGENTS.md before coaching. Record only gaps supported by a learner response or observed work; do not infer mastery from existing code.

For each gap record:
- ID and date:
- Project phase / ticket:
- Trigger and evidence:
- Missing concept:
- Priority: blocking / foundational / later
- Focused study exercise and completion condition:
- Project task to resume:
- Status: open / studying / ready for recheck / closed
- Independent closure evidence:
- Later retrieval check and result:

Record evaluation results separately:
- Phase and date:
- Implementation evidence:
- Understanding: not assessed / needs reinforcement / demonstrated
- Uncoached explanation, configuration change, and failure diagnosis evidence:
- Strengths:
- Linked gaps and next action:

A gap closes only after independent proof. Keep closed records for retrieval; do not erase failed attempts.

## Phase 5 assessment — 2026-12-19

- Implementation evidence: PR #39 merged at `cd9832f`, 65 Python tests and five Venom E2E cases previously passed. AKS/Grafana delivery verified. SonarQube and SonarCloud failures and skipped Terrascan remain open.
- Understanding: assessment completed; demonstrated in Kubernetes/Helm diagnosis and recovery, request flow and storage role explanations, with guided reinforcement in other areas. This is a bounded assessment, with later retrieval still needed on coached concepts.
- Configuration change: `helm upgrade hivebox charts/hivebox --kube-context kind-hivebox --set readinessProbe.httpGet.path=/wrong-path` created revision 2; new Pod `0/1 Running`, event `Readiness probe failed: HTTP probe failed with statuscode: 404`; old Pod continued serving. Learner chose revision 1, `helm rollback hivebox 1 --kube-context kind-hivebox --wait` created revision 3, and `/readyz` returned 200 with all checks true.
- Controlled failure: scaled `hivebox-valkey` to 0; HiveBox showed `0/1 Running`, zero restarts and direct Pod port-forward returned 503 with `cache:false`. After scaling Valkey to 1, readiness initially remained 503, then recovered to 200 with all checks true and the same HiveBox Pod `1/1 Running`, zero restarts. Recovery mechanism (manual or periodic refresh) was not confirmed by the submitted output.
- Strengths: independently predicted Service routing, restart count, Valkey outage behavior, Helm rollback revision, application request path, cache benefits, separate cache/snapshot roles and the MinIO-outage behavior. Recalled E2E, Terraform node-count drift and Loki correctly after explanation.
- Transition: on 2026-12-19, the user explicitly approved closing Step 8 and Checkpoint 2 with CI deferral. PR #40 merged; Venom, SonarCloud Code Analysis and post-merge Scorecard passed. SonarQube scanner HTTP 403 and Terrascan findings remain deferred; the roadmap records the security carry-forward. Step 9 starts with Bastion Host. Focused retrieval checks below remain available alongside later in-scope practice.

### Demonstrated gaps and follow-up

| ID | Trigger / missing concept | Priority | Status and closure evidence | Later retrieval check / completion condition |
|---|---|---|---|---|
| P5-01 | Initially predicted 200 for two inaccessible boxes; later predicted 503 for stale snapshot. Failed readiness was briefly associated with replacement and 500. | foundational | ready for recheck — correctly predicted live 503, 0/1, no restarts; verified 200 recovery and explained old-Pod retention. The senseBox count boundary has not yet been independently retested. | With five boxes, state the threshold and predict readiness with three versus four unreachable; explain 404 versus 503 without notes. |
| P5-02 | Valkey recovery: assumed a probe itself repopulates cache. | foundational | ready for recheck — observed 503 after Valkey became Ready and later 200, but did not independently explain refresh mechanism. | Explain why a restarted empty cache fails readiness, how scheduled or `/cache` refresh helps, and how the probe observes the result; verify cache field. |
| P5-03 | `/store` purpose: described snapshot contents but omitted manual triggering outside the five-minute cycle. | later | ready for recheck — coached explanation provided. | Explain when `/store` is called versus scheduled storage, and predict what happens if MinIO fails. |
| P5-04 | Terraform: initially predicted destroy for manually deleted AKS and asked how Terraform detects missing infrastructure. | foundational | ready for recheck — correctly predicted node-count reconciliation after explanation. | Trace configuration, state, provider/API refresh, plan and apply without notes; predict missing-resource recreation. |
| P5-05 | E2E versus unit tests: initially did not know why E2E tests are required. | foundational | closed — independently chose E2E for a wrong Kubernetes Service port after the worked example. | Inspect CI pipeline and explain the deploy/test sequence and failure signal for a bad dependency Service name. |
| P5-06 | Monitoring: confused metrics with log descriptions. | foundational | ready for recheck — identified Loki for log cause after feedback. | Given repeated upload failures, identify the Prometheus counter/rate and Loki log query, and explain which evidence answers frequency versus cause. |

All gaps relate to HiveBox Phase 5. Use the retrieval checks during the next relevant task; close an open check only when the learner produces independent evidence. No additional blocking learning gap was demonstrated by the completed lab.

## Step 9 — Bastion Host quiz, 2026-12-25

Lab and teardown done per handoff. README documented in docs/bastion-host/README.md. Understanding demonstrated after guided practice across 13 questions. No live recovery from a changed rule was observed.

| ID | Evidence and missing concept | Priority and assessment | Later retrieval |
| --- | --- | --- | --- |
| S9-01 | Mixed up the Mac and jump host, temporary source port and SSH listener, and first-match order. | Foundational, closed. Independently explained the source-port mismatch, deny at 120 before allow at 150, and why private-nsg needs TCP 22 from 10.0.1.4/32. | Trace both connections with a different jump address and predict a reordered rule set. |
| S9-02 | Attributed publickey rejection to network filtering and initially inspected the wrong host. | Foundational, demonstrated after coaching. Identified both login stages in Q11 and selected the correct network checks for both timeout cases. Command recall for hostname needed prompting. | During Linux Server Setup, identify the responding host and distinguish login rejection from timeout without hints. Recall hostname and echo "$SSH_CONNECTION" in a live shell. |

## Linux Server Setup

2026-12-26 · Delivery done. Understanding assessed through guided diagnosis and live verification. The learner compared key lengths and lowercase r counts on two machines, verified the transferred key, then demonstrated a separate login. The coach supplied the repair commands. S9-02 remains available for independent retrieval.

| ID | Trigger and concept | Priority and status | Bounded exercise and independent closure |
| --- | --- | --- | --- |
| S9-03 | Counted four failures before 11:20 toward the 11:30 decision and estimated 600 seconds as one hour. Correctly counted five inside the window after coaching. | Foundational, needs reinforcement. Carry forward to the next log review. | At the next log review, group matching failures by IP, discard events older than findtime and compute expiry from the triggering event. Close after an unaided prediction on a new timeline with two sources and different findtime and bantime. Step 9 closed without independent retest. Recheck at the next log review. |

### Error and recovery evidence

- Windows SSH ignored the PEM because another Windows group had access. Restricted the file to the owner, checked `icacls $key`, then logged in. Check local permissions before changing the VM.
- The second authorized_keys line failed parsing. Key data shortened from 68 to 65 characters and lost all three lowercase r characters. Suspected quoting in the transfer pipeline. A clipboard attempt returned length zero. SCP preserved the fingerprint. Backed up the file, replaced line 2 and verified both fingerprints with `ssh-keygen -lf ~/.ssh/authorized_keys`. Keep the working session until a new login succeeds.
- Immediately after starting Fail2Ban, systemd reported active while the jail query failed. Later `sudo fail2ban-client status sshd` succeeded without edits. Startup timing is plausible, exact ordering unproven. Check readiness separately from process state.

## Blue-Green Deployment

Step 9 delivery done. Guided practice demonstrated rollback, readiness gating and the limits of rollback when Valkey is shared. The learner cited HTTP 200 and version 0.0.1 through the unchanged proxy URL with Green still stopped. No automatic failover or continuous uptime measurement.

| ID | Evidence and gap | Priority and status | Practice and closure |
| --- | --- | --- | --- |
| S9-04 | Explained the 502 by assigning the Mac listener to Green. The same number 8080 described two different endpoints. | Foundational, needs independent recheck. Continue to Phase 6. | During the first Azure routing task, trace client → listener → backend using a new port mapping. Predict which endpoint fails if the backend stops and verify against the deployed configuration without hints. Recheck during rollback review. |

**Recovery record.** Stopping Green left Nginx pointing at an unavailable upstream. Blue was ready but received no proxy traffic. Restoring Blue as the target and reloading Nginx recovered service. Next time verify the candidate directly before cutover and the selected version afterward with `curl -i http://127.0.0.1:8080/version`.
