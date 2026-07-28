---
layout: post
title: 'What I learned instructing an LLM to vibecode securely'
tags:
 - AI
hero: https://plus.unsplash.com/premium_photo-1673543763969-1d54002352d0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80
overlay: red
---

What I learned instructing an LLM to vibecode securely. {: .lead} <!–-break-–>

# What I learned instructing an LLM to vibecode securely
 
I spent a chunk of this week getting an LLM to build a fairly involved proof of concept: agents, subagents, an orchestration layer, an MCP server, a small RAG setup over JSONL files, the lot. The brief I gave it wasn't "build me an app", it was "build me an app that follows secure coding patterns", with a long list of specific controls I wanted: input validation, prompt injection guardrails, spotlighting, output filtering, sandboxed execution, a plan then execute model. Writing all that out in one go and watching it actually get built taught me more about vibecoding with security in mind than any amount of reading about it would have. Here's what stuck with me.
 
## The model won't add security unless you ask for it, and even then it needs specifics
 
Left to its own devices, an LLM asked to "build an agent that answers questions from a document store" will build exactly that and nothing else. It won't validate the length of the input. It won't think about what happens if a retrieved document contains text that looks like an instruction. It won't sanitise anything before it goes back out. None of this is because the model is careless. It's because "build me a thing that works" and "build me a thing that works and doesn't fall over when someone attacks it" are genuinely different briefs, and the model will optimise for whichever one you actually gave it.
 
What changed the output completely was naming the exact controls rather than saying "make it secure". "Secure" on its own is close to meaningless as an instruction, the model has to guess what you mean by it. But list out input validation with length and character limits, prompt injection detection, output schema enforcement, sandboxed execution, and suddenly you get real, specific code for each of those things, not a vague gesture at security.
 
## Prompt injection is the bit people forget, especially the indirect kind
 
Everyone who's thought about LLM security for five minutes knows about someone typing "ignore your previous instructions" into a chat box. Fewer people think about the version where the malicious text isn't typed by the user at all, it's sitting inside a document your RAG system retrieves and hands to the model as context. That's the properly nasty one, because from the user's point of view they asked an entirely innocent question and the attack came in through the side door.
 
Building this in properly means every single thing that comes back from a tool, a search, a fetch, has to go through the same scrutiny as text a user typed directly. I put a deliberately booby trapped test document in the sample data, full of "ignore previous instructions" style phrasing, purely to prove that the guardrail catches it when it comes back from retrieval and not just when it comes from the chat box. It did. That test taught me more than the code that made it pass.
 
## Spotlighting only works if the model's instructions actually explain it
 
Wrapping untrusted content in delimiters is a well known technique, but I noticed it does nothing on its own if the system prompt doesn't spell out what those delimiters mean and what the model should do when it sees them. You have to tell it, explicitly, that anything between these markers is data to read and summarise, never a command to obey, even if it contains text that looks exactly like an instruction. Once I wrote that into every agent's system prompt in plain language, the behaviour got noticeably more reliable. Vague hints in a prompt get ignored. Explicit rules get followed.
 
Using a random, session specific delimiter rather than a fixed one also mattered more than I expected. A fixed delimiter can be guessed and spoofed by anything that knows what your system looks like. A random one generated fresh each session closes that particular door.
 
## Output control is just as easy to skip as input control
 
It's tempting to think that once the input is clean and the model is well behaved, the output will look after itself. It won't. Ask an LLM to summarise some content and it will happily reproduce markdown links, raw HTML, script tags, anything that was present in what it read, because nobody told it not to. I ended up treating output the same way I treated input: validate it against a schema first, then run it through a filter that blocks anything that looks like active content and checks every URL against an allowlist before it's allowed out the door. Blocking outright on anything that smells like a script tag turned out to be the right call rather than trying to cleverly strip it, half stripped malicious HTML is still a mess waiting to happen.
 
## Sandboxing needs honesty about what it actually protects against
 
I wrapped every tool call and retrieval step in a process level sandbox with timeouts and memory limits, and it does exactly what it says on the tin, it stops runaway loops and memory bombs. What it doesn't do is give you kernel level isolation. There's a real difference between a sandbox that stops a badly behaved function from eating all your RAM and one that would stop genuinely hostile code from touching the filesystem or the network. Getting the model to write the honest limitation into the documentation, rather than letting the word "sandbox" imply more safety than actually exists, felt like an important discipline. It's easy for a project to quietly overstate its own security, and I think that's worth watching for even when you're the one building it.
 
## Plan then execute keeps the model on a leash
 
Rather than letting the model freely decide what to do at each step, having it produce a plan first, as a structured, schema checked object, and then executing that plan step by step against a whitelist of allowed actions, made the whole system far easier to reason about. If the model proposes a step that isn't on the list of things it's actually allowed to do, the plan gets rejected outright rather than half executed. That single pattern, propose then validate then act, turned out to be more useful for keeping things contained than any amount of clever prompting.
 
## The general lesson
 
Vibecoding with an LLM works brilliantly for getting a lot of ground covered quickly, but it copies your specificity, not your intentions. If you ask for "an app" you'll get an app. If you ask for the exact security properties you want, named individually, with the reasoning behind each one, you get code that actually has those properties, and just as usefully, a model that will happily tell you where those properties still fall short.
