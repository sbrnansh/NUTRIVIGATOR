# NUTRIVIGATOR
Aplikasi web rekomendasi diet berbasis LLM. Pengguna mengisi data diri lewat form, lalu sistem memberikan rekomendasi restoran, menu sarapan, menu makan malam, dan jenis olahraga.

## Tech Stack
- Python 3.10
- Flask
- LangChain
- Groq API (model `llama-3.3-70b-versatile`)

## Input
Usia, gender, berat badan, tinggi badan, vegetarian atau non-vegetarian, riwayat penyakit, wilayah, alergi, dan preferensi jenis makanan.

## Output
- Rekomendasi restoran
- Menu sarapan
- Menu makan malam
- Rekomendasi olahraga

## Struktur Folder
```
NUTRIVIGATOR/
├── app.py                  # aplikasi web Flask
├── main.py                 # versi terminal untuk testing
├── requirements.txt
├── templates/
│   ├── index.html          # halaman form input
│   └── result.html         # halaman hasil rekomendasi
└── ytta/
    └── secret.toml.example # contoh format API key
```

## Cara Menjalankan
1. Clone atau download repo ini
2. Buat virtual environment dan install library
   ```bash
   python -m venv nutri_env
   nutri_env\Scripts\activate
   pip install -r requirements.txt
   ```
3. Buat API key di [console.groq.com](https://console.groq.com)
4. Buat file `ytta/secret.toml` dengan isi:
   ```toml
   LLM_API_KEY = "api_key_groq_kamu"
   ```
5. Jalankan aplikasi
   ```bash
   python app.py
   ```
6. Buka `http://127.0.0.1:5000` di browser

> File `ytta/secret.toml` jangan di-upload ke GitHub karena berisi API key.
