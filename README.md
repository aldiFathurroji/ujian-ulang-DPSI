# Backend JWT Authentication

Backend sederhana untuk autentikasi menggunakan JWT (JSON Web Token) dengan Express.js.

## Instalasi

1. Install dependencies:
```bash
npm install
```

2. Jalankan server:
```bash
# Mode production
npm start

# Mode development (dengan auto-restart)
npm run dev
```

Server akan berjalan di `http://localhost:3000`

## API Endpoints

### 1. Registrasi User
**POST** `/register`

Body (JSON):
```json
{
  "username": "aldi",
  "password": "123456"
}
```

Response:
```json
{
  "message": "User berhasil registrasi"
}
```

### 2. Login User
**POST** `/login`

Body (JSON):
```json
{
  "username": "aldi",
  "password": "123456"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 3. Akses Data Terproteksi
**GET** `/protected`

Headers:
```
Authorization: Bearer <token_dari_login>
```

Response:
```json
{
  "message": "Halo aldi, ini data rahasia!"
}
```

## Testing dengan Postman/Thunder Client

### Registrasi
- Method: POST
- URL: `http://localhost:3000/register`
- Headers: `Content-Type: application/json`
- Body: 
```json
{
  "username": "aldi",
  "password": "123456"
}
```

### Login
- Method: POST
- URL: `http://localhost:3000/login`
- Headers: `Content-Type: application/json`
- Body:
```json
{
  "username": "aldi",
  "password": "123456"
}
```

### Akses Data Proteksi
- Method: GET
- URL: `http://localhost:3000/protected`
- Headers: 
  - `Content-Type: application/json`
  - `Authorization: Bearer <token_dari_login>`

## Dependencies

- **express**: Framework server HTTP
- **jsonwebtoken**: Untuk membuat & memverifikasi JWT
- **bcryptjs**: Untuk hash password
- **body-parser**: Untuk parsing request body
- **nodemon**: Untuk auto-restart saat development (dev dependency)

## Keamanan

⚠️ **Peringatan**: SECRET_KEY dalam kode ini hanya untuk demo. Untuk production, gunakan environment variable dan key yang lebih aman. 