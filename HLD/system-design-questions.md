# System design questions: basic to advanced

Practise these in order. Give yourself 40–45 minutes each. Draw the architecture, explain decisions, and discuss bottlenecks and trade-offs. Try the problem on paper before watching any solution.

Use this structure every time:

1. Requirements (functional and non-functional)
2. Scale estimation (users, QPS, storage, bandwidth)
3. API design
4. Database / data model
5. High-level architecture
6. Deep dives that the problem needs (cache, queue, WebSockets, CDN, and so on)
7. Scalability, reliability, and bottlenecks

---

## Basic

Start here. One clear core problem each. Good for applying fundamentals from the video.

| # | System | Focus |
| --- | --- | --- |
| 1 | URL Shortener | Hashing, redirects, unique IDs, basic DB and cache |
| 2 | Rate Limiter | Counters, windows, Redis, abuse protection |
| 3 | Pastebin / text paste service | Short-lived storage, expiry, read-heavy traffic |
| 4 | Key-value store | Put/get, replication basics, consistency choices |

---

## Intermediate

More moving parts. Caching, queues, and fan-out start to matter.

| # | System | Focus |
| --- | --- | --- |
| 5 | Notification System | Fan-out, queues, email/SMS/push, retries, idempotency |
| 6 | News Feed | Fan-out on write vs read, ranking, timeline storage |
| 7 | Instagram (photos) | Object storage, CDN, feed, likes/comments |
| 8 | Twitter / X (posts + timeline) | High write rate, fan-out, hot users |
| 9 | Dropbox / Google Drive (file storage) | Chunking, object storage, sync, metadata DB |
| 10 | Web crawler | Queues, politeness, dedup, URL frontier |

---

## Advanced

Real-time, media, maps, or heavy scale. Use after the intermediate set feels comfortable.

| # | System | Focus |
| --- | --- | --- |
| 11 | WhatsApp / chat | WebSockets, message delivery, receipts, groups, online status |
| 12 | YouTube | Upload pipeline, transcoding, CDN, recommendations at a high level |
| 13 | Netflix | CDN, catalog, streaming, personalization at a high level |
| 14 | Uber / ride sharing | Matching, geo indexing, real-time location, dispatch |
| 15 | Ticketmaster / book-my-show | Inventory, locks, payments, hot events, idempotency |
| 16 | Google Docs (collaborative editing) | Concurrency, conflict resolution, real-time sync |

---

## Suggested order (do these first)

If you only have time for a short list, do this sequence:

1. URL Shortener  
2. Rate Limiter  
3. Notification System  
4. WhatsApp  
5. Instagram  
6. YouTube  
7. Netflix  
8. Uber  

That matches a solid path from simple CRUD-style design to real-time and media systems.

---

## Tracking

Copy this checklist and tick as you go:

- [ ] URL Shortener  
- [ ] Rate Limiter  
- [ ] Pastebin  
- [ ] Key-value store  
- [ ] Notification System  
- [ ] News Feed  
- [ ] Instagram  
- [ ] Twitter / X  
- [ ] Dropbox / Drive  
- [ ] Web crawler  
- [ ] WhatsApp  
- [ ] YouTube  
- [ ] Netflix  
- [ ] Uber  
- [ ] Ticket booking  
- [ ] Google Docs  

Goal: independently design at least 7–8 systems and explain why you chose each database, cache, queue, and architecture choice.
