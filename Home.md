### Langkah membuat branch baru (dilakukan di lingkungan pengembangan)
```
git pull gventuri main 

git checkout -b apuchat1.0 gventuri/main
git fetch

git checkout apu -- workspace/ .gitignore   
git add workspace/ .gitignore   
git commit -m "Use workspace directory and .gitignore from apu branch"   
```
### Push ke remote repository 
`git push origin apuchat1.0`

# Use Case: {menambah branch baru di local repository}
*Use case ini bertujuan untuk mendokumentasikan proses penambahan branch baru di repository lokal.*

## 1. Informasi Dasar
- **ID Use Case:** UC-{Nomor ID Use Case}
- **Nama Use Case:** menggunakan branch baru dari remote repository 
- **Deskripsi Singkat:** {Deskripsi singkat tentang use case ini}

## 2. Aktor
- **Aktor Utama:** {Aktor utama yang terlibat dalam use case ini}
- **Aktor Pendukung:** {Aktor lain yang mendukung atau terlibat dalam use case ini}

## 3. Prakondisi
- {Prakondisi yang harus dipenuhi sebelum use case ini dapat dimulai}
- terdapat perubahan / penambahan branch baru pada remote repository yang dilakukan di komputer lain
- sudah membuka pycharm dan masuk ke direktory project   

## 4. Alur Utama
{Gunakan format berikut untuk setiap langkah dalam alur utama.}

```
git fetch origin 
git branch -a 
git checkout -b apuchat1.0 origin/apuchat1.0
```
## 5. Alur Alternatif
{Deskripsikan alur alternatif yang mungkin terjadi selama use case ini.}
```
git pull origin apuchat1.0
```
### 5.1 {Nama Alur Alternatif}
{Deskripsi alur alternatif, dengan langkah-langkah yang terlibat}

## 6. Paskakondisi
{Deskripsi kondisi yang harus dipenuhi setelah use case selesai}

- komputer lain / workstation di lab  / laptop mendapatkan dan menggunakan branch baru

## 7. Catatan Tambahan
- {Catatan atau keterangan tambahan terkait use case ini}

## 8. Diagram Use Case (Opsional)
{Tambahkan diagram use case jika ada, atau hapus bagian ini jika tidak ada diagram.}



### Deployment ke server
git clone -b apuchat1.0 https://github.com/kuriotechid/APUChat.git APUChat


