# Hi, I'm Shreejan Bhandary 👋

<div align="center">

**Backend Engineer | Distributed Systems | Real-Time Infrastructure**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/shreejan-bhandary-87893520a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shreejanbhandary2012@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://shreejan-bhandary.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-FF0000?style=for-the-badge&logo=adobe&logoColor=white)](https://shreejan-bhandary.vercel.app/resume)

![](https://komarev.com/ghpvc/?username=shree302001&color=blueviolet&style=flat-square)

</div>

---

## 🚀 About Me

Backend engineer with **2+ years** architecting scalable distributed systems at **Avysh**. Specialized in:
- Real-time infrastructure (ONDC sync engines, inventory systems)
- Hybrid multi-database architectures (MongoDB + MySQL)
- Microservices and async processing (Node.js, Python)
- AI/ML pipelines (NLP chatbots, recommendation engines)

I thrive building systems that handle scale from day one — where architecture decisions matter and every millisecond counts.

---

## 💼 Currently Building

**Agentic Commerce** — Enabling ChatGPT and Claude to execute ONDC commerce flows conversationally using MCP connectors and Gemini API.

**Learning:** Advanced distributed systems patterns, consistency models, and observability at scale.

---

## 🛠️ Tech Stack

<div align="center">

**Languages & Runtimes**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Backend & Databases**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C87?style=flat-square&logo=mysql&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)

**AI/ML & Data**

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=shree302001&theme=dark&show_icons=true&hide_border=true&count_private=true&include_all_commits=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=shree302001&theme=dark&hide_border=true&layout=compact)

</div>

---

## 🎯 Highlighted Projects

### 1. **Quick Commerce Backend** 
**Microservices architecture for high-performance e-commerce**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Problem:** Quick commerce platforms need sub-second response times for catalog queries and inventory updates across thousands of SKUs. Typical CRUD APIs choke under this load.

**Solution:**
- Async request processing with task queues (Celery-like pattern)
- Connection pooling and query optimization (N+1 query elimination)
- Caching layer for frequently accessed products
- Batch inventory sync to reduce database writes

**Key Metrics:**
- **P95 latency:** < 200ms for product search
- **Throughput:** 10K+ requests/second
- **Inventory sync:** Real-time with < 500ms propagation

[View Repository →](https://github.com/shree302001/quick-commerce-backend)

---

### 2. **WhatsApp Order Integration**
**Serverless order-processing pipeline**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-527FFF?style=flat-square&logo=amazondynamodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

**Problem:** Merchants need to capture orders from WhatsApp conversations without building complex parsing logic.

**Solution:**
- Webhook integration with WhatsApp Business API
- Event-driven Lambda functions for order validation and routing
- DynamoDB for fast order lookups and fulfillment tracking
- Dead-letter queues for failure handling

**Impact:** Reduced manual order entry by 60% for early adopters

[View Repository →](https://github.com/shree302001/Passwordmanager-android)

---

### 3. **Distributed ONDC Sync Engine** *(In Production at Avysh)*
**Real-time inventory synchronization across storefronts**

**Architecture Overview:**
```
WhatsApp/Web → Order Capture → Inventory Ledger → ONDC Network
                     ↓
                Event Queue
                     ↓
         Multi-DB Sync (MongoDB + MySQL)
```

**Key Achievements:**
- ✅ 100% synchronization across 5+ storefronts
- ✅ 15% reduction in order cancellations
- ✅ Sub-second inventory updates
- ✅ Handles 10,000+ concurrent inventory requests

**Technologies:** Node.js, Redis, PostgreSQL, Apache Kafka

---

## 📈 What I've Built at Scale

| Project | Problem | Impact |
|---------|---------|--------|
| **Hybrid Multi-DB System** | Managing product catalogs across multiple brands | 40% faster queries, 10x catalog capacity |
| **NLP Order Automation** | Manual sales overhead eating margins | 85% of orders automated, 25% conversion uplift |
| **Real-Time Inventory Sync** | Cross-storefront inconsistency causing cancellations | 100% sync accuracy, 15% fewer cancellations |
| **SAP ERP Integration** | Weeks-long onboarding for enterprise clients | 60% less manual data entry, 5x faster onboarding |
| **Fintech Data Layer** | Credit verification bottleneck in lending flow | 70% faster verification, secure logging |
| **Predictive Nudging Engine** | Low repeat engagement rates | 15% uplift in user re-engagement |

---

## 🔗 Let's Connect

I'm always interested in discussing **systems design, distributed infrastructure, and building at scale**.

- 💬 Ask me about: Real-time systems, multi-database architectures, microservices patterns
- 📧 Reach out: [shreejanbhandary2012@gmail.com](mailto:shreejanbhandary2012@gmail.com)
- 🔗 LinkedIn: [shreejan-bhandary-87893520a](https://linkedin.com/in/shreejan-bhandary-87893520a)

---

<div align="center">

**Built with ❤️ | Always shipping, always learning**

![Stars](https://img.shields.io/github/stars/shree302001?style=social)
![Followers](https://img.shields.io/github/followers/shree302001?style=social)

</div>
