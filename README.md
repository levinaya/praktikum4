# siperpus

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Run End-to-End Tests with [Playwright](https://playwright.dev)

```sh
# Install browsers for the first run
npx playwright install

# When testing on CI, must build the project first
npm run build

# Runs the end-to-end tests
npm run test:e2e
# Runs the tests only on Chromium
npm run test:e2e -- --project=chromium
# Runs the tests of a specific file
npm run test:e2e -- tests/example.spec.ts
# Runs the tests in debug mode
npm run test:e2e -- --debug
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```
# 📚 SiPerpus - Komponen Vue
## 📦 Daftar Komponen
### 1. AppHeader.vue
Komponen header utama aplikasi.
Fungsi:
- Navigasi halaman
- Search buku
- Menu user
### 2. KartuBuku.vue
Komponen untuk menampilkan data buku dalam bentuk kartu.
Props:
- buku (Object)
Event:
- lihat-detail
- pinjam
### 3. DataList.vue
Komponen reusable untuk menampilkan list data.
Props:
- items (Array)
Slot:
- default → isi data
- empty → jika data kosong
### 4. Button.vue
Komponen tombol dari shadcn UI.
### 5. Input.vue
Komponen input dari shadcn UI.
### 6. Card.vue
Komponen container kartu.
### 7. Badge.vue
Komponen label kecil (status/kategori).
### 8. DropdownMenu.vue
Komponen dropdown menu untuk user profile.
## 🚀 Cara Menjalankan
```bash
npm install
npm run dev
