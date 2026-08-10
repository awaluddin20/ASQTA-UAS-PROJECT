# ASQTA-UAS-PROJECT

ASTQA Enterprise Test Suite adalah proyek pengujian perangkat lunak otomatis (Automated Software Testing) berbasis Node.js dan Express.js. Proyek ini dibuat untuk menguji kualitas dan keandalan aplikasi web melalui beberapa jenis pengujian, mulai dari pengujian fungsi hingga pengujian performa.

Komponen utama proyek
Web Application
Dibangun menggunakan Node.js + Express.js.
Menyediakan dashboard web dan REST API.
Salah satu endpoint yang tersedia adalah autentikasi/login.
Unit Testing
Menguji fungsi atau modul secara individual.
Digunakan untuk memastikan setiap bagian kode bekerja sesuai yang diharapkan.
Menggunakan Jest.
Integration Testing
Menguji hubungan antara beberapa komponen sistem, terutama API dan business logic.
Bertujuan memastikan antar-komponen dapat bekerja dengan baik.
Menggunakan Jest/Supertest.
End-to-End (E2E) Testing
Menguji aplikasi dari sisi pengguna secara keseluruhan.
Contohnya membuka dashboard dan melakukan interaksi dengan aplikasi.
Menggunakan Cypress.
Performance / Load Testing
Digunakan untuk mengetahui kemampuan aplikasi ketika menerima banyak request secara bersamaan.
Menggunakan Apache JMeter.

File pengujian berada pada:

tests/performance/ASTQA_Load_Test.jmx
Test Coverage & Reporting
Proyek menyediakan pengukuran code coverage untuk mengetahui seberapa banyak kode yang telah diuji.
Hasil pengujian dan coverage dapat digunakan sebagai bahan evaluasi kualitas aplikasi.
Tujuan proyek

Tujuan utama proyek ini adalah memastikan aplikasi memiliki kualitas, fungsionalitas, integrasi, dan performa yang baik melalui pengujian otomatis. Dengan menggunakan beberapa level pengujian, kesalahan dapat ditemukan lebih awal dan kualitas aplikasi dapat dievaluasi secara lebih menyeluruh.

Singkatnya: ASTQA Enterprise Test Suite merupakan platform pengujian aplikasi Node.js yang menggabungkan Unit Testing, Integration Testing, E2E Testing, Code Coverage, dan Performance Testing dalam satu proyek.
