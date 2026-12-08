---
created_at: 2026-12-07 22:45:00 +0100
author: Andrzej Krzywda
tags: ['ai', 'chess', 'programming']
publish: true
---

# What chess can tell programmers about AI

I often compare what is happening with AI in programming to what happened in the chess world over the last couple of decades. In this post I'd like to explain that analogy in more detail.

<!-- more -->

First things first: chess and programming are very different, so not every comparison makes sense. Still, I think it's worth thinking about, because some interesting things happened in chess that may or may not happen in programming.

<img src="<%= src_fit("chess-and-ai/andrzej-warsaw-2026-12-07-crop.jpg") %>" width="100%">

*Me today at a chess tournament in Warsaw. Little did I know how crazy this game would become: [a fighting draw against an International Master](https://lichess.org/broadcast/mega-big-norms-warsaw-winter-26-im-b/round-6/IICfhkoM/r7dbPcuc).*

## Engines

In chess we call AI "engines". Today these are Stockfish or Leela; in the past it was Fritz or Rybka. Engines are not LLMs, but they play the same role in chess that models play in IT.

They entered the chess world slowly, over decades. For many years they were actually very bad. The algorithms weren't optimised and the hardware wasn't good enough. Over time they reached the level of candidate masters, then masters, then grandmasters, and finally where we are now: a human has no chance against an engine.

Today engines serve us as an oracle. We don't discuss whether they are right. They are always right.

We do still distinguish between "human moves" and "computer moves". The closest thing in AI would be what we call slop. The difference is that computer moves are excellent; they just often look weird to humans, and we struggle to understand why they're good. The nice thing about chess is that when an engine suggests a move, we can play it out against the engine and watch how the position develops until we see the point of it.

## How chess engines actually work

There's plenty going on inside an engine, but two concepts are the most crucial.

The first is the **evaluation function**. It looks at a position and says who stands better and by how much.

The second is the **search algorithm**. It's some sort of brute force with neural network extensions: it determines candidate moves, then goes deeper and deeper into the tree of calculation, evaluating the positions it finds along the way.

## The end of chess?

When engines reached master and grandmaster level, many people said it was the end of chess as a game. What's the point of playing a game that's been solved?

By the way, chess isn't actually solved. We humans just can't compete with engines anymore. There are engine championships where they play each other, sometimes with surprising results. If they've proved anything, it's that chess is a drawish game.

Nowadays we've fully accepted engines as part of our daily chess routine. In tournament games they're forbidden, of course, and there's anti-cheating detection. But the tournament game is not the whole of chess. Most of our time goes into training, almost always with the engine on.

Some chess coaches still recommend training without engines. I think that's very smart advice. When we learn with an engine, we don't really know why a move is best, and very often we're too lazy to find out. Also, we don't have the engine during the game, so it's important for training to simulate game conditions.

That debate is still ongoing. There's no right or wrong answer.

## The chess economy

The part that might be most interesting for programmers is what happened to the chess economy.

Some context first. I live in Poland. I play tournaments mostly in Poland and around Europe, rarely outside it. So my perspective is mostly European, though I suspect it's not that different elsewhere.

Also, correlation is not causation. Over the last 15 years chess has had a huge boom, and there are many theories about why:

- Covid: people were locked down and started playing chess.
- *The Queen's Gambit* came out at the same time and triggered a lot of popularity.
- Magnus Carlsen, probably the strongest player in history.
- Locally in Poland, Jan-Krzysztof Duda winning the World Cup.
- The social media boom.
- And the AI effect.

You can see the AI effect in every commentary and stream: the evaluation bar. It shows who stands better, without explaining why. That bar is crucial. It's AI reduced to its simplest form in chess.

Here's an example from game 11 of the 2026 World Championship, Sindarov–Gukesh, played on December 7, the day I wrote this post. Gukesh won it with Black and cut Sindarov's lead to 6–5. For more than 40 moves the bar barely moved. Then Sindarov played 54.Rc4?? and the bar jumped to Black's side. You didn't need to understand why to see that something important had just happened.

<img src="<%= src_fit("chess-and-ai/sindarov-gukesh-g11-eval-bar.png") %>" width="100%">

Here is the same bar over the whole game:

<img src="<%= src_fit("chess-and-ai/sindarov-gukesh-g11-eval-graph.png") %>" width="100%">

## New roles

In my circles, slightly more players can make a living from playing chess than before. But if you count everyone who lives from chess, not only players, I'd say it's ten times more people than 15 years ago. I don't have exact numbers; this is what I see around me.

Most of that comes from roles that didn't exist before. More people play chess, so there's demand for coaches. There are far more coaches now, and many of them make good money. For the same reason there are many more arbiters and tournament organisers.

Another role is chess streamers and commentators. Chess suddenly turned out to be very media efficient, a great fit for YouTube and Twitch. There are plenty of streamers, and somehow they manage to earn money from it too. The evaluation bar helps here: a viewer who barely knows the rules can still follow who's winning. Some of them become influencers with their own sponsors.

Other roles appeared only recently:

- **Esports organisations.** Top players now sign with esports teams and compete for huge money.
- **Anti-cheating experts**, both online and over the board.
- **Electronic chessboard makers.** A whole new part of the economy exists because games are now transmitted automatically from the board to the internet.
- **Chess platforms** like Chess.com, Lichess, Chessable and Chessbook. They hire programmers, content creators, puzzle creators and community people.

There are also content creators. In chess we mostly call them course creators, and their courses are usually opening courses. They use engines heavily. Courses have largely replaced books. The role of course creator didn't exist before; the closest thing was a chess book author.

In theory, anyone with an engine can create an opening course. In practice, it doesn't happen as often as you'd think. Some people simply operate engines much better and more efficiently than others.

## What this could mean for programmers

**Slop.** My prediction is that slop will get better and better, but some weirdness will remain, and we'll recognise things that were created only by AI. Just like we still recognise computer moves in chess.

**Learning with or without AI.** We are super early in AI adoption among programmers, and it's not clear yet how to train to be a programmer: with AI or without it. Personally, I think it's better to use AI, because programming is a lot about building. In chess, you play the game without the engine, so it makes sense to train without it. In programming, you'll work with AI every day, so it makes sense to learn with it.

The closest chess role to a programmer's work is probably the course creator. A course creator basically needs the engine. But the best chess courses always have a human touch: a certain motif, a coherent set of ideas. You can even recognise a course author by it. I suppose something like that remains in programming, probably at the level of architecture. You could recognise my code even if AI wrote it, because it would be heavily influenced by domain-driven design, probably with event sourcing and so on.

So for juniors who want to learn things like DDD, I think it's still something you need to learn without AI. Or rather: you can use AI to learn, but you need to be able to explain those concepts without reaching for it.

**New roles.** In chess, AI created roles that didn't exist before. I expect the same in programming, but we are still early, and it's hard to say which ones will appear. My bet is a return to the roots, which today is called a Forward Deployed Engineer: someone who talks to clients and works on the solution together with them. When the engine can produce the moves, the valuable part is knowing which position you want to reach. In software, that knowledge sits with the client, so the programmer has to sit closer to the client too.

**The bar.** I'm not sure what the evaluation bar could be in programming. Chess was better prepared when engines arrived. Even before engines, evaluating a position was fairly clear, just not in numbers: "White is slightly better", "the position is unclear", "Black is winning". Engines turned that into a number. Chess also has a clear signal, win or lose, and that's what let engines learn.

In programming we struggle with this. Is a project in a better or worse position than a month ago? Maybe a set of metrics would tell us, maybe tests, probably observability combined with some other metrics. I don't think we've grown enough to have such a bar yet. We programmers still need to develop our own evaluation function.

**Hallucinations.** Engines don't hallucinate today, but Leela is built on a neural network, and in the past you could sometimes see something like hallucinations in its play. It grew out of that and is now basically perfect. If there's a lesson here, maybe it's that models in programming will also stop hallucinating at some point.

**The delay.** Engines became stronger than humans around 2000, but the boom happened later, with a delay of 10 or 15 years. Still, I don't think chess ever shrank in that time. Maybe a tiny percentage of people quit because of engines, but it wasn't a real factor. Chess just didn't grow immediately.

<img src="<%= src_fit("chess-and-ai/engines-vs-chess-boom-timeline.png") %>" width="100%">

The bad news for programmers is that we might get an in-between time that chess didn't have: a temporary reset. It's hard to say what will happen, because programming has other factors than AI, like the overhiring of the last years. And chess players mostly don't belong to companies; programmers do. I think people for whom programming matters will keep being programmers, but unfortunately they may not have jobs all the time.

**Where the analogy breaks.** Of course, the comparison between chess and programming doesn't fully work. Chess is a game; programming is production. Course creators are probably the closest, because big money is involved, you are responsible for what you create, and people actually use it. But still, it's not the same.

What I'm most sure about is the lesson from course creators. The winners will be the ones who use the engines best: the fastest and the most efficiently.

When engines became stronger than us, people said it was the end of chess. It wasn't. Chess got bigger, and most of the new money went to people who found new roles around the engine. I don't know if programming will follow the same path, or how long the in-between time will be. But I'd rather prepare for the chess scenario than for the end of programming.

I still play chess tournaments, even though my phone would beat me every single game. Nobody around me asks anymore whether chess still makes sense. I hope that in ten or fifteen years, we'll talk about programming with AI the same way.

---

[Does the chess analogy hold for programming? Let's discuss on X →](https://x.com/andrzejkrzywda/status/2130074728102817859)
