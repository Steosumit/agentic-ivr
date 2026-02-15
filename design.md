# Design Document
## AI-Powered Civic Information Assistant

### Document Version: 1.0
### Last Updated: February 15, 2026

---

![Architecture](.\architecture.png)

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture
The system follows a **Centralized Retrieval-Augmented Voice AI** architecture with the following key components:

```
User Interfaces (IVR/WhatsApp/Web)
    ↓
Voice Interface Layer/Speech Processing Layer (STT/TTS)
    ↓
RAG Engine (Retrieval + LLM Reasoning)
    ↓
Vector Database (OpenSearch with Metadata)
    ↑
Knowledge Ingestion Pipeline (Agentic Scraping)
```

### 1.2 Deployment Model
- **Phase 1**: Centralized cloud deployment (AWS)
- **Phase 2**: Edge deployment for offline scenarios

---

## 2. Component Design

### 2.1 Voice Interface Layer

#### 2.1.1 IVR Integration
- **Technology**: Twilio / Exotel
- **Flow**:
  1. User calls designated number
  2. IVR prompts for language selection
  3. User speaks query
  4. Audio sent to Speech Processing Layer
  5. Response played back via TTS

#### 2.1.2 WhatsApp Voice Bot
- **Technology**: WhatsApp Business API
- **Flow**:
  1. User sends voice message
  2. Bot downloads audio file
  3. Processes through STT pipeline
  4. Returns text or voice response

#### 2.1.3 Web/PWA Interface
- **Technology**: React/Vue.js with Web Speech API
- **Features**:
  - Voice input button
  - Text fallback option
  - Language selector
  - Location input for geo-personalization

---

### 2.2 Speech Processing Layer

#### 2.2.1 Speech-to-Text (STT)
- **Primary Engine**: OpenAI Whisper
- **Alternative**: Google Speech-to-Text for regional languages
- **Input**: Audio stream (WAV/MP3)
- **Output**: Transcribed text with language detection
- **Optimization**: Batch processing for multiple queries

#### 2.2.2 Text-to-Speech (TTS)
- **Regional TTS**: Language-specific engines
- **Fallback**: Google Cloud TTS
- **Output Format**: MP3/WAV optimized for telephony
- **Caching**: Pre-generate common responses

---

### 2.3 Knowledge Ingestion Pipeline

#### 2.3.1 Agentic High-Accuracy Scraping

**Scraper Agent Architecture**:
```
Scheduler → Scraper Agent → Content Validator → Embedder → Vector DB
                ↓
            Hash Comparator
                ↓
            Version Store (S3)
```

**Scraping Workflow**:
1. **Scheduled Trigger**: Cron-based or event-driven
2. **Adaptive Scraping**: 
   - Detect page structure changes
   - Handle dynamic content (JavaScript rendering)
   - Respect robots.txt and rate limits
3. **Hash Comparison**:
   - Calculate SHA-256 hash of scraped content
   - Compare with previous version
   - Skip processing if unchanged
4. **Content Validation**:
   - Remove HTML artifacts
   - Extract structured data (scheme name, eligibility, documents)
   - Validate completeness
5. **Chunking Strategy**:
   - Semantic chunking (by section/paragraph)
   - Chunk size: 512-1024 tokens with 128 token overlap
6. **Embedding Generation**:
   - Model: text-embedding-ada-002 or open-source alternative
   - Batch processing for efficiency
7. **Storage**:
   - Vector DB: Embeddings + metadata
   - S3: Raw HTML versions with timestamps

**Metadata Schema**:
```json
{
  "id": "unique_doc_id",
  "source_url": "https://...",
  "geo": {
    "state": "Maharashtra",
    "district": "Mumbai"
  },
  "category": "health_scheme",
  "scheme_name": "Ayushman Bharat",
  "last_updated": "2026-02-15T10:30:00Z",
  "version": "v3",
  "language": "en"
}
```

#### 2.3.2 Document Processing Pipeline
- **Cleaner**: Remove boilerplate, ads, navigation elements
- **Extractor**: Identify key information (dates, amounts, eligibility criteria)
- **Validator**: Check for mandatory fields, detect duplicates

---

### 2.4 Vector Database Design

#### 2.4.1 Single OpenSearch Cluster with Metadata Filtering

**Why Single Cluster?**
- Avoids data duplication
- Simplifies infrastructure
- Reduces synchronization overhead
- Enables unified search with filtering

