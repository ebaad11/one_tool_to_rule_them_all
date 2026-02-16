### Current Workflow & Productivity Challenges

- Running 6 parallel terminals for development work
  - 2 Claude Code sessions
  - 2 Codex sessions
  - 2 SSH terminals into remote EC2 with TMUX
- Major context switching problems when managing multiple AI agents
  - Lose track of running processes and their status
  - Difficult to maintain awareness across parallel workstreams
  - Agents hit max output tokens, get stuck in loops, need manual intervention
- All development happens on EC2 with dangerous permissions for persistence
  - Multi-hour processes that need to survive laptop shutdowns
  - Single main branch deployment approach

### Agent Orchestration & Outreach Automation Needs

- Primary work focus: outreach, coding, chatbot strategy
- Failed attempt with browser automation for co-founder/customer outreach
  - Asked for 50 potential co-founders and company prospect lists
  - Results were too generic despite specific criteria (ed-tech backgrounds, Stanford grads, build space participants)
  - High activation energy prevents consistent execution
- Hiring search similarly challenging
  - Wants smart, motivated people but manual filtering too time-intensive
  - Would use agent system if it could ask clarifying questions and iterate
- Expected value concerns about existing tools like Lindy
  - Won't invest time learning new tools without clear PMF proof
  - Prefers waiting for social proof from multiple recommendations

### Ideal Productivity Solution Requirements

- Visual dashboard showing all running processes and their status
  - Click-through access to specific terminals and logs
  - Clear separation between different workstreams
- Context switching optimization as highest priority
  - Everything visible in one interface
  - Reduce cognitive load of tracking parallel work
- Memory persistence across sessions
  - Automatic MD file generation for context retention
  - File tagging system for better organization
- Built on top of existing tools (Claude Code) rather than replacement
  - Minimal setup time and learning curve
  - Integration with current EC2/TMUX workflow and we can refere to it later down the line if we want