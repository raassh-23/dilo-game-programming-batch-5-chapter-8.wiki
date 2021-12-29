# Content Version History
|Time|Ver|Author|Changes|
|----|---|------|-------|
|3-12-2021|v.0.1|Rauf|Initial Document|
|27-12-2021|v0.2|Rauf|Add Introduction|
|27-12-2021|v0.3|Rauf|Add Technical Overview|
|28-12-2021|v0.4|Rauf|Add Technical Feature|
|28-12-2021|v0.5|Rauf|Add Technical Design|
|29-12-2021|v0.6|Rauf|Add Administrative Data|
|29-12-2021|v0.7|Rauf|Add Reusable Code|
|29-12-2021|v0.8|Rauf|Fix Unity Version|

# Table of Content
* [Content version history](#Content-version-history)
* [Table of Content](#Table-of-Content)
* [Introduction](#Introduction)
    * [Purpose & Objective](#Purpose-&-Objective)
    * [Project Scope](#Project-Scope)
* [Technical Overview](#Technical-Overview)
    * [Target System Requirements](#Target-System-Requirements)
    * [Tools Used](#Tools-Used)
    * [Engines & Middleware](#Engines-&-Middleware)
    * [File Format](#File-Format)
    * [Technical Code](#Technical-Code)
        * [Technical Specification](#Technical-Specification)
* [Technical Feature](#Technical-Feature)
    * [Auto Collect](#Auto-Collect)
    * [Achievement](#Achievement)
    * [Load System](#Load-System)
* [Technical Design](#Technical-Design)
    * [Class Diagram](#Class-Diagram)
    * [Activity Diagram](#Activity-Diagram)
* [Administrative Data](#Administrative-Data)
    * [Firebase](#Firebase)
* [Reusable Codes](#Reusable-Codes)
    * [User Data Module](#User-Data-Module)
    * [Analytics Module](#Analytics-Module)


# Introduction
DIlo Incremental Game adalah game kasual dimana player harus mengumpulkan gold dan mengupgrade resource yang dimiliki. Player akan melakukan tap untuk mengumpulkan gold yang akan digunakan untuk membuka kemudian mengupgrade resource.

## Purpose & Objective
DIlo Incremental Game ditujukan untuk pemain yang suka dengan genre kasual. Game ini memiliki auto collect sehingga juga cocok untuk pemain yang suka bermain sambil bekerja. 

Tujuan utama dari game ini adalah mengumpulkan gold sebanyak mungkin. Untuk mencapai target itu, player dapat meng-tap layar permainan atau dengan menunggu auto collect untuk mendapatkan gold. Selain itu player juga dapat membuka dan mengupgrade resource yang ada untuk meningkatkan nilai yang didapat auto collect.

## Project Scope
Fitur-fitur yang akan diimplementasi di game ini adalah:
- Tap untuk menambah gold
- Auto collect gold
- Unlock dan upgrade resource
- UI untuk gold dan resource yang dimiliki
- Achievement


# Technical Overview

## Target System Requirements
Platform: Android 5.0 API Level 21

RAM: 512 MB

## Tools Used
|Users|Tool|Use|
|-----|----|---|
|Prog|Java SDK|jdk_v1.8.0 and jre_v1.8.0|
|Prog|Unity|Ver 2018.3.3f1|

## Engines & Middleware
Game ini akan dibuat dengan menggunakan game engine Unity.

## File Format
|Name|Extensions|Description|
|----|----------|-----------|
|Image Assets|.png|Images used in game|
|Game Script|.cs|Script used in game|

## Technical Code
### Technical Specification
|   |   |
|---|---|
|Platform|Android Mobile|
|Programming Language|C#|


# Technical Feature
## Auto Collect
Pada game ini, akan terdapat auto collect gold sehingga player dapat bermain sambil melakukan hal lain.

### Implementation 1
Membuat counter yang akan ditambah nilainya dengan deltaTime setiap update pada Game Manager. Jika nilai counter sudah lebih dari satu, maka method yang akan menghitung output resource lalu menambahkan gold dipanggil dan counter direset.

### Implementation 2
Mnggunakan Coroutine yang akan melakukan infinite loop. Di dalam infinite loop tersebut, coroutine akan mereturn waitForSecond dan memanggil method yang akan menghitung output resource lalu menambahkan gold.

### Selected Implementation
Implementasi menggunakan update dipilih karena lebih mudah dan umum diimplementasikan.

## Achievement
Game ini memiliki achievement untuk meningkatkan waktu bermain player dengan menyediakan tantangan yang dapat diselesaikan.

### Implementation 1
Mengecek kondisi achievement di setiap kelas yang berpotensi untuk membuka suatu achievement seperti ketika menambahkan gold atau membuka resource. Jika sudah terpenuhi, maka akan menampilkan achievement tersebut

### Implementation 2
Membuat Achievement Controller yang memiliki method untuk mengecek apakah suatu kondisi achievement dan menampilkan achievement tersebut jika sudah terpenuhi. Method ini bisa dipanggil di kelas lain yang berpotensi untuk membuka suatu achievement

### Selected Implementation
Implementasi menggunakan Achievement Controller dipilih untuk memudahkan maintenance ke depannya. Apabila ada penambahan seperti perubahan atau pengurangan achievement, yang perlu diubah hanyalah Achievement Controller dan kelas yang bersangkutan saja.

## Load System
Game ini akan menyediakan penyimpanan untuk player sehingga player dapat menutup dan menjalankan kembali permainan tanpa mengulang dari awal.

### Implementation 1
Menggunakan PlayerPrefs untuk menyimpan secara lokal string json yang akan berisikan data pemain.

### Implementation 2
Menggunakan Firebase untuk menyimpan string json yang akan berisikan data pemain di cloud.

### Selected Implementation
Kedua solusi diimplementasikan karena memiliki keuntungannya masing-masing. Penyimpanan di lokal bisa dilakukan secara offline tetapi data bisa terhapus apabila device player direset. Penyimpanan di cloud dapat tetap menyimpan data pemain meskipun device tereset tetapi hanya bisa dilakukan jika pemain online.


# Technical Design
## Class Diagram
Berikut adalah class diagram pada game ini:
![Class Diagram](https://raw.githubusercontent.com/raassh-23/dilo-game-programming-batch-5-chapter-8/cloud/Diagram/Class%20Diagram.jpg)

## Activity Diagram
Berikut adalah activity diagram pada game ini:
![Activity Diagram](https://raw.githubusercontent.com/raassh-23/dilo-game-programming-batch-5-chapter-8/cloud/Diagram/Activity%20Diagram.jpg)


# Administrative Data
## Firebase
|Item|Value|Note|
|----|-----|----|
|Firebase Account|muh.nur.abdurrauf@gmail.com|Owner of firebase project|
|Project Name|Dilo-Incremental-Game|Name for the project|
|Project ID|dilo-incremental-game-5dbab|ID for the project|
|Package Name|com.raassh.incrementalgame|Package for app|
|App ID|1:150569611063:android:5435e9fb5e51308f7474b2|ID for the app|


# Reusable Codes
## User Data Module
### Description
Modul ini digunakan untuk menyimpan dan memuat kembali data pemain. Data pemain dapat disimpan di local dengan menggunakan PlayerPrefs ataupun di cloud dengan menggunakan Firebase Storage. Dalam game ini, data yang disimpan adalah jumlah gold dan resource. Data tersebut kemudian disimpan dalam bentuk string JSON dan nantinya akan dilakukan parsing ketika memuat data.

Modul ini terdiri dari `UserDataManager.cs` dan `UserProgressData.cs`.

### How To Use
Pastikan Firebase SDK sudah terimport pada proyek game. Deklarasikan data yang akan disimpan di kelas `UserProgressData.cs` dan pastikan semua progress disimpan di objek kelas tersebut yang ada di `UserDataManager.cs`. Kemudian Game Manager atau kelas lainnya dapat memanggil method `Save` untuk menyimpan data ketika diperlukan. Untuk memuat data user, dapat menggunakan `LoadFromCloud` untuk memuat dari cloud ataupun `LoadFromLocal` untuk memuat dari local storage.

## Analytics Module
### Description
Modul ini digunakan untuk menyimpan data analitik ke Firebase Analytics. Data tersebut dapat berupa event seperti ketika player melakukan unlock resource ataupun user properties seperti jumlah gold player. Data tersebut dapat dilakukan analisis oleh developer untuk mendapatkan insight tentang game dan player.

Modul ini terdiri dari `AnalyticsManager.cs`.

### How To Use
Sama seperti User Data Module, pastikan Firebase SDK sudah terimport. Untuk menyimpan user properties, hanya perlu memanggil `SetUserProperties` dengan parameter yang diinginkan. Untuk menyimpan event, ada beberapa cara yang bisa dilakukan. Cara pertama dengan mendeklarasikan method untuk menyimpan masing-masing event yang ada terlebih dahulu di `AnalyticsManager.cs` seperti di game ini kemudian memanggil method-method tersebut jika diperlukan. Cara kedua adalah mengubah method `LogEvent` menjadi public dan memanggil langsung method tersebut di kelas lain.