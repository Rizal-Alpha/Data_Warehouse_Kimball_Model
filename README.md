\#Part 1: Mendesain Skema Data Warehouse



\##Tahap inisiasi



```pthon

from urllib.parse import urljoin

from bs4 import BeautifulSoup

import requests





\#buat referensi diletakkan ke luar

RATING = {

&#x20;   "one": 1,

&#x20;   "two": 2,

&#x20;   "three": 3,

&#x20;   "four": 4,

&#x20;   "five": 5

}



\#khusus link per kategori

url = "https://books.toscrape.com/"

resp = requests.get(url, timeout=10)

soup = BeautifulSoup(resp.text, "html.parser")

\#cari html terkait kategori side

side\_category = soup.select("div.side\_categories > ul.nav > li > ul > li > a")

list\_ctg = \[]

for item in side\_category:

&#x20; name\_ctg = item.getText().strip()

&#x20; #ambil url terluar terkait kategori

&#x20; url\_ctg = item.get("href")

&#x20; url\_combine = urljoin(url, url\_ctg)

&#x20; list\_ctg.append({"category": name\_ctg, "url\_ctg":url\_combine})

\# print(list\_ctg)





\#counter basis/inisial

counter\_url = 0



list\_book\_desc = \[]

current\_url = None



while counter\_url < len(list\_ctg):

&#x20; #ambil kategori dan link terkait buku per loop index dari  list\_book\_category = \[{"category": name\_ctg, "url\_ctg":url\_combine}]

&#x20; ctg\_book = list\_ctg\[counter\_url].get('category')

\#koneksinya diatas/diluar loop current\_url= None, ketika berubah ke bukan None maka if-else akan pakai angka itu

&#x20; if current\_url is None:

&#x20;   current\_url = list\_ctg\[counter\_url].get('url\_ctg')



\#scraping halaman html cari link judul terkait deskripsi buku

&#x20; resp\_ctg = requests.get(current\_url, timeout=10)

&#x20; resp\_ctg.encoding = "utf-8" #biar tanda baca aman

\#baca halaman html buat dapatkan link deskripsi per masing2 buku

&#x20; soup\_ctg = BeautifulSoup(resp\_ctg.text, "html.parser")

\#ambil link deskripsi (for loop)

&#x20; book\_title = soup\_ctg.select("article.product\_pod h3 a")

&#x20; for title in book\_title:

&#x20;   to\_book = title.get("href")

&#x20; #url join

&#x20;   link\_to\_book = urljoin(current\_url, to\_book)

&#x20; #scraping halaman deskripsi buku

&#x20;   resp\_book\_desc = requests.get(link\_to\_book, timeout=10)

&#x20;   resp\_book\_desc.encoding = "utf-8"

&#x20;   soup\_desc = BeautifulSoup(resp\_book\_desc.text, "html.parser")



&#x20;   #cari judul

&#x20;   title = None

&#x20;   title\_el = soup\_desc.select\_one("div.product\_main h1")

&#x20;   title = title\_el.getText()





&#x20;   #cari kategori: sudah, di ctg\_book, diletakkan di dalam while loop, karena counter\_url yg diluar akan diupdate dengan counter\_url += 1



&#x20;   #cari rating

&#x20;   rating = None

&#x20;   rating\_el = soup\_desc.select\_one("div.product\_main p.star-rating")

&#x20;   if rating\_el:

&#x20;     rating\_class = rating\_el.get("class",\[])

&#x20;     for rc in rating\_class:

&#x20;       key = rc.lower()

&#x20;       if key in RATING:

&#x20;         rating = RATING\[key]



&#x20;   #cari harga

&#x20;   price = None

&#x20;   price\_el = soup\_desc.select\_one("div.product\_main p.price\_color")

&#x20;   price = price\_el.getText()



&#x20;   #cari stok

&#x20;   stok = None

&#x20;   stok\_el = soup\_desc.select\_one("div.product\_main > p.instock")

&#x20;   stok = stok\_el.getText()



&#x20;   #cari upc

&#x20;   upc = None

&#x20;   upc\_el = soup\_desc.select\_one("table.table tr td")

&#x20;   upc = upc\_el.getText()



&#x20;   #cari img

&#x20;   img\_url = None

&#x20;   img\_loc = soup\_desc.select\_one("div.item>img")

&#x20;   img\_src = img\_loc.get("src")

&#x20;   img\_url = urljoin(url, img\_src)



&#x20;   #masukkan ke list

&#x20;   list\_book\_desc.append({"judul": title, "kategori": ctg\_book, "rating":rating, "harga":price, "jumlah\_stok": stok, "upc":upc, "gambar":img\_url})





\#nah, ini buat putaran link berikutnya (letakkan di luar for)

\# jika masih ada halaman berikutnya per kategori

&#x20; next\_el = soup\_ctg.select\_one("li.next > a")

&#x20; if next\_el and next\_el.get("href"):

&#x20;   #jika pakai urljoin(url dst..) maka path malah mengarah ke root bukan ke halaman terkait yg sedang dibuka (url root + url hlmn terkait)

&#x20;   current\_url = urljoin(current\_url, next\_el.get("href"))

&#x20; else:



&#x20;   #karena kita hanya akan berputar di dalam while loop. dan akan mengambil nilai counter\_url = 0 dan current\_url di luar/atas while loop

&#x20;   #maka didalam while loop ini, current\_url tetap dibuat None lagi, agar ini bisa jalan

&#x20;   #if current\_url is None: current\_url = list\_ctg\[counter\_url].get('url\_ctg')

&#x20;   #tapi counter\_url yg terluar akan berubah menjadi +1

&#x20;   current\_url = None

&#x20;   counter\_url += 1

&#x20;   #dan ketika counter\_url = 1 setelah diubah maka   current\_url = list\_ctg\[1].get('url\_ctg')



import pandas as pd

df\_book = pd.DataFrame(list\_book\_desc)

df\_book



```

