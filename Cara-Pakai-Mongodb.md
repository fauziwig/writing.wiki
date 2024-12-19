Welcome to the writing wiki!

## Relational DB vs Document DB (mongodb)
Database - Database
Tabel - Collection
Column - Field 
Row, Record - Document (JSON, XML)
Join Table - Embedded document, reference
SQL - Javascript (mongodb)

## install mongodb
- masuk [mongodb.com/try/download/community](mongodb.com/try/download/community) 
- download mongodb dalam bentuk achive file
- pilih windows, packagenya: zip, version: (current)

## jalankan mongodb 
- buat folder untuk simpan data mongodb, contoh: folder 'data', foldernya di dalam folder 'bin'
- gunakan perintah bin/mongod --dbpath=lokasi/folder/data
- untuk stop, klik ctrl+C

## mongodb client / mongodb compass
- ga seperti mysql, mongodb berjalan sebagai server aja
- jika ingin konek ke mongodb, harus pake aplikasi client 
- pake aplikasi, mongodb compass 
- [mongodb.com/products/compass](mongodb.com/products/compass)

## mongo client 
- setelah install app client, kita bisa konek ke mongodb server

## konek ke mongodb server 
- masuk ke folder hasil ekstrak 'mongodb-windows-x86_64-8.0.4'
- masuk sampai folder bin
- ketik perintah mongod --dbpath=data

# menggunakan mongodb shell 
- mongodb shell untuk memberikan perintah untuk membuat database/manipulasi database
- extract archive yg sudah didownload, masuk sampai ke folder 'bin' 
- beri perintah 'mongosh mongodb://host:port/namadatabase'




 

