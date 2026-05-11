# Current Methods of Creating Software Systems with Agents are not Good Enough


## Ambiguity makes communication efficient
LLMs allow us to describe systems much more efficiently. We do not need to communicate details, we can leave out things we do not care about (and LLMs do their best guess) and we can rely on a common understanding of many concepts. 

I can tell the LLM to implement snake. It will understand what I mean. It will do collision detection with walls, it will do random spawning of food, it will implement snake growth and it will implement a way for the user to steer the snake. 
This is one word that encompasses so many concepts. Even professional code golfers can't beat that (1)[https://github.com/donno2048/snake/blob/master/snake.asm].

> English (with our shared understanding of the world) is at least an order of magnitude more efficient than code.

There are two objection to this: "my problem is novel" and "ambiguity will break systems". Let me tackle them later.

So, if english is an order of magnitude more efficient in communicating intent than code, where are the systems that are an order of magnitude more complex? Where are all the 10x teams?
Software development does not yet feel an order of magnitude more efficient.

## English as primary artifact for system description

As an industry we have not yet found a way to lift english to the primary artifact for system description. We still read code to understand systems and direct changes. Some even still write code.

Recently, Wei Zhang and Jessie Jie Xia tried to propose a way out of this with Structured-Prompt-Driven Development. [1](https://martinfowler.com/articles/structured-prompt-driven/). But it is not good enough.
Structured prompts, as imperative changes to the system become a first level artifact. But they are imperative, and thus have one main disadvantage:
Prompts cannot be inspected in isolation to gain sufficient understanding of the system (prompts before and after might have changed aspects).

The future needs to be strictly better than the past. In every way.
We need ways to share code, to build common abstractions, we will want things like frameworks and libraries to work, we will want to read something somewhere, go ahh! and then be able to more or less copy-paste it into our system. We need something composable.

## Making it declarative
Already hinted at it in the previous paragraph. The history of makeing things declarative is vast. I won't bore you here with it. We will take Kubernetes as example.

Before Kubernetes we had to run ansible scripts, which is just a collection of manual steps we took before that.
With Kubernetes we can now describe desired system state, and then reconciler does the rest.
(If you do not have an intuition about the kubernetes reconciler, I urge you to look into it. Its a powerful oncept.)

On that basis (making infrastructure declarative) a super powerful ecosystem has evolved. You can now download an just apply the encapsoled complexity of running a kafka with a helm chart. You can create your own custom resources and your own operators, manage dns entries, secrets, probably some other weird things we don't want to know about with this concept.

The declarativity of Kubernetes allows these ecosystems to exist, it allows sharing, abstraction and managing complexity.
You need to learn new words to create with it, and some of them ARE confusing at first, but nevertheless, it is a super powerful concept. 

We need something like that for code. And now, with LLMs allowing us to fly high, we can have it.

## Language Native System Description

Let's copy the reconcilation loop and assume for now, that agents are able to implement it.
That means, we have two artefacts in our repository: 

A description of the system (in english) and its implementation (in code).
The agent reconciliation loop makes sure they are in sync.

I want to make a concrete example:

```
kind: Behavior
title: Playing field wraps at the edges
story: When the snake moves past an edge of the playing field, it reappears on the opposite edge.
```

This specifies, that when we say "snake" we mean one where the playing field wraps.
To be honest, this is probably more verbose than it would need to be.
When we give this to the agent it should understand the requirement, look up the correct part of the code, create a test for it, implement the change, update the system description to:

```
kind: Behavior
title: Playing field wraps at the edges
story: When the snake moves past an edge of the playing field, it reappears on the opposite edge. Going off the top reappears at the bottom, off the bottom reappears at the top, and the same for left and right. The snake never dies from leaving the field; only self-collision ends the round.

status:
    implementation:
        status: implemented
        files:
            - src/game.go
    evidence:
        tests:
            - src/game_test.go::TestStepWrapsAroundEdges
```

## Iterating on the system description

Now we need an iterative way to change the system description.
Let's add another loop. 