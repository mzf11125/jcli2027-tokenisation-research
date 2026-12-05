# Dokumen eksplorasi, Topik 3. Tokenisasi aset dan perimeter regulasi di Indonesia

> Edisi publik. Nama operator komersial, nama produk, domain proyek, dan nama entitas internal diganti dengan label netral. Versi bernama tetap berada di tangan penulis dan tidak termasuk dalam salinan publik ini. Rujukan numerik, misalnya [12], merujuk ke `02-daftar-sumber.md`.

Pembagian kewenangan BI, OJK, dan Bappebti atas token komoditas dan sukuk, dengan studi kasus demo tokenisasi testnet (anonim).

Disiapkan untuk naskah JCLI 2027, tema konferensi: Digital Currencies, Financial Innovation, and Their Implications for Central Bank Mandates and Regulatory Frameworks. Posisi data: 1 Desember 2026. Status: bahan kerja untuk menguji argumen, bukan naskah dan bukan nasihat hukum.

## 1. Ringkasan eksekutif

Pertanyaan inti Topik 3: di mana "letak" sebuah token tokenisasi dalam peta kewenangan Indonesia, dan apa artinya bagi mandat Bank Indonesia? Temuan riset sampai 1 Desember 2026:

- Tidak ada satu perimeter, melainkan empat rezim yang bersinggungan. Model seperti Platform Demo menyentuh (a) pasar modal dan urun dana, POJK 17/2025 [28][29], (b) aset keuangan digital dan tokenisasi di bawah OJK, POJK 27/2024 jo. 23/2025 [12][13] dan rancangan POJK penawarannya [14], (c) sistem pembayaran dan uang rupiah di bawah BI [9][34], (d) kesesuaian syariah oleh DSN-MUI [36][38]. Untuk komoditas ada rezim kelima: bursa mineral dan komoditas strategis (BMKS) di bawah OJK mulai 1 Januari 2027 [24][25].
- Kerangka khusus tokenisasi aset nyata belum final. OJK menargetkan POJK-nya paling lambat kuartal III-2026 [18], tetapi per awal Oktober 2026 masih disusun [15], dan pada 23 November 2026 target dinyatakan "akhir 2026" untuk rancangannya [16]. Naskah JCLI terbit di tengah masa transisi ini, sehingga analisis harus dibingkai sebagai analisis kerangka yang sedang terbentuk.
- Titik masuk mandat BI bukan token aset, melainkan aset penyelesaiannya. Tujuan BI mencakup stabilitas nilai rupiah, stabilitas sistem pembayaran, dan ikut menjaga stabilitas sistem keuangan [9]. OJK menempatkan stablecoin sebagai instrumen transaksi, bukan alat pembayaran [33], dan pengaturan sistem pembayaran tetap di BI [34]. Artinya pilihan stablecoin, deposit token, atau Rupiah Digital sebagai media penyelesaian token aset adalah titik di mana kedua otoritas bertemu.
- Studi kasus Platform Demo menunjukkan lima titik tegang hukum (Bagian 4.3): transferabilitas token versus sifat sukuk SCF yang tidak dapat diperdagangkan, kendaraan "kampanye" sebagai investor kelembagaan versus batas pembelian investor ritel, subscribe dengan stablecoin atas sukuk berdenominasi rupiah, validitas NAV dan proof of reserve, dan ketidaksesuaian likuiditas pada jendela penebusan. Semuanya berstatus pertanyaan terbuka karena Platform Demo baru berupa demo testnet [2]. Dokumen ini tidak menuduh pelanggaran.
- Standar internasional mendukung pendekatan berbasis fungsi. IOSCO menilai sebagian besar risiko tokenisasi sudah tercakup kerangka yang ada, tetapi muncul dengan cara berbeda di arsitektur DLT [42][50]. BIS menilai stablecoin belum memenuhi sifat dasar uang dan menawarkan unified ledger dengan uang bank sentral tertokenisasi sebagai jangkar [39][40].

Arah naskah yang direkomendasikan: tesis "perimeter berbasis fungsi yang berjangkar pada uang penyelesaian". Platform Demo dipakai sebagai stress test hipotetis atas kerangka OJK-BI, bukan sebagai objek penilaian kepatuhan. Detail di Bagian 8.

## 2. Konteks konferensi dan kecocokan topik

| Aspek | Informasi | Implikasi untuk naskah |
| --- | --- | --- |
| Acara | 5th International JCLI Conference and Call for Papers 2027, 13 Mei 2027, Bali. Penyelenggara: Journal of Central Banking Law and Institutions, dengan Bank Indonesia sebagai tuan rumah [1]. | Pembaca utama adalah ahli hukum dan ekonomi bank sentral, bukan komunitas blockchain. |
| Tenggat | Full paper 12 Februari 2027 (GMT+8), pemberitahuan 5 Maret 2027 [1]. | Sekitar 10 minggu dari 1 Desember 2026. |
| Format | Bahasa Inggris, 7.000 sampai 10.000 kata termasuk referensi. Template JCLI, abstrak maksimum 150 kata, footnote Chicago edisi ke-17, sumber diutamakan 5 tahun terakhir [1]. | Gaya naskah hukum dengan catatan kaki, bukan paper teknis. |

