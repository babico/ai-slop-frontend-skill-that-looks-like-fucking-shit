# AI Slop Frontend Skill That Looks Like Fucking Shit

> Your AI built a dashboard. It has twelve rounded cards, a purple gradient, and absolutely no fucking idea what the user does.

Congratulations. You've discovered AI slop.

This skill exists because apparently giving an AI access to every frontend library on Earth still isn't enough to stop it from building the same shitty SaaS landing page.

## Install this shit

```bash
npx skills add babico/ai-slop-frontend-skill-that-looks-like-fucking-shit
```

Works with agents that support the [Agent Skills format](https://agentskills.io/). If your agent doesn't discover it automatically, clone the repo and copy the [skill directory](skills/ai-slop-frontend-skill-that-looks-like-fucking-shit/) into its configured skills folder. Actual compatibility depends on your agent.

## Symptoms of AI frontend disease

- Purple gradient: check.
- Rounded rectangle inside a rounded rectangle inside another fucking rounded rectangle: check.
- Three cards explaining why your groundbreaking revolutionary platform is groundbreaking: check.
- A chart that goes up because capitalism: check.
- Every button says "Get Started": check.
- Mobile layout looks like it fell down the stairs: check.
- The AI says "fully accessible" after testing absolutely nothing: check.

If you recognize your own project, welcome to the club.

## What the fuck does it do?

It tells your coding agent to:

1. Look at your actual project before installing half of npm.
2. Pick libraries that already solve the problem. You do not need to invent the dropdown again.
3. Make the interface fit the product, not the AI's favorite template.
4. Use animations like seasoning, not like the entire fucking meal.
5. Check keyboard navigation, mobile layouts, loading states, errors, and performance.
6. Open the actual website and look at it. Revolutionary technology.
7. Admit when it hasn't tested something instead of announcing that everything is production-ready.

The jokes are in the README. The [actual skill](skills/ai-slop-frontend-skill-that-looks-like-fucking-shit/SKILL.md) is serious, framework-aware, and intentionally boring where it needs to be.

## Weapons against slop

| Problem | Stuff that already exists |
|---|---|
| Basic UI | shadcn/ui, Base UI, Radix |
| Toasts and interactions | Sonner, cmdk, NumberFlow |
| Fancy shit | Magic UI, Aceternity, Rare UI, React Bits |
| AI-native UI | Beautiful UI, AI Elements |
| Need inspiration instead of another gradient | 21st.dev, BeUI, Origin UI |
| Did it actually work? | Playwright, accessibility checks, your own fucking eyes |

[Full library routing manual](skills/ai-slop-frontend-skill-that-looks-like-fucking-shit/references/specialist-libraries.md). No, the skill does not install all of these. That would be a different kind of disaster.

## Example prompts

```text
Use ai-slop-frontend-skill-that-looks-like-fucking-shit.
Make this dashboard look like a real infrastructure product.
```

```text
Fix this landing page. It looks like every other AI-generated
landing page. Keep the functionality. Lose the bullshit.
```

```text
Audit this UI on desktop and mobile. Actually test it.
Do not tell me it works just because it compiles.
```

## Under the hood

One SKILL.md, eleven on-demand implementation manuals, and [evaluation scenarios](evals/scenarios.md). The design rules live here. No other skill, no scavenger hunt through a hundred links, no mandatory internet trip. Read what you need instead of dumping the entire frontend internet into the context window.

The workflow is framework-aware. It will not force React, Tailwind, or shadcn into your existing project just because the model has a crush on them.

## Credits (people who actually know what they're doing)

Inspired by [Emil Kowalski](https://github.com/emilkowalski/skills), [shadcn](https://ui.shadcn.com/), and the frontend community. [All references and attribution](SOURCES.md).

Independent project. No official affiliation. Third-party components keep their own licenses.

## Does it guarantee your frontend won't look like shit?

No. It's a Markdown file, not divine intervention.

But at least now your agent has instructions to stop making the same mistakes.

**Make frontends less fucking shit.**

## License

[WTFPL v2](LICENSE). Do what the fuck you want to.

Third-party code and assets still follow their own licenses.
