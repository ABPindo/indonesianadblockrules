# Setup uBlock Origin Lite untuk browser berbasis Chromium

Sekarang uBlock Origin Lite telah menambahkan fitur [custom filter](https://www.reddit.com/r/uBlockOrigin/comments/1vnbeud/ublock_origin_lite_now_supports_importing_custom/) yang mengizinkan ABPindo untuk diupdate lebih cepat, [sesuai dengan setelan "Expires"](https://github.com/uBlockOrigin/uBOL-home/issues/167#issuecomment-4847861611) di header filter

Namun filter bawaan masih lebih lambat daripada AdGuard dan penambahan custom filter ini masih memiliki keterbatasan jumlah dikarenakan Manifest V3. Berikut langkah langkah menambahkan ABPindo dan ABPindo Annoyance pada uBlock Origin Lite

1. Install uBlock Origin Lite dari Chrome Webstore melalui [link ini](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh)

![](assets/chrome-ubol-setup/fig1.png)

2. Setel default filtering mode ke Complete agar semua elemen iklan terblokir.

![](assets/chrome-ubol-setup/fig2.png)
![](assets/chrome-ubol-setup/fig3.png)
![](assets/chrome-ubol-setup/fig4.png)

3. (PENTING) Masuk ke chrome://extensions dan idupkan izin "Allow User Scripts" untuk menghidupkan opsi custom filter. Ikuti petunjuk di gambar

![](assets/chrome-ubol-setup/fig5.png)
![](assets/chrome-ubol-setup/fig6.png)

4. Matikan ABPindo Bawaan uBlock Origin Lite agar tidak menimbulkan konflik, dan kemudian hidupkan "AdGuard/uBO – URL Tracking Protection" di kategori "Privacy"

![](assets/chrome-ubol-setup/fig7.png)

5. Pergi ke [halaman utama ABPindo](https://github.com/ABPindo/indonesianadblockrules) kemudian copy link raw file dari ABPindo dan paste ke kolom URL di opsi `Add filter list…` Ikuti petunjuk di gambar

![](assets/chrome-ubol-setup/fig8.png)

6. (Opsional) Lakukan hal yang sama pada ABPindo Annoyances kemudian hidupkan juga filter di kategori "Annoyances" sesuai selera dan kebutuhan anda

![](assets/chrome-ubol-setup/fig9.png)
