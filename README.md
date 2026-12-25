Using AI to Assess the Impact of News on Financial Markets
With the amount of news published every day, it can be difficult to keep track of all the developments that could potentially affect financial markets. Often, a single news article may not provide enough information to understand the significance of an event. A series of developments reported over a period of time, however, may tell a much bigger story.

I would like to develop a prototype that brings together related news articles, identifies the sectors that are likely to be affected and alerts the relevant research analysts or portfolio managers.

I would start by building a pipeline that continuously collects news articles from multiple sources through RSS feeds, APIs or MCP servers. As a first step, I would introduce a lightweight classifier to filter out articles that are unlikely to have any financial implications. This would also help reduce the number of articles that need to be processed by an LLM.

For the remaining articles, I would generate embeddings and store them in a vector database along with the article content, source and publication date. Whenever a new article is received, I would perform a semantic search to retrieve previously published articles related to the same event.

I would then develop an AI agent that reads the new article alongside the retrieved articles to understand how the event has unfolded over time. The agent would identify what has changed, whether the latest development is significant and which sectors could be directly or indirectly affected.

For instance, news about rising geopolitical tensions may initially have limited implications for certain sectors. However, subsequent reports of disruptions to oil supplies could indicate a potential increase in operating costs for airlines and logistics companies. Connecting these developments could help analysts identify risks earlier.

Based on its assessment, the agent would classify the potential impact on each sector as positive, negative or neutral and assign an impact rating. Significant developments would be communicated to the relevant teams along with a brief explanation and links to the supporting articles.

Through this prototype, I would particularly like to test whether providing an LLM with related historical news improves its assessment compared with analysing individual articles in isolation.