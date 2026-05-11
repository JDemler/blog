# English as the primary medium to understand, modify and share software systems

tldr:
With agents becoming more powerful, we might soon be able to switch from code to english.
(SPDD)[https://martinfowler.com/articles/structured-prompt-driven/] describes one possible approach. But it is not good enough.
It describes saving the imperative changes to a system. 
This means I have to understand prompts before and after, I cannot understand a prompt in isolation.
What we need is a way to

- be able to explore parts of the system without needing to understand unrelated parts
- an ability to share learnings from one system to another (think frameworks, libraries)
- being able to collaborate, reason about and argue
- simple things should be simple, complex things should be possible [1](https://www.goodreads.com/quotes/8636264-simple-things-should-be-simple-complex-things-should-be-possible)
- I want to be vague or precise

Borrowing from kubernetes and functional programming: we need a declarative way to specify the software system in english. 
And that needs a reconciliation loop.

## What problem are we solving?
Software systems are huge complex things. When thrown into one, you first have to learn how to swim again. 
As an industry we tried to improve the situation (shared design and architectural patterns) 

## What things do I care about in a software system?
We all know the endless bikeshedding discussions. MySQL vs Postgres, Rust vs Go, React vs Vue, your favourite thing which is clearly better than their favourite thing. Lines should be 80 characters long, functions should not be longer then a screen, etc, etc, etc.
You should not care about this.

But when writing code you necessarily have to spend alot of time about things that do not really matter. They are intuitively obvious () or in some 

The only relevant aspect of software systems is observable behaviour!


## Where are we "now"?
"now" intentionally being in apostrhophes here. Don't know what you are doing, I probably missed something.

On an abstract level, changing a software system now happens by communicating a desired change to the LLM, the LLM understanding the current state, diffing it to your desired state and then implementing that diff. (There might be some reviewing, planning, asking, but thats just you.)

We then either throw the prompt away or store it somewhere for historical reasons. But the main problem is, that if you do not go back to the code, there is an undetectable drift. Your understanding of the system and the system implementation diverges. As there is no middle layer, the only possible way to reduce that drift is to read the code. Which does not get us anywhere...


## Learning from the past
As an industry we have time and time again learned that in complex systems with many moving parts and many helping hands, declarative (what I want the system to look like) beats imperative (how to get to a desired system state).
Kubernetes is a good recent example some people might be familiar with and I want to use this as a primary image for this idea.


## Proposing Language Native Software Systems
### Modules
The intent corpus. A (hierarchical) set of intents



## Where does the complexity go?
Complexity cannot be reduced and thus must be moved somewhere. In the case of kubernetes it goes in the reconciliation loop.
In case of english as first level artifact it is moved to the LLMs weights.


## If we describe the system in english it won't be shorter than writing code
Humans and LLMs share alot of context. Both understand what a snake game constitutes, both understand what a dashboard is, what the SOLID principles are and at least one of them how to implement quicksort.
The level of abstraction we will think about and change the system will rise significantly because we have common building blocks and concepts with the LLM.



## English is ambiguous

That is exactly what we want. Ambiguity allows us to define systems one level of abstraction higher.
