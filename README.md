# Part 1: Mendesain Skema Data Warehouse

## Link Google Collab terkait:

https://colab.research.google.com/drive/1vXEEw9N9EAsT1-zgv3ZCwdLM3xhqpw1M#scrollTo=hu3q378DWax3

## Tahap inisiasi: lakukan web scraping

```python
from urllib.parse import urljoin
from bs4 import BeautifulSoup
import requests

RATING = {
    "one": 1,
    "two": 2,
    "three": 3,
    "four": 4,
    "five": 5
}

# buat referensi diletakkan ke luar
RATING = {
    "one": 1,
    "two": 2,
    "three": 3,
    "four": 4,
    "five": 5
}

# khusus link per kategori
url = "https://books.toscrape.com/"
resp = requests.get(url, timeout=10)
soup = BeautifulSoup(resp.text, "html.parser")
# cari html terkait kategori side
side_category = soup.select("div.side_categories > ul.nav > li > ul > li > a")
list_ctg = []
for item in side_category:
  name_ctg = item.getText().strip()
# ambil url terluar terkait kategori
  url_ctg = item.get("href")
  url_combine = urljoin(url, url_ctg)
  list_ctg.append({"category": name_ctg, "url_ctg":url_combine})

# counter basis/inisial
counter_url = 0

list_book_desc = []
current_url = None

while counter_url < len(list_ctg):
# ambil kategori dan link terkait buku per loop index dari  list_book_category = [{"category": name_ctg, "url_ctg":url_combine}]
  ctg_book = list_ctg[counter_url].get('category')

# Awal kategori (counter_url = 0, current_url = None):
# current_url is None bernilai True → ambil URL kategori ke-0 dari list_ctg.

# Ada halaman next di kategori yang sama:
# current_url diisi URL halaman berikutnya (i=1 atau .../page-2.html). Di putaran while berikutnya, current_url sudah bukan None,
# jadi if current_url is None: tidak dijalankan—current_url tetap pakai halaman berikutnya itu.

# Ketika Tidak ada halaman next lagi di kategori ini (else):
# current_url = None (di-reset agar kategori berikutnya bisa ambil URL awalnya) dan counter_url += 1
# (pindah ke kategori berikutnya). Di putaran while berikutnya, current_url kembali None, sehingga if current_url is None:
# jalan lagi untuk mengambil URL kategori baru

  if current_url is None:
    current_url = list_ctg[counter_url].get('url_ctg')

# scraping halaman html cari link judul terkait deskripsi buku
  resp_ctg = requests.get(current_url, timeout=10)
  resp_ctg.encoding = "utf-8" #biar tanda baca aman
# baca halaman html buat dapatkan link deskripsi per masing2 buku
  soup_ctg = BeautifulSoup(resp_ctg.text, "html.parser")
# ambil link deskripsi (for loop)
  book_title = soup_ctg.select("article.product_pod h3 a")
  for title in book_title:
    to_book = title.get("href")
# url join
    link_to_book = urljoin(current_url, to_book)
# scraping halaman deskripsi buku
    resp_book_desc = requests.get(link_to_book, timeout=10)
    resp_book_desc.encoding = "utf-8"
    soup_desc = BeautifulSoup(resp_book_desc.text, "html.parser")

# cari judul
    title = None
    title_el = soup_desc.select_one("div.product_main h1")
    title = title_el.getText()

# cari kategori: sudah, di ctg_book, diletakkan di dalam while loop, karena counter_url yg diluar akan diupdate dengan counter_url += 1

# cari rating
    rating = None
    rating_el = soup_desc.select_one("div.product_main p.star-rating")
    if rating_el:
      rating_class = rating_el.get("class",[])
      for rc in rating_class:
        key = rc.lower()
        if key in RATING:
          rating = RATING[key]

# cari harga
    price = None
    price_el = soup_desc.select_one("div.product_main p.price_color")
    price = price_el.getText()

# cari stok
    stok = None
    stok_el = soup_desc.select_one("div.product_main > p.instock")
    stok = stok_el.getText()

# cari upc
    upc = None
    upc_el = soup_desc.select_one("table.table tr td")
    upc = upc_el.getText()

# cari img
    img_url = None
    img_loc = soup_desc.select_one("div.item>img")
    img_src = img_loc.get("src")
    img_url = urljoin(url, img_src)

# masukkan ke list
    list_book_desc.append({"judul": title, "kategori": ctg_book, "rating":rating, "harga":price, "jumlah_stok": stok, "upc":upc, "gambar":img_url})


# nah, ini buat putaran link berikutnya (letakkan di luar for)
# jika masih ada halaman berikutnya per kategori
  next_el = soup_ctg.select_one("li.next > a")
  if next_el and next_el.get("href"):
# jika pakai urljoin(url dst..) maka path malah mengarah ke root bukan ke halaman terkait yg sedang dibuka (url root + url hlmn terkait)
    current_url = urljoin(current_url, next_el.get("href"))
  else:

# karena kita hanya akan berputar di dalam while loop. dan akan mengambil nilai counter_url = 0 dan current_url di luar/atas while loop
# maka didalam while loop ini, current_url tetap dibuat None lagi, agar ini bisa jalan
# if current_url is None: current_url = list_ctg[counter_url].get('url_ctg')
# tapi counter_url yg terluar akan berubah menjadi +1

    current_url = None
    counter_url += 1
# dan ketika counter_url = 1 setelah diubah (misal dari awalnya 0) maka  current_url = list_ctg[1].get('url_ctg')
```

