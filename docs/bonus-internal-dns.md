# Bonus Task — Internal DNS Communication

## Tujuan

Mendemonstrasikan komunikasi antar service di dalam cluster Kubernetes menggunakan DNS internal tanpa menggunakan alamat IP secara langsung.

---

## Implementasi

Ditambahkan service kedua bernama:

- auth-api

Resource yang dibuat:

- auth-deployment.yaml
- auth-service.yaml

Service menggunakan tipe:

```yaml
type: ClusterIP
```

sehingga hanya dapat diakses dari dalam cluster.

---

## Langkah Pengujian

Membuat pod tester:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  -n taskflow-prod \
  -- sleep 3600
```

Masuk ke pod:

```bash
kubectl exec -it dns-test -n taskflow-prod -- sh
```

Memverifikasi DNS:

```bash
nslookup auth-api
```

Hasil menunjukkan bahwa Kubernetes berhasil menerjemahkan nama service menjadi DNS internal:

```text
auth-api.taskflow-prod.svc.cluster.local
```

Menguji komunikasi:

```bash
wget -qO- http://auth-api
```

Output:

```text
Halo dari Auth API!
```

---

## Kesimpulan

Kubernetes menyediakan DNS internal yang memungkinkan komunikasi antar service menggunakan nama service tanpa perlu mengetahui alamat IP. Pengujian berhasil membuktikan bahwa service `auth-api` dapat diakses melalui DNS internal Kubernetes.