# Luiz Fernando Rianelli

**Software Engineer · Java Backend · Spring Boot · SQL**\
Rio de Janeiro, Brazil

Junior Software Engineer at **NTT DATA** (Systems Engineering Analyst), working with Java backend. I build REST APIs with Spring Boot, model relational databases, and automate repetitive work with n8n and Python. Computer Science student at Universidade Veiga de Almeida (expected Dec 2027), currently exploring how to bring LLMs into Java applications with Spring AI and the Gemini API.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luizrianelli)
[![Portfolio](https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=githubpages&logoColor=white)](https://luizrianelli.github.io/MeuPortifolio/index.html)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:luizfrianellifv@gmail.com)

---

### ⚡ Highlights

- **Query performance:** structured 4 MySQL databases for freelance clients and made their queries 40% faster.
- **Automation:** built 5 automated workflows with n8n and Python, saving about 15 hours of manual work per month.
- **Secure APIs in production:** shipped [Smart Wallet](https://github.com/luizrianelli/smart-wallet), a Spring Boot API with JWT authentication and per-user data isolation, deployed on Render with PostgreSQL.
- **AI in Java:** completed the *Java with Artificial Intelligence* bootcamp (DIO · Itaú, Sep–Dec 2026), building a voice-driven budgeting API with Spring AI.

---

### 🚀 Featured Projects

#### 💰 [Smart Wallet](https://github.com/luizrianelli/smart-wallet) · [live](https://smart-wallet-coj6.onrender.com)
Personal expense manager in BRL that works on desktop and mobile.

- **Sign-up and login** with Spring Security + JWT; each user only sees their own data
- **Expenses, monthly goals and category breakdown**, with search and progress tracking
- **AI recommendations:** three monthly suggestions generated through the Gemini REST API
- **Database migrations** with Flyway, running on MySQL locally and PostgreSQL in the cloud

**Stack:** Java 17 · Spring Boot · Spring Security · JWT · Flyway · PostgreSQL · MySQL · Docker · Render

#### 🎙️ [Voice Budget (orcamento-voz-dio)](https://github.com/luizrianelli/orcamento-voz-dio)
REST API that records income and expenses from Portuguese text or audio commands.

- **Whisper** transcribes the audio; a Spring AI `ChatClient` decides which tool to call
- **Tool calling** to register transactions and query the monthly summary
- **Monthly summary** (income, expenses, balance) exposed over HTTP and as an assistant tool
- **Text-to-speech** endpoint that turns the answer into MP3

**Stack:** Java 21 · Spring Boot · Spring AI · OpenAI · Spring JDBC · H2 · JUnit 5

#### 📦 [Orders & Inventory (pedidos-estoque-dio)](https://github.com/luizrianelli/pedidos-estoque-dio)
Order and stock control with a REST API and a web interface, built around GoF design patterns.

- **Facade** that validates every item before reducing stock and registering the order
- **Strategy** for discount policies (none or 10% promotional)
- **Concurrency-safe** order creation, so two requests never consume the same stock
- **`BigDecimal`** for money and proper HTTP status codes (201, 400, 404, 409)

**Stack:** Java 21 · Spring Boot · Maven · Design Patterns

---

### 🧰 Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Databases**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)

**AI & Automation**

![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

**Frontend**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Tools & DevOps**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)

---

### 📍 Currently

- Junior Software Engineer at **NTT DATA**, working on Java backend.
- Studying Computer Science at **Universidade Veiga de Almeida** (2024–2027).
- Languages: Portuguese (native), Spanish (advanced), English (intermediate).
