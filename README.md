# Wordvest - AI Assistant Edukasi Pasar Modal

Asisten berbasis **Retrieval-Augmented Generation (RAG)** untuk menjawab pertanyaan seputar Pasar Modal Indonesia, menggunakan PDF di `data/raw/` sebagai sumber pengetahuan (utamanya buku **"Buku 3 - Pasar Modal"**).

### Fitur

- Tanya jawab interaktif via **Web UI (Next.js + FastAPI)** atau **CLI**
- Akun lokal (register/login) dengan profil risiko dan riwayat chat tersimpan di SQLite
- Onboarding berbasis profil: pengguna tanpa profil diarahkan ke `/kuesioner`, pengguna dengan profil langsung ke `/home`
- History-aware: bisa menanyakan follow-up tanpa kehilangan konteks
- Prompt strict anti-halusinasi (hanya jawab dari konteks, fallback `"Maaf, informasi tidak tersedia pada referensi"`)
- Normalisasi input Bahasa Indonesia (ejaan baku/tidak baku, misal "reksadana" → "reksa dana")
- Sumber: 2 PDF di `data/raw/` (`Buku 3 - Pasar Modal.pdf` 268 halaman + `Kuesioner-Profil-Risiko.pdf`), dengan total **1.082 chunk** terindeks (**1.073** dari buku + **9** dari kuesioner; cek ulang via `python scripts/cek_chunk.py`)

### Prasyarat

- Python 3.10+
- Node.js **>= 20.9.0** dan npm (untuk frontend Next.js 16)
- Docker Desktop/daemon aktif (untuk menjalankan Ollama)
- RAM 8GB+ (LLM ~4.7GB + model embedding ~470MB)

### 1. Clone & Setup

```bash
git clone https://github.com/DeclanJustine/Wordvest.git
cd Wordvest
python -m venv .venv

# Linux / Mac
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 2. Setup Ollama (via Docker)

```bash
docker run -d --name ollama -p 11434:11434 ollama/ollama
docker exec -it ollama ollama pull qwen3:8b

# Opsional: hanya untuk evaluasi dengan dua judge
docker exec -it ollama ollama pull gemma3:12b
```

Pastikan Ollama berjalan: `curl http://localhost:11434`

### 3. Siapkan PDF

Letakkan file PDF di `data/raw/` (sudah ada `Buku 3 - Pasar Modal.pdf` dan `Kuesioner-Profil-Risiko.pdf` secara default; `build_index.py` mengindeks semua PDF di folder tersebut).

### 4. Bangun Vector Index

```bash
python scripts/build_index.py
```

Proses: membaca PDF → chunking (chunk_size=500, overlap=100) → embedding (BAAI/bge-m3) → simpan ke ChromaDB di folder `chroma_db/`.

### 5. Jalankan

**CLI (Terminal):**
```bash
python cli.py
```

**Web UI (Next.js + FastAPI):**
```bash
# Terminal 1 - API
python -m uvicorn api.main:app --port 8000

# Terminal 2 - Frontend (development)
cd frontend
npm install
npm run dev
```

Untuk demo **offline**, build frontend sekali saat masih online (font Google perlu diunduh saat build), lalu jalankan hasil build:

```bash
cd frontend
npm install
npm run build
npm start
```

Frontend mem-proxy `/api` ke `http://127.0.0.1:8000`, jadi buka `http://localhost:3000` dan jangan mengakses API langsung dari browser.

### Akun & Database

- Buka `/register` untuk membuat akun. Setelah registrasi berhasil, pengguna otomatis login.
- Alur halaman: `/` memeriksa profil. Jika profil belum ada, pengguna diarahkan ke `/kuesioner`; jika sudah ada, ke `/home`.
- Database SQLite dibuat otomatis di `data/app.db` saat API pertama kali dijalankan. Mode WAL aktif, sehingga saat API berjalan biasanya juga muncul `data/app.db-wal` dan `data/app.db-shm`.
- Sesi login menggunakan cookie `HttpOnly` `wordvest_session` selama 30 hari. Token sesi disimpan sebagai hash SHA-256 di tabel `auth_sessions`, sedangkan kata sandi disimpan sebagai hash bcrypt.
- Profil risiko dan riwayat chat terikat ke akun; riwayat bisa dihapus dari tombol **Hapus riwayat** di Chat AI.
- Untuk mereset semua akun dan data, hentikan API lalu hapus `data/app.db`.
- Konfigurasi opsional ada di `.env` (lihat `.env.example`); tanpa `.env` semuanya memakai default lokal.

