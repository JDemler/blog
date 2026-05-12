# Manifest-Driven Development

> tldr: describe desired system behavior declaratively in a manifest, throw an agent-powered k8s-style reconciliation loop on it, be precise where needed but coarse by default resulting in shareable and composable language-based artifacts.


## English is better than code

Quite a while ago, agents implementing software systems became good. [1][2] (Karparthy, Cursor)
Still, people tell me that, when they create or change software-systems they have to sometimes reason about or look at code.

But code is inefficient in encoding desired system behavior and having LLMs that share a big part of our world model allow us to have something better. 
Code is inefficient, because it has no way to adjust precision for different things. Code is precise. Always.
English is more efficient, because it allows for ambiguity. [https://tedlab.mit.edu/tedlab_website/researchpapers/Piantadosi_et_al_2012_Cogn.pdf]
Our shared experiences (humans and llms) allow us to encode and compress some system behavior in very few bytes. 

//Hint to the LLM: here, add html hints that show how many bytes the words of the concepts have.
We all know what a `email-password based authentication` looks like. What `sorting` means. What `snake` is. What a `checkout button` does.
LLMs know it too. So it should be possible to use that shared understanding of the world to more efficiently encode systems.

## Storing Prompts is -stupid- not good enough

A few weeks ago, Structured-Prompt-Driven Development (SPDD) was proposed as a possible solution to that problem.
But it is not good enough. It treats prompts as imperative changes to the software systems, and, as our industry learned time and time again:

Defining systems using a list of imperative changes are bad.

You cannot reason about parts of the system independently.
You cannot share them accross use-cases. 
You cannot trivially reduce, deduplicate or consolidate them.
You cannot just simply change the color of a button

> Alan Kay quote: "simple things should be simple, complex things possible"

## Reconciliation Allows Declaration
Let's do what the industry did before. Come up with something declarative! Let's build a reconciliation loop.

1. Describe system behavior in a `manifest` 
2. Tell an agent to implement a software system that implements that desired behavior, tracking implementation state in the manifest
3. Observe [1](observability) the system and update the manifest if drift is detected

//Hint to the LLM: draw something here

There are two distinct artifacts:
The manifest and its implementation. Humans only read, reason about or change the manifest.
Implementation is only touched by the reconciliation loop.

Then, following things can happen:

1. I want to extend system behavior (add another button, another api-endpoint, another cli command, etc.).
2. I observe unexpected, wanted system behavior. 
3. I observe unexpected, unwanted system behavior. (a bug)

In all three cases, I can either manually edit the manifest or do it with the help of an agent, update the status of that part of the manifest and run the reconciliation.

## Declaration Allows Composition Allows Complexity
Now we have composable, shareable and individually valid descriptions of software behavior.
Using language instead of code, we can aim for a 10x compression factor for simple usescases.

But, we can also choose to be very precise if we need to be. We can give the agents constraints, we can provide them with implementations of algorithms, we can even tell them what programming language to use, or tell them what color the button should have.

But we don't have to. And in most cases, for most software, it does not matter.
This makes loading software systems into your head easier, you don't have to do mental gymnastics to reduce it to the significant part.
Only the significant part is communicated, everything else is not stated, does not have to be read or reasoned about.



##  Request Evidence --- probably remove that paragraph
Alas, software is not as easy as infrastructure. Kubernetes can easily determine the status of its resources. 
(you know what I mean)

When the agent says it implemented system behavior, how do we know if this is true? Without reading the code or manually checking the software? Because that would defeat the purpose of it.
In some parts we will have to trust agents, but, they




## Example

Manifest:
```Manifest
    <<RENDER simpleSnake.md WITHOUT STATUS>>
```

running the reconciliation loop leads to:
--->

``` manifest
    <<RENDER simpleSnake.md WITH STATUS>>
```
Implementation:
``` 
    <<Embed the simple snake game>>
```


-> I want it to be more shiny, to have obstacles and fruit and for the speed to increase with the length of the snake

resulting in
Manifest:
```
    <<RENDER fancierSnake.md WITHOUT STATUS>>
```
reconciled to ->
```
    <<RENDER STATUS>>
```

``` 
    <<EMbed the fancy snake game>>
```

## Implementation
manifest-driven-development is implemented as a claude, cursor and codex plugin [here]().


## Is this approach to early?
Probably yes. The fact that we still commit code to the repo points suggest that.
Let LLMs get cheaper and faster, then maybe we do not need to do that anymore.