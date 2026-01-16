# Reverse Engineering Project 2025

_Turning "WTF?" into "I see what you're doing"_

## Heritage Foundation's Project 2025

The 920-page [Project 2025 document](./2025_MandateForLeadership_FULL.pdf) by the [Heritage Foundation](./history/heritage_foundation_project2025.md) is remarkable. It's a masterclass in political messaging. It lays out the Heritage Foundation's strategy for taking control of the United States government and society using a series of political maneuvers and policy enactments.

Usually, political strategies like this are kept secret. At the time it was published, though, several other groups were competing for influence over the Republic Party and its presidential candidate, Donald Trump. They needed to gather and consolidate support.

This was tricky. Their ultimate aims are offensive to the majority of Americans. Fortunately, the Heritage Foundation has experimented with crafting their messaging over decades, finding ways to appeal to a variety of communities and unite them under a single umbrella. They have been wildly successful, primarily by picking and choosing which parts of their ideology to highlight for different audiences, downplaying or outright hiding the more extreme elements.

Yet here, in this Project 2025 document, they have laid it all out in one place. In an attempt to bring their policy objectives together in a single document, they also give a rare glimpse at their full ideology and objectives, hidden in plain sight under layers of expertly-crafted messaging.

## Reverse Engineering Project 2025

Reverse-engineering is the process of taking something apart to understand how it works.

This project was driven by a single question: "Can we reverse engineer the ideology of the Heritage Foundation from Project 2025 and does that help us explain the what the hell is going on today in the United States?"

_Spoiler alert: It's Christian Nationalism. Even though Donald Trump disavowed Project 2025 (claiming to not know what it was during his 2024 campaign), his administration is clearly implementing its policies now._

## Methodology

Large Language Models (LLMs), underlying AI services like ChatGPT and Claude Code, were developed from a branch of AI research named NLP (Natural Language Processing). They were initially designed to analyze and process human language. While their application is fraught with challenges (like hallucination, context-poisoning, bias, etc.) they are particularly well-suited for textual operations like summarization, extraction, and translation. These are just the things needed to reverse engineer a political ideology from an policy document. Essentially, what took Heritage Foundation decades of experimentation with messaging strategies with various communities, can now be made plane with simple prompting with non-biased LLMs (and yes, people are working diligently to make LLMs more biased in the future, but that's a topic for another day).

So the methodology of this project was straightforward and you can replicate it yourself:

1. Download [Project 2025](./2025_MandateForLeadership_FULL.pdf).
2. Optionally: Convert it to text using any PDF-to-text tool (some language models can process PDFs directly, but text is more reliable).
3. Attach the text to a a ChatGPT, Claude, or other LLM-backed chat assistant.
4. Ask it questions:
  - "Summarize the main policy goals of this document."
  - "What can we learn about the ideologies from these policies?"
  - "What are the underlying values and beliefs that inform these policies?"
  - "What is the ultimate aim of these policies?"
5. Iterate as needed. At various points of your exploration, you can save responses as new documents for further analysis. If you start a "project" on your chat platform of choice, you can keep all you documents and conversations together for easy reference.

## The Result

Here are the results of my early explorations:

### The Ideology

- [What's Happening](./ideology/what's-happening.md): A summary of the current political situation in the United States as it relates to Project 2025.
- [The Ideology of Project 2025](./ideology/the-ideology.md): An analysis of the underlying ideology of Project 2025, based on the policy goals and actions outlined in the document.
- [The Framework](./ideology/the-framework.md): A more academic breakdown of the ideological framework that drives the policy goals of Project 2025.

### Indoctrination

I was particularly interested in understanding how so many people could be convinced to support an ideology that is clearly harmful to them and their communities. The answer, as it turns out, is indoctrination. Christian Nationalism is a powerful tool for convincing people to accept and defend an ideology that ultimately seeks to subjugate them.

To demonstrate how this indoctrination works. I asked my chat assistant to help me create some good content for indoctrinating new members of my future political movement using the ideology reverse engineered above. If our reverse engineering worked well, and the ideology and the resulting strategy is accurate, we would expect the forward-engineering of indoctrination materials from it to result in materials that closely resemble those used by Christian Nationalists today. You be the judge!

- [The Initiates Manual](./indoctrination/the-initiates-manual.md): A guide for new members of the movement, outlining the beliefs, values, and practices they are expected to adopt.
- [The Initiate's Manual--Leader Companion](./indoctrination/the-initiates-manual-leader-companion.md): A companion guide for leaders within the movement, providing additional insights and strategies for guiding new members.

_Note: It took the individuals behind Heritage Foundation decades of experimentation to perfect their messaging and indoctrination strategies. We did it in a few hours. What does this mean for the future of political movements and ideologies?_

The language of Christian Nationalism can be intoxicating. It appeals to deep-seated emotions (belonging and fear primarily) and values (pride and purity mostly), making it a powerful tool for indoctrination. Even if you are fully aware of the manipulative nature of this language and are a supporter of civil rights and democratic values, you can get lost. If, after reading the above manuals, you are experiencing a bit of delirium, I have prepared some notes to bring you back to your senses (a type of epsom salt, if you will).

- [Notes from the opposition](./indoctrination/the-initiates-manual-opposition-notes.md): Observations and reflections from those who oppose the movement, highlighting the challenges and resistance faced by the movement.

How well has this all worked so far? Read this un-fact-checked but sniff-test-reasonable [analysis by ChatGPT](./ideology/cn-progress.md). Pretty far!

## Want to know more?

With the above as context, you can explore more about these ideologies and how they repeatedly appear in our societies. If you want to explore more of what I found (in the space of an afternoon):

- [Historical Sources](./history/README.md): A collection of historical case studies and theoretical frameworks related to the ideology of Project 2025.
