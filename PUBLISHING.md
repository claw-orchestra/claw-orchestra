# Panduan Lengkap: Publish SDK ke npm

Panduan step-by-step untuk mempublikasikan `@claw-orchestra/sdk` ke npm registry.

---

## Prerequisites

- **Node.js 22+** terinstall
- **Git** terinstall
- **Akun npm** — daftar gratis di [npmjs.com/signup](https://www.npmjs.com/signup)
- **Akun GitHub** — untuk hosting kode dan CI/CD

---

## Step 1: Buat Akun npm & Login

```bash
# Daftar di https://www.npmjs.com/signup (jika belum punya)
# Verifikasi email kamu

# Login dari terminal
npm login

# Ikuti prompt: username, password, email, OTP (jika 2FA aktif)
# Jika berhasil, akan muncul:
# Logged in as <username> on https://registry.npmjs.org/
```

**Enable 2FA (sangat disarankan):**
- Buka npmjs.com → Profile → Security → Enable 2FA
- Pilih "Require two-factor authentication for authorization and publishing"

---

## Step 2: Pilih Nama Package

SDK ini menggunakan **scoped package**: `@claw-orchestra/sdk`.

Ada 2 opsi:

### Opsi A: Pakai scope username kamu (gratis)

```bash
# Rename di package.json:
# "@claw-orchestra/sdk" → "@your-npm-username/claw-orchestra-sdk"
```

Setiap npm username otomatis punya scope. Jika username kamu `johndoe`, maka `@johndoe/claw-orchestra-sdk` langsung milik kamu.

### Opsi B: Buat npm Organization (untuk scope `@claw-orchestra`)

```bash
# 1. Buka https://www.npmjs.com/org/create
# 2. Buat org bernama "claw-orchestra"
# 3. Org scope gratis untuk public packages
```

> **Cek apakah nama sudah dipakai:**
> ```bash
> npm view @claw-orchestra/sdk
> # Jika "404 Not Found" → nama tersedia!
> ```

---

## Step 3: Setup Repository GitHub

```bash
cd claw-orchestra

# Inisialisasi git
git init
git add .
git commit -m "feat: initial SDK implementation"

# Buat repo di GitHub (pakai GitHub CLI atau manual)
gh repo create claw-orchestra --public --source=. --push

# Atau manual:
git remote add origin https://github.com/claw-orchestra/claw-orchestra.git
git branch -M main
git push -u origin main
```

Update `repository`, `homepage`, dan `bugs` di `package.json` dengan URL GitHub kamu yang sebenarnya.

---

## Step 4: Install Dependencies & Build

```bash
# Install semua dependencies
npm install

# Build TypeScript → JavaScript (output ke dist/)
npm run build

# Jalankan tests
npm test

# Typecheck
npm run typecheck
```

Pastikan folder `dist/` terisi dengan file `.js` dan `.d.ts`.

---

## Step 5: Cek Isi Package Sebelum Publish

```bash
# Lihat file apa saja yang akan di-publish
npm pack --dry-run
```

Output seharusnya hanya berisi:
```
dist/          ← compiled JS + type declarations
LICENSE        ← MIT license
README.md      ← documentation
package.json   ← metadata
```

**JANGAN** sampai ada: `src/`, `tests/`, `node_modules/`, `.env`, dll.

File `.npmignore` dan field `"files"` di `package.json` mengontrol ini.

```bash
# Buat actual tarball untuk inspeksi
npm pack

# Ini menghasilkan: claw-orchestra-sdk-0.1.0.tgz
# Bisa diekstrak untuk verifikasi: tar -xzf *.tgz
```

---

## Step 6: Test Lokal Sebelum Publish

```bash
# Dari project lain, install package dari path lokal
cd /path/to/test-project
npm install /path/to/claw-orchestra

# Atau pakai npm link
cd claw-orchestra
npm link

cd /path/to/test-project
npm link @claw-orchestra/sdk
```

Buat file test:
```typescript
import { Orchestra, defineAgents } from "@claw-orchestra/sdk";

const team = defineAgents({
  principal: {
    id: "lead",
    name: "Lead",
    soul: "test",
    canDelegateTo: ["dev"],
  },
  specialists: [
    { id: "dev", name: "Dev", soul: "test" },
  ],
});

console.log("✅ Import works! Agents:", team.specialists.length);
```

---

## Step 7: Publish ke npm! 🚀

### Opsi A: Manual Publish (Pertama Kali)

```bash
cd claw-orchestra

# Build ulang
npm run build

# Publish (--access public WAJIB untuk scoped packages)
npm publish --access public
```

Jika berhasil:
```
+ @claw-orchestra/sdk@0.1.0
```

**Cek di browser:** `https://www.npmjs.com/package/@claw-orchestra/sdk`

### Opsi B: Automated Publish dengan Changesets + GitHub Actions (Recommended)

SDK ini sudah dilengkapi dengan setup Changesets dan GitHub Actions workflows.

```bash
# 1. Install changesets (sudah di devDependencies)
npm install

# 2. Inisialisasi (jika belum)
npx changeset init

# 3. Setiap kali ada perubahan, buat changeset:
npx changeset

# Pilih: patch / minor / major
# Tulis deskripsi perubahan
# Ini membuat file markdown di .changeset/

# 4. Commit dan push
git add .
git commit -m "feat: add new feature"
git push

# 5. GitHub Actions otomatis:
#    - Membuat "Version Packages" PR
#    - Saat PR di-merge → auto publish ke npm
```

**Setup npm token untuk GitHub Actions:**

```bash
# 1. Buat Access Token di npm
#    npmjs.com → Profile → Access Tokens → Generate New Token
#    Pilih "Automation" type (untuk CI/CD)

# 2. Tambahkan ke GitHub Secrets
#    Repo → Settings → Secrets → Actions → New Repository Secret
#    Name: NPM_TOKEN
#    Value: <paste token dari npm>
```

---

## Step 8: Update & Versioning

### Manual:
```bash
# Patch (0.1.0 → 0.1.1) — bug fixes
npm version patch
npm publish --access public

# Minor (0.1.0 → 0.2.0) — new features, backward compatible
npm version minor
npm publish --access public

# Major (0.1.0 → 1.0.0) — breaking changes
npm version major
npm publish --access public
```

### Dengan Changesets (recommended):
```bash
# Setelah membuat perubahan:
npx changeset
# → pilih severity → tulis deskripsi

# Apply version bump:
npx changeset version

# Publish:
npx changeset publish

# Atau biarkan GitHub Actions yang handle (auto via PR merge)
```

---

## Step 9: Setelah Publish

### Verifikasi

```bash
# Install dari npm (project lain)
npm install @claw-orchestra/sdk

# Cek info
npm info @claw-orchestra/sdk
```

### Badge untuk README

```markdown
[![npm version](https://badge.fury.io/js/%40claw-orchestra%2Fsdk.svg)](https://www.npmjs.com/package/@claw-orchestra/sdk)
[![CI](https://github.com/claw-orchestra/claw-orchestra/actions/workflows/ci.yml/badge.svg)](https://github.com/claw-orchestra/claw-orchestra/actions)
```

### Promote

- Share di OpenClaw Discord/community
- Post di X/Twitter
- Submit ke ClawHub skill registry
- Tulis blog post tentang SDK

---

## Checklist Sebelum Publish

```
[ ] npm login berhasil
[ ] package.json: name, version, description, author, license ✅
[ ] package.json: repository, homepage, bugs URLs valid ✅
[ ] package.json: "files" field hanya include dist/ ✅
[ ] package.json: "main" dan "types" mengarah ke dist/ ✅
[ ] README.md lengkap dengan contoh penggunaan ✅
[ ] LICENSE file ada ✅
[ ] npm run build sukses tanpa error ✅
[ ] npm test passed ✅
[ ] npm pack --dry-run hanya menunjukkan file yang dibutuhkan ✅
[ ] Test lokal (npm link) berjalan ✅
[ ] .npmignore mengecualikan src/, tests/, dll ✅
[ ] GitHub repo public dan up to date ✅
[ ] NPM_TOKEN sudah di GitHub Secrets (untuk CI/CD) ✅
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `403 Forbidden` saat publish | Pastikan sudah `npm login` dan punya akses ke scope/org |
| `402 Payment Required` | Scoped package default private. Tambah `--access public` |
| `ENEEDAUTH` | Jalankan `npm login` ulang |
| `EPUBLISHCONFLICT` | Version sudah ada. Bump version dulu: `npm version patch` |
| `dist/` kosong | Jalankan `npm run build` dulu |
| Types tidak terdeteksi | Pastikan `"types": "dist/index.d.ts"` di package.json |
| GitHub Actions gagal publish | Cek NPM_TOKEN di repo Settings → Secrets |

---

## Ringkasan Command

```bash
# First time setup
npm login                          # Login ke npm
npm run build                      # Build TypeScript
npm pack --dry-run                 # Preview isi package
npm publish --access public        # Publish!

# Subsequent updates
npx changeset                      # Buat changeset
npx changeset version              # Apply version bump
npm run build                      # Rebuild
npx changeset publish              # Publish update

# Atau cukup push ke GitHub dan biarkan CI/CD handle semuanya
git push origin main
```

**Selamat! SDK kamu sekarang ada di npm** 🎉🦞
