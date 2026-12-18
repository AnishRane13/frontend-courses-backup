# Missing HLD topics to learn separately

The 5-hour fundamentals video covers the main building blocks well. These topics are still worth learning before or while you practise full system designs.

These videos are **supplementary**, not another full course. Prefer ByteByteGo, Hello Interview, and similar short explainers.

You do not need to master every topic at once. Learn each one when a design problem needs it.

---

## Recommended videos

### 1. CDN (Content Delivery Network)

**What Is A CDN? How Does It Work? – ByteByteGo**  
Recommended · about 4 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=RI9np1LWzqw)

Understand:

- CDN edge servers
- Origin servers
- Cache hit and cache miss
- How static content is delivered globally
- How Netflix and YouTube benefit from CDNs

---

### 2. Object Storage (Amazon S3)

**Deep Dive into Amazon S3 Architecture and Engineering Principles – AWS**  
Recommended for deeper understanding · about 52 minutes  
Search on YouTube: `AWS reInvent 2024 STG302 Deep Dive Amazon S3`  
[YouTube search](https://www.youtube.com/results?search_query=AWS+reInvent+2024+STG302+Deep+Dive+Amazon+S3)

Understand:

- Object storage vs file storage
- Buckets and objects
- Metadata
- Durability and availability
- Multipart uploads
- How large files are stored

Especially useful for Google Drive, Dropbox, and YouTube.

---

### 3. Rate Limiting

**Rate Limiter System Design: Token Bucket, Leaky Bucket, Scaling – ByteByteGo**  
Highly recommended · about 8 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=YXkOdWBwqaA)

Understand:

- Fixed window counter
- Sliding window
- Token bucket
- Leaky bucket
- Redis-based rate limiting
- Distributed rate limiting

---

### 4. Consistent Hashing

**Consistent Hashing | Algorithms You Should Know #1 – ByteByteGo**  
Highly recommended · about 8 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=UF9Iqmg94tk)

Understand:

- Hashing ring
- Nodes and keys
- Virtual nodes
- Adding and removing servers
- Minimizing data redistribution

Useful for distributed caching and database sharding.

---

### 5. WebSockets

**WebSockets Explained: 5 Things Most Developers Never Learn – ByteMonk**  
Recommended · about 9 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=BKonNa7XPdg)

Understand:

- Polling vs long polling
- WebSocket handshake
- Full-duplex communication
- Persistent connections
- WebSockets vs Server-Sent Events

Especially relevant to WhatsApp, live dashboards, and multiplayer apps.

---

### 6. Eventual Consistency

**How Do Distributed Systems Stay Reliable? – ByteByteGo**  
Recommended · about 10 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=Qd9tJ3H_hPE)

Understand:

- Strong consistency vs eventual consistency
- Replication lag
- Consistency vs availability
- CAP theorem in practical scenarios
- How distributed databases handle updates

---

### 7. Database Indexing

**DB Indexing in System Design Interviews – Hello Interview**  
Recommended · about 14 minutes  
Search on YouTube: `Hello Interview DB Indexing in System Design Interviews`  
[YouTube search](https://www.youtube.com/results?search_query=Hello+Interview+DB+Indexing+in+System+Design+Interviews)

Understand:

- Why indexes are required
- B-Tree and B+Tree
- Hash indexes
- Composite indexes
- Indexing trade-offs
- When indexes improve query performance

Pay special attention to composite indexes. They show up often in real database design.

---

### 8. Circuit Breaker and Retries

**How Do Distributed Systems Stay Reliable? – ByteByteGo**  
Recommended · about 10 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=Qd9tJ3H_hPE)

For circuit breakers in more depth:

**Martin Fowler – Circuit Breaker Pattern**  
[Watch on YouTube](https://www.youtube.com/watch?v=ADHcBxEXvFA)

Understand:

- Closed, open, and half-open states
- Retry mechanisms
- Exponential backoff
- Timeout handling
- Preventing cascading failures

---

### 9. Idempotency

**Idempotency – Stripe Engineering**  
Recommended  
[Watch on YouTube](https://www.youtube.com/watch?v=voUVLPFY5f4)

Understand:

- What idempotency means
- Idempotency keys
- Duplicate API requests
- Payment processing
- Handling retries without duplicate transactions

Especially important for payments, orders, and booking systems.

---

### 10. Capacity Estimation (Back-of-the-Envelope)

**Back-Of-The-Envelope Estimation / Capacity Planning – ByteByteGo**  
Must watch · about 20 minutes  
[Watch on YouTube](https://www.youtube.com/watch?v=UC5xf8FbdJc)

Understand:

- Daily active users (DAU)
- Requests per second (RPS / QPS)
- Read-to-write ratio
- Storage estimation
- Bandwidth estimation
- Server capacity

This is one of the most useful skills when explaining how an architecture handles millions of users.

---

## Study checklist

Follow this order. Tick as you finish.

**Additional HLD topics**

- [ ] CDN — about 4 min
- [ ] Object Storage — about 52 min
- [ ] Rate Limiting — about 8 min
- [ ] Consistent Hashing — about 8 min
- [ ] WebSockets — about 9 min
- [ ] Eventual Consistency — about 10 min
- [ ] Database Indexing — about 14 min
- [ ] Circuit Breaker and Retries — about 15–20 min
- [ ] Idempotency — video
- [ ] Capacity Estimation — about 20 min

---

## What to do after these videos

Do not keep watching theory forever. Start solving real HLD problems.

Suggested order:

| No. | System design problem | Concepts you will apply |
| --- | --- | --- |
| 1 | URL Shortener | Caching, DB, indexing |
| 2 | Rate Limiter | Redis, algorithms |
| 3 | Notification System | Queues, Pub/Sub |
| 4 | WhatsApp | WebSockets, messaging |
| 5 | Instagram | CDN, feeds, caching |
| 6 | Google Drive | Object storage, uploads |
| 7 | YouTube | CDN, transcoding, storage |
| 8 | Netflix | Streaming, CDN, scalability |
| 9 | Uber | Geospatial indexing, real-time updates |

Full question list with basic → advanced order: [system-design-questions.md](system-design-questions.md)

**Advice:** Finish the original 5-hour fundamentals video first, then these supplementary topics. After that, start with URL Shortener and solve it yourself before watching anyone else's solution.

Aim to explain **why you chose a component, when you need it, and what trade-offs it introduces**. That is what helps in HLD interviews.
