# Vendoring notes — dberzan/no-ai-slop

A **patched vendored fork**, not a contribution fork. It exists so the skill installs as a Claude Code
plugin and appears in Settings → Capabilities → Plugins.

## Frozen at

Upstream `petergyang/no-ai-slop` @ `d30eddb9e04562234f2070b5ee63ca4649d9a05e` — the commit vetted on
2026-08-09 (verdict INSTALL, all Legs clean). Upstream HEAD was still at this exact commit when the
fork was taken.

## Patches applied on top of the vetted commit

1. `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — **added**. Upstream ships a
   `.codex-plugin/plugin.json` and no Claude equivalent, which is precisely why the 2026-08-09 vet
   routed this to a flat copy rather than a fork. Adding the Claude manifest is what removes that
   constraint; the Codex manifest is left untouched.
2. `skills/no-ai-slop/SKILL.md` — added `disable-model-invocation: true`. Reachable as
   `/no-ai-slop`, never auto-invoked, zero tokens in the per-turn skill listing. Once a skill is
   plugin-provided, `skillOverrides` in settings no longer applies to it, so this flag is the only
   remaining lever.

Nothing else was modified; the skill body is byte-identical to the vetted tree.

## Taking an upstream update

Never fast-forward. Re-vet the new commit through `security:install-guard`, replay both patches, then
bump `pinned_sha` in `~/.claude/security/vendored-forks.json`.
