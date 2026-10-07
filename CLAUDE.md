# Working practices

## Delegate tasks to Sonnet subagents

When the user gives a task, hand the legwork to subagents running Sonnet
(Agent tool with `model: "sonnet"`): research, searches, file sweeps, drafting,
implementation, and independent sub-parts run in parallel. The main session
plans, writes the subagent prompts, checks what comes back, and gives the
final answer.

Skip delegation for a reply that needs no tool calls, or one that would take
fewer steps to do directly than to brief an agent.
