# DevSecOps : Netflix Clone CI-CD with Monitoring | Email

![topology-Netflix](./image/image.png)

## Troubleshoot

1. ubuntu@ip-172-31-6-92:~$ sudo systemctl start node_exportter
Failed to start node_exportter.service: Unit node_exportter.service not found.

- Sebelumnya ada command 
```bash
sudo mv \
  node_exporter-1.6.1.linux-amd64/node_exporter \
  /usr/local/bin/
```
- tibanya itu menyebabkan seluruh folder node expoerter yang sudah di export masuk ke direktori konfigurasi `/usr/local/bin`

- fix 
```bash
cd /usr/local/bin/node_exporter-1.6.1.linux-amd64
sudo mv node_exporter /usr/local/bin
cd ..
sudo rm -rf node_exporter-1.6.1.linux-amd64/
```

2. Output logs stuck di Sonarqube scan


Sebenarnya jenkins dan sonarqube sudah berhasil, namun sonarqube tidak memberikan jawaban kembali memgenai Aplikasi yang telah di scan. Fix error cek konfigurasi webhook sonarqube. Administration --> Configuration --> Webhook.


3. Error node: error while loading shared libraries: libatomic.so.1: cannot open shared object file: No such file or directory.


Ini bukan masalah script yang error, namun ersi Node.js terbaru yang diunduh oleh Jenkins ternyata membutuhkan sebuah komponen kecil dari Linux bernama libatomic1 agar bisa berjalan. Fix
```bash
sudo apt-get update
sudo apt-get install libatomic1 -y
```

4. dial tcp 172.31.6.92:6443: connect: connection refused


Pipeline mengalami error pada saat melakukan deployment ke Cluster Kubernetes, berikut logsnya 
```bash
+ kubectl apply -f deployment.yml
error: error validating "deployment.yml": error validating data: failed to download openapi: Get "https://172.31.6.92:6443/openapi/v2?timeout=32s": dial tcp 172.31.6.92:6443: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
```
Jika kita cek di cluster dengan memasukan command berikut
```bash
ubuntu@K8s-Master:~$ kubectl get nodes
The connection to the server 172.31.6.92:6443 was refused - did you specify the right host or port?
```
Berarti errornya ada 2 kemungkinan yaitu: 
 - Jika instance pernah restart atau mati, kemungkinan saat menyala ipnya berubah, jadi cek ip nya dengan command:
 ```bash
hostname -I
 ```
 - Kedua, kemungkinan Cluster Kubernetes mati dikarenakan fitur Swap memory Ubuntu menyala otomatis setelah server di-restart. Begitu swap dimatikan Kubernetes akan menyala, fix:
 ```bash
 sudo systemctl restart kubelet
 sudo systemctl status kubelet
 ```