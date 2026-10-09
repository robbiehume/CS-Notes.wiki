## Overview

## General Notes
- Need to have good restraints, testing, verification 
  - Manual QA
  - Tests: unit tests, integration tests, architecture tests
  - Mutation testing 
  - Skills to tell agent how to test/verify code it produces
  - Can build custom debuggers, add harnesses to ensure whatever code is produced works correctly
  - Can make/use tools to help validate the functionality of the app/code
  -  

## Claude Code
### Workflow
1. Plan mode (shift-tab)
  * It will just think through things instead of generate / modify code
2. Use a CLAUDE.md file
  * The brain / memory for your project; similar to cursor rules
  * `/init` will auto generate it for you
3. Use git as a checkpoint system 
  * Claude code doesn't have good rollback feature like Cursor
  * When happy with changes, make a commit
4. Use screenshots / folders
  * Can drag in images or folders
5. Can use web search for having Claude read documentation or look something up 
6. Use subagents
  * Claude has ability to spin up subagents, which are instances of Claude code with their own context that will go off in parallel 
  * Useful for long / large tasks
7. When it's done, ask it to double check its work and/or find any edge cases
  * Also make sure you review its work 


## Uncle Bob on Software Fundamentals in the Age of AI ([link](https://www.youtube.com/watch?v=zcLPGC-tvgk))
- His approach is to start pulling himself a bit away from the code and full human review, to construct scaffolding around the code so that you don’t have to interact with it much yourself and the agent is constrained enough so that it doesn't make a mistake 
- You can try to stuff everything in a CLAUDE.md, but that can get long and they can just treat them as "guidelines" and not actually follow them 
- There's a "lost in the middle" phenomenon where the stuff at the very beginning and end of the conversation have more prominence than the stuff in the middle and can get forgotten 
- The key with agents is to trim that initial prompt down to the absolute minimum where you can get as much of it as possible into it's a priority and then do deterministic tools after the fact. 
- 





