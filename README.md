# Jingwen Hu

I build AI agent products end to end: the agent, the tools it calls, the evals that keep it honest, and the web app around it.

For the past year I have been the sole engineer of **[Thinker](https://thinker.aristai.io)**, an AI teaching-agent platform at AristAI, and I led the company's AI eTextbook. Both are live and used in university courses.

**See it in 30 seconds:** [a live multi-agent debate](https://thinker.aristai.io/debate) · [a live panel of agents](https://thinker.aristai.io/panel)

## Where the code is

The products above are company code, so their repositories are private. To show how I work, I rebuild the same engineering patterns from scratch as small public projects, on public data, with no company code, prompts or data in them.

| What I built at work | See it live | Public code showing the same pattern |
|---|---|---|
| MCP server with OAuth, published as a ChatGPT and Claude plugin | [Thinker's OAuth metadata](https://thinker.aristai.io/.well-known/oauth-authorization-server) (PKCE, refresh tokens, revocation) | [library-mcp](https://github.com/Jingwen-lr/library-mcp): [`provider.ts`](https://github.com/Jingwen-lr/library-mcp/blob/main/src/oauth/provider.ts), [`oauth.test.ts`](https://github.com/Jingwen-lr/library-mcp/blob/main/tests/oauth.test.ts) |
| Hybrid retrieval (vector plus keyword, rank fusion) measured on a golden question set | Thinker answers cite the source they came from | [library-mcp](https://github.com/Jingwen-lr/library-mcp): [`retrieve.ts`](https://github.com/Jingwen-lr/library-mcp/blob/main/src/library/retrieve.ts), [eval results](https://github.com/Jingwen-lr/library-mcp/blob/main/evals/RESULTS.md) |
| Multi-agent conversations where an LLM director picks the next speaker | [Debate](https://thinker.aristai.io/debate) · [Panel](https://thinker.aristai.io/panel) | Private |
| Tool-calling assistant with a step cap and 12 tools | Inside Thinker (sign-in required) | Private |
| Long-term learner memory with evidence, and teacher review before AI behaviors go live | Inside the AI eTextbook (course access) | Private |
| Voice tutor over WebRTC in English, Spanish and Chinese | Inside the AI eTextbook (course access) | Private |
| Document accessibility remediation service on AWS | [PDF product page](https://aristai.io/product/a11ydoc) · [Web and LMS product page](https://aristai.io/product/a11yweb) | Private |

Rows marked Private are ones I am glad to walk through in an interview.

## Public projects

**[library-mcp](https://github.com/Jingwen-lr/library-mcp)** · TypeScript  
A remote MCP server that lets Claude or ChatGPT search a document library after the owner signs in and chooses what to share. OAuth 2.1 with consent, PKCE, scoped tokens, refresh-token rotation and revocation. Search is scored on 60 questions: hybrid retrieval finds the right passage in the top 5 for 76.7% of them, against 60.0% for keyword search alone, and a local gate fails if that number drops.

## Contact

[LinkedIn](https://linkedin.com/in/jingwen-hu-46100b321)
