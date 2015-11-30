# Arsitektur

`schema.js` digunakan untuk mendaftarkan aturan produksi pada _grammar_.

`config.js` digunakan sebagai masukan dari pengguna yang berbentuk Javascript Simple Object Notation (JSON).

`main.js` akan melakukan validasi _grammar_ berdasarkan `schema.js`.

Jika isi dari `config.js` valid maka `main.js` akan melakukan _parsing_ masukan pengguna dengan tambahan _jQuery_.

Hasil _parsing_ adalah _source code_ HTML yang akan ditampilkan oleh `index.html`.

Kemudian, `index.html` akan digabung dengan _bootstrap_ sebagai _template_ CSS yang akan di-_render_ oleh _browser_ menjadi sebuah halaman web.


![arsitektur](https://raw.githubusercontent.com/yafithekid/profile-page-generator/master/arsitektur.png)