Butir lingkup yang relevan: mata uang digital, inovasi keuangan, dan implikasinya bagi mandat serta regulasi bank sentral. stabilitas sistem keuangan dan sistem pembayaran. pembayaran lintas batas dan transaksi mata uang lokal. kerangka hukum dan regulasi lintas batas [1]. Topik 3 cocok bila porosnya adalah kewenangan dan mandat, bukan teknologi.

Dukungan: tanpa biaya registrasi, hadiah best paper, BI menanggung akomodasi dan perjalanan satu penulis per paper terpilih hingga IDR 10 juta [1]. Cek syarat transfer hak cipta dan surat komitmen.

## 3. Lanskap regulasi Indonesia per 1 Desember 2026

### 3.1 Peta kewenangan

Tabel ini adalah kerangka kerja analitis, disusun dari sumber di daftar. Kolom terakhir menandai status yang masih bergerak.

| Aktivitas | Contoh dalam model Platform Demo atau token komoditas | Otoritas utama dan dasar | Status |
| --- | --- | --- | --- |
| Penawaran sukuk melalui urun dana (SCF) | Sukuk mudharabah UMKM yang menjadi aset dasar kampanye [2][3] | OJK, pasar modal. POJK 17/2025 [28][29] | Berlaku. Sukuk SCF harus berdenominasi rupiah, terkait proyek, tidak dapat diperdagangkan, tenor maksimum 2 tahun [29] |
| Penawaran dan perdagangan aset keuangan digital, termasuk aset ditokenisasi | Token unit kampanye, token emas atau properti [2][20] | OJK. UU P2SK jo. UU 4/2026 [8], POJK 27/2024 jo. 23/2025 [12][13], PP 49/2024 [10] | RPOJK penawaran dan "aset ditokenisasi" belum final [14][15][16] |
| Bursa komoditas strategis | Komoditas strategis nasional yang kelak ditokenisasi atau dirujuk token [2][20] | OJK, BMKS. UU 4/2026 Pasal 132A, POJK 15 dan 16/2026 [24][26] | Operasi 1 Januari 2027, daftar komoditas menunggu Perpres [25][27] |
| Perdagangan berjangka komoditi, SRG, pasar lelang | Komoditas non-bursa strategis | Bappebti, tetap. UU PBK [51] | Peran masa depan perlu dipetakan |
| Uang, alat pembayaran, sistem pembayaran, termasuk Rupiah Digital | Stablecoin sebagai media subscribe dan redeem, rencana token deposito BPRS [2][5] | Bank Indonesia. Pasal 7 UU BI sebagaimana diubah UU 4/2026 [9], Rupiah Digital hanya diterbitkan BI [30] | Stablecoin rupiah via sandbox direncanakan, peluncuran diproyeksikan 2027 [16][35] |
| Kesesuaian syariah | Akad mudharabah, sukuk, rencana deposito syariah [3][5] | DSN-MUI, fatwa, dan DPS | Belum ada fatwa umum aset kripto [38], dua kategori tokenisasi teridentifikasi, draf menuju pleno [36] |

### 3.2 Perkembangan inti

- Peralihan Bappebti ke OJK dan BI. PP 49/2024 mengalihkan tugas pengaturan dan pengawasan aset keuangan digital termasuk aset kripto serta derivatif keuangan dari Bappebti kepada OJK dan BI sesuai kewenangan masing-masing [10]. OJK menyatakan peralihan berlangsung sejak 10 Januari 2025 dan dituntaskan dengan addendum BAST pada Juli 2025 [11].
- Aset keuangan digital lebih luas daripada kripto. POJK 23/2025 memperluas cakupan: aset keuangan digital terdiri atas aset kripto dan aset keuangan digital lainnya, termasuk derivatifnya [13]. Draf RPOJK Penawaran mendefinisikan "aset ditokenisasi" sebagai aset keuangan digital yang merepresentasikan aset dalam bentuk digital melalui tokenisasi, serta "aset kripto terdukung" [14]. Berkas draf berformat .docx dan isi pasal-pasalnya belum terbaca penuh dalam riset ini (lihat Bagian 9).
- UU 4/2026. Mengubah UU P2SK dengan memperkenalkan kategori lembaga jasa keuangan aset keuangan digital dan aset kripto, serta mandat OJK atas BMKS [8][15]. Berlaku sejak 17 Juni 2026 menurut Bareksa [15], perlu dikonfirmasi pada naskah resmi.
- Sandbox. OJK menyatakan tokenisasi emas, SBN melalui kontrak pengelolaan dana (KPD), dan manfaat properti telah lulus sandbox [49][22]. Hingga September 2026 tercatat 236 sesi konsultasi dan tujuh inovasi lulus [35]. Uji coba tokenisasi emas mencatat transaksi sekitar Rp8 miliar, termasuk pengujian penebusan token [21].
- Arah pengaturan. Ludy Arlianto dari OJK menyebut dua hal dasar yang harus dipastikan: kedudukan hukum aset dasar dan keterkaitan aset dengan token [17]. Aset yang layak harus bernilai, dapat dinilai, tidak bersengketa, dan tidak dijaminkan [17]. Pemegang token tidak otomatis memiliki aset fisik. haknya bergantung pada struktur hukum dan dokumen penerbitan [16]. Audit smart contract mendapat perhatian khusus [16].
- Peringatan industri. Pelaku industri menyoroti bahwa persoalan RWA kembali ke cara memvalidasi keberadaan aset [19]. Ini adalah isi dari apa yang dalam Bagian 4 disebut "validitas, bukan sekadar verifiabilitas".