![Tahap inisasi: mengambil data dari web scraping](tahap_inisiasi_scraping.png)

## Tahap Bronze: Buat Salinan Data dari Source

```python
df_book_copy = df_book.copy()
```

## Tahap Silver: Membersihkan data

```python
import re
#Tahap Silver: Data bersih dan terstandar
#--ubah "harga" ke int bersihkan dari karakter
df_book_copy["harga_new"] = (
    df_book_copy["harga"]
    .astype(str)
    .str.replace(r"[^\d.]", "", regex=True)
#.replace("", None).astype(float): Mencegah error konversi jika ada string kosong setelah dibersihkan, lalu mengubahnya menjadi angka desimal (float).
    .replace("", None)
    .astype(float)
)

#--ubah "jumlah_stok" ke int bersihkan dari karakter
df_book_copy["jumlah_stok_new"] = (
    df_book_copy["jumlah_stok"]
    .astype(str)
    .str.strip()
    .str.extract(r"(\d+)")[0]  #(\d+) mengambil satu atau lebih angka (misalnya 19 dari "In stock (19 available)").
    .astype(int)  # atau pakai Int64 jika ingin integer yang aman terhadap NaN
)
#--hapus kolom raw: jumlah_stok, harga
df_book_copy_clean = df_book_copy.drop(columns=["jumlah_stok", "harga"])
df_book_copy_clean
```

![Tahap Silver: Pembersihan Data](tahap_silver_dwhmodelling.png)

## Tahap Gold: Mendesain Database dengan Kimbal Model

dalam hal ini dipilih Star Model, karena lebih cepat dan struktur lebih sederhana
![Tahap Gold: Data Warehouse Star Model](BooktoScrape.drawio.png)

# Part 2: Implementasi Database di Data Warehouse

```sql
CREATE SCHEMA IF NOT EXISTS dwh_model_day22;

CREATE TABLE IF NOT EXISTS dwh_model_day22.dim_buku (
	buku_key SERIAL PRIMARY KEY,
	upc VARCHAR UNIQUE NOT NULL,
	judul VARCHAR NOT NULL,
	rating INT,
	gambar VARCHAR
);

CREATE TABLE IF NOT EXISTS dwh_model_day22.dim_kategori (
	kategori_key SERIAL PRIMARY KEY,
	kategori VARCHAR NOT NULL
);

CREATE TABLE IF NOT EXISTS dwh_model_day22.fact_buku_inventori (
	inventory_id SERIAL PRIMARY KEY,
	buku_key INT references dwh_model_day22.dim_buku(buku_key),
	kategori_key INT references dwh_model_day22.dim_kategori(kategori_key),
	harga NUMERIC NOT NULL,
	jumlah_stok NUMERIC NOT NULL
);

/*
catatan buatku: di tabel fact [karena key diciptakan SERIAL atau auto by system (surrogate key)
di masing2 tabel dimensi] maka ketika fact mengimpor kolom tersebut berupa FK dari
masing2 tabel dimensi tadi maka hasilnya tidak muncul, sebabnya mending hapus aja dulu,
then kita pakai cara ini: buat staging table dimana isinya adalah seluruh kolom terkait
lalu "left join" dgn kolom di fact yaitu berdasarkan key berupa kolom "harga" dan "jumlah_stok".
Jangan pakai "inner join", karena dengan kolom yg tidak unik tersebut
hasilnya row akan banyak dihasilkan dan double karena duplikat,
untuk "harga" saja duplicated ada 97
df_book_copy_clean["harga"].duplicated().sum()  #np.int64(97)

berikut caranya (di SQL):
*/

--Buat hapus isi tabel fact
TRUNCATE TABLE dwh_model_day22.fact_buku_inventori RESTART IDENTITY;

--buat staging atasi missing value di tabel fact
CREATE TABLE IF NOT EXISTS staging_buku (
    upc VARCHAR(50),
    judul TEXT,
    kategori VARCHAR(100),
    rating INTEGER,
    gambar TEXT,
    harga NUMERIC(10, 2),
    jumlah_stok INTEGER
);

--isi kembali
INSERT INTO dwh_model_day22.fact_buku_inventori (buku_key, kategori_key, harga, jumlah_stok)
SELECT DISTINCT ON (s.upc)
    b.buku_key,
    k.kategori_key,
    s.harga,
    s.jumlah_stok
FROM dwh_model_day22.staging_buku s
LEFT JOIN dwh_model_day22.dim_buku b
    ON TRIM(s.upc) = TRIM(b.upc)
LEFT JOIN dwh_model_day22.dim_kategori k
    ON TRIM(s.kategori) = TRIM(k.kategori)
ORDER BY s.upc, b.buku_key;
```

