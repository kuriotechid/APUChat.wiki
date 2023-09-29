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

# Use Case: {Nama Use Case}
*Use case ini bertujuan untuk mendokumentasikan proses {deskripsi singkat tentang use case}.*

## 1. Informasi Dasar
- **ID Use Case:** UC-{Nomor ID Use Case}
- **Nama Use Case:** menggunakan branch baru dari remote repository 
- **Deskripsi Singkat:** {Deskripsi singkat tentang use case ini}

## 2. Aktor
- **Aktor Utama:** {Aktor utama yang terlibat dalam use case ini}
- **Aktor Pendukung:** {Aktor lain yang mendukung atau terlibat dalam use case ini}

## 3. Prakondisi
- terdapat perubahan / penambahan branch baru pada remote repository yang dilakukan di komputer lain  

## 4. Alur Utama
{Gunakan format berikut untuk setiap langkah dalam alur utama.}

1. {Aktor} {aksi yang dilakukan aktor}.
2. {Sistem} {respons sistem terhadap aksi aktor}.
3. {dan seterusnya}

## 5. Alur Alternatif
{Deskripsikan alur alternatif yang mungkin terjadi selama use case ini.}

### 5.1 {Nama Alur Alternatif}
{Deskripsi alur alternatif, dengan langkah-langkah yang terlibat}

## 6. Paskakondisi
- {komputer lain / workstation di lab  / laptop mendapatkan dan menggunakan branch baru}

## 7. Catatan Tambahan
- {Catatan atau keterangan tambahan terkait use case ini}

## 8. Diagram Use Case (Opsional)
{Tambahkan diagram use case jika ada, atau hapus bagian ini jika tidak ada diagram.}



### Deployment ke server
git clone -b apuchat1.0 https://github.com/kuriotechid/APUChat.git APUChat