### 3.3 Mandat Bank Indonesia dan titik temu dengan OJK

- Tujuan BI menurut Pasal 7 ayat (1) UU BI sebagaimana diubah UU 4/2026: mencapai stabilitas nilai rupiah, memelihara stabilitas sistem pembayaran, dan turut menjaga stabilitas sistem keuangan [9].
- Rupiah Digital hanya dapat diterbitkan BI. Proof of concept wholesale cash ledger rampung Desember 2024, termasuk penerapan DLT dan smart contract pada proses pasokan uang [30][31]. Pada 2025 BI menyampaikan rencana Rupiah Digital berunderlying SBN yang digambarkan sebagai versi stablecoin resmi nasional, bertahap hingga 2030 [32]. Posisi terkini BI perlu dikonfirmasi karena pernyataan tersebut berasal dari 2025.
- Stablecoin. OJK menyatakan stablecoin diposisikan sebagai instrumen transaksi, bukan alat pembayaran, dengan koordinasi bersama BI [33]. Ringkasan sekunder atas penjelasan Pasal 213 UU 4/2026 menyebut stablecoin dapat menjadi alat transaksi setelah rekomendasi bursa dan persetujuan OJK, tanpa dimaknai sebagai alat pembayaran [53]. Bagian ini wajib diverifikasi pada naskah resmi. Stablecoin rupiah berunderlying 1:1 akan diuji lewat sandbox dengan pembahasan bersama BI [16], diproyeksikan 2027 [35].

Celah analitis yang menjadi inti naskah: kategori "alat transaksi bukan alat pembayaran" bersifat pembeda hukum, tetapi dalam praktik tokenisasi sebuah stablecoin dapat menjadi media penyelesaian de facto antara investor dan vehikel investasi. Pertanyaannya: pada titik mana fungsi itu masuk wilayah sistem pembayaran milik BI, dan siapa yang menilai?

### 3.4 Garis waktu

| Tanggal | Peristiwa | Sumber |
| --- | --- | --- |
| 13 Des 2024 | BI menyelesaikan PoC wholesale Rupiah Digital, Proyek Garuda | [31] |
| 10 Jan 2025 | Mulai peralihan pengawasan aset keuangan digital dari Bappebti ke OJK dan BI | [10][11] |
| 25 Jul 2025 | POJK 17/2025, SCF, berlaku, menggantikan POJK 57/2020 | [29] |
| Sep 2025 | Konsultasi publik draf RPOJK Penawaran Aset Keuangan Digital | [15] |
| Des 2025 | Tiga model tokenisasi, emas, properti, SBN, lulus sandbox. POJK 23/2025 terbit 4 Des | [52][13] |
| 17 Jun 2026 | UU 4/2026 berlaku, menurut sumber sekunder | [15] |
| Jun 2026 | OJK menargetkan POJK tokenisasi aset nyata paling lambat Q3-2026 | [18] |
| 18 Sep 2026 | POJK 15 dan 16/2026 tentang BMKS terbit | [24] |
| Okt 2026 | Draf POJK RWA masih disusun. DSN-MUI mengidentifikasi dua kategori tokenisasi yang berpeluang syariah | [15][36] |
| 18-19 Nov 2026 | IOSCO 2026 Monitoring Report, MAS Guide on Tokenisation of Bank Deposits | [43][45] |
| 23 Nov 2026 | OJK: rancangan POJK penawaran aset ditokenisasi ditargetkan akhir 2026 | [16] |
| 1 Jan 2027 | BMKS dijadwalkan beroperasi | [25][27] |
| 12 Feb 2027 dan 13 Mei 2027 | Tenggat full paper JCLI dan hari konferensi | [1] |

## 4. Studi kasus: demo tokenisasi testnet

### 4.1 Profil dan status

