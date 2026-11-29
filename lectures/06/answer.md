# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — glossary_search_glossary

- STEP 2 [tool call] — glossary_search_glossary({'query': '3 levels'}) 

- STEP 3 [tool call] — fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 [tool call] — aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})

- Observations and questions — An agent should only have the tools it actually needs. Sometimes one tool is enough, but maybe other tasks may benefit from multiple smaller tools. I'm curious, when is it better to separate tasks into multiple tools rather than combine them into one?

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted (Basic / Implementation / Advanced) — Basic

- What you did — Published get_lecture_summary on the glossary MCP server by adding server.tool()(tools.get_lecture_summary) in app/mcp_server.py.
- Results —  Successfully exposed glossary_get_lecture_summary. The agent listed the new tool and called it when asked, "What do we learn in Lecture 2?"

- Observations and questions — : I learned that an MCP server only needs to expose the tools that an agent needs to access, rather than every internal tool in the application. Does this mean internal tools that don't need to be accessed by external agents can remain outside MCP and be called directly within the application?

Verified from ChatGPT: Internal functions can still be called directly by your application without going through MCP. MCP is useful when you want to make specific capabilities accessible to an MCP client or agent, not as a requirement for every function.

AI Assistance: I used ChatGPT to support my learning process, clarify parts of the learning materials, and refine the wording of this assignment. I verified the exercise results and answers myself. I also used ChatGPT to understand the distinction between MCP-exposed tools and internal functions that can be called directly within an application.
