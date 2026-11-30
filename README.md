```sql
CREATE TABLE IF NOT EXISTS dwh_model_day22.fact_buku_inventori (
	inventory_id SERIAL PRIMARY KEY,
	buku_key INT references dwh_model_day22.dim_buku(buku_key),
	kategori_key INT references dwh_model_day22.dim_kategori(kategori_key),
	harga NUMERIC NOT NULL,
	jumlah_stok NUMERIC NOT NULL
);
```
