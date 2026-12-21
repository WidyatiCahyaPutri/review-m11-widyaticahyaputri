
<h1>Review Paper dan GitHub: Deteksi Penyakit Tanaman dari Foto Daun</h1>

<p>
  <strong>Nama:</strong> Widyati Cahya Putri<br>
  <strong>NPM:</strong> 1052600053<br>
  <strong>Mata kuliah:</strong> Implementasi AI – Pertemuan 11
</p>

<hr>

<h2>1. Permasalahan</h2>

<p>
Deteksi penyakit tanaman sejak dini masih menjadi permasalahan di bidang pertanian karena petani sering kali kesulitan mengenali penyakit pada daun tanpa bantuan tenaga ahli atau fasilitas laboratorium. Selain itu, model deteksi penyakit tanaman yang sudah ada umumnya dilatih menggunakan gambar dengan latar belakang sederhana dan kondisi pencahayaan terkontrol, sehingga kurang akurat ketika digunakan pada kondisi nyata di lahan pertanian yang memiliki latar belakang beragam, pencahayaan tidak stabil, serta kualitas gambar yang rendah. Oleh karena itu, penelitian ini mengembangkan dataset PlantDoc yang berisi gambar tanaman dalam kondisi lingkungan nyata untuk membantu model computer vision mengenali dan mengklasifikasikan penyakit tanaman secara lebih akurat.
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
      <td>PlantDoc: A Dataset for Visual Plant Disease Detection</td>
    </tr>
    <tr>
      <td><strong>Penulis &amp; tahun</strong></td>
      <td>Davinder Singh*, Naman Jain*, Pranjali Jain*, Pratik Kayal*, Sudhakar Kumawat, Nipun Batra (2020)</td>
    </tr>
    <tr>
      <td><strong>Jurnal / konferensi</strong></td>
      <td>Proceedings of the 7th ACM IKDD CoDS and 25th COMAD (CoDS COMAD 2020), halaman 249–253</td>
    </tr>
    <tr>
      <td><strong>DOI / link paper</strong></td>
      <td><a href="https://doi.org/10.1145/3371158.3371196">https://doi.org/10.1145/3371158.3371196</a></td>
    </tr>
    <tr>
      <td><strong>Repositori GitHub</strong></td>
      <td><a href="https://github.com/pratikkayal/PlantDoc-Dataset">https://github.com/pratikkayal/PlantDoc-Dataset</a></td>
    </tr>
  </tbody>
</table>

<h2>3. Metode</h2>

<p>
Paper ini menggunakan metode <strong>Deep Learning</strong> berbasis CNN dengan arsitektur VGG16, Faster R-CNN, dan MobileNet untuk mendeteksi daun serta mengklasifikasikan penyakit tanaman melalui gambar. Model dilatih menggunakan dataset PlantDoc dengan teknik data augmentation dan fine-tuning agar mampu mengenali penyakit pada kondisi lingkungan nyata.
</p>

<h2>4. Alur Proses</h2>

<ol>
  <li>
    <strong>Data:</strong> Dataset PlantDoc berisi 2.598 gambar daun dari 13 jenis tanaman dengan 27 kelas penyakit dan kondisi sehat.
  </li>
  <li>
    <strong>Pra-pemrosesan:</strong> Gambar diberi label dan dilakukan *data augmentation* seperti rotasi, pembalikan, dan perubahan skala untuk memperbanyak variasi data.
  </li>
  <li>
    <strong>Pemodelan:</strong> CNN menggunakan VGG16 untuk klasifikasi penyakit tanaman, serta Faster R-CNN dengan InceptionResNetV2 dan MobileNet untuk mendeteksi daun.
  </li>
  <li>
    <strong>Evaluasi:</strong> Model diuji untuk mengukur kemampuan mendeteksi dan mengklasifikasikan penyakit tanaman pada gambar dengan kondisi lingkungan nyata.
  </li>
</ol>

<h2>5. Kelebihan</h2>

<ul>
  <li>Dataset PlantDoc menggunakan gambar dari kondisi lingkungan nyata, bukan hanya foto laboratorium.</li>
  <li>Mencakup 13 jenis tanaman dan 27 kelas penyakit, sehingga lebih beragam.</li>
  <li>Membantu pengembangan sistem deteksi penyakit tanaman secara otomatis melalui gambar.</li>
</ul>

<h2>6. Keterbatasan</h2>

<ul>
  <li>Jumlah dataset relatif kecil, yaitu 2.598 gambar.</li>
  <li>Kualitas dan kondisi gambar beragam, sehingga proses deteksi lebih sulit.</li>
  <li>Akurasi model masih perlu ditingkatkan agar dapat diandalkan untuk diagnosis langsung di lapangan.</li>
</ul>

<h2>7. Insight</h2>

<p>
Kesesuaian data latih dengan kondisi nyata sangat memengaruhi kemampuan model dalam mendeteksi penyakit tanaman. Untuk mini project, menggunakan model CNN pretrained dan menambahkan foto daun dari berbagai kondisi pencahayaan serta latar belakang dapat meningkatkan akurasi dan menghemat waktu pelatihan dibandingkan melatih model dari awal.
</p>

<h2>8. Uji Coba di Google Colab</h2>
<img width="832" height="270" alt="Cuplikan layar 2026-12-21 071219" src="https://github.com/user-attachments/assets/08a70351-2a83-46cd-a988-55a3411c7ca1" />

<p>
<strong>Notebook yang dicoba:</strong> Plant Disease Image Classification
</p>

<p><em>Model CNN memiliki performa lebih baik pada dataset PlantVillage yang kondisi gambarnya terkontrol, sedangkan SVM lebih unggul pada PlantDoc yang memiliki kondisi gambar lebih beragam. Namun, performa kedua model menurun pada lingkungan nyata dan pengujian antar dataset. Hal ini menunjukkan bahwa model perlu dilatih menggunakan data yang beragam agar mampu mengenali penyakit tanaman dengan baik dalam kondisi lapangan.</em></p>

<h2>9. Sumber</h2>

<ol>
  <li>
    Singh, D., Jain, N., Jain, P., Kayal, P., Kumawat, S., & Batra, N. (2020). PlantDoc: A dataset for visual plant disease detection. Proceedings of the 7th ACM IKDD CoDS and 25th COMAD, 249–253.
    <a href="https://doi.org/10.1145/3371158.3371196">https://doi.org/10.1145/3371158.3371196</a>
  </li>
  <li>
    Repositori Deteksi Penyakit Daun dari Foto Lapangan:
    <a href="https://github.com/pratikkayal/PlantDoc-Dataset">https://github.com/pratikkayal/PlantDoc-Dataset</a>
  </li>
</ol>