**Index Structure**:
```json
{
  "mappings": {
    "properties": {
      "content": {"type": "text"},
      "embedding": {"type": "knn_vector", "dimension": 1536},
      "geo_state": {"type": "keyword"},
      "geo_district": {"type": "keyword"},
      "category": {"type": "keyword"},
      "scheme_name": {"type": "text"},
      "source_url": {"type": "keyword"},
      "timestamp": {"type": "date"}
    }
  }
}
```

**Query Strategy**:
1. **Step 1**: Apply metadata filters (geo, category)
2. **Step 2**: Run k-NN similarity search on filtered subset
3. **Step 3**: Re-rank results using cross-encoder
4. **Step 4**: Return top-k documents

**Example Query**:
```python
query = {
  "query": {
    "bool": {
      "must": [
        {"knn": {"embedding": {"vector": query_embedding, "k": 20}}}
      ],
      "filter": [
        {"term": {"geo_state": "Maharashtra"}},
        {"term": {"category": "health_scheme"}}
      ]
    }
  }
}
```

---

### 2.5 RAG Engine

#### 2.5.1 Retrieval Module
- **Input**: User query (text)
- **Process**:
  1. Generate query embedding
  2. Apply geo-filters from user context
  3. Retrieve top-k relevant chunks (k=5-10)
  4. Extract metadata for context enrichment
- **Output**: List of relevant document chunks with metadata

#### 2.5.2 LLM Reasoning Layer
- **Model Options**:
  - OpenAI GPT-4 / GPT-3.5-turbo
  - Open-source: Llama 3, Mistral
  - Regional: Sarvan AI
  
- **Example Minimal Prompt Template**:
```
You are a helpful assistant providing information about government schemes and public services in India.

Context from official sources:
{retrieved_chunks}

User location: {state}, {district}
User query: {user_question}

Provide accurate, concise information. If unsure, say so. Include scheme names and eligibility criteria when relevant.
```

- **Response Generation**:
  - Temperature: 0.3 (for factual accuracy)
  - Max tokens: 300
  - Stop sequences: Custom markers

#### 2.5.3 Context-Aware Response Generator
- **Confidence Scoring**:
  - Retrieval score (cosine similarity)
  - LLM confidence (logprobs analysis)
  - Metadata match score
  - Combined threshold: 0.75

- **Confidence Score Escalation**:
```
IF confidence < 0.75 OR retrieval_empty:
    1. Trigger Deep Search Agent
    2. Scrape targeted government site in real-time
    3. Extract relevant info
    4. Generate temporary embedding
    5. Answer user with disclaimer
    6. Flag for admin validation
```

---

### 2.6 Geo-Personalization Module

#### 2.6.1 Location Detection
- **Methods**:
  - Explicit user input (preferred)
  - Phone number area code (IVR)
  - IP geolocation (web interface)
  - Previous interaction history

#### 2.6.2 Filtering Logic
```python
def apply_geo_filter(query, user_location):
    filters = []
    
    # State-level filter
    filters.append({"term": {"geo_state": user_location.state}})
    
    # District-level filter (if available)
    if user_location.district:
        filters.append({"term": {"geo_district": user_location.district}})
    
    # Include national schemes
    filters.append({"term": {"geo_state": "national"}})
    
    return {"bool": {"should": filters, "minimum_should_match": 1}}
```

---

### 2.7 Intent Classification

#### 2.7.1 Intent Categories
1. **Scheme Query**: "What schemes are available for farmers?"
2. **Legal Rights**: "What are my rights as a tenant?"
3. **Document Checklist**: "What documents do I need for Aadhaar?"
4. **Complaint Guidance**: "How to file a complaint about water supply?"
5. **Eligibility Check**: "Am I eligible for PM-KISAN?"

#### 2.7.2 Classification Approach
- **Method**: Few-shot prompting with LLM or fine-tuned classifier
- **Fallback**: Keyword matching
- **Output**: Intent label + confidence score

---

### 2.8 Multi-Agent System (Future)

#### 2.8.1 Agent Architecture
```
User Query
    ↓
Intent Classifier Agent
    ↓
[Scraper Agent] [Validation Agent] [Eligibility Reasoner]
    ↓
Translation & Localization Agent
    ↓
Monitoring Agent
    ↓
Response to User
```

