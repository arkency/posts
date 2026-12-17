---
created_at: 2026-12-09 12:00:00 +0100
author: Maciej Korsan
tags: []
publish: false
---
# Arkency Wrapped 2026

2026 is almost over, and oh boy, I think it's safe to say it's been a revolutionary year. We stopped writing code by hand, saw an explosion of tooling, and moved from Ruby to Rust (well, maybe not all of us yet ;)). I gathered the team, and here's a summary of our favourite models, tools, conference talks, and a few predictions for 2027.

---

## Maciej Korsan

### Favourite model / tool / harness 

I used Opus the most and tried [Herdr](https://herdr.dev) and Codex (now Grok Build), but my current favourite is [OMP](https://omp.sh).

### Favourite skills

- [Ponytail](https://ponytail.dev) - great for coding tasks / reviews
- [copywriting-classic](https://github.com/roohe/agentic-super-skills/blob/master/skills_library/copywriting-classic/SKILL.md) - when you need better copy based on Ogilvy's legendary rules
- [show-me](https://www.humanlayer.com/blog/show-me-skill) - helpful when joining a project or analysing complicated logic
- [impeccable](https://impeccable.style) - use it when you don't have a design and want to avoid generic AI UI

### Biggest surprise of 2026

2026 completely changed not only the way I work, but also what I do at work. I used to work a lot on the UI layer of digital products; now I deal with databases, cross-service events, and all the backend stuff – a truly career-changing experience for me.

Looking at the world around me, I'm surprised how many small businesses and organisations have adopted generative AI for their marketing. AI posters, songs and videos are everywhere – it's a bit sad, because in most cases they all look the same and lack originality.

### Favourite conference talk of 2026

[How to scale intent, quality, and artistry with AI | Katie Dill (Stripe)](https://www.youtube.com/watch?v=GLvFTMtw4Jk)

### Predictions for 2027

I think we'll see more tools for non-coders. There will also be more security "discoveries", so we'll need to be quick with updates.

---

## Andrzej Krzywda

### Favourite model / tool / harness

Opus 5.5
The biggest tool winner for me is [Amp](https://ampcode.com/) - it helped me deliver much more with its harness and VM per chat.

### Favourite skills

I don't use too many external skills that much nowadays. The models seem to handle the generic parts well enough for me.
For my Rails DDD projects, I am quite fond of the skills I created for the ecommerce project.
- [Rails DDD skills](https://github.com/RailsEventStore/ecommerce/tree/master/.claude/skills) - a skill per read model, domain, process manager, testing etc

### Biggest surprise of 2026

I was always a big fan of developing projects locally and I didn't like the idea of "working in the cloud".
With [Amp](https://ampcode.com/) it has completely changed. I love the idea that I can run >20 agents for the same project at one time and they don't interfere on my local machine. They spawn a new VM per an agent conversation. This VM is automatically setup with my code, database etc. Which nicely decreases the risk of security issues too. 
It is still a surprise to me how quickly I converted to this flow and can't imagine going back.

### Favourite conference talk of 2026

[Rails World 2026 Opening Keynote - DHH](https://www.youtube.com/watch?v=vDjW_dRyKXY)

I was sitting there in the second row and felt that a historical moment is happening. This talk took us by surprise.
I respect the impact it made on the community, even if I didn't agree with all the content.

### Predictions for 2027

- More developers will start using dozens of concurrent agents at one time and will switch to VMs in the cloud
- The technology will become more secure - agents discover more vulnerabilities but this is followed up by fixing the fundamentals
- more AI-boosted Rails projects will come to Arkency for help

---

## Paweł Dąbrowski

### Favourite model / tool / harness

My favourite model is Opus 5.5. For me, it offers the best balance between quality and cost. At the start of the year I mostly used Cursor, but I've since switched completely to OpenCode, and I'm planning to use OMP more.

### Favourite skills

I don't have a favourite skill. I use a mix of them, but there isn't one I couldn't work without.

### Biggest surprise of 2026

For almost 16 years I followed the Rails Way, but this year was a revolution for me: I switched to DDD and Event Sourcing and haven't looked back since. 2026 is also the year I stopped writing code by hand entirely, and the timing was perfect, because well-applied DDD helps agents respect boundaries and better understand a project's context. The biggest surprise for me was how much all of this changed the way I work.

### Favourite conference talk of 2026

[Rails World 2026 Opening Keynote - DHH](https://www.youtube.com/watch?v=vDjW_dRyKXY)

For me, the opening of Rails World 2026 also marked the end of an era: for Rails, for how we work in general, and for what's now possible. I don't agree with all parts of it, but it's a symbolic talk for me.

### Predictions for 2027

I think more and more developers will invest time in understanding the business domain they work in and focus on providing conditions for AI to write the code.

---

## Mirosław Pragłowski

### Favourite model / tool / harness

Model: Opus 5.5, I've tried using Sonnet for some time only until I've switched to higher plan. And the tool: [Amp](https://ampcode.com/) TUI integrated with mu "minions" scripts with [Herdr](https://herdr.dev).

### Favourite skills

- [show-me](https://www.humanlayer.com/blog/show-me-skill) - recommended here already
- UI: taste.... design... on no... I've just read Korsi's section [impeccable](https://impeccable.style) FTW :)
- my own skills: `mutant` to validate changes in the Ruby code, `pr-artifacts` to use new GitHub feature and keep concepts & descriptions close to the code changes

### Biggest surprise of 2026

A one year ago I was a sceptic. I have not used AI coding agents almost at all. So the biggest surprise for me is how fast it "clicked" for me, how fast my workflow has changed.
And the other one... with [Amp](https://ampcode.com/) (and the great customers that allow a lot of freedom) I do not need local development environment almost at all.

### Predictions for 2027

Right now everyone is building its own harness, its own work environment. It makes sense as we still experiment a lot. But I think there some harness & tooling that will be widely
accepted by the developers will emerge. Some will be focused on specific language / technology. Some will be language agnostics.
Another thought: tablets with pencils might be quite good tools to do the work - I would definitely try that.

---

## Łukasz Reszke

### Favourite model / tool / harness

Currently my favourite models are Neon as a default, Haiku as task executor and Sol 6.2 as reviewer. My favourite tools are OhMyPi, Herdr and Waycar.
I especially enjoy using combo of Herdr + OMP as both are easy to extend and match to my workflow. 

### Favourite skills

I crave visual over text responses. Therefore my favourite skill is already mentioned show-me skill.
I have my own [extended version](https://github.com/arkency/ddd-es-ws/commit/33554f2952df1fc4115bc0b9f14ff1357235399b) that help me visualize event-driven systems in event storming notation.
I am still a big fan of event storming and I think it became event more important. 

My second set of fav skills are ones that allow me to manipulate my harness, such as dispatching agents in new herdr session with specific context from main session, etc.  

### Biggest surprise of 2026

Honestly, how good the models got. I totally didn't expect it. Then all consequences that came out of it. Studying diagrams, workflows and high level architecture instead of reading code (well, most of the time).

### Favourite conference talk of 2026

[All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI](https://www.youtube.com/watch?v=O_zcc6Xl12g) – why? I generally believe that investment in modernizing and cleaning up system is the best levarage for creating better solutions quickly with AI

### Predictions for 2027

We, software engineers, will have more work than ever.

---

## Name Surname

### Favourite model / tool / harness



### Favourite skills

- [skill](https://link) - what it's good for

### Biggest surprise of 2026



### Favourite conference talk of 2026

[Talk title | Speaker](https://link)

### Predictions for 2027

