---


---

<p><strong>All (**) are MUST HAVE</strong><br>
التفاصيل لكل حاجه ممكن تتعمل ازاي بالتفصيل موجودة في الفايل الاساسي ده بس مجرد تلخيص</p>
<h1 id="core-project-اساسي">** Core Project (اساسي)</h1>
<ul>
<li>real mvp solves real world problem</li>
<li>5 team members in 4 weeks timeline</li>
<li>supports <strong>BOTH</strong> arabic and english</li>
</ul>
<h2 id="tech-stack">** Tech Stack</h2>
<ul>
<li>Must be a full-stack</li>
<li>uploaded on git, and has its documentation</li>
<li>hosted on cloud (AWS, Azure…) and has CI/CD Pipeline</li>
</ul>
<h1 id="mandatory-genai-features-مطلوب-ايه-ك-ai">** Mandatory GenAI Features (مطلوب ايه ك ai)</h1>
<ul>
<li>A- Foundation Model:
<ul>
<li>integrate a primary llm(GPT,Gemini…) and a secondary model as your plan B, and describe why you choosed this model</li>
</ul>
</li>
<li>B- What the LLM do?:
<ul>
<li>Text generation and Structured output as JSON (for example), Manage good prompts, handle token usage and context</li>
</ul>
</li>
<li>C-  Advanced Features (Choose 2):
<ul>
<li>Funbtion calling, Streaming responses, batch processing, embeddings, find tuned models</li>
</ul>
</li>
</ul>
<h1 id="rag-implementation">** RAG IMPLEMENTATION</h1>
<p>WHAT IS RAG?<br>
<strong>RAG</strong>, or <strong>Retrieval-Augmented Generation</strong>, is a technique used to give LLMs (Large Language Models) access to specific, up-to-date, or private data that wasn’t included in their original training.</p>
<h3 id="how-it-works-the-3-step-loop">How It Works (The 3-Step Loop)</h3>
<ol>
<li>
<p><strong>Retrieval:</strong> When you ask a question, the system searches a specific database (like your company’s documents or a personal knowledge base) for relevant information.</p>
</li>
<li>
<p><strong>Augmentation:</strong> It takes the snippets it found and adds them to your original prompt, providing the AI with “context.”</p>
</li>
<li>
<p><strong>Generation:</strong> The AI reads the retrieved snippets and uses them to write a grounded, accurate response</p>
</li>
</ol>
<h2 id="rag-implementation-1">Rag Implementation</h2>
<ul>
<li>A- Document Processing Pipeline:
<ul>
<li>Supports multiple formats(pdf, docx, md, html…), OCR and text extraction</li>
</ul>
</li>
<li>B- Chunking Strategy (بتقسم التيكست لاجزاء اصغر علشان تعرف تتعامل معاها)</li>
<li>C- Vector Database &amp; Embeddings (Pinecode, Weaviate…, Embedding Models and Indexing Strategies)</li>
<li>D- Retrieval Strategy (Implement minimum 2) :
<ul>
<li>Semantic Search, Keyword Search, Hybrid Retrieval, Reranking, MMR, Parent-Child</li>
</ul>
</li>
<li>E- RAG Quality &amp; Evaluation:
<ul>
<li>Context Precision &amp; Recall</li>
<li>Answer Faithfulness &amp; Relevancy</li>
<li>Citation/Source Attribution</li>
</ul>
</li>
<li>F- Advanced RAG Features (Choose minimum 1):
<ul>
<li>Query Transformation, Multi-query RAG, Hypothetical Document Embeddings (HyDE), Corrective RAG, Self-RAG, Adaptive RAG</li>
</ul>
</li>
</ul>
<h1 id="agents-ai-implementation">** AGENTS AI IMPLEMENTATION</h1>
<ul>
<li>A- Single Agent Foundation: (Framework, Architecture, Goal and Reasoning)</li>
<li>B- Agent Tool Use (Minimum 3 Tools)</li>
<li>C- Agent Memory &amp; Context:
<ul>
<li>Short-term Memory: Conversation/session context</li>
<li>Long-term Memory: Persistent storage across sessions</li>
<li>Episodic Memory: Store and retrieve past interactions</li>
<li>Context Window Management: Handle long conversations with summarization</li>
</ul>
</li>
<li>D. Multi-Agent Systems (Implement at least ONE approach) لو هيكون عندك كذا agent:
<ul>
<li>
<p>Option 1: Sequential Agents (Pipeline):</p>
<ul>
<li>في الاسلوب ده هيبقا تلاتة اجينتس بيشتغلوا بالترتيب كل واحد بيسلم اللي وراه</li>
<li>Example: Research → Analysis → Report Generation</li>
</ul>
</li>
<li>
<p>Option 2: Parallel Agents (Collaborative)</p>
<ul>
<li>الاسلوب ده هيبقا انه كذا اجينت شغالين مع بعض في نفس الوقت وبنجمع الاوتبوت بتاعهم</li>
<li>Example: Multiple agents analyzing different data sources</li>
</ul>
</li>
<li>
<p>Option 3: Hierarchical Agents (Manager-Worker):</p>
<ul>
<li>Manager Agent: Breaks down complex tasks</li>
<li>Worker Agents: Specialized agents for subtasks (minimum 2 workers)</li>
<li>Dynamic Delegation: Manager assigns tasks based on agent capabilities</li>
</ul>
</li>
<li>
<p>Option 4: Swarm/Consensus Agents:</p>
<ul>
<li>الاسلوب ده هيكون بانه نفس التاسك بيشتغل عليه كذا اجينت</li>
</ul>
</li>
</ul>
</li>
<li>E- Agent Evaluation &amp; Monitoring (Task success rates, tools usage, latency, cost and reasoning tracking)</li>
<li>F- Advanced Agent Features (Choose minimum 2):
<ul>
<li>Human-in-the-Loop, Agent Self-Reflection, Dynamic Replanning, Multi-modal Agents, Agent Learning</li>
</ul>
</li>
</ul>
<h1 id="multimodalai-capabilities-choose-minimum-2">** MULTIMODALAI CAPABILITIES (Choose minimum 2)</h1>
<p>Choose 2 of (Vision/Image Understanding, Image Generation, Speech-to-Text (STT), Text-to-Speech (TTS),<br>
Video Understanding, Audio Analysis)</p>
<h1 id="llm--frameworks">** LLM  FRAMEWORKS</h1>
<ul>
<li>A- Framework Selection (Choose ONE primary framework):
<ul>
<li>LangChain, LangGraph, LlamaIndex, etc…</li>
</ul>
</li>
<li>B- Framework Implementation (Modular Architecture. With Error Handling and Comprehensive Logging with Unit Tests for chains and agents</li>
<li>Prompt Management (Centralized Prompts, Version Control, A/B Testing, Prompt Templates,Few-shot Examples)</li>
</ul>
<h1 id="security-safety--compliance">**  SECURITY, SAFETY &amp; COMPLIANCE</h1>
<ul>
<li>A- OWASP LLM Top 10 2025 Coverage:
<ul>
<li>اشهر عشر ثغرات امنية للموديلز في 2025 لازم ناخد بالنا ان الابلكيشن بتاعنا يكون متامن قصادهم</li>
</ul>
</li>
<li>B- Guardrails &amp; Content Moderation:
<ul>
<li>تفلتر وتحجب المحتوى الغير لائق او العنصري او المعلومات الشخصية</li>
</ul>
</li>
<li>C- Rate Limiting &amp; Abuse Prevention:
<ul>
<li>تمنع السبامينج على الموديل واساءة استخدامه</li>
</ul>
</li>
<li>D- Data Privacy &amp; Compliance:
<ul>
<li>الحفاظ على سرية البيانات واخذ موافقة المستخدم لاستخدام بياناته واعطائه الحق في مسحها في اي وقت</li>
</ul>
</li>
</ul>
<h1 id="monitoring-observability--evaluation">** MONITORING, OBSERVABILITY &amp; EVALUATION</h1>
<p>دي حاجات ليها علاقة بطريقة تقييم اداء الموديلز واننا نكتب لوجز كاملة عنهم ومرفق طرق لاننا نعمل<br>
Quality Evaluation (Implement minimum 3 metrics): Retrieval Quality, Generation Quality, LLM-as-a-Judge, Human Evaluation<br>
وكمان بنتكلم عن انظمة الانذار لو احتجنا زي لو في مشكلة في الكوست او التاخير وهكذا</p>
<h1 id="user-experience--interface">** USER EXPERIENCE &amp; INTERFACE</h1>
<p>في السكشن ده بيتكلم عن ال ui<br>
والمفةوض شكله يبقا عامل ازاي، مفيش فيه حاجات مش مفهومة كتير، سهل يتقري من الفايل نفسه</p>
<h1 id="cost-optimization--scalability">** COST OPTIMIZATION &amp; SCALABILITY</h1>
<ul>
<li>A- Cost Management:
<ul>
<li>Token Optimization, Model Selection, Caching Strategy</li>
<li>Build Cost Dashboard, Send Budget Alerts</li>
</ul>
</li>
<li>B-Performance Optimization:
<ul>
<li>Response Caching, Lazy Loading, Database Indexing</li>
</ul>
</li>
<li>C. Scalability Architecture:
<ul>
<li>Stateless Design : Enable horizontal scaling</li>
<li>Load Balancing, Database Scaling</li>
</ul>
</li>
<li>D. Fallback &amp; Reliability:
<ul>
<li>Model Fallback: Switch to alternative model on failure</li>
<li>Graceful Degradation: Reduced functionality instead of complete failure</li>
<li>Health Checks: Monitor service availability</li>
</ul>
</li>
</ul>
<h1 id="testing--quality-assurance">** TESTING &amp; QUALITY ASSURANCE</h1>
<ul>
<li>A. Unit Testing:
<ul>
<li>On Backend and Frontend, at least 60% code coverage</li>
</ul>
</li>
<li>B. Integration Testing: APIs with Database, LLM with Vector DB etc…</li>
<li>C. End-to-End (E2E) Testing</li>
<li>D. LLM-Specific Testing</li>
<li>E. Manual Testing</li>
</ul>
<h1 id="deployment--devops">**DEPLOYMENT &amp; DEVOPS</h1>
<ul>
<li>A. Containerization: Docker</li>
<li>B. Cloud Deployment (AWS or AZURE or Google Cloud etc…)</li>
<li>C. Infrastructure as Code (IaC) (Optional but recommended)</li>
<li>D. CI/CD Pipeline</li>
<li>E. Secrets Management (,env for example)</li>
<li>F. Monitoring &amp; Logging (Infrastructure)</li>
</ul>
<h1 id="domain-specific-implementations-choose-based-on-project">DOMAIN-SPECIFIC IMPLEMENTATIONS (Choose based on project)</h1>
<p>بتحدد الموديلز بتاعتك هتشتغل في ايه بالظبط على حسب مشروعك بيتكلم عن ايه<br>
امثلة:</p>
<ul>
<li>Conversational AI / Chatbots</li>
<li>Document Intelligence</li>
<li>Search &amp; Recommendations</li>
<li>Code Generation &amp; Analysis</li>
<li>Content Creation</li>
<li>Data Analysis &amp; Insights</li>
</ul>
<h1 id="documentation--knowledge-transfer">** DOCUMENTATION &amp; KNOWLEDGE TRANSFER</h1>
<p>معلومات عامة عن الدوكيمنتيشنز والبريزنتيشنز المطلوبة</p>
<h1 id="innovation--differentiation-recommended">INNOVATION &amp; DIFFERENTIATION (RECOMMENDED)</h1>
<ul>
<li>
<p>A. Unique Value Proposition:</p>
<ul>
<li>تقديم قيمة مميزة ومختلفة</li>
</ul>
</li>
<li>
<p>B- Advanced AI Techniques (Choose minimum 1 to stand out)</p>
</li>
<li>
<p>C- Arabic Language Excellence (If targeting Arabic market):</p>
<ul>
<li>لو التارجت بتاعك الماركت العربي يبقا بتبتدي تشتغل على موديلز للغة العربية وتحاول تدعم اللهجات وتخلي الموقع مقروء بشكل كامل من اليمين لليسار</li>
</ul>
</li>
</ul>
<p>في الاخر في طريقة ال evaluation<br>
لما نوصل باذن الله وربنا ييدينا طولة العمر لاخر السنة</p>
<p>وفي كمان في اخر الفايل اقتراحات لافكار وتوولز للاستخدام وهكذا</p>