### Endpoint API

| Metode | Endpoint | Fungsi | Autentikasi |
| --- | --- | --- | --- |
| `GET` | `/api/kuesioner` | Mengambil data kuesioner profil risiko. | Tidak perlu login |
| `POST` | `/api/auth/register` | Membuat akun dan sesi login. | Tidak perlu login |
| `POST` | `/api/auth/login` | Memvalidasi kredensial dan membuat sesi login. | Tidak perlu login |
| `POST` | `/api/auth/logout` | Menghapus sesi dan cookie login. | Cookie opsional |
| `GET` | `/api/auth/me` | Mengambil pengguna yang sedang login. | Wajib login |
| `GET` | `/api/profile` | Mengambil profil risiko dan jawaban kuesioner. | Wajib login |
| `PUT` | `/api/profile` | Menyimpan atau memperbarui profil risiko. | Wajib login |
| `GET` | `/api/chat/history` | Mengambil maksimal 200 pesan terbaru. | Wajib login |
| `POST` | `/api/chat` | Mengirim pertanyaan ke pipeline RAG. | Wajib login |
| `POST` | `/api/chat/reset` | Menghapus riwayat chat pengguna. | Wajib login |

### Struktur Proyek

```
├── api/
│   ├── main.py              # FastAPI: auth, profil, dan chat
│   ├── auth.py              # Password, sesi, dan cookie
│   ├── db.py                # Engine dan sesi SQLite
│   ├── models.py            # Tabel user, auth_sessions, profiles, chat_messages
│   └── chat_history.py      # Riwayat chat per pengguna dari SQLite
├── data/
│   ├── raw/                 # 2 PDF sumber
│   └── kuesioner.json       # Data kuesioner (hasil ekstrak)
├── evaluation/              # Skrip dan data evaluasi yang sudah di-commit
│   ├── eval_common.py
│   ├── evaluate_ablation.py
│   ├── evaluate_kualitas.py
│   ├── test_batch.py
│   └── data/                # Label, pertanyaan, hasil, dan ringkasan evaluasi
├── frontend/                # Next.js web UI
│   ├── public/
│   ├── src/app/             # Route /, /login, /register, /kuesioner, /home
│   ├── src/components/      # Komponen antarmuka
│   ├── src/context/         # State auth, profil, dan chat
│   ├── src/data/            # Data statis (FAQ, sumber)
│   ├── src/lib/             # Client API dan util
│   ├── next.config.ts       # Proxy /api dan timeout 300 detik
│   └── README.md
├── scripts/
│   ├── build_index.py       # Bangun vector store dari PDF
│   └── cek_chunk.py         # Inspeksi isi ChromaDB
├── src/
│   ├── rag/
│   │   ├── chain.py         # RAG pipeline utama
│   │   ├── prompts.py       # Prompt untuk LLM
│   │   ├── store.py         # Interface ChromaDB
│   │   └── history.py       # Fallback history in-memory
│   ├── document/
│   │   ├── loader.py        # Load PDF
│   │   └── splitter.py      # Chunking dokumen
│   └── kuesioner/
│       ├── data.py          # Load data kuesioner
│       └── extract.py       # Ekstrak PDF kuesioner
├── cli.py                   # Terminal client
├── config.py                # Konfigurasi (model, chunk size, dll)
├── Manual_Book.pdf          # Dokumen manual tambahan (tidak diindeks)
├── README.md
├── requirements.txt
├── requirements.lock
└── .env.example
```

### Catatan Penting

- File `.env`, `data/app.db`, file WAL/SHM (`data/app.db-wal`, `data/app.db-shm`), dan folder `chroma_db/` sudah di-*gitignore* — tidak perlu diatur ulang.
- `Manual_Book.pdf` disimpan di root sebagai dokumen tambahan dan tidak dipakai sebagai sumber RAG. Dua PDF sumber tetap berada di `data/raw/` dengan total 1.082 chunk.
- Frontend production (`npm start`) bisa dipakai offline setelah `npm run build` dilakukan sekali saat online.
- Model embedding (`BAAI/bge-m3`) akan ter-download otomatis saat `build_index.py` pertama kali dijalankan.
- Default retriever: similarity search dengan k=10.
- Skrip dan data evaluasi yang sudah di-commit tersedia di folder `evaluation/`.
- Semua proses berjalan lokal — tidak perlu koneksi internet setelah Ollama dan embedding model ter-download.