- Platform Demo mengklaim menokenisasi penawaran sukuk SCF dari platform berlisensi menjadi unit per kampanye yang dapat diverifikasi on-chain, dirancang untuk investor internasional, saat ini berupa demo testnet di Arbitrum Sepolia dengan dana uji [2]. Situs menyatakan "Not an offer of securities" serta bahwa profit dan modal tidak dijamin [2].
- Entitas pembuat menurut metadata halaman: Operator Demo. Pencapaian yang diklaim: juara ketiga dalam program akselerator pada track produk potensial [2]. Kedua klaim belum diverifikasi independen.
- Dalam glosarium, Platform Demo menyebut dirinya mitra tokenisasi dan verifikasi bagi platform urun dana, bukan manajer investasi, dan menyatakan token bukan simpanan serta tidak dijamin LPS [5]. Nama platform SCF dan manajer investasi mitra tidak tercantum pada halaman yang dibaca [2][5].
- Roadmap: sekarang sukuk SCF per kampanye. berikutnya portofolio SCF dengan satu token lintas kampanye. kemudian deposito syariah di BPRS berlisensi [2]. Sembilan akad hanya sebagian kecil yang berstatus demo, yaitu mudharabah dan sukuk [3].

### 4.2 Arsitektur dan jalur kepercayaan menurut Platform Demo

Tujuh langkah di situs: verifikasi wallet, subscribe dengan stablecoin ke escrow kampanye, kampanye berinvestasi di penawaran sukuk dari wallet Safe miliknya, penerbitan unit, pencatatan holding pada holdings ledger, profit terlihat di NAV, dan penebusan pada NAV dalam jendela redemption [2]. Pemisahan yang diklaim: satu kampanye, satu token, satu wallet, NAV, dan ledger. Kas dan holding antarkampanye tidak bercampur [2].

Pada halaman Proof of Reserve, jalur kepercayaan digambarkan: core banking BPRS atau platform mitra, lalu middleware API, lalu anchor contract di Arbitrum yang menjangkarkan Merkle root, lalu mint gate yang hanya mencetak token terhadap leaf yang terverifikasi di bawah root yang telah dijangkarkan, sehingga suplai tidak melampaui cadangan terbukti [4]. Data pada demo adalah data uji [4]. Pada saat halaman dibuka dalam riset ini, grafik cadangan menampilkan "Loading reserve" sehingga angka cadangan tidak dapat diverifikasi. Halaman juga menyebut jaringan demo testnet telah dipensiunkan [4].

### 4.3 Pemetaan hukum tahap demi tahap

Tabel berikut adalah inti analisis. Kolom "Pertanyaan terbuka" adalah hipotesis kerja untuk diuji, bukan temuan pelanggaran.

| Tahap, menurut Platform Demo | Isu hukum | Otoritas | Pertanyaan terbuka |
| --- | --- | --- | --- |
| 1. Verify: wallet punya klaim identitas dan kelayakan, ERC-3643 [2][6] | Siapa penerbit klaim identitas, hubungan dengan KYC penyelenggara SCF, OJK berencana menerapkan SID bagi investor aset kripto [33], investor lintas yurisdiksi | OJK dan otoritas APU-PPT | Apakah klaim on-chain memenuhi kewajiban KYC yang melekat pada penyelenggara berizin, atau hanya mencerminkannya? |
| 2. Subscribe dengan stablecoin ke escrow kampanye [2] | Sukuk SCF wajib berdenominasi rupiah [29], stablecoin adalah alat transaksi, bukan alat pembayaran [33], konversi valas dan rupiah, sistem pembayaran tetap di BI [34] | BI dan OJK | Di titik mana stablecoin dikonversi ke rupiah, oleh pihak apa, dengan izin apa? Apakah rangkaian ini menjadi penyelenggaraan jasa pembayaran lintas batas? |
| 3. Invest: Safe kampanye berlaku sebagai investor institusional [2] | Dompet multisig Safe bukan subjek hukum. Investor SCF wajib memiliki rekening dana pada lembaga penyimpanan atau pihak yang disetujui [29]. Batas pembelian 5 persen atau 10 persen penghasilan tidak berlaku bagi badan hukum dan investor berpengalaman [29] | OJK | Apa bentuk hukum "kampanye"? Apakah pooling ritel melalui vehikel kelembagaan dapat menjadi jalan menghindari batas pembelian? Platform Demo menyatakan batas investor ditegakkan on-chain pada demo [3]. Apakah ini setara secara hukum? |
| 4. Units: token hanya berpindah antarwallet terverifikasi [2] | Sukuk SCF tidak dapat diperdagangkan [29]. Token unit yang dapat dipindahtangankan antarwallet berpotensi membentuk pasar sekunder atau instrumen baru, yaitu "aset ditokenisasi" menurut draf RPOJK [14] | OJK | Apa kualifikasi hukum token unit, efek, unit penyertaan, atau aset keuangan digital? Apakah pemindahtanganan token melanggar sifat nontradable atas aset dasarnya? |
| 5. Proof: holdings ledger mencatat holding dan valuasi [2] | Validitas eksistensi aset dan keterkaitannya dengan token [17][19], jalur data dari BPRS atau platform ke ledger [4] | OJK | Siapa atestor, bagaimana standar audit, dan siapa menanggung tanggung jawab bila data yang diposting keliru? |
| 6. Profit tercermin pada NAV [2] | Sukuk UMKM tidak punya harga pasar, NAV bergantung pada model valuasi, gagal bayar UMKM menurunkan NAV [2] | OJK dan DSN-MUI | Metodologi valuasi dan auditor independen, konsistensi dengan prinsip syariah atas pembagian profit dan rugi |
| 7. Redeem pada NAV dalam jendela, Safe membayar putaran [2] | Jendela penebusan berhadapan dengan aset dasar bertenor tetap dan nontradable [29], modal tidak dijamin [2] | OJK dan stabilitas keuangan | Sumber likuiditas penebusan? Perlakuan bila permintaan penebusan melebihi kas kampanye? |

