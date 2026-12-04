# OWASP-Juice-Shop-DOM-based-Cross-Site-Scripting (XSS)

Deskripsi: DOM-based Cross-Site Scripting (XSS) adalah kerentanan di sisi klien yang terjadi ketika aplikasi web memproses data tidak tepercaya di dalam Document Object Model (DOM) peramban tanpa validasi atau sanitasi yang tepat. Berbeda dengan kerentanan XSS tradisional yang dieksekusi di server, DOM-based XSS memanfaatkan kode JavaScript sisi klien yang secara dinamis menulis data yang dapat dikendalikan pengguna ke halaman. Penyerang dapat menyuntikkan skrip berbahaya melalui parameter URL, fragmen hash, atau sumber sisi klien lainnya yang diproses oleh kode JavaScript rentan, sehingga menyebabkan peramban mengeksekusi kode arbitrer dalam konteks sesi korban.

OWASP-Juice-Shop-XSS
Temuan kerentanan DOM-based Cross-Site Scripting (DOM XSS), tingkat keparahan, catatan rekognisi, penilaian dampak, remediasi, dan referensi standar pada OWASP Juice Shop ([http://192.168.1.20:3000](http://192.168.1.20:3000)) menggunakan Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: DOM-based Cross-Site Scripting (DOM XSS)
* Tingkat Keparahan Bug Ini: Medium
* Aplikasi Target: OWASP Juice Shop ([http://192.168.1.20:3000](http://192.168.1.20:3000))
* Rute dan Parameter Terdampak: /#/search?q=
* Payload Bukti Konsep: 
* Perilaku yang Diamati: Pengiriman payload melalui parameter q pada rute pencarian sisi klien diproses di dalam DOM peramban dan memicu eksekusi JavaScript berupa kotak dialog alert yang menampilkan teks XSS.



## Tingkat Keparahan (Critical, High, Medium, Low)

* Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
* High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau XSS berdampak tinggi pada sesi administrator maupun pengguna bernilai tinggi.
* Medium: Kerentanan yang memberikan dampak moderat atau memerlukan interaksi maupun kondisi tertentu seperti mengarahkan korban membuka tautan berisi payload XSS, paparan informasi terbatas, atau kelemahan yang dampaknya bergantung pada kontrol keamanan lain. Bug DOM-based XSS pada temuan ini berada pada tingkat Medium.
* Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug DOM-based Cross-Site Scripting (DOM XSS) pada temuan ini diklasifikasikan sebagai Medium karena eksekusi JavaScript terjadi di sisi klien melalui rute pencarian dan memerlukan interaksi korban membuka tautan berisi payload, dengan dampak yang bergantung pada konteks sesi serta kontrol keamanan aplikasi.

## Catatan Teknis dan Rekognisi

* Perilaku Rute Sisi Klien: Fragmen hash (#/search?q=...) ditangani di sisi klien pada Firefox dan mengeksekusi payload yang disuntikkan di dalam DOM, sedangkan permintaan ke jalur dasar / pada Repeater mengembalikan kerangka dokumen HTML dasar aplikasi halaman tunggal (SPA) beserta header respons seperti Access-Control-Allow-Origin: * dan X-Recruiting: /#/jobs.


* Pengamatan Burp Suite Pro: Pencatatan Logger merekam permintaan dan respons HTTP 200 terhadap host 192.168.1.20 pada port 3000 dari berbagai alat seperti Repeater dan Intruder.


* Pengujian Intruder: Menyiapkan daftar payload XSS pada Intruder (Simple list, 13 payload) untuk menguji berbagai alternatif tag HTML, atribut event handler, serta ekspresi JavaScript.



## Dampak

* Eksekusi JavaScript Arbitrer dalam Konteks Peramban: Penyerang dapat menyusun URL berisi payload berbahaya pada parameter q di bawah jalur /#/search?q= dan mengecoh korban untuk membukanya, sehingga mengeksekusi JavaScript arbitrer dalam konteks asal aplikasi.


* Risiko Paparan Sesi dan Data Sensitif: Skrip berbahaya yang dijalankan pada sesi peramban korban dapat berupaya membaca data sisi klien yang dapat diakses (seperti token atau item penyimpanan lokal) maupun melakukan tindakan tidak sah atas nama pengguna, bergantung pada kontrol keamanan peramban dan atribut cookie.
* Phishing dan Manipulasi Antarmuka Pengguna: Penyerang dapat mengubah konten halaman secara dinamis di dalam DOM atau mengelabui pengguna melalui elemen antarmuka dan jendela dialog palsu.

## Log Bukti

* Screenshot_2026-12-04_08_48_39_2.png: Tampilan pencarian awal pada OWASP Juice Shop ([http://192.168.1.20:3000/#/search?q=xss](http://192.168.1.20:3000/#/search?q=xss)) di peramban Firefox.


* Screenshot_2026-12-04_08_48_46_2.png: Tab Logger pada Burp Suite Professional yang mencatat permintaan dan respons HTTP 200 terhadap 192.168.1.20 beserta header Access-Control-Allow-Origin dan X-Recruiting.


* Screenshot_2026-12-04_08_48_55_2.png: Tab Repeater pada Burp Suite Professional yang menampilkan permintaan dan respons HTTP 200 dengan dokumen HTML dasar OWASP Juice Shop.


* Screenshot_2026-12-04_08_49_02_2.png: Konfigurasi posisi payload pada tab Intruder Burp Suite Professional dengan target [http://192.168.1.20:3000](http://192.168.1.20:3000).


* Screenshot_2026-12-04_08_49_21_2.png: Tab Payloads pada Intruder Burp Suite Professional yang dikonfigurasi dengan daftar 13 payload XSS.


* Screenshot_2026-12-04_08_49_27_2.png: Hasil eksekusi serangan Intruder yang menampilkan seluruh payload mendapatkan respons HTTP 200.


* Screenshot_2026-12-04_08_49_35_2.png: Dialog Show response in browser pada hasil Intruder untuk payload .


* Screenshot_2026-12-04_08_49_48_2.png: Tampilan Firefox yang merender payload XSS pada [http://192.168.1.20:3000/#/search?q=](http://192.168.1.20:3000/#/search?q=) dengan payload  dan memicu kemunculan popup alert XSS.

## Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) ([https://cwe.mitre.org/data/definitions/79.html](https://cwe.mitre.org/data/definitions/79.html))
* OWASP DOM Based XSS Prevention Cheat Sheet ([https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html))
* OWASP Web Security Testing Guide: Testing for DOM-based Cross Site Scripting ([https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting))
* OWASP Top 10:2021 - A03:2021 Injection (Mencakup CWE-79 Cross-site Scripting) ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* Dokumentasi OWASP Juice Shop ([https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/))
