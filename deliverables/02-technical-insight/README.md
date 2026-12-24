## Map of methods

### Deterministic checks for AppWorld agents

A tool call can satisfy the API schema and still send a message to the wrong person. We investigated where a Python controller can detect such mistakes while the language model retains responsibility for choosing the next action.

The planner proposes one operation and its arguments per turn. The dispatcher checks the operation against the registry, validates the arguments and resolves the authenticated session. Before execution, the verifier can block a proposed action using facts from earlier calls. After execution, it records relevant facts from the API response. AppWorld independently scores the final outcome.

The checks cover three task patterns on the development split. Spotify requires the follower count of the artist currently playing. Phone requires invitations to eligible contacts across two groups. Venmo requires a sum of likes over payments matching the requested direction and period.

## Comparison

| Method | Related challenge | What the controller does | What we learned |
| --- | --- | --- | --- |
| Registry and session checks | Unknown operations or missing credentials | Rejects an unregistered operation or an invalid session before dispatch. | A valid session alone cannot establish recipient eligibility. |
| One schema correction | Missing, unexpected or invalid arguments | Returns the expected fields and gives the planner one retry. | A corrected artist lookup led to a Spotify pass. An unknown operation fails before this check. |
| Operation menu after login | The planner invents an API name | Lists registered operations for the first app the planner logs into. | GigaChat made fewer immediate lookup errors. Qwen recorded the same number of passes with and without the menu in each pilot. |
| Check before sending | The planner acts before checking who qualifies | Requires contact and account evidence, the requested message and an eligible recipient. Blocks duplicate sends. | Both Qwen configurations recovered from a premature send on the same Phone task. Both included this check. |
| Completion verification | The planner claims success without enough evidence | Compares the claim with recorded facts. Verified can request missing evidence once and stops a second unsupported claim. | All six live success claims already met the rules. The experiment could not measure the effect of corrective feedback. |

### Pilot results

Each row compares two configurations on nine scheduled tasks per configuration. Each cell reports **passes / scored failures / unavailable scores**. A timeout leaves the official outcome unknown. Compare configurations within a row because the model, prompt and shared checks varied across experiments.

| AppWorld dev experiment (December 2026, UTC) | Model | Control | With intervention |
| --- | --- | --- | --- |
| 21 Dec, schema correction, completed run | GigaChat-2-Pro | 0 / 9 / 0 | 1 / 8 / 0 |
| 22 Dec, first-login menu | GigaChat-2-Pro | 0 / 9 / 0 | 1 / 8 / 0 |
| 22 Dec 12:39, first-login menu | Qwen3.6-27B | 2 / 5 / 2 | 2 / 6 / 1 |
| 22 Dec 13:49, first-login menu | Qwen3.6-27B | 2 / 7 / 0 | 2 / 5 / 2 |
| 23 Dec 08:00, completion feedback | Qwen3.6-27B | 2 / 5 / 2 | 4 / 2 / 3 |

**Operation selection.** On the eight GigaChat task pairs where both configurations logged in, the next operation was unknown in four control attempts and zero menu attempts. None of those four menu attempts passed. Fixing the first lookup still left later decisions unresolved.

**Completion.** Both Qwen configurations used the menu, one schema correction and the same send restrictions. Control recorded missing evidence for recognized claims, while Verified could withhold the claim and give feedback. Of nine pairs, five had two official scores. Both configurations passed two pairs and failed two. Verified alone passed one Spotify task where control stopped on an unknown app before reaching completion. Five timeouts affected the other four pairs. With one attempt per configuration per task, these results cannot establish repeatability or an accuracy gain from completion feedback.

### How the Phone check changed a decision

On task `0d8a4ee_1`, Qwen had to invite only parents and siblings without a Venmo account.

1. Qwen found four contacts. On turn 5 the dispatcher rejected a send with one missing field and one extra field.
2. On turn 6 Qwen corrected the arguments. The verifier still blocked the send because Qwen had yet to check every email against Venmo. It asked for an exact lookup per address.
3. Qwen looked up all four profiles. Two contacts had no account. Qwen sent one invitation to each and retrieved both messages by ID.
4. The verifier checked the recipients and message content and matched the two confirmed IDs against the send results. It accepted the first completion claim on turn 16. AppWorld scored the task as a pass.

The intervention occurred before the send. A check at completion alone would have come too late to prevent an incorrect message.

## Conclusion

**Selected approach for the next experiment**

Retain the shared send checks and bounded schema correction. Test one targeted retry when the planner reads documentation for a registered read operation for the authenticated app and then proposes an unknown app. Return the documented operation name and let the planner supply the arguments. Keep completion verification under observation until unsupported claims occur often enough to evaluate feedback.

**Why**

Six of seven scored failures in the Qwen completion pilot followed a documentation lookup and ended with an unknown app. This exploratory finding suggests an earlier opportunity to intervene. Compare the retry against the same controller without it on fresh task variants with equal budgets. Track how often the retry triggers, whether the next call succeeds, official passes and timeouts. Repeat each task to measure consistency.

Before expanding write tests, address a limitation found in synthetic checks. An apparently complete result can omit a record seen on an earlier partial page. For the same account, filters and stable snapshot, require the complete result to agree with earlier observations. If the records conflict, block the write and refresh the evidence.
