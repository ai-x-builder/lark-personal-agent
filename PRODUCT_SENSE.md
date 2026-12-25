# LPA product principles

[Project overview](README.md) · [Interaction design](DESIGN.md) · [Roadmap](ROADMAP.md)

**LPA helps you follow through on work you take on in Lark (Feishu) until it is ready for review.** You choose which conversations matter, which messages can receive automatic replies, and what work to delegate to AI. When you open a task, you should be able to see where it came from, who owns it now, what has been delivered, and what still needs your decision.

## 1. Who needs LPA

A typical user receives requests in Lark while managing several local projects. One message may need only a reply. Another may take days of follow-up. LPA earns its place by reducing how often the user has to move information between chats, task lists, and project sessions.

| Situation | What LPA should make possible |
|---|---|
| Only a few messages in a busy group need my attention. | Apply my filters to the conversations I select and leave me undisturbed by the rest. |
| I replied “Got it” but haven’t recorded the work yet. | Create or link a Lark task from the original message so I can follow up without losing context. |
| I’m working on several projects at once. | Show the project and session for each task so I can add requirements and pick up where I left off. |
| AI returned a result that I haven’t reviewed. | Distinguish completed work from items awaiting my decision or blocked by a dependency or failure. |

## 2. How to resolve trade-offs

**Protect the user’s control and preserve work already done.** If saving a click could create a duplicate commitment, send a message to the wrong person, or change the wrong project, show the user the target and consequences first. Users can preauthorize repetitive, low-risk actions with a clearly defined scope.

| Principle | How it guides decisions |
|---|---|
| Focus on the individual | Prioritize work the user follows up on every day. The first release targets one user on one machine. Team scheduling and organization-wide administration are out of scope. |
| Keep collaboration in Lark | Users and teammates view, assign, and complete parent tasks and subtasks in Lark. LPA tracks execution progress so there is only one authoritative completion status. |
| Local-first operation | Personal settings and execution records stay on the user’s machine. Before calling a remote model, explain who will receive which data and why. |
| Act on events | Advance work when a request arrives, a task changes, the user acts, or the system needs to reconcile state. Reading the same item again should create no extra work for the user. |
| Authorize each action separately | Replying, creating a task, and modifying a project are three decisions. Users can pause future actions or revoke each permission independently and still verify past outcomes. |
| Keep AI interchangeable | Switching models preserves task ownership, approval scope, and history. Keep a manual path available when no suitable consumer is available. |
| Make actions traceable and recoverable | Users should be able to explain why an action occurred. When the outcome is unclear, show what is known, what needs verification, and what the user can do next. |

## 3. How to evaluate a feature request

Start by identifying whose work the feature simplifies and which step it removes. Then check what additional permissions it needs, how to detect and recover from failure, and what happens to existing work if the feature is turned off.

| Proposed feature | Recommendation | Reason |
|---|---|---|
| Automatically send an approved template when the user is mentioned in a selected group | Prioritize | The destination and wording are clear, which reduces repetitive approvals. |
| Treat “Got it” as permission to create a task and modify a project | Decline | An ordinary reply does not specify which actions the user authorized. |
| Automatically forward a failed direct-message request to another available AI service | Require approval for the new destination first | The original authorization covers a specific service. |
| Start a session for the parent task and every subtask | Use the parent to summarize progress and assign executable work to subtasks | This avoids duplicate work and makes each result easier to find. |

## 4. How to assess value

These are proposed observations. There are no measurements or targets yet.

- **Effort.** Count how many times users must re-enter or correct information between selecting a message and routing the task to the right project.
- **Trust.** Track duplicate replies, duplicate tasks, incorrect project assignments, and unauthorized actions separately. Users should be able to trace each incident and pause the affected automation.
- **Recovery.** After an interruption, can users distinguish successes, confirmed failures, and uncertain outcomes, then address only the missing work?
- **Progress.** Can users tell from the parent task what is complete, what is pending review, what is blocked and why, and which decision they need to make next?

[Interaction design and acceptance criteria](DESIGN.md) define the expected behavior. The [roadmap](ROADMAP.md) explains how to validate these principles at each stage.
