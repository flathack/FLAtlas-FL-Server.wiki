# Anti-Cheat

Freelancer trusts its players with credits, cargo and position. The FLAtlas Server anti-cheat checks what players report to the server and responds according to your rules. Moderators see the reports, administrators change the rules.

![Anti-cheat page](images/anticheat.png)

## Reports

The last 100 violations: time, character, account, rule, measured **Value**, configured **Limit** and the **Action** taken. In the screenshot a test player deliberately reported an impossible speed.

## Rules

| Rule | Checks |
| --- | --- |
| **Impossible speed or teleport** | Movement faster than the top speed. |
| **Invalid position or orientation** | Positions outside the system or impossible values. |
| **Controls another ship** | Reports for a ship that doesn't belong to the player. |
| **Credit gain too large** | More credits at once than the limit. |
| **Invalid ship state** | Impossible values for hull and equipment. |
| **Invalid item or amount** | Unknown goods or amounts that are too large. |
| **Unknown ship type** | A ship that doesn't exist in the game data. |
| **Too many requests** | More requests per second than the limit. |
| **Too many shots** | More shots per second than the limit. |
| **Chat flood** | More chat messages in 10 seconds than the limit. |
| **Developer packets** | Debug commands that a normal game never sends. |

For each rule you choose a **Response**:

| Response | Effect |
| --- | --- |
| **Off** | The rule checks nothing. |
| **Report only** | An entry in the reports, nothing else. |
| **Drop request** | The server ignores the suspicious request. |
| **Disconnect** | Drops the request. If a player reaches the configured number of violations per minute with this rule, they are disconnected. |
| **Ban** | Like Disconnect, plus a ban for the configured length. |

A short burst of requests counts as at most one violation per second, so a single moment never disconnects anyone.

**Recommendation:** start with **Report only**. Only tighten a rule once the reports show that it doesn't hit honest players. Mods with faster ships or higher prices often need higher limits.

## Limits

| Field | Default |
| --- | --- |
| Top speed (m/s) | 3000 (trade lanes run at 2500 m/s) |
| Largest credit gain per request | 2,000,000 |
| Largest amount per request | 5000 |
| Requests per second | 500 |
| Shots per second | 60 |
| Chat messages per 10 seconds | 20 |
| Violations per minute before disconnect or ban | 3 |
| Ban length in hours | 24 |

**Save** applies rules and limits right away.
