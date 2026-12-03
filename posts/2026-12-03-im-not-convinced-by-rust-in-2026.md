---
created_at: 2026-12-03 01:31:07 +0100
author: Andrzej Krzywda
tags: ['ruby', 'rust', 'ai']
publish: false
---

# I'm not convinced by Rust in 2026

Recently, many people have asked me what I think about Rust.

<!-- more -->

Usually I form opinions easily. This time it's harder. First, I'm not that experienced with Rust. Second, we live in weird times, and it's really hard to predict anything.

In times like these, I try to think in two modes. The first, and the most important to me: what matters right now? The second: with all the AI trends, where might we be with this topic three years from now?

## How I got into Rust

I was sitting in the second row when DHH talked about rewriting HEY in Rust.

That alone wouldn't have convinced me. But just one week earlier, I had met my friend [Carmine Paolino](https://paolino.me/), who showed me his Rust setup for the apps he works on, like [Spotifast](https://spotifast.rocks/).

After Rails World, I decided to build some apps in Rust. Some were desktop clients, some were backends.

At first it was amazing, as with so many vibe-coding situations. But once the applications grew bigger, the compilation time surprised me. Negatively.

Then I started talking to friends who happen to work on big Rust projects. They have the same problem. Compilation time really sucks.

## What Rust does better

Rust is definitely faster than Ruby and uses less memory. If those factors were crucial to my projects, I would consider Rust.

But I mostly work on business applications. There, Ruby is simply enough, and infrastructure cost is only a fraction of developer cost.

## The counterargument

One counterargument: long compilation times usually come from poor architecture, not from Rust itself. I understand that, and I agree. How you structure an application is a matter of skill.

But AI makes the compilation problem worse. Agents have to compile again and again, so the cost moves to the infrastructure that runs the agents.

## Ruby is catching up

Meanwhile, Ruby is getting interesting investment: Spinel and Roundhouse. Together, these two projects give me hope for vastly better Ruby performance and memory usage.

Will they catch up with Rust? Probably not. But they could get us close enough that we stop worrying about memory and performance.

## Readability still matters

Readability still matters to me. Like many of us, I read less code than I used to, but I still read it, and I much prefer reading Ruby to reading Rust.

Maybe this is one of those things that matter now and won't in two years. But for now, it matters.

## My opinion for 2026

Given all the arguments above, I'm just not convinced by Rust in 2026.

Rust might be a good fit at the operating-system level, or for small tools that don't need much architecture. For the business applications I work on, Ruby is still my choice.
