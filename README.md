<div align="center">

# ShopEase – Online Store

## Hands-On Lab 3 – Product & Category Management System

![PHP](https://img.shields.io/badge/PHP-8%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

Repositori ini berisi implementasi **Hands-On Lab (HOL) 3** pada aplikasi **ShopEase – Online Store**. Praktikum ini melanjutkan **HOL 1** (fondasi proyek) dan **HOL 2** (Authentication & RBAC) dengan membangun **modul manajemen kategori dan produk** pada area admin, lengkap dengan upload multi-gambar, pencarian, filter, statistik, dan update cepat stok.

</div>
---

## 📋 Informasi Praktikum

| Keterangan      | Detail                                                  |
| --------------- | ------------------------------------------------------- |
| Judul Praktikum | Hands-On Lab 3 – Product & Category Management System   |
| Nama Aplikasi   | ShopEase – Online Store                                 |
| Basis Proyek    | Melanjutkan HOL 1 & HOL 2                               |
| Arsitektur      | MVC (Model–View–Controller)                             |
| Database        | `db_shopease`                                           |
| Hak Akses Modul | `admin` dan `operator` (`auth:admin,operator`)          |

**Tujuan Praktikum:**

- Membangun CRUD kategori dan produk dengan relasi antartabel.
- Mengimplementasikan upload multi-gambar yang aman (validasi MIME dan ukuran).
- Menyediakan pencarian, filter, pagination, dan statistik produk.
- Menjaga integritas data melalui pengecekan relasi dan Foreign Key.
- Menerapkan keamanan dasar: otorisasi, CSRF, dan XSS.

---

## Tech Stack

| Komponen  | Teknologi                       |
| --------- | ------------------------------- |
| Bahasa    | PHP 8+                          |
| Framework | CodeIgniter 4 (Arsitektur MVC)  |
| Database  | MySQL / MariaDB (`db_shopease`) |
| Front-End | Bootstrap 5                     |

---

### Peran Masing-Masing File

| File | Fungsi |
| ---- | ------ |
| `Admin/CategoryController.php` | Mengelola CRUD kategori dan mencegah penghapusan kategori yang masih memiliki produk. |
| `Admin/ProductController.php` | Mengelola CRUD produk, pencarian, filter kategori/stok, statistik, upload multi-gambar, penetapan gambar utama, penghapusan gambar, dan quick update stok. |
| `Models/CategoryModel.php` | Akses data tabel `categories` beserta aturan validasi dan pembuatan slug. |
| `Models/ProductModel.php` | Akses data tabel `products`, query pencarian/filter, dan perhitungan statistik. |
| `Models/ProductImageModel.php` | Akses data tabel `product_images` dan pengelolaan gambar utama. |
| `Views/admin/categories/*` | Antarmuka daftar, tambah, dan edit kategori. |
| `Views/admin/products/*` | Antarmuka daftar produk (dengan filter dan statistik), tambah, dan edit produk. |
| `Views/layouts/admin.php` | Kerangka tampilan area admin. |
| `Views/partials/flash.php` | Menampilkan pesan sukses/error hasil proses. |
| `public/uploads/products/` | Tempat penyimpanan file gambar produk yang diunggah. |
| `database/db_shopease.sql` | Skema tabel dan data awal untuk import database. |

---

## Fitur Utama & Keamanan

### 1. Manajemen Kategori

- Tambah, edit, dan hapus kategori.
- **Pengecekan relasi sebelum hapus:** kategori yang masih memiliki produk **tidak dapat dihapus**, dan pengguna menerima pesan peringatan.

```php
if ($this->productModel->where('id_category', $id)->countAllResults() > 0) {
    return redirect()->back()->with('error', 'Kategori tidak dapat dihapus karena masih memiliki produk.');
}
```

### 2. Manajemen Produk & Multi-Gambar

- CRUD produk lengkap (nama, kategori, deskripsi, harga, stok, status).
- **Upload banyak gambar sekaligus** melalui input `images[]`.
- **Validasi file:** tipe MIME `image/jpeg`, `image/png`, `image/webp` dan ukuran maksimal **2 MB** per file.
- **Penamaan acak** menggunakan `getRandomName()` untuk mencegah bentrok nama dan menyamarkan nama file asli.
- **Gambar utama (`is_primary`):** admin/operator dapat menetapkan satu gambar sebagai gambar utama produk.
- **Penghapusan file fisik:** `unlink()` dijalankan saat gambar individual atau seluruh produk dihapus, sehingga tidak ada file yatim di `public/uploads/products/`.

```php
$rules = [
    'images' => 'is_image[images]|mime_in[images,image/jpeg,image/png,image/webp]|max_size[images,2048]',
];

foreach ($this->request->getFileMultiple('images') as $file) {
    if ($file->isValid() && ! $file->hasMoved()) {
        $newName = $file->getRandomName();
        $file->move(FCPATH . 'uploads/products', $newName);
        // simpan $newName ke tabel product_images
    }
}

// Hapus file fisik
$path = FCPATH . 'uploads/products/' . $image['image'];
if (is_file($path)) {
    unlink($path);
}
```

### 3. Pencarian, Filter & Statistik

| Fitur | Deskripsi |
| ----- | --------- |
| Pencarian | Mencari produk berdasarkan nama. |
| Filter Kategori | Menampilkan produk pada kategori tertentu. |
| Filter Stok | Menampilkan produk dengan **stok rendah** atau **stok habis**. |
| Pagination | Membagi daftar produk ke beberapa halaman. |
| Quick Update Stok | Mengubah stok langsung dari daftar produk tanpa membuka form edit. |
| Kartu Statistik | Ringkasan jumlah produk (mis. total, aktif, stok rendah, stok habis). |

### 4. Keamanan & Otorisasi

- **Otorisasi:** seluruh rute modul dilindungi `AuthFilter` dengan `auth:admin,operator`.
- **CSRF:** `<?= csrf_field() ?>` dipasang pada **seluruh form POST** (tambah, edit, hapus, hapus gambar, set gambar utama, dan quick update stok).
- **XSS:** seluruh output dinamis disanitasi dengan `esc()`.

```php
$routes->group('admin', ['filter' => 'auth:admin,operator'], static function ($routes) {
    $routes->get('categories', 'Admin\CategoryController::index');
    $routes->get('products', 'Admin\ProductController::index');
    // ... rute create, store, edit, update, delete, dll.
});
```

```php
<form action="<?= base_url('admin/products/' . $product['id_product'] . '/delete') ?>" method="post">
    <?= csrf_field() ?>
    <button type="submit" class="btn btn-danger btn-sm">Hapus</button>
</form>

<td><?= esc($product['name']) ?></td>
```

---

## Dokumentasi Screenshot

### 1. Daftar Produk & Statistik
<img width="1897" height="910" alt="image" src="https://github.com/user-attachments/assets/6d51a5b4-5a1e-4ba1-a36b-c02f30fdbd68" />

### 2. Form Tambah Produk
<img width="1900" height="912" alt="image" src="https://github.com/user-attachments/assets/07b2561c-508b-4a69-9e27-957722668031" />

### 3. Edit Produk & Galeri Gambar
<img width="1901" height="911" alt="image" src="https://github.com/user-attachments/assets/a11ae568-e670-4496-b277-decee46d3040" />

### 4. Manajemen Kategori
<img width="1916" height="912" alt="image" src="https://github.com/user-attachments/assets/4298b014-ed68-4deb-9863-6aca10c062c4" />

