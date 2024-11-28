## What is Learning Nugget?

Learning Nugget is a methodology of learning (and potential platform) I came up with for learning computer science knowledge that makes use of a parallel programming concept called [MapReduce](https://en.wikipedia.org/wiki/MapReduce). It can be extended to be its own platform in the future.

## How does it work?

1) Keep a backlog of things to learn 
2) Distribute the learning goals to people on the team
3) Each team member
    - learns their material
    - optional: creates personal notes based on their learning
    - optional: creates concise notes of their learning and shares it with the team or simply says: `"This is a great explanation of X: <link>"`
4) Each team member
    - Reads the notes they are interested in
    - Asks the "experts" questions related to what they learned

## Some Problems This Technique Addresses

1) "I took a systems design course, but there are definitely things I'm missing"
2) "I spent 4 hours on a course and learned one page of new knowledge."
3) "I spent 10 days on a side project and the key things learned could've simply been summed up in a 1-hour talk. The rest was pretty straight-forward."
4) "I'd like to learn something new and useful, but I don't know where to go."
5) "I read this article, but its topic probably won't come up again in my career. How do I know an article is a 'must-read' before reading?"
6) "I did a side project, but I'm not sure if it uses enough best practices. Where would I even find these best practices?"

These problems get addressed by having multiple people in the group. If the group has 10 people, by distributing tasks, one person gets 10x the exposure to content that potentially contains new knowledge. Furthermore, the notes can be tagged as say "must-read for CSS", so you make sure you get the knowledge you want. As another point, if someone spends more time learning something than it takes to read the finalized notes of the material, only 1 person needs to go through that struggle, and the other 9 people can learn the "faster way" using the notes.

## Why Should this System Exist?

1) **Bridge the learning gap between being junior/intermediate and being an expert**: Suppose you were given the task of building the Spotify code base from scratch yourself. Would you be able to do it while following best practices?
2) **Discover new (and useful) knowledge easier**: "Juniors don't know what they don't know"
3) **Learn things you wouldn't have otherwise learned unless you were working with technology X for a company**: For example, how to properly test frontend code
4) **Learn things guaranteed to be new for you**
5) **Faster learning**: ... by making use of a distributed systems concept (MapReduce).

## How Would this be Implemented?

### Implementation 1) Discord with Github wikis

- Discord would be used for co-ordination
- Each team member would have their own space on github for their notes
- A single github wiki would be for notes shared (every month?) with the team
    - Put your notes in the github wiki under the appropriate section (e.g. backend, JavaScript, etc)
    - Post a link in the "Notes" page so people can refresh (once per week?) and check for new articles

### Implementation 2) New Website/Platform

This idea can be generalized into a project I've had in mind. Essentially, you can do the following.

1) **Add "learning nuggets"**: learning nuggets are basically (usually small) pieces of information such as binary search, pros/cons of microservices, etc. When adding notes to the platform, they should be hierarchical in nature and structured.
    - one key aspect of these nuggets is tags (e.g. CSS, must-know, design pattern, etc)
        - helps with recommendation and filtering
2) **Browse "learning nuggets"**
3) **Learning "Vault"**: Users can mark material as the following.
    - read and mastered (your "vault" of information you shouldn't need to study anymore)
    - read, but not mastered
    - to learn
    - interested
    - uninterested
4) **Have a "feed" of learning material**: Instead of doomscrolling, you can go through this feed, learn new and useful things personalized to you, and be productive.
5) **Test Yourself**: Users can test themselves based on what knowledge they've read, but not mastered
6) **Add comments and ask questions?**

