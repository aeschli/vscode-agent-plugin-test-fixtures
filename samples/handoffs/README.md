# Custom-agent handoffs

These are standalone workspace agents, not plugin contributions. Open this folder as your workspace in a VS Code build containing [microsoft/vscode#352830](https://github.com/microsoft/vscode/pull/352830). No extension, Node.js setup, or plugin installation is needed for this sample. Live turns require normal Copilot access.

1. Note your current `chat.agentHost.handoffs.enabled` value, then set it to `true`.
2. Open the Agents window, choose the **Copilot** harness, and start a fresh chat in this folder. Use a mode that allows questions, not Autopilot or automatic replies.
3. Select **Handoff Planner** and send `Plan a welcome message for a visitor named Mango.`
4. Choose **Write the Message**. The chat switches to **Handoff Writer** and runs the prompt in the same conversation. Expect a welcome message mentioning Mango and `HANDOFF_WRITER_OK`.
5. In another fresh Planner chat, choose **Review the Plan**. Expect Mango and `HANDOFF_REVIEWER_OK`. In Copilot, even this choice's `send: false` sends the prompt after approval; draft-only handoffs are not supported.
6. Try declining the question in a fresh Planner chat. The agent and model should stay unchanged, with no follow-up turn.
7. Select **Handoff Tool Planner** in a fresh chat and send the same request. This agent has no `handoffs` front matter. Its instructions name the `request_agent_handoff` tool, and its `tools` list includes it. Expect the same question, and choosing **Write the Message** should again end with `HANDOFF_WRITER_OK`.
8. Set `chat.agentHost.handoffs.enabled` to `false` and start a fresh Planner chat. Expect only a plan, without a handoff question.
9. Restore the original setting value.

The sample only produces text. It does not need hooks, MCP servers, shell commands, or file changes.

For optional model coverage, add `model: <an exact available model ID or display name>` to one handoff in [handoff-planner.agent.md](.github/agents/handoff-planner.agent.md), then start a fresh chat. Approval should switch to that model; a handoff without `model` should keep the current one. Remove the added field afterward.
