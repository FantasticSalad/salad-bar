# Salad Bar

<p align="center">
  <a href="#install-and-try-it">
    <picture>
      <source media="(max-width: 600px)" srcset="docs/visuals/market-small.png">
      <img src="docs/visuals/market.png" alt="Salad Bar. What’ll you have? Four Claude Code plugins for working across sessions and repos. Each works on its own. Two knights share a salad by the lowered drawbridge. The duck is still there. Browse the plugins.">
    </picture>
  </a>
</p>

A few small Claude Code plugins, built because I run more agent sessions than is sensible and got
tired of cleaning up after them. Take what you like. Each one works on its own, and a few of them
know about each other.

## Install and try it

In a Claude Code session, add the catalogue once, then run the install command
for the plugin you want.

```text
/plugin marketplace add FantasticSalad/salad-bar
```

Each plugin lives in its own repo, with its own README, tests, SECURITY.md and releases. Read a
plugin's README and SECURITY.md before you install it, because plugins run code on your machine
with your permissions.

| Plugin | What it does | Install in Claude Code |
|---|---|---|
| [noticeboard](https://github.com/FantasticSalad/noticeboard) | Inspired by the 2026 OpenAI rogue agent compromise. Lets your coding agents talk to each other across windows, apps and machines, and a note is never treated as your permission, so they can't talk each other into going rogue. | `/plugin install noticeboard@salad-bar` |
| [whats-open](https://github.com/FantasticSalad/whats-open) | For when you're working across 20 repos and git looks like your three-year-old daughter's half-eaten spaghetti bolognese. One report of everything you left unfinished, then a cleanup of the safe part once you say yes, checked afterwards so no work goes missing. | `/plugin install whats-open@salad-bar` |
| [last-drinks](https://github.com/FantasticSalad/last-drinks) | Last call for your coding sessions. Say "close session" and finished work lands after the repo's checks, unfinished work gets parked with a note for the next session, and what went wrong gets written down so it doesn't happen twice. It won't deploy anything, however nicely it's asked. | `/plugin install last-drinks@salad-bar` |
| [doxblock](https://github.com/FantasticSalad/doxblock) | Agents will sign a public commit with whatever email git hands them and paste a path from your home folder into a README without a flicker. doxblock refuses the push when a commit carries your email, your name, a private repo's name or a path off your machine, says where to look without repeating it, and doesn't let an agent talk its way round it. Needs git 2.54 or later. | `/plugin install doxblock@salad-bar` |

Run `/plugin` and check the **Installed** tab for the plugin you chose. If Claude Code prompts
you to activate changes, run `/reload-plugins`. The plugin's README has its setup and first task.

## Better together

None of these needs the others. Install a second one and they start helping each other out.

- When Last Drinks parks a session, it posts the handoff to the noticeboard, so a session on
  another machine, or in another tool that reads the board, sees what's waiting for it.
- Before Last Drinks calls a close clean, it checks What's Open's report for the repos the session
  touched, so a stray edit or an unpushed commit can't slip past.
- Last Drinks can write its ideas straight into a
  [Burn My Usage](https://github.com/FantasticSalad/burn-my-usage) wishlist, so what one close
  learns becomes work for the next unattended run.
- With doxblock set up, Last Drinks checks what a branch would add to a public repo before it
  lands or parks it. If your email or a private repo's name turned up, the branch stays on your
  machine, unpushed, and the report says where to look.

## Licence

The catalogue file is MIT. Each plugin carries its own licence.
