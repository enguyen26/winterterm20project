# Presentation Script - Evolutionary Game Theory Simulator

**Duration:** ~2-3 minutes
**Tone:** Casual, enthusiastic, clear

---

## Opening (15 seconds)

Hey everyone! So I built this evolutionary game theory simulator, and honestly, it's way cooler than it sounds. It's basically a 50-by-50 grid where little agents play the Prisoner's Dilemma with their neighbors and learn from each other. And the patterns that emerge are genuinely wild.

---

## What It Does (30 seconds)

So here's the setup: you've got 2,500 cells—each one is either a cooperator (blue) or a defector (pink). Every generation, they play the Prisoner's Dilemma with their 8 neighbors and score points. Then—and this is key—each cell looks around and copies whoever scored the highest. That's it. That's the whole algorithm.

But from this super simple rule—"imitate the most successful neighbor"—you get these amazing emergent patterns. Clusters form. Strategies invade each other's territory. Sometimes cooperators survive in pockets. Sometimes defectors take over completely. It depends on the starting conditions and the payoff structure.

---

## The Cool Part (45 seconds)

What makes this really powerful is all the features I added:

**Drawing tools** - You can paint patterns with different brush sizes instead of clicking individual cells. So if you want to test whether a big cluster of cooperators can resist defector invasion, just paint it and hit play.

**Pattern sharing** - You can export patterns, save them to your browser, or even share them via URL. So if you find something interesting, you can literally send someone a link and they can explore the same configuration.

**Custom payoffs** - You're not stuck with just the Prisoner's Dilemma. There are four game presets—Hawk-Dove, Stag Hunt, Harmony Game—or you can edit the numbers yourself and see how different incentive structures completely change the evolutionary dynamics.

**Analytics** - It tracks things like average scores by strategy and counts clusters using a flood-fill algorithm. So you can see beyond just "50% cooperators"—you can tell if it's chaotic or if there are stable territories.

And it all works on mobile with full touch support.

---

## Why It Matters (30 seconds)

This isn't just an abstract toy. The Prisoner's Dilemma shows up everywhere—climate agreements, arms races, business competition. Any situation where individuals benefit from defecting but everyone's better off if we all cooperate. Think about why countries struggle to reduce emissions or why cartels are unstable.

What the simulator shows is that *spatial structure matters*. When agents are clustered and interact locally, you get different outcomes than if everyone plays everyone randomly. Cooperation can sometimes survive when cooperators stick together, even though the Nash equilibrium is mutual defection.

---

## The Tech (20 seconds)

Oh, and technically—it's pure vanilla JavaScript. No frameworks, no build process. Just HTML5 Canvas for the grid, CSS3 for styling, and a bunch of event handlers for interaction. I wanted to prove you can build something genuinely powerful without pulling in React or whatever. It's fast, it works offline, and it's like 40KB total.

---

## Demo/Wrap-Up (20 seconds)

[If you have time to demo]
Let me show you real quick—*[click to simulator, enable paint mode, draw a pattern, hit play]*—see how the boundaries shift? That's emergent behavior from simple rules.

[If no time]
Anyway, you can try it yourself. It's hosted on GitHub Pages, and there's a tutorial with six experiments to walk you through. Thanks!

---

## Backup: If Asked Questions

**Q: How long did this take?**
A: The basic simulator was maybe a few hours. The power features—drawing tools, analytics, custom payoffs—took another session to polish up. The hardest part was getting the evolution algorithm correct. You have to create a new grid each generation instead of mutating in place, or the timing gets all weird.

**Q: What did you learn?**
A: Flood-fill algorithms for cluster counting. Touch event handling for mobile. And a ton about evolutionary game theory—like how different payoff matrices produce totally different stable outcomes. Hawk-Dove games, for example, often stabilize at mixed populations instead of all-defector.

**Q: Can you add [feature]?**
A: Yeah! I've been thinking about adding a timeline graph so you can see cooperation percentage over time, or maybe preset patterns like "gliders" that create traveling waves. The architecture makes it pretty easy to extend.

---

## Tips for Delivery

- **Pace yourself** - Don't rush. You have 2-3 minutes. Breathe.
- **Show enthusiasm** - This is cool! Let that come through.
- **Use the visual** - If the showcase page is up, point to the grid or stats.
- **Be ready to adapt** - If time is short, skip the "Why It Matters" section.
- **End strong** - Make it clear where people can try it (GitHub Pages link).

---

## One-Liner Summary (if needed)

"I built an evolutionary game theory simulator where 2,500 agents play the Prisoner's Dilemma, learn from their neighbors, and form emergent patterns—with drawing tools, custom payoffs, and pattern sharing all built in vanilla JavaScript."
