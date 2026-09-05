Welcome to the agent-memory wiki!


CÀI ĐẶT – CỰC NHANH
Python SDK:
pip install neo4j-agent-memory
# Thêm provider tùy chọn
pip install neo4j-agent-memory[openai] # OpenAI
pip install neo4j-agent-memory[anthropic] # Anthropic
pip install neo4j-agent-memory[langchain] # LangChain
pip install neo4j-agent-memory[mcp] # MCP server
pip install neo4j-agent-memory[all] # Tất cả trừ ML nặng
pip install neo4j-agent-memory[full] # Tất cả bao gồm spaCy, GLiNER
TypeScript SDK:
npm install @neo4j-labs/agent-memory
MCP Server – không cần cài đặt:
# Chạy trực tiếp với uvx
uvx "neo4j-agent-memory[mcp]" mcp serve --password <your-password>
# Với Claude Code
claude mcp add neo4j-agent-memory -- \
uvx "neo4j-agent-memory[mcp]" mcp serve --password <your-password>
Full-stack scaffold:
uvx create-context-graph
Trả lời

AGENT-MEMORY: HỆ THỐNG BỘ NHỚ GRAPH-NATIVE CHO AI AGENTS – 3 TẦNG BỘ NHỚ (SHORT-TERM, LONG-TERM, REASONING), GRAPH KNOWLEDGE VỚI POLE+O, TÍCH HỢP LANGCHAIN, CREWAI, GOOGLE ADK + HƠN 8 FRAMEWORKS, MCP SERVER VỚI 16 TOOLS, HỖ TRỢ HOSTED NAMS HOẶC SELF-HOSTED NEO4J!
Neo4j Agent Memory là hệ thống bộ nhớ graph-native mã nguồn mở của Neo4j Labs, giúp AI Agent ghi nhớ và sử dụng lại thông tin từ các cuộc trò chuyện trước. Thay vì chỉ lưu embedding như vector database, hệ thống xây dựng knowledge graph để lưu thực thể, mối quan hệ, sở thích và ngữ cảnh, đồng thời hỗ trợ chia sẻ bộ nhớ giữa nhiều agent, giúp agent nhớ lâu và hiểu bối cảnh tốt hơn.
1️⃣ AGENT-MEMORY LÀ GÌ?
Agent Memory là một hệ thống bộ nhớ graph-native cho AI agents, cho phép lưu trữ cuộc trò chuyện, xây dựng knowledge graphs và để agent học hỏi từ chính quá trình suy luận của mình – tất cả được hỗ trợ bởi Neo4j. Nó hoạt động như một “bộ não” dài hạn cho agent của bạn.
Dự án được phát triển bởi Neo4j Labs và cung cấp SDK cho cả Python và TypeScript với cùng một mô hình bộ nhớ, cho phép các agent viết bằng hai ngôn ngữ khác nhau đọc và ghi vào cùng một bộ nhớ dùng chung.
2️⃣ TÍNH NĂNG NỔI BẬT
1. BA TẦNG BỘ NHỚ – GHI NHỚ MỌI THỨ
Agent Memory chia bộ nhớ thành 3 tầng riêng biệt:
- Short-Term Memory: Lưu trữ cuộc trò chuyện và tin nhắn theo từng phiên (per-session history). Hỗ trợ tìm kiếm vector + text.
- Long-Term Memory: Xây dựng knowledge graph về entities, preferences và facts. Sử dụng mô hình POLE+O (Person, Organization, Location, Event, + Other) để tổ chức dữ liệu. Tự động phân giải và deduplicate entities.
- Reasoning Memory: Lưu trữ reasoning traces và tool usage – giúp agent học hỏi từ những quyết định trong quá khứ.
2. TRÍCH XUẤT THỰC THỂ ĐA GIAI ĐOẠN
Agent Memory tự động trích xuất entities từ cuộc trò chuyện qua nhiều phương thức: spaCy, GLiNER, LLM và trích xuất relationship với GLiREL. Có thể làm giàu dữ liệu với Wikipedia hoặc Diffbot.
3. TÍCH HỢP VỚI 8+ FRAMEWORK PHỔ BIẾN
Agent Memory cung cấp integrations chính thức cho các framework agent hàng đầu:
- LangChain
- Pydantic AI
- Google ADK
- Strands (AWS)
- CrewAI
- LlamaIndex
- OpenAI Agents
- Microsoft Agent
4. MCP SERVER VỚI 16 TOOLS
Agent Memory đi kèm với MCP Server (Model Context Protocol) – cho phép bất kỳ AI assistant nào (Claude Desktop, Claude Code, Cursor, VS Code Copilot) truy cập vào bộ nhớ graph-backed.
- Profile core: 6 tools thiết yếu (search, get_context, store_message, add_entity, add_preference, add_fact)
- Profile extended (default): 16 tools đầy đủ: conversation history, entity details, graph export, relationship creation, reasoning traces, observations, read-only Cypher
5. LINH HOẠT DEPLOYMENT – HOSTED HOẶC SELF-HOSTED
Agent Memory hỗ trợ cả hai cách triển khai:
- Hosted NAMS (Zero infrastructure): Đăng ký tại [memory.neo4jlabs.com](https://l.facebook.com/l.php?u=http%3A%2F%2Fmemory.neo4jlabs.com%2F%3Ffbclid%3DIwcGRvZgFleHRuA2FlbQIxMABicmlkETFQbEZWNGh2d1dVZHUyenYyc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHhx4pnp8SXAwW-Sfcg_QO7flil5Qj0QzjFA2Ddj4pIDMVI_uyplM8DGYnqme_aem_5MFtnLAsw4FQD6L8-_KYxw&h=AUDTp1X2OpJzeCqFgW8VzwI19vhugvmLdwyGlLu5GWyhug6JM0Qqh8iImlZ9-AjvDNLOsOPYET5dLsMfUOVltbEREkWvv82tl6_4nTJcFQleOJ9Dlz7_Hyqy7BKF1qlKrkvZj8RVkz757vMG7xbD_aKZ26YmJ_wL&__tn__=-UK-R&c[0]=AUBvTXMZ9koBQ3aygtUHxqxmbUVUdmVDCpjgpci3OlD7f3SACOJLV9i-qqyOLD6d0Pauyx4JlwT09mj0VY-yKaRsHEliRl4GwEjOOindJ9yk-eoe6goGWmf73TXL0wndKiO-A37wsYCZfJbleKV9thU63HjXVtjEqSw0vSskT8t69vtgyDFc4o9OH7CNPeOVvssl0KC37q9Xfndu7Yzz27IErk14tw), set một API key là dùng ngay – không cần quản lý database.
- Self-hosted Neo4j (bolt): Chạy trên Neo4j Desktop, Docker hoặc Aura – unlock các tính năng bolt-only: write-Cypher, geospatial queries, adopt_existing_graph và air-gapped operation.
6. PRODUCTION-READY FEATURES
- Adopt existing graph: Tích hợp với graph Neo4j đã có sẵn trong production
- Multi-tenant scoping: Hỗ trợ user_identifier để phân tách dữ liệu theo tenant
- Buffered writes: Ghi không đồng bộ, agent responses không bị chặn bởi Neo4j round-trips
- Consolidation primitives: Deduplicate entities và audit trail
- Eval harness: Chạy test suite để đánh giá chất lượng memory
7. BYOM – BRING YOUR OWN MODEL
Hỗ trợ native adapters cho OpenAI, Anthropic, AWS Bedrock, Vertex AI, sentence-transformers. LiteLLM universal fallback cover 100+ providers (Cohere, Voyage, Groq, Together, Mistral, Ollama, ...).
8. FULL-STACK SCAFFOLD VỚI CREATE-CONTEXT-GRAPH
Một câu lệnh duy nhất: uvx create-context-graph – tạo ra một full-stack app hoàn chỉnh với FastAPI backend, Next.js frontend, Neo4j knowledge graph và neo4j-agent-memory pre-configured.
3️⃣ CÀI ĐẶT – CỰC NHANH
HƯỚNG DẪN DƯỚI COMMENT
4️⃣ AI NÊN DÙNG?
- AI/ML Engineer: Xây dựng agents có bộ nhớ dài hạn, không quên context giữa các phiên
- Software Developer: Tích hợp persistent memory cho AI agents trong ứng dụng của mình
- DevOps / MLOps: Triển khai multi-agent systems với shared memory graph
- Product Owner: Xây dựng ứng dụng AI cá nhân hóa, nhớ sở thích và lịch sử người dùng
- Researcher: Thử nghiệm các memory architectures cho AI agents
- Bất kỳ ai dùng Claude Desktop / Cursor: Muốn AI assistant có bộ nhớ lâu dài qua MCP Server
II. TÓM LẠI
Neo4j Agent Memory là hệ thống bộ nhớ graph-native cho AI agents, giải quyết triệt để vấn đề “agents hay quên” bằng cách xây dựng knowledge graph từ cuộc trò chuyện, sở thích và reasoning traces của agent.
[#AIAgents](https://www.facebook.com/hashtag/aiagents?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#AgentMemory](https://www.facebook.com/hashtag/agentmemory?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#Neo4j](https://www.facebook.com/hashtag/neo4j?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#KnowledgeGraph](https://www.facebook.com/hashtag/knowledgegraph?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#AgenticAI](https://www.facebook.com/hashtag/agenticai?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#MCP](https://www.facebook.com/hashtag/mcp?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#LLMOps](https://www.facebook.com/hashtag/llmops?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) [#AIEngineering](https://www.facebook.com/hashtag/aiengineering?__cft__[0]=AZiQTOsoCwi2nL-BPlVMmgq9gV0JKtutQfhRVVqa0sPAxeqEhLUqNyOIplL_VVjnbl7-gaC93nPcj0my5D_tAj38_CzzQvy-I8Iv_8BxSwQW4CUy1sP6W7S-phdsW4oVRS8mgclAhxXJBvcdaZqbsA0omx4rVZfZsra7up2sWOnt0e9pMHOSnonFR7gnDLA&__tn__=*NK-R) Ẩn bớt
