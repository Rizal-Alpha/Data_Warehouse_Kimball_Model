\# Part 1: Mendesain Skema Data Warehouse



\## Tahap inisiasi



```python

from urllib.parse import urljoin

from bs4 import BeautifulSoup

import requests

\# buat referensi diletakkan ke luar

RATING = {

&#x20;   "one": 1,

&#x20;   "two": 2,

&#x20;   "three": 3,

&#x20;   "four": 4,

&#x20;   "five": 5

}

\# khusus link per kategori

url = "\[https://books.toscrape.com/](https://books.toscrape.com/)"

resp = requests.get(url, timeout=10)

soup = BeautifulSoup(resp.text, "html.parser")

\# cari html terkait kategori side

side\_category = soup.select("div.side\_categories > ul.nav > li > ul > li > a")

list\_ctg = \[]

for item in side\_category:

&#x20; name\_ctg = item.getText().strip()

\# ambil url terluar terkait kategori

&#x20; url\_ctg = item.get("href")

&#x20; url\_combine = urljoin(url, url\_ctg)

&#x20; list\_ctg.append({"category": name\_ctg, "url\_ctg":url\_combine})

\# counter basis atau inisial

counter\_url = 0

list\_book\_desc = \[]

current\_url = None

while counter\_url < len(list\_ctg):

\# ambil kategori dan link terkait buku per loop index dari  list\_book\_category = \[{"category": name\_ctg, "url\_ctg":url\_combine}]

&#x20; ctg\_book = list\_ctg\[counter\_url].get('category')

\# koneksinya diatas/diluar loop current\_url= None, ketika berubah ke bukan None maka if-else akan pakai angka itu

&#x20; if current\_url is None:

&#x20;   current\_url = list\_ctg\[counter\_url].get('url\_ctg')

\# scraping halaman html cari link judul terkait deskripsi buku

&#x20; resp\_ctg = requests.get(current\_url, timeout=10)

&#x20; resp\_ctg.encoding = "utf-8" #biar tanda baca aman

\# baca halaman html buat dapatkan link deskripsi per masing2 buku

&#x20; soup\_ctg = BeautifulSoup(resp\_ctg.text, "html.parser")

\# ambil link deskripsi (for loop)

&#x20; book\_title = soup\_ctg.select("article.product\_pod h3 a")

&#x20; for title in book\_title:

&#x20;   to\_book = title.get("href")

\# url join

&#x20;   link\_to\_book = urljoin(current\_url, to\_book)

\# scraping halaman deskripsi buku

&#x20;   resp\_book\_desc = requests.get(link\_to\_book, timeout=10)

&#x20;   resp\_book\_desc.encoding = "utf-8"

&#x20;   soup\_desc = BeautifulSoup(resp\_book\_desc.text, "html.parser")

\# cari judul

&#x20;   title = None

&#x20;   title\_el = soup\_desc.select\_one("div.product\_main h1")

&#x20;   title = title\_el.getText()

\# cari kategori: sudah, di ctg\_book, diletakkan di dalam while loop, karena counter\_url yg diluar akan diupdate dengan counter\_url += 1

\# cari rating

&#x20;   rating = None

&#x20;   rating\_el = soup\_desc.select\_one("div.product\_main p.star-rating")

&#x20;   if rating\_el:

&#x20;     rating\_class = rating\_el.get("class",\[])

&#x20;     for rc in rating\_class:

&#x20;       key = rc.lower()

&#x20;       if key in RATING:

&#x20;         rating = RATING\[key]

\# cari harga

&#x20;   price = None

&#x20;   price\_el = soup\_desc.select\_one("div.product\_main p.price\_color")

&#x20;   price = price\_el.getText()

\# cari stok

&#x20;   stok = None

&#x20;   stok\_el = soup\_desc.select\_one("div.product\_main > p.instock")

&#x20;   stok = stok\_el.getText()

\# cari upc

&#x20;   upc = None

&#x20;   upc\_el = soup\_desc.select\_one("table.table tr td")

&#x20;   upc = upc\_el.getText()

\# cari img

&#x20;   img\_url = None

&#x20;   img\_loc = soup\_desc.select\_one("div.item>img")

&#x20;   img\_src = img\_loc.get("src")

&#x20;   img\_url = urljoin(url, img\_src)

\# masukkan ke list

&#x20;   list\_book\_desc.append({"judul": title, "kategori": ctg\_book, "rating":rating, "harga":price, "jumlah\_stok": stok, "upc":upc, "gambar":img\_url})

\# nah, ini buat putaran link berikutnya (letakkan di luar for)

\# jika masih ada halaman berikutnya per kategori

&#x20; next\_el = soup\_ctg.select\_one("li.next > a")

&#x20; if next\_el and next\_el.get("href"):

\# jika pakai urljoin(url dst..) maka path malah mengarah ke root bukan ke halaman terkait yg sedang dibuka (url root + url hlmn terkait)

&#x20;   current\_url = urljoin(current\_url, next\_el.get("href"))

&#x20; else:

&#x20;   """

&#x20;   karena kita hanya akan berputar di dalam while loop. dan akan mengambil nilai counter\_url = 0 dan current\_url di luar/atas while loop

&#x20;   maka didalam while loop ini, current\_url tetap dibuat None lagi, agar ini bisa jalan

&#x20;   if current\_url is None: current\_url = list\_ctg\[counter\_url].get('url\_ctg')

&#x20;   tapi counter\_url yg terluar akan berubah menjadi +1

&#x20;   """

&#x20;   current\_url = None

&#x20;   counter\_url += 1

\# dan ketika counter\_url = 1 setelah diubah maka   current\_url = list\_ctg\[1].get('url\_ctg')

import pandas as pd

df\_book = pd.DataFrame(list\_book\_desc)

df\_book

