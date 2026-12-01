# Bintang Sinaga | Portfolio

Portfolio ini dibuat dengan React dan Vite, lalu disajikan sebagai static site
menggunakan Nginx di dalam Docker.

## Menjalankan secara lokal

```bash
npm ci
npm run dev
```

## Build dan push ke Docker Hub

Pastikan Docker sudah terpasang dan ganti `DOCKERHUB_USERNAME` dengan username
Docker Hub Anda:

```bash
docker login
docker build -t DOCKERHUB_USERNAME/portofolio:latest .
docker push DOCKERHUB_USERNAME/portofolio:latest
```

Untuk menjalankan image secara lokal setelah build:

```bash
docker run --rm -p 8080:80 DOCKERHUB_USERNAME/portofolio:latest
```

Buka <http://localhost:8080> untuk melihat aplikasi.

Image menggunakan multi-stage build: Node.js hanya digunakan untuk menghasilkan
file produksi, sedangkan container akhirnya menggunakan Nginx. Konfigurasi Nginx
juga mendukung fallback routing untuk halaman aplikasi.
