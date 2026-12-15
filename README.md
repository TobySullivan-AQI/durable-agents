# durable-agents

An APM package of durable-agent identity and persistence instructions.

## Creating a durable agent

1. From the root of your repository, initialize APM if you do not already have an `apm.yml`:

   ```sh
   apm init
   ```

2. Add and install the package, then compile the instructions for your agent:

   ```sh
   apm install TobySullivan-AQI/durable-agents
   apm compile
   ```

   The install command adds the package to your `apm.yml`. In an existing checkout where the dependency is already declared, run `apm install` to restore it before `apm compile`.

3. Create `.apm/instructions/purpose.instructions.md` with this format, replacing the placeholder with the confirmed purpose:

   ```markdown
   ---
   description: Declares the agent's purpose
   applyTo: "**"
   ---

   Your purpose is to <specific, well-defined purpose>.
   ```

   Keep `applyTo: "**"` so the instruction applies unconditionally; without it, some harnesses do not know when to load the instruction. Do not add separate goals or done criteria: durable agents are long-lived, even when their purpose is time-bound. Do not repeat the persistence rules supplied by the dependency.
4. Deploy the purpose instruction and compile again:

   ```sh
   apm install
   apm compile --clean
   ```
5. Verify the dependency is in `apm.yml`, `targets` lists `copilot` and `claude`, and the purpose instruction exists at the specified path. Verify both tools get the durable-agent rules and the purpose:

   - GitHub Copilot: `.github/copilot-instructions.md` and `AGENTS.md`.
   - Claude Code: `.claude/rules/`, or `CLAUDE.md` if `.claude/rules/` does not exist.
6. Commit changes to `main`.
7. Optional: add a `git remote` and push.