#### 2.8.2 Agent Responsibilities

**Scraper Agent**:
- Adaptive scraping with structure detection
- Change detection and alerting
- Handles CAPTCHAs and authentication

**Validation Agent**:
- Fact verification against multiple sources
- Detects outdated schemes (checks expiry dates)
- Filters duplicates using fuzzy matching

**Eligibility Reasoner**:
- Rule-based engine for eligibility criteria
- LLM for complex conditional logic
- Condition-based filtering (age, income, location)

**Translation Agent**:
- Multi-language response generation
- Dialect simplification for rural users
- Cultural context adaptation

**Monitoring Agent**:
- Hallucination detection (cross-reference with sources)
- Feedback loop learning from admin corrections
- Performance metrics tracking

---

### 2.9 Admin Panel

#### 2.9.1 Features
- **Dashboard**: System health, query volume, error rates
- **Data Management**:
  - View scraping logs
  - Trigger manual scrapes
  - Review flagged content
- **Content Validation**:
  - Approve/reject low-confidence responses
  - Edit incorrect information
  - Add manual entries
- **Analytics**:
  - Popular queries
  - Regional usage patterns
  - Accuracy metrics

#### 2.9.2 Technology
- **Frontend**: React Admin / Vue.js
- **Backend**: FastAPI with admin endpoints
- **Authentication**: OAuth 2.0 / JWT

---

## 3. Data Flow Diagrams

### 3.1 User Query Flow
```
User → Voice Interface → STT → Intent Classifier
                                    ↓
                            Geo-Personalization
                                    ↓
                            Vector DB Query (with filters)
                                    ↓
                            Retrieve Top-K Chunks
                                    ↓
                            LLM Reasoning
                                    ↓
                            Confidence Check
                                    ↓
                    [High] → Response → TTS → User
                    [Low]  → Deep Search Agent → Temporary Answer → Flag for Admin
```

### 3.2 Scraping & Ingestion Flow
```
Scheduler → Scraper Agent → Fetch HTML
                                ↓
                        Hash Comparison
                                ↓
                    [Changed] → Validate & Clean
                                    ↓
                                Chunk Content
                                    ↓
                            Generate Embeddings
                                    ↓
                            Store in OpenSearch
                                    ↓
                            Version to S3
                    [Unchanged] → Skip
```

---

## 4. Technology Stack

### 4.1 Core Services
| Component | Technology | Rationale |
|-----------|-----------|-----------|
| LLM | OpenAI GPT-4 / Llama 3 | Balance of accuracy and cost |
| Embeddings | text-embedding-ada-002 | High quality, 1536 dimensions |
| Vector DB | OpenSearch | Open-source, metadata filtering |
| Backend | FastAPI | Async support, fast development |
| STT | Whisper | Multi-language support |
| TTS | Google Cloud TTS | Regional language coverage |
| IVR | Twilio / Exotel | India-specific telephony |
| Messaging | WhatsApp Business API | High penetration in India |

### 4.2 Infrastructure (AWS)
- **Compute**: ECS/EKS for containerized services
- **Storage**: S3 for versioned data
- **Database**: OpenSearch Service
- **Queue**: SQS for scraping jobs
- **CDN**: CloudFront for static assets
- **Monitoring**: CloudWatch + Prometheus

---

## 5. API Design

### 5.1 Core Endpoints

#### POST /api/v1/query
```json
Request:
{
  "query": "What schemes are available for farmers?",
  "language": "hi",
  "location": {
    "state": "Maharashtra",
    "district": "Pune"
  },
  "interface": "whatsapp"
}

Response:
{
  "answer": "किसानों के लिए निम्नलिखित योजनाएं उपलब्ध हैं...",
  "confidence": 0.92,
  "sources": [
    {"title": "PM-KISAN", "url": "https://..."}
  ],
  "audio_url": "https://cdn.../response.mp3"
}
```

#### POST /api/v1/voice/query
- Accepts audio file
- Returns audio response

#### POST /api/v1/admin/validate
- Admin validation of flagged content

#### GET /api/v1/admin/metrics
- System performance metrics

---

## 6. Security Design

### 6.1 Authentication & Authorization
- **User APIs**: Rate limiting, no auth required (public service)
- **Admin APIs**: JWT-based authentication
- **Scraper APIs**: API key authentication

