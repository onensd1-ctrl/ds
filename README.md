[index.html](https://github.com/user-attachments/files/27627964/index.html)
# ds<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Admin</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="container">

        <!-- Sidebar -->
        <aside class="sidebar">
            <h2>AdminPanel</h2>
            <ul>
                <li>Dashboard</li>
                <li>Mahasiswa</li>
                <li>Dosen</li>
                <li>Jadwal</li>
                <li>Perkuliahan</li>
            </ul>
        </aside>

        <!-- Main Content -->
        <main class="main-content">

            <!-- Header -->
            <header class="header">
                <h1>Dashboard Admin</h1>
            </header>

            <!-- Navbar -->
            <nav class="navbar">
                <input type="text" placeholder="Cari data...">
                <div class="profile">
                    Admin
                </div>
            </nav>

            <!-- Statistik Cards -->
            <section class="cards">

                <div class="card">
                    <h3>Total Mahasiswa</h3>
                    <p>1.250</p>
                </div>

                <div class="card">
                    <h3>Total Dosen</h3>
                    <p>120</p>
                </div>

                <div class="card">
                    <h3>Mata Kuliah</h3>
                    <p>75</p>
                </div>

                <div class="card">
                    <h3>Pengumuman</h3>
                    <p>15</p>
                </div>

            </section>

            <!-- Tabel -->
            <section class="table-section">

                <h2>Data Mahasiswa</h2>

                <table>
                    <thead>
                        <tr>
                            <th>No</th>
                            <th>Nama</th>
                            <th>NIM</th>
                            <th>Jurusan</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr>
                            <td>1</td>
                            <td>Chaesar</td>
                            <td>22001</td>
                            <td>Informatika</td>
                        </tr>

                        <tr>
                            <td>2</td>
                            <td>Nia</td>
                            <td>22002</td>
                            <td>Sistem Informasi</td>
                        </tr>

                        <tr>
                            <td>3</td>
                            <td>Dimas</td>
                            <td>22003</td>
                            <td>Teknik Komputer</td>
                        </tr>
                    </tbody>
                </table>

            </section>

            <!-- Footer -->
            <footer class="footer">
                <p>© 2026 Dashboard Admin ala-Dimas</p>
            </footer>

        </main>

    </div>

</body>

</html>
