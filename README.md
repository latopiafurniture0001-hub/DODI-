# ISUDETI Mobile — prototipe integrasi aktual
Upload isi folder ini ke repository GitHub privat, jalankan Actions > Build Android APK, unduh artifact APK debug. Instal plugin pendamping. Di WordPress Settings > ISUDETI Mobile, administrator membuat tautan aktivasi dan membukanya pada Android (misalnya melalui adb shell am start -a android.intent.action.VIEW -d 'TAUTAN' pada komputer tepercaya). Jangan simpan token di GitHub. Token lama dicabut saat token baru dibuat. HTTPS wajib. Aplikasi langsung membuka dashboard tanpa login. Tidak ada input transaksi. API menggunakan financial_report dan inventory_snapshot. Posisi kas, AR/AP dan persediaan saat ini, bukan historis. Aset, kekayaan total, rincian per konsumen/seller, PDF, AI, profit sharing dan role pemilik/pengelola belum terintegrasi. Build dan koneksi server belum diuji. API laporan lama dapat melakukan pemulihan skema internal jika diperlukan; tidak ada endpoint mutasi transaksi baru. APK debug bukan rilis produksi.

## Pembaruan UI
Dashboard native Java, lima tab bawah, kartu ringkasan, filter periode, tanpa data dummy. API tetap sama. Aset, total kekayaan, pembagian keuntungan, AI, PDF dan rincian AR belum tersedia. Build Android dan koneksi server belum diuji lokal.

V4: navigasi ikon vektor native, akses cepat, ikon launcher, header dan filter baru. Build belum diuji.

V7: laporan laba rugi, arus kas, posisi keuangan, privasi nominal dan batas tanggal. Memerlukan plugin V6 WIB. Build dan server belum diuji.

Kompatibilitas: plugin ISUDETI V7 WIB FINANCE FIX tanpa perubahan. APK mengirim from/to tahunan otomatis ke executive/report.

V9: APK only, API V7 unchanged. Audit details in Account. Annual reports and current balances remain distinct. No unsupported feature cards.
