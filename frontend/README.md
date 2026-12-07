# Wordvest Frontend

Antarmuka web Wordvest berbasis **Next.js 16** dan **React 19**. Frontend menangani registrasi/login, kuesioner profil risiko, Chat AI, FAQ, dan halaman sumber data. Data akun, profil, serta riwayat chat disimpan oleh API FastAPI di SQLite.

## Prasyarat

- Node.js yang kompatibel dengan Next.js 16
- API FastAPI berjalan di `http://127.0.0.1:8000`
- Untuk fitur Chat AI: Ollama dan indeks ChromaDB sudah siap

## Menjalankan

```bash
cd frontend
npm install
npm run dev
```

Buka `http://localhost:3000`.

Frontend mem-proxy `/api` ke `http://127.0.0.1:8000` melalui `next.config.ts`. Jangan mengakses API langsung dari browser agar cookie sesi tetap satu origin.

## Route

| Route | Fungsi |
| --- | --- |
| `/login` | Login akun. Pengguna yang sudah login diarahkan ke `/`. |
| `/register` | Registrasi akun baru. Setelah berhasil, pengguna otomatis login. |
| `/` | Gate onboarding: profil ada → `/home`, profil belum ada → `/kuesioner`. |
| `/kuesioner` | Pengisian dan pengulangan kuesioner profil risiko. |
| `/home` | Halaman utama. Pengguna tanpa profil diarahkan ke `/kuesioner`. |

## Autentikasi dan Data

- Login memakai cookie `HttpOnly` bernama `wordvest_session`.
- Frontend mengirim request dengan `credentials: "include"`.
- Profil risiko dan riwayat chat dimuat dari API setelah pengguna terautentikasi.
- Jumlah chunk pada halaman sumber diatur di `src/data/sumber.ts`: 1.073 chunk buku + 9 chunk kuesioner = 1.082 chunk total.

## Perintah

```bash
npm run dev      # development
npm run lint     # ESLint
npm run build    # build produksi
npm start        # jalankan hasil build
```

Untuk demo offline, jalankan `npm run build` sekali saat masih online karena proses build membutuhkan font Google, lalu gunakan `npm start`.

## Struktur Singkat

```text
src/
├── app/            # route Next.js
├── components/     # komponen halaman dan chat
├── context/        # auth, chat, dan state profil
├── data/           # data statis (FAQ, sumber)
└── lib/            # client API dan util
```
