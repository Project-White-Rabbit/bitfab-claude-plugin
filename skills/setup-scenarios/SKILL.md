---
name: setup-scenarios
description: Scenarios phase of the Bitfab Setup flow. Invoked by the setup flow; not run directly
user-invocable: false
allowed-tools: ["Bash", "AskUserQuestion", "mcp__plugin_bitfab_Bitfab__seed_scenarios", "mcp__plugin_bitfab_Bitfab__save_scenario", "mcp__plugin_bitfab_Bitfab__generate_scenario", "Skill"]
---

# Bitfab Setup: Scenarios

**Mode:** you were dispatched with a mode (`wizard` or `instrument` or `replay`); which steps apply and where they route below depend on it.

**Run only when mode is `wizard`, `instrument` or `replay`.**

Tell Bitfab the parameters of each registered function, then offer scenarios written from descriptions, so the user can test the function before it has ever run. TypeScript and Python only: Ruby and Go cannot replay scenarios.

1. For a TypeScript or Python replay registry, run the SDK-installed `bitfab-register --registry <registry-path>` from the project directory, with the same runner as `bitfab-run-scenarios` (`pnpm exec`, `uv run`, or `poetry run`). It reads each registered function's parameters and sends them to Bitfab without calling the function. Report its one line per function. A function it could not read is listed and not sent: say so and go on.

   When the command is not found, the installed SDK is older than `bitfab-register`. Say in one line that `/bitfab:update` brings it, and finish without offering scenarios.

   - **the registry is TypeScript or Python and `bitfab-register` sent at least one function**: continue → step 2
   - **the project is Ruby or Go, there is no registry, or `bitfab-register` is missing or sent nothing**: continue → the `setup-cleanup` skill

   **Next:**

   - The project is Ruby or Go, there is no registry, or `bitfab-register` is missing or sent nothing (mode `wizard` or `instrument` or `replay`): invoke the `setup-cleanup` skill with the current mode (`wizard` or `instrument` or `replay`), forwarding `$ARGUMENTS` minus the leading mode keyword (if the user typed one).
2. Offer to write a few scenarios for a registered function now, so the user can run it without waiting for a first trace. > A) **Write a few scenarios** *(recommended)* → step 3
   > B) **Not now** → the `setup-cleanup` skill

   **Next:**

   - Option B (Not now) (mode `wizard` or `instrument` or `replay`): invoke the `setup-cleanup` skill with the current mode (`wizard` or `instrument` or `replay`), forwarding `$ARGUMENTS` minus the leading mode keyword (if the user typed one).
3. Read the function and its callers, then draft three to five situations it should handle, each a sentence or two saying the situation and what should happen. Show them to the user and create the ones they keep with `mcp__plugin_bitfab_Bitfab__seed_scenarios` under the function's trace function key. Then give each its inputs: `mcp__plugin_bitfab_Bitfab__generate_scenario` with its `scenarioId` writes them from the description and the function's parameters, or send them yourself with `mcp__plugin_bitfab_Bitfab__save_scenario` (`scenarioId`, `input`). When the function reads a service with a sandbox, send that sandbox's starting state with `mcp__plugin_bitfab_Bitfab__save_scenario` (`sandboxes`). End with the command that runs them, `bitfab-run-scenarios --registry <registry-path> <trace-function-key> --scenario-ids <id>,<id> --code-change working-tree --experiment-group-id <new UUID> --experiment-group-name "<what the run tests>"`, and say that the first run of each becomes its trace. Do NOT run it yourself: it calls the function for real wherever nothing is mocked.

   **Next:**

   - Mode `wizard` or `instrument` or `replay`: invoke the `setup-cleanup` skill with the current mode (`wizard` or `instrument` or `replay`), forwarding `$ARGUMENTS` minus the leading mode keyword (if the user typed one).
