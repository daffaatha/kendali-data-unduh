# Halaman unduhan Kendali Data

Halaman statis (GitHub Pages). Installer ada di GitHub Releases `daffaatha/kendali-data-rilis`.

Memperbarui setelah rilis baru (dari folder aplikasi):

    python scripts/buat_halaman_unduh.py ../kendali-data-unduh
    cd ../kendali-data-unduh && git add versions.json && git commit -m "Versi baru" && git push