Lintas tahap, kesesuaian syariah [3][5]: Platform Demo mencantumkan rujukan fatwa DSN-MUI dengan label "illustrative" [3]. Belum ada fatwa umum aset kripto [38]. DSN-MUI menyebut tokenisasi RWA dan instrumen syariah berpeluang memenuhi kaidah syariat, dengan syarat lain di luar karakter aset [36]. Pertanyaan: siapa yang memberi opini syariah atas struktur token, bukan hanya atas akad sukuk dasarnya? Otoritas: DSN-MUI dan DPS.

Roadmap, token deposito BPRS [2][5]: Platform Demo menyatakan token bukan simpanan dan tidak dijamin LPS [5]. MAS menekankan bahwa apakah token merupakan deposit bergantung pada karakteristiknya [45]. Pertanyaan: bila token menyerupai klaim yang dapat dipakai seperti uang, apakah label "bukan simpanan" cukup? Otoritas: OJK, LPS, BI untuk aspek uang.

### 4.4 Observasi kritis

1. Verifiabilitas bukan validitas. Penjangkaran Merkle root membuktikan integritas data setelah diposting, tidak membuktikan bahwa cadangan di core banking BPRS atau platform mitra benar ada. Pada demo, data tersebut adalah data uji [4]. Ini selaras dengan peringatan industri tentang validasi aset [19].
2. Kendaraan kampanye adalah titik hukum paling rapuh. Seluruh model bertumpu pada kampanye yang membeli sukuk sebagai investor institusional dari wallet Safe [2]. Selama bentuk hukumnya tidak jelas, status pengecualian investor kelembagaan, kustodi, dan tanggung jawab pemilik Safe juga tidak jelas.
3. Dua sifat yang berlawanan: aset dasar nontradable [29] dan token unit yang dirancang dapat berpindah antarwallet terverifikasi [2]. Resolusinya mungkin sederhana, misalnya hanya redeem, bukan transfer sekunder, tetapi situs tidak menjelaskannya.
4. Kata "berlisensi" belum disertai identitas. Platform SCF berlisensi disebut tanpa nama pada halaman yang dibaca [2][5], sehingga rantai izin tidak dapat ditelusuri dari sumber publik Platform Demo.
5. Skala. Karena testnet dan dana uji, tidak ada dasar untuk klaim risiko sistemik saat ini. Dari sisi data, uji coba tokenisasi emas di sandbox OJK baru sekitar Rp8 miliar [21]. Naskah harus bersifat antisipatif, bukan alarmis.

## 5. Teknologi tokenisasi yang relevan secara hukum

### 5.1 ERC-3643, T-REX: kepatuhan sebagai kode

ERC-3643 adalah standar token permissioned yang kompatibel dengan ERC-20, tetapi transfernya dikondisikan pada verifikasi identitas penerima. Spesifikasi mendefinisikan antarmuka Token, Identity Registry, Identity Registry Storage, Compliance, Trusted Issuers Registry, dan Claim Topics Registry [6]. Dalam fungsi transfer, kontrak memeriksa saldo yang tidak dibekukan dan memanggil isVerified atas penerima [6]. Identitas dikelola lewat ONCHAINID yang menyimpan klaim terverifikasi tentang pemilik wallet [7].

Implikasi hukum yang layak diangkat di naskah:

- Aturan perimeter dikodekan, tetapi aturannya ditetapkan manusia. Siapa yang diakui sebagai penerbit klaim, trusted issuer, dan topik klaim apa yang disyaratkan adalah keputusan tata kelola, bukan sifat teknologi [6]. Tanggung jawab hukum menempel pada pemegang peran tersebut.
- Peran agent. Spesifikasi mensyaratkan kontrak token dan registry kompatibel dengan antarmuka IAgentRole [6] dan memuat mekanisme pembekuan token [6]. Menurut pemahaman penulis, spesifikasi juga memuat forced transfer dan pemulihan wallet. Hal ini perlu dikonfirmasi pada teks EIP. Bila benar, token ini bukan tanpa penjaga. Ada titik kendali yang relevan bagi pengawasan dan bagi penyitaan atau pemulihan.
- Cap penerbitan on-chain. Glosarium Platform Demo menyatakan token tidak dapat dicetak melampaui placement yang tercatat [5][4]. Ini bentuk regulation by design yang konkret, tetapi bergantung pada kebenaran data masukan.

