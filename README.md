
<h1>Review Paper dan GitHub: Deteksi Penyakit Tanaman dari Foto Daun</h1>

<p>
  <strong>Nama:</strong> Widyati Cahya Putri<br>
  <strong>NPM:</strong> 1052600053<br>
  <strong>Mata kuliah:</strong> Implementasi AI – Pertemuan 11
</p>

<hr>

<h2>1. Permasalahan</h2>

<p>
Penyakit tanaman dapat menurunkan hasil panen petani, tetapi tidak semua petani punya akses ke ahli penyakit tanaman untuk memeriksa daun yang sakit. Jika penyakit bisa dikenali otomatis dari foto daun menggunakan ponsel, petani bisa mengambil tindakan lebih cepat.
</p>

<p><strong>Jenis data:</strong> gambar</p>

<h2>2. Referensi</h2>

<table>
  <thead>
    <tr>
      <th align="left">Informasi</th>
      <th align="left">Detail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Judul paper</strong></td>
      <td>Using Deep Learning for Image-Based Plant Disease Detection</td>
    </tr>
    <tr>
      <td><strong>Penulis &amp; tahun</strong></td>
      <td>Sharada P. Mohanty, David P. Hughes, Marcel Salathé (2016)</td>
    </tr>
    <tr>
      <td><strong>Jurnal / konferensi</strong></td>
      <td>Frontiers in Plant Science, Vol. 7, Artikel 1419</td>
    </tr>
    <tr>
      <td><strong>DOI / link paper</strong></td>
      <td><a href="https://doi.org/10.3389/fpls.2016.01419">https://doi.org/10.3389/fpls.2016.01419</a></td>
    </tr>
    <tr>
      <td><strong>Repositori GitHub</strong></td>
      <td><a href="https://github.com/spMohanty/PlantVillage-Dataset">https://github.com/spMohanty/PlantVillage-Dataset</a></td>
    </tr>
  </tbody>
</table>

<h2>3. Metode</h2>

<p>
Paper ini memakai <strong>Deep Learning</strong>, yaitu <strong>Convolutional Neural Network (CNN)</strong> dengan dua arsitektur: <strong>AlexNet</strong> dan <strong>GoogLeNet</strong>. CNN dipilih karena mampu mempelajari ciri-ciri gambar (warna, bercak, tekstur daun) secara otomatis, tanpa harus ditentukan manual seperti pada Machine Learning klasik.
</p>

<h2>4. Alur Proses</h2>

<ol>
  <li>
    <strong>Data:</strong> dataset PlantVillage berisi 54.306 foto daun dari 14 jenis tanaman dan 26 penyakit (plus daun sehat).
  </li>
  <li>
    <strong>Pra-pemrosesan:</strong> gambar disiapkan dalam tiga versi, yaitu berwarna, grayscale, dan tersegmentasi (latar belakang dihilangkan).
  </li>
  <li>
    <strong>Pemodelan:</strong> CNN AlexNet dan GoogLeNet dilatih untuk mengklasifikasikan pasangan tanaman–penyakit.
  </li>
  <li>
    <strong>Evaluasi:</strong> model diuji dengan data uji terpisah. Akurasi terbaik mencapai <strong>99,35%</strong>.
  </li>
</ol>

<h2>5. Kelebihan</h2>

<ul>
  <li>Akurasi sangat tinggi pada data uji (<strong>99,35%</strong>).</li>
  <li>Dataset besar dan terbuka, sehingga penelitian bisa diulang orang lain.</li>
  <li>Pendekatannya membuka jalan untuk diagnosis penyakit tanaman lewat ponsel.</li>
</ul>

<h2>6. Keterbatasan</h2>

<ul>
  <li>Foto diambil di laboratorium dengan latar belakang seragam.</li>
  <li>Saat diuji dengan foto dari kondisi nyata, akurasi turun menjadi sekitar <strong>31,4%</strong>.</li>
  <li>Perlu data yang lebih beragam agar bisa dipakai langsung di lapangan.</li>
</ul>

<h2>7. Insight</h2>

<p>
Model yang sangat akurat di laboratorium belum tentu bagus di dunia nyata. Untuk mini project, saya perlu memastikan data latih mirip dengan kondisi saat model dipakai, misalnya menambah foto daun yang diambil langsung di kebun dengan pencahayaan dan latar belakang yang berbeda-beda.
</p>

<h2>8. Uji Coba di Google Colab</h2>

<p>
<strong>Notebook yang dicoba:</strong> (contoh) notebook klasifikasi PlantVillage dengan CNN di Google Colab.
</p>

<p><em>Di sini mahasiswa menempelkan screenshot hasil, misalnya grafik akurasi atau contoh prediksi.</em></p>

<p><strong>Contoh jika error:</strong></p>

<blockquote>
  <p>Muncul <code>ModuleNotFoundError: No module named 'tensorflow_datasets'</code>. Saya menambahkan sel <code>!pip install tensorflow-datasets</code>, lalu menjalankan ulang notebook dari atas. Setelah itu notebook berjalan.</p>
</blockquote>

<h2>9. Sumber</h2>

<ol>
  <li>
    Mohanty, S. P., Hughes, D. P., &amp; Salathé, M. (2016). Using Deep Learning for Image-Based Plant Disease Detection. <em>Frontiers in Plant Science, 7</em>, 1419.
    <a href="https://doi.org/10.3389/fpls.2016.01419">https://doi.org/10.3389/fpls.2016.01419</a>
  </li>
  <li>
    Repositori PlantVillage Dataset:
    <a href="https://github.com/spMohanty/PlantVillage-Dataset">https://github.com/spMohanty/PlantVillage-Dataset</a>
  </li>
</ol>