!\[Tahap inisiasi mengambil data dari link scraping books.toscrape.com ](tahap\_inisiasi\_scraping.png)





\##Tahap Bronze

```python

\#Buat Salinan data

df\_book\_copy = df\_book.copy() 

\#untuk checking data kotor => silahkan lihat \[link gcolab](https://colab.research.google.com/drive/1vXEEw9N9EAsT1-zgv3ZCwdLM3xhqpw1M?usp=sharing) berikut

```

!\[Tahap Bronze membuat Salinan atas data sumber](tahap\_inisiasi\_scraping.png)



\##Tahap Silver

```python

import re

\#Tahap Silver: Data bersih dan terstandar

\#--ubah "harga" ke int bersihkan dari karakter

df\_book\_copy\["harga\_new"] = (

&#x20;   df\_book\_copy\["harga"]

&#x20;   .astype(str)

&#x20;   .str.replace(r"\[^\\d.]", "", regex=True)

\#.replace("", None).astype(float): Mencegah error konversi jika ada string kosong setelah dibersihkan, lalu mengubahnya menjadi angka desimal (float).

&#x20;   .replace("", None)

&#x20;   .astype(float)

)



\#--ubah "jumlah\_stok" ke int bersihkan dari karakter

df\_book\_copy\["jumlah\_stok\_new"] = (

&#x20;   df\_book\_copy\["jumlah\_stok"]

&#x20;   .astype(str)

&#x20;   .str.strip()

&#x20;   .str.extract(r"(\\d+)")\[0]  #(\\d+) mengambil satu atau lebih angka (misalnya 19 dari "In stock (19 available)").

&#x20;   .astype(int)  # atau pakai Int64 jika ingin integer yang aman terhadap NaN

)

\#--hapus kolom lama(raw): jumlah\_stok, harga

df\_book\_copy\_clean = df\_book\_copy.drop(columns=\["jumlah\_stok", "harga"])

df\_book\_copy\_clean



\#--rename kembali

df\_book\_copy\_clean = df\_book\_copy\_clean.rename(columns = {

&#x20;   "harga\_new": "harga",

&#x20;   "jumlah\_stok\_new": "jumlah\_stok",

})



\#--export to .csv  agar bisa dimasukkan ke PostgreSql atau Google BigQuery

output\_file = "/content/drive/MyDrive/Colab Notebooks/Dataset\_DE16/df\_book\_copy\_clean.csv"

df\_book\_copy\_clean.to\_csv(output\_file, index=False, encoding="utf-8-sig")

```

!\[Tahap Silver data bersih dan terstandar](tahap\_silver\_dwhmodelling.png)





\##Tahap Gold

mengaplikasikan star model di tahap Gold agar data siap dianalisis

!\[Tahap Gold diagram model star (kimball)](BooktoScrape.drawio.png)







\#Part 2: Implementasi Database di Data Warehouse

```sql

CREATE SCHEMA IF NOT EXISTS dwh\_model\_day22



CREATE TABLE IF NOT EXISTS dwh\_model\_day22.dim\_buku (

&#x09;buku\_key SERIAL PRIMARY KEY,

&#x09;upc VARCHAR UNIQUE NOT NULL, 

&#x09;judul VARCHAR NOT NULL, 

&#x09;rating INT, 

&#x09;gambar VARCHAR 

);



CREATE TABLE IF NOT EXISTS dwh\_model\_day22.dim\_kategori (

&#x09;kategori\_key SERIAL PRIMARY KEY,

&#x09;kategori VARCHAR NOT NULL

);



CREATE TABLE IF NOT EXISTS dwh\_model\_day22.fact\_buku\_inventori (

&#x09;inventory\_id SERIAL PRIMARY KEY,

&#x09;buku\_key INT references dwh\_model\_day22.dim\_buku(buku\_key),

&#x09;kategori\_key INT references dwh\_model\_day22.dim\_kategori(kategori\_key),

&#x09;harga NUMERIC NOT NULL,

&#x09;jumlah\_stok NUMERIC NOT NULL

);



/\*

catatan buatku: di tabel fact, karena key diciptakan SERIAL atau auto by sistem di masing2 tabel dimensi, maka ketika fact mengimpor file berikut FK dari masing2 tabel dimensi tadi tidak muncul, sebabnya mending hapus aja dulu, then kita pakai cara ini: 

* buat staging table dimana isinya adalah seluruh kolom
* lalu left join dgn "on key" kolom di fact yaitu kolom "harga" dan "jumlah\_stok".

jangan pakai inner join, karena dengan kolom yg tidak unik tadi (harga dan jumlah\_stok) akan duplikat, untuk "harga" saja data duplicated ada 97

df\_book\_copy\_clean\["harga"].duplicated().sum()  #np.int64(97)

berikut caranya (di SQL):

\*/



\--Buat hapus isi tabel fact

TRUNCATE TABLE dwh\_model\_day22.fact\_buku\_inventori RESTART IDENTITY;



\--buat staging atasi missing value di tabel fact

CREATE TABLE IF NOT EXISTS staging\_buku (

&#x20;   upc VARCHAR(50),

&#x20;   judul TEXT,

&#x20;   kategori VARCHAR(100),

&#x20;   rating INTEGER,

&#x20;   gambar TEXT,

&#x20;   harga NUMERIC(10, 2),

&#x20;   jumlah\_stok INTEGER

);



\--isi kembali

INSERT INTO dwh\_model\_day22.fact\_buku\_inventori (buku\_key, kategori\_key, harga, jumlah\_stok)

SELECT DISTINCT ON (s.upc)

&#x20;   b.buku\_key,

&#x20;   k.kategori\_key,

&#x20;   s.harga,

&#x20;   s.jumlah\_stok

FROM dwh\_model\_day22.staging\_buku s

LEFT JOIN dwh\_model\_day22.dim\_buku b

&#x20;   ON TRIM(s.upc) = TRIM(b.upc)

LEFT JOIN dwh\_model\_day22.dim\_kategori k

&#x20;   ON TRIM(s.kategori) = TRIM(k.kategori)

ORDER BY s.upc, b.buku\_key;

```

!\[Pembuatan Model Database Star Model](gambar diagram \& ss di sisi kiri dan \& info terkait kolom2 nya yg varchar bla bla   .png)



