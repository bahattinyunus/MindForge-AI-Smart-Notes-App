

# 🚀 **PROJECT: MindForge – AI Smart Notes App**

**Kullanıcı not alıyor → sistem otomatik özet, etiket, görev çıkarımı, içerik arama, benzer not önerileri yapıyor.**
Bayağı küçük Notion + ChatGPT kırması.

---

# ⚙️ **Tech Stack (Çok Net)**

* **Frontend:** React + Tailwind + Zustand
* **Backend:** FastAPI *veya* Node.js (Express) — sana bırakıyorum
* **AI:** OpenAI API (gpt-4o-mini veya 4.1)
* **Database:** PostgreSQL + Prisma
* **Auth:** JWT + Refresh Token
* **File Storage:** Supabase / S3 (opsiyonel)
* **Search:** PostgreSQL + trigram search *veya* Elasticsearch (opsiyonel)
* **DevOps:** Docker Compose

---

# 📁 **Klasör Yapısı**

```
mindforge/
│
├── backend/
│   ├── src/
│   │   ├── auth/
│   │   ├── ai/
│   │   ├── notes/
│   │   ├── tasks/
│   │   ├── routes/
│   │   ├── db/
│   │   └── utils/
│   ├── Dockerfile
│   └── pyproject.toml / package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   ├── hooks/
│   │   └── utils/
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml
├── README.md
└── .env.example
```

---

# 🧠 **AI Özellikleri (Sistemin Canı)**

### **1) Auto-Summary**

Her not kaydedildiğinde sistem otomatik özet çıkarır.

### **2) Auto-Tags**

Not içeriğinden 3–6 adet akıllı etiket üretir:

* teknoloji
* psikoloji
* finans
* motivasyon
  vs.

### **3) Task Extraction**

Not içindeki görev ifadelerini yakalar:

* “Şunu araştır”
* “Yarın bunu yap”
* “Checklist: …”
  → To-do list’e otomatik ekler.

### **4) Smart Search (AI-powered)**

“Geçen ay enerji sistemleri ile ilgili yazdığım notu bul”
→ embeddings ile benzer notları tarar.

### **5) Suggestions**

Benzer not önerileri + “bu başlık sana şu konuyu da hatırlatabilir”.

---

# ✍️ Not CRUD (Core)

* Not oluşturma
* Düzenleme
* Silme
* Favori notlar
* Kategorileme
* Bookmark sistemi

---

# 📑 **README Şablonu (Direkt repo için)**

**MindForge – AI Smart Notes App**
Zeki not alma uygulaması. Notları analiz eder, özetler, etiketler, görev çıkarır ve arama yapar.

### 🚀 **Features**

* AI summarization
* AI tagging
* AI task extraction
* Embeddings ile arama
* React + FastAPI + PostgreSQL
* JWT auth
* Docker Compose ile hızlı kurulum

---

### 🧩 **How It Works**

1. Kullanıcı not oluşturur.
2. API → OpenAI'ye isteği yollar.
3. Model → özet, etiketler, görevler ve embedding üretir.
4. DB → not + metadata olarak kaydeder.
5. Frontend → kullanıcıya zeki sonuçları gösterir.

---

### ⚙️ **Run Locally**

```
cp .env.example .env
docker compose up --build
```

Frontend → `localhost:5173`
Backend → `localhost:8000`

---

### 🛠️ **Tech Stack**

* React
* FastAPI
* PostgreSQL
* Prisma
* Tailwind
* Zustand
* OpenAI API
* Docker

---

### 🗺️ Roadmap

* [ ] Markdown editor
* [ ] Voice-to-text
* [ ] PDF export
* [ ] Multi-user workspace
* [ ] Table & calendar view
* [ ] Prompt templates

---

# 🏗️ **Milestone Plan (2–3 hafta)**

## **Hafta 1**

✔ Backend API
✔ Database modelleri
✔ JWT auth
✔ Not CRUD
✔ Özet/etiket/görev AI endpointleri

## **Hafta 2**

✔ Frontend dashboard
✔ Note editor (TipTap veya textarea)
✔ AI sonuçlarını gösterme
✔ Filtreleme
✔ Tema

## **Hafta 3**

✔ Smart search (embeddings)
✔ Docker Compose
✔ README
✔ Deployment (Railway / Fly.io)

ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

<!-- ARAT-DYNAMICS-BRAND -->
<p align="center">
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-AI%20%26%20MACHINE%20LEARNING-7C3AED?style=for-the-badge" alt="AI & Machine Learning" />
  </a>
</p>

<p align="center">
  <strong>BUILDING WHAT COMES NEXT</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · Bahattin Yunus ÇETİN</sub>
</p>
<!-- /ARAT-DYNAMICS-BRAND -->