### 5.2 Aset penyelesaian: pusat mandat bank sentral

FSI-BIS mencatat bahwa tokenisasi dapat memakai stablecoin, deposit bank tertokenisasi, atau uang bank sentral sebagai aset penyelesaian, dan bahwa pilihan ini relevan bagi stabilitas keuangan. Komposabilitas dapat menciptakan saling ketergantungan yang tidak transparan [44].

BIS 2025 menilai stablecoin belum lolos tiga uji, yaitu singleness, elasticity, dan integrity [39]. Edisi 2026 menambah interoperabilitas dan menyatakan desain stablecoin saat ini masih bermasalah pada sifat dasar uang dan integritas keuangan [40]. BIS mengusulkan trilogi reserve, uang bank komersial, dan obligasi pemerintah tertokenisasi dalam unified ledger [39]. Proyek Agorá menguji apakah reserve dan deposit tertokenisasi dapat mematuhi aturan yang ada tentang finalitas penyelesaian, APU-PPT, dan privasi data [41].

Relevansi untuk Indonesia: Platform Demo menyelesaikan subscribe dalam stablecoin [2], sementara BI menguji Rupiah Digital wholesale [31]. Pertanyaan naskah: apakah tokenisasi aset nyata yang dimaksudkan OJK sebaiknya diarahkan menyelesaikan transaksi dalam uang bank sentral tertokenisasi atau deposit token, dan apa dasar hukum bagi BI untuk menetapkan syarat itu bila aset tokennya berada di bawah OJK?

### 5.3 Rantai publik dan integritas keuangan

Unit Platform Demo berada di Arbitrum, rantai publik. BIS 2026 mencatat bahwa blockchain publik tanpa izin menghadapi tantangan skalabilitas dan mungkin memerlukan aturan yang berbeda untuk menjaga integritas keuangan [40]. ERC-3643 mencoba menjembatani lewat token permissioned di atas infrastruktur publik. Kecukupan pendekatan ini bagi kewajiban APU-PPT dan resolusi gangguan operasional adalah pertanyaan regulasi terbuka. IOSCO juga mencatat risiko operasional dan siber khusus infrastruktur DLT, termasuk serangan pada node [42].

### 5.4 Oracle dan bukti cadangan

Pola anchor Merkle root dan mint hanya terhadap leaf terverifikasi [4] memindahkan masalah kepercayaan dari kontrak pintar ke penyedia data off-chain, yaitu core banking, platform mitra, dan middleware. Bahasa hukumnya: siapa yang menjadi penyedia data yang diandalkan dan standar kehati-hatian apa yang berlaku. OJK sendiri menyebut audit smart contract, audit berkala, kustodi aman, dan penanganan insiden termasuk pembekuan dan pemulihan aset sebagai fokus perlindungan [16].

## 6. Dari sukuk ke komoditas: empat model token

Platform Demo menokenisasi klaim atas sukuk. Perluasan ke komoditas dapat mengambil empat bentuk dengan konsekuensi hukum berbeda.

| Model | Contoh | Kualifikasi yang mungkin | Otoritas dan isu |
| --- | --- | --- | --- |
| A. Token sebagai klaim atas komoditas fisik yang disimpan | Emas tertokenisasi | Aset keuangan digital atau aset ditokenisasi | OJK. Kustodi, validasi aset, kepemilikan atas fisik tidak otomatis [16] |
| B. Token sebagai unit dalam kontrak pengelolaan dana, KPD | SBN melalui KPD [49], glosarium Platform Demo menjelaskan KPD [5] | Produk pasar modal yang ditokenisasi | OJK, pasar modal. Manajer investasi dan bank kustodian |
| C. Token sebagai klaim atas sukuk SCF | Model Platform Demo [2] | Efek SCF dengan lapisan token | OJK. Sifat nontradable, kendaraan kampanye, Bagian 4.3 |
| D. Token terkait perdagangan di bursa komoditas atau derivatif | Referensi harga atau penyelesaian pada BMKS | Transaksi bursa komoditas, derivatif | OJK untuk BMKS, Bappebti untuk PBK dan SRG [24][25][51]. Batas dengan model A belum dipetakan |

BMKS: UU 4/2026 membentuk bursa mineral dan komoditas strategis, Pasal 132A, dan memberi OJK wewenang mengatur serta mengawasinya [8][26]. POJK 16/2026 memuat antara lain mekanisme berbasis digital, harga dan mutu, penyelesaian transaksi, dan manajemen risiko [26]. Bursa dijadwalkan beroperasi 1 Januari 2027, dan daftar komoditasnya menunggu Perpres [25][27]. Hubungan antara token komoditas, dengan OJK sebagai pengawas aset keuangan digital, dan transaksi komoditas di BMKS, dengan OJK sebagai pengawas bursa, adalah celah penelitian. Dua fungsi di bawah satu otoritas, tetapi dengan rezim, direktorat, dan kepala eksekutif pengawas yang berbeda [8][26].

