# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Build dan push ke Docker Hub

Workflow GitHub Actions pada branch `main` akan membuat dan mengirim image
`NAMA_USER_DOCKERHUB/portofolio` dengan tag `latest` dan tag commit. Tambahkan
dua repository secrets di **Settings → Secrets and variables → Actions**:

- `DOCKERHUB_USERNAME`: username Docker Hub.
- `DOCKERHUB_TOKEN`: Docker Hub access token dengan izin untuk push.

Untuk build dan push secara manual dari root proyek, ganti `NAMA_USER_DOCKERHUB`
dengan username Docker Hub:

```sh
docker login -u NAMA_USER_DOCKERHUB
docker build -t NAMA_USER_DOCKERHUB/portofolio:latest .
docker push NAMA_USER_DOCKERHUB/portofolio:latest
```

Jalankan image lokal dengan:

```sh
docker run --rm -p 8080:80 NAMA_USER_DOCKERHUB/portofolio:latest
```

Lalu buka `http://localhost:8080`.
