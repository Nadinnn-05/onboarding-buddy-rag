# Onboarding Buddy System

Chatbot **RAG** (Retrieval-Augmented Generation) di Langflow yang membantu karyawan baru dengan menjawab pertanyaan berdasarkan dokumen perusahaan.

## Alur kerja

**1. Menyimpan dokumen**

```mermaid
flowchart LR
    A[Read File: PDF] --> B[Split Text] --> C[(Astra DB)]
```

**2. Menjawab pertanyaan**

```mermaid
flowchart LR
    Q[Chat Input] --> S[(Astra DB: cari konteks)] --> P[Parser] --> T[Prompt Template] --> M[Language Model] --> O[Chat Output]
    Q --> T
```

## Teknologi

- Langflow 1.13.1
- Astra DB (vector store)
- Google Gemini (`gemini-3.8-flash`)

## Cara menjalankan

1. Impor file JSON ke Langflow.
2. Isi token Astra DB dan pilih database serta collection di kedua komponen Astra DB.
3. Masukkan Google API key di komponen Language Model.
4. Unggah PDF referensi di Read File, lalu jalankan alur penyimpanan.
5. Buka Playground dan ajukan pertanyaan.

## Pembuat

Nadin, Politeknik Negeri Madiun. Proyek contoh dengan data IBM.