![Hasil eksekusi create tabel](table_from_ddl.png)
![Diagram fact_buku_inventory](fact_buku_inventori.png)
![Diagram dim_buku](dim_buku.png)
![Diagram dim_kategori](dim_kategori.png)

# Part 3: Memasukkan Data Hasil Scraping ke Data Warehouse

### Tabel dim_buku telah diisi data

![data imported to dim_buku](imported_dim_buku.png)

### Tabel dim_kategori telah diisi data

![data imported to dim_kategori](imported_dim_kategori.png)

### Tabel fact_buku_inventori telah diisi data

![data imported to fact_buku_inventori](imported_fact_buku_inventori.png)

## Analisis yang bisa dilakukan terkait Proses bisnis: Inventarisasi Buku

#### 1. Mencari jumlah buku berdasarkan kategori dan total jumlah buku per kategori

```sql
select db.judul, dk.kategori, fb.jumlah_stok, sum(fb.jumlah_stok) over(partition by dk.kategori ) jumlah_per_kategori
from dim_buku db
inner join fact_buku_inventori fb on db.buku_key = fb.buku_key
inner join dim_kategori dk on fb.kategori_key = dk.kategori_key
order by dk.kategori;
```

![table jumlah stok buku per kategori](jumlah_stok_kategori.png)

#### 2. Mencari jumlah buku berdasarkan rating

```sql
select db.rating, sum(fb.jumlah_stok) jumlah_stok
from fact_buku_inventori fb
inner join dim_buku db on fb.buku_key = db.buku_key
group by db.rating
order by db.rating;
```

![table jumlah stok buku per rating](jumlah_buku_rating.png)

#### 3. Mencari perkiraan total pendapatan jika seluruh buku terjual per kategori

```sql
select dk.kategori  , sum(fb.harga*fb.jumlah_stok) total_pendapatan
from fact_buku_inventori fb
inner join dim_kategori dk on fb.kategori_key = dk.kategori_key
group by dk.kategori
order by dk.kategori;
```

![table potensi jumlah pendapatan per kategori](potensi_total_pendapatan_kategori.png)

## Note: Tambahan update materi dan rekomendasi perbaikan

- Seharusnya di tiap table minimal ada dua key: "Surrogate Key" (di DWH modern pakai Hash--misal natural key+tanggal update BUKAN SERIAL) dan "Natural Key". Ini sangat berguna untuk Tipe-2 SCD, dimana Surrogate Key berbeda tapi Natural key tetap sama karena merujuk ke transaksi yg sama
- Hasil diskusi dengan AI bahwa booktoscrape ini event/proses bisnis/fact table adalah "inventarisasi barang berdasar waktu saat melakukan scraping" karena tidak ada proses bisnis terkait dengan aktivitas penjualan, atau proses stocking buku-buku baru. Itu sebabnya harga, jumlah barang, rating itu melekat di identitas si buku tidak peduli siapa yg membeli dan akan memberi rating apa karena rating akan tetap seperti itu. Jadi berikut tabelnya:
  fact_book_inventory (Tabel Fakta) => book_key (FK ke dim_book), category_key (FK ke dim_category), date_key (FK ke dim_date), price (dari kolom harga), stock_quantity (dari kolom qty), star_rating (Angka 1–5 hasil konversi dari teks "One", "Two", dst.), (Opsional - kolom turunan/calculated fact): total_inventory_value (price \* stock_quantity) -> Ini boleh ditambahkan di tahap ETL jika ingin memperkaya tabel fakta tanpa perlu mengambil data baru dari web.; dim_book (Tabel Dimensi) => book_key (PK), upc (dari kolom UPC), title (dari kolom title); dim_category (Tabel Dimensi) => category_key (PK), category_name (dari kolom kategori); dim_date (Tabel Dimensi) => date_key (PK), scrape_date (tanggal hari Anda menjalankan Python)
  from datetime import date

# Ambil tanggal hari ini saat skrip dijalankan

scrape_date = date.today()

- Di balik layar, Alur prosesnya itu seperti ini: Ketika create table dim dan fact > maka kita import data (kecuali tabel fact tidak perlu diimpor datanya, jika id di tabel dimensi berupa serial key bukan natural key atau key yg berasal dari data sumber) > pilih kolom terkait sesuai kolom di table > hasilnya untuk table fact (jika terlanjur import, walau referensi sudah dibuat ke dim) tetapi hasilnya akan "null" untuk kolom buku_key dan kategori_key > kita hapus dulu (TRUNCATE) > kita buat table staging yg isinya mencakup semua kolom > import csv ke semua kolomnya > lalu kita insert ulang fact table tadi dengan data dari staging left join dim dimana kuncinya ON pada kolom di dim = kolom di staging > hasilnya kolom key di fact yg terkait dgn dim akan diambil dari dim terkait sedangkan untuk kolom value/analitis dari fact diambil dari staging table tadi
