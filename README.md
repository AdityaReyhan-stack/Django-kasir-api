# 🧾 Kasir API (Backend)

Backend sistem kasir sederhana menggunakan Django REST Framework.

---

## 🚀 Fitur Utama

- CRUD Produk
- Transaksi penjualan
- Detail transaksi (multi item)
- Perhitungan total otomatis
- Pengurangan & pengembalian stok otomatis

---

## 🛠️ Teknologi

- Python
- Django
- Django REST Framework
- SQLite

---

## 📦 Struktur Database

- **Product** → menyimpan data barang
- **Transaction** → menyimpan transaksi utama
- **TransactionItem** → detail barang dalam transaksi

---

## 🔗 Endpoint API

### Produk
- GET `/api/products/`
- POST `/api/products/`

### Transaksi
- GET `/api/transactions/`
- POST `/api/transactions/`
- DELETE `/api/transactions/{id}/`

---

## 🧪 Contoh Request

### Tambah Produk
```json
{
  "name": "Indomie",
  "price": 3000,
  "stock": 100
}
Transaksi
{
  "user": 1,
  "items": [
    {
      "product": 1,
      "quantity": 2,
      "price": 0
    }
  ]
}

⚙️ Cara Menjalankan
pip install django djangorestframework
python manage.py migrate
python manage.py runserver

👨‍💻 Author
Aditya Reyhan A.P