### 6.2 Data Protection
- **In Transit**: TLS 1.3 for all communications
- **At Rest**: Encrypted S3 buckets, encrypted OpenSearch
- **Voice Data**: Temporary storage, auto-deletion after 24 hours
- **PII Handling**: No storage of user identifiers

### 6.3 Rate Limiting
- **Per IP**: 100 requests/hour
- **Per Phone Number**: 50 requests/day
- **Admin**: 1000 requests/hour

---

## 7. Scalability Considerations

### 7.1 Horizontal Scaling
- **API Layer**: Auto-scaling based on CPU/memory
- **Scraper Agents**: Queue-based distribution
- **Vector DB**: Sharding by geo-region

### 7.2 Caching Strategy
- **Response Cache**: Redis for common queries (TTL: 1 hour)
- **TTS Cache**: Pre-generated audio for frequent responses
- **Embedding Cache**: Cache query embeddings (TTL: 5 minutes)

### 7.3 Load Balancing
- **Application Load Balancer** for API endpoints
- **Round-robin** for scraper job distribution

---

## 8. Monitoring & Observability

### 8.1 Metrics
- Query latency (p50, p95, p99)
- Scraping success rate
- Vector DB query performance
- LLM token usage
- Confidence score distribution

### 8.2 Logging
- Structured JSON logs
- Query logs (anonymized)
- Error logs with stack traces
- Scraping logs with status codes

### 8.3 Alerting
- High error rate (>5%)
- Scraping failures
- Low confidence queries spike
- System resource exhaustion

---

## 9. Deployment Strategy

### 9.1 Phase 1: MVP (Months 1-3)
- Single region deployment (Mumbai)
- WhatsApp bot + Web interface
- 5 major government portals
- Hindi + English support
- Manual admin validation

### 9.2 Phase 2: Scale (Months 4-6)
- Multi-region deployment
- IVR integration
- 20+ government portals
- 5 regional languages
- Automated validation agent

### 9.3 Phase 3: Edge (Months 7-12)
- Offline Android app
- On-device LLM
- Multi-agent system
- 10+ regional languages
- Community feedback loop

---

## 10. Open Design Questions

### 10.1 Confidence Score Calculation
**Proposed Formula**:
```
confidence = (0.4 * retrieval_score) + 
             (0.3 * llm_confidence) + 
             (0.2 * metadata_match) + 
             (0.1 * source_authority)
```
**Needs validation through A/B testing**

### 10.2 Scraping Efficiency
**Options**:
1. Headless browser (Playwright) - Accurate but slow
2. HTTP + BeautifulSoup - Fast but misses dynamic content
3. Hybrid approach - Use headless for dynamic sites only

**Decision**: Start with hybrid, optimize based on site characteristics

### 10.3 Vector Database Selection
**Comparison**:
- **OpenSearch**: Open-source, metadata filtering, self-hosted
- **Pinecone**: Managed, fast, expensive at scale
- **FAISS**: In-memory, fastest, no persistence

**Recommendation**: OpenSearch for production, FAISS for development

---

## 11. Testing Strategy

### 11.1 Unit Tests
- Individual agent logic
- Embedding generation
- Metadata filtering

### 11.2 Integration Tests
- End-to-end query flow
- Scraping pipeline
- Voice interface integration

### 11.3 Accuracy Testing
- Ground truth dataset (100+ queries)
- Human evaluation of responses
- Confidence score calibration

### 11.4 Load Testing
- Simulate 1000 concurrent users
- Measure latency under load
- Identify bottlenecks

---

## 12. Cost Estimation (Monthly)

| Component | Estimated Cost (USD) |
|-----------|---------------------|
| OpenAI API (100K queries) | $500 |
| AWS Infrastructure | $800 |
| Twilio/Exotel (IVR) | $300 |
| WhatsApp Business API | $200 |
| OpenSearch Cluster | $400 |
| TTS Services | $150 |
| **Total** | **$2,350** |

*Assumes 100,000 queries/month, scales linearly*

---

## 13. Success Criteria

- **Accuracy**: >90% correct responses (validated by admin)
- **Latency**: <3 seconds end-to-end
- **Availability**: 99.5% uptime
- **Coverage**: 50+ government schemes in Phase 1
- **Adoption**: 10,000 active users in first 6 months
- **Languages**: 5 regional languages by Month 6

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-15 | AI Team | Initial design document |