Pelaku industri menilai tokenisasi emas paling potensial [21], dan OJK menyebut emas sebagai contoh komoditas nasional yang didorong [18]. Untuk komoditas perkebunan atau mineral lain, naskah perlu menunjukkan komoditas itu masuk atau tidak dalam daftar strategis, yang belum ditetapkan [27].

## 7. Perbandingan internasional, ringkas

| Lembaga | Temuan relevan | Pelajaran untuk Indonesia |
| --- | --- | --- |
| IOSCO, Nov 2025, Monitoring Report 18 Nov 2026 | Adopsi masih terbatas. Sebagian besar risiko sudah tercakup kerangka yang ada tetapi muncul berbeda pada arsitektur DLT. Ketidakpastian hukum, risiko operasional, dan siber ditekankan. Pendekatan regulator beragam [42][50]. Laporan 2026: tokenisasi maju tetapi masih transisional dan terfragmentasi [43]. | Argumen same activity, same risk. Menguatkan pendekatan berbasis fungsi dan menolak pengecualian karena teknologi. |
| BIS, AER 2025 dan 2026, Agorá | Stablecoin belum memenuhi singleness, elasticity, integrity [39]. Edisi 2026 menegaskan sifat dasar uang dan integritas keuangan [40]. Unified ledger dan Agorá menguji reserve serta deposit tertokenisasi di platform bersama [39][41]. | Jangkar uang bank sentral sebagai dasar bagi klaim bahwa mandat BI hadir pada aset penyelesaian. |
| FSI-BIS dan FSB, 2024 sampai 2025 | Tokenisasi masih awal. Pilihan aset penyelesaian dan komposabilitas relevan bagi stabilitas keuangan. Kendala adopsi: permintaan investor, interoperabilitas, ketidakpastian hukum [44]. | Kerangka risiko untuk bagian stabilitas keuangan. |
| MAS Singapura, 2026 | Guide on the Tokenisation of Bank Deposits, 18 Nov 2026. Karakter token menentukan apakah ia deposit [45]. MAS menerbitkan MAS Bills tertokenisasi senilai S$100 juta yang diselesaikan dengan CBDC dolar Singapura pada November 2026 [46]. Konsultasi kerangka penerbitan stablecoin pada 1 Sep 2026 [47]. | Contoh bank sentral yang mengaitkan tokenisasi aset dengan uang bank sentral dan memberi uji karakter untuk token deposito. |

## 8. Kerangka argumen untuk naskah JCLI

### 8.1 Pertanyaan riset dan tesis

1. RQ1. Bagaimana UU 4/2026 dan peraturan turunannya membagi kewenangan antara OJK dan BI atas aset yang ditokenisasi, dan apa celahnya untuk token yang berfungsi ganda, yaitu investasi dan media transaksi?
2. RQ2. Apakah pilihan aset penyelesaian, stablecoin, deposit token, atau Rupiah Digital, merupakan titik masuk yang tepat bagi mandat BI atas tokenisasi aset nyata?
3. RQ3. Apa konsekuensi desain kepatuhan sebagai kode, ERC-3643, bagi akuntabilitas hukum dan kapasitas pengawasan?

Tesis yang diuji: perimeter regulasi tokenisasi sebaiknya ditarik berdasarkan fungsi, yaitu apa yang dilakukan token dan dengan uang apa ia diselesaikan, bukan berdasarkan bentuk teknologi atau label "aset ditokenisasi" semata. Mandat BI atas stabilitas sistem pembayaran dan nilai rupiah paling kuat diaktifkan melalui syarat aset penyelesaian.

### 8.2 Usulan judul kerja

- Where Does the Token Sit? Regulatory Perimeters, Settlement Money, and the Mandate of Bank Indonesia in Asset Tokenisation
- Programmable Compliance, Unsettled Perimeters: Tokenised Sukuk and Commodities under Indonesia's Post-2026 Financial Sector Law

### 8.3 Kerangka struktur, format JCLI

