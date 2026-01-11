# 🤖 Chatbot Reservasi Restoran (NLP Project)

Proyek ini adalah sistem **Chatbot Reservasi Restoran** berbasis web yang menggunakan teknologi *Natural Language Processing* (NLP) dan *Generative AI*. 

Dibangun untuk memenuhi Tugas Akhir Mata Kuliah NLP, chatbot ini mampu menangani percakapan multi-turn, melakukan *slot filling* (melengkapi data reservasi), dan menyimpan log percakapan secara otomatis.

## 🚀 Fitur Utama

* **Smart Reservation:** Menerima pesanan meja dengan bahasa alami (Bahasa Indonesia).
* **Contextual Understanding:** Menggunakan LLM (LLaMA-3 via Groq) untuk memahami konteks percakapan.
* **Slot Filling:** Otomatis menanyakan data yang kurang (Nama, Jam, Jumlah Orang).
* **Auto-Logging:** Menyimpan riwayat percakapan dan data reservasi ke file CSV (`log_percakapan_uas.csv`).
* **Responsive UI:** Antarmuka chat modern menggunakan React + Vite.

## 🛠️ Teknologi yang Digunakan

* **Frontend:** React.js, Vite, Tailwind CSS (opsional jika pakai), Axios/Fetch.
* **Backend:** Python Flask.
* **AI Engine:** Groq API (Model: `llama-3.3-70b-versatile`).
* **Data Storage:** CSV (Simple Logging).

## 📂 Struktur Folder

```bash
├── chatbot/             # Folder Frontend (React)
├── api_nlp.ipynb        # Kode Backend (Jupyter Notebook)
├── requirements.txt     # Daftar library Python
└── log_percakapan_uas.csv # File log output
