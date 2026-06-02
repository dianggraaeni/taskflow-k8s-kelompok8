# Laporan Tugas 6 — Namespace Isolation

## Konteks Insiden

Tim development sedang melakukan eksperimen dan pengujian pada environment development. Tanpa isolasi yang baik, kesalahan pada environment development berisiko mempengaruhi aplikasi production yang sedang digunakan pengguna.

---

## Solusi Kubernetes

Kubernetes menyediakan fitur **Namespace** untuk memisahkan resource antar environment. Pada proyek ini digunakan dua namespace:

* `taskflow-prod`
* `taskflow-dev`

Dengan namespace, Deployment, Service, dan Pod pada development tidak akan mempengaruhi resource yang berada pada production.

---

## Langkah Pengujian

### 1. Memastikan kedua namespace aktif

```bash
kubectl get pods -n taskflow-dev
kubectl get pods -n taskflow-prod
```

Hasil menunjukkan kedua namespace memiliki Pod yang berjalan normal.

### 2. Simulasi gangguan pada development

```bash
kubectl delete pods --all -n taskflow-dev
```

Seluruh Pod pada namespace development dihapus.

### 3. Verifikasi production

```bash
kubectl get pods -n taskflow-prod
```

Hasil menunjukkan seluruh Pod pada namespace production tetap berstatus **Running**.

---

## Hasil Pengujian

| Pengujian                             | Hasil         |
| ------------------------------------- | ------------- |
| Pod development dihapus               | Berhasil      |
| Pod production terdampak              | Tidak         |
| Pod development dibuat ulang otomatis | Ya            |
| Status production setelah pengujian   | Tetap Running |

---

## Bukti Isolasi

* Namespace `taskflow-dev` menggunakan Service pada port `30081`
* Namespace `taskflow-prod` menggunakan Service pada port `30080`
* Aplikasi development menampilkan:

```text
Halo dari TaskFlow DEV!
```

* Aplikasi production tetap berjalan normal tanpa perubahan.

---

## Kesimpulan

Namespace Kubernetes berhasil mengisolasi environment development dan production. Gangguan yang terjadi pada namespace development tidak mempengaruhi aplikasi production, sehingga aktivitas pengembangan dapat dilakukan dengan aman tanpa mengganggu layanan yang sedang digunakan pengguna.