| Bagian | Isi | Perkiraan kata |
| --- | --- | --- |
| I. Introduction | Masalah, tesis, kontribusi, metode, doktrinal, komparatif, studi kasus ilustratif | 900 |
| II. Tokenisation and the Perimeter Problem | Konsep tokenisasi, ERC-3643, aset penyelesaian, kerangka BIS, IOSCO, FSB | 1.400 |
| III. Indonesia's Evolving Framework | UU 4/2026, POJK 27/2024 jo. 23/2025, RPOJK, POJK 17/2025, BMKS, mandat BI, sandbox | 1.900 |
| IV. Case Study: A Tokenised SCF Sukuk Model | Platform Demo sebagai stress test, pemetaan Tabel 4.3, lima titik tegang | 1.800 |
| V. Commodity Tokens and the BMKS Boundary | Empat model token, batas dengan bursa dan derivatif | 900 |
| VI. Settlement Money and the Central Bank Mandate | Argumen utama, syarat aset penyelesaian, koordinasi BI dan OJK, Rupiah Digital | 1.300 |
| VII. Comparative Notes and Recommendations | MAS dan lainnya, rekomendasi kelembagaan | 700 |
| VIII. Conclusion |  | 300 |

### 8.4 Kelemahan yang harus diantisipasi

- Platform Demo tidak dapat dinilai sebagai pelanggaran. Demo ini berada di testnet dan menyatakan bukan penawaran efek [2]. Gunakan sebagai ilustrasi desain dengan bahasa hipotesis.
- Risiko sistemik masih kecil. Sandbox emas sekitar Rp8 miliar [21]. Argumen berbasis mandat BI harus tentang desain kelembagaan sebelum skala membesar.
- Sumber sekunder berat. Banyak informasi 2026 berasal dari media. Gantikan dengan naskah resmi sebelum naskah dikirim, Bagian 9.
- Format hukum. JCLI memakai footnote Chicago dan penomoran bagian romawi [1]. Ahli hukum sebagai ko-penulis akan memperkuat bagian doktrinal.

## 9. Celah verifikasi dan langkah berikutnya

| No. | Item yang harus diverifikasi | Alasan | Cara |
| --- | --- | --- | --- |
| 1 | Isi pasal draf RPOJK Penawaran Aset Keuangan Digital, tersedia sebagai .docx, tidak terbaca oleh alat riset | Inti analisis Bagian 3 dan 4.3 bergantung pada definisi dan syarat penawarannya | Unduh berkas dari laman rancangan regulasi OJK [14] dan baca penuh |
| 2 | Apakah POJK tokenisasi aset nyata sudah terbit setelah 23 Nov 2026 | Target bergeser dari Q3-2026 menjadi akhir 2026 atau awal 2027 [15][16][18] | Pantau laman regulasi OJK sampai tenggat 12 Feb 2027 |
| 3 | Naskah resmi UU 4/2026, Pasal 7 UU BI, Pasal 132A, dan penjelasan Pasal 213, stablecoin | Beberapa rujukan memakai ringkasan dan sumber sekunder [8][9][53] | Unduh dari JDIH atau Setneg |
| 4 | Tanggal berlaku POJK 17/2025 | Sumber berbeda tentang tanggal berlaku. Laman OJK mencantumkan format tanggal berbeda dari yang dilaporkan Allen and Gledhill [28][29] | Cek teks resmi POJK |
| 5 | Fatwa DSN-MUI tentang aset digital syariah dan tokenisasi | DSN-MUI menargetkan fatwa Nov 2026 [37], statusnya belum diketahui | Cek siaran DSN-MUI |
| 6 | Entitas dan pemilik Safe kampanye, identitas platform SCF dan manajer investasi mitra, kode kontrak dan audit, data proof of reserve aktual | Sebagian besar klaim bersumber dari situs Platform Demo [2] sampai [5] | Baca kontrak di Arbiscan, minta dokumentasi hukum ke operator |
| 7 | Spesifikasi ERC-3643, forced transfer, recovery, dan peran agent | Pernyataan pada Bagian 5.1 sebagian berasal dari pemahaman penulis dan belum dikonfirmasi pada teks [6] | Baca teks EIP dan dokumentasi ERC3643 Association |
| 8 | Posisi terkini BI tentang Rupiah Digital dan stablecoin | Rujukan utama berasal dari 2025 [32] dan kebijakan dapat berubah sejak itu | Cek pernyataan BI terbaru dan dokumen Proyek Garuda tahap lanjut |
| 9 | Rujukan fatwa DSN-MUI yang dicantumkan Platform Demo dan relevansinya bagi sukuk mudharabah | Platform Demo memberi label "illustrative" [3], kecocokan rujukan belum diperiksa | Bandingkan dengan daftar fatwa DSN-MUI |

Langkah berikutnya yang disarankan: unduh dan baca draf RPOJK, pilih satu dari tiga RQ sebagai poros dan jadikan dua lainnya sub-argumen, tentukan ko-penulis hukum, susun versi Bahasa Inggris dari kerangka Bagian 8.3 dengan footnote Chicago.

## 10. Daftar sumber

Lihat `02-daftar-sumber.md`. Sumber media dan ringkasan pihak ketiga ditandai dalam judul. Naskah akhir sebaiknya mengutip dokumen resmi OJK, BI, BIS, IOSCO, dan MAS. Semua tautan diakses pada atau sebelum 1 Desember 2026. Tautan ke situs proyek komersial sengaja disembunyikan dalam edisi publik ini.
