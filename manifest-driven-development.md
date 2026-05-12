# Manifest-Driven Development

> tldr: describe desired system behavior declaratively in a manifest, throw an agent-powered k8s-style reconciliation loop on it, be precise where needed but coarse by default resulting in shareable and composable language-based artifacts.


## Motivation

Quite a while ago, agents implementing software systems became good. [1][2] (Karparthy, Cursor)
Still, when we create and change software-systems we have to sometimes reason about or look at code.

Code is inefficient in encoding desired system behavior. Our shared experiences encode and compress some system behavior in very few bytes. 

//Hint to the LLM: here, add html hints that show how many bytes the words of the concepts have.

We all know what a `email-password based authentication` looks like. What `sorting` means. What `snake` is. What a `checkout button` does.
LLMs know it too. So it should be possible to use that shared understanding of the world to more efficiently encode systems.

A few weeks ago, Structured-Prompt-Driven Development (SPDD) was proposed as a possible solution to that problem.
But it is not good enough. It treats prompts as imperative changes to the software systems, and, as our industry learned time and time again:

Definitions using list of imperative changes are bad.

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

In all three cases, I can either manually edit the manifest or do it with the help of an agent, update the status and run the reconciliation.
 
## Declaration Allows Composition Allows Complexity
Now we have composable, shareable and individually valid descriptions of software behavior.
Using language instead of code, we can aim for a 10x compression factor for simple usescases.

But, we can also choose to be very precise if we need to be. We can give the agents constraints, we can provide them with implementations of algorithms, we can even tell them what programming language to use, can tell them what color the button should have.

But we don't have to. And in most cases, for most software, it does not matter.


## Example

Manifest:
```Manifest
    in a html page embeddable snake game that can be played on mobile and the browser
```

running the reconciliation loop leads to:
--->

``` manifest
status:
    implementation:
        status: implemented

```
Implementation:
``` 
    rendered snake game
```

-> I want it to be more shiny, to have obstacles and fruit and for the speed to increase with the length of the snake

resulting in
Manifest:
```

```
reconciled to ->
```

```

``` 
rendered
```

## Implementation
manifest-driven-development is implemented as a claude, cursor and codex plugin [here]().

