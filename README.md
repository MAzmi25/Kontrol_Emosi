<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Bagaimana Cara Mengatasi Amarah?", "id": "Tarik Napas Dalam." },
  { "en": "Mengapa Perlu Kontrol Emosi?", "id": "Untuk Ketenangan Batin." },
  { "en": "Apa Langkah Pertama Kendalikan Emosi?", "id": "Sadarilah Perasaan Anda." },
  { "en": "Bagaimana Menenangkan Pikiran Kalut?", "id": "Fokus Pada Saat Ini." },
  { "en": "Apa Manfaat Jeda Sejenak?", "id": "Mencegah Reaksi Berlebihan." },
  { "en": "Bagaimana Cara Mengelola Stres?", "id": "Lakukan Aktivitas Menenangkan." },
  { "en": "Saat Sedih Harus Berbuat Apa?", "id": "Izinkan Diri Merasakannya." },
  { "en": "Bagaimana Menghadapi Rasa Kecewa?", "id": "Terima Dan Lepaskan." },
  { "en": "Teknik Apa Untuk Redakan Cemas?", "id": "Gunakan Teknik Relaksasi." },
  { "en": "Pentingkah Menulis Jurnal Emosi?", "id": "Sangat Membantu Refleksi." },
  { "en": "Bagaimana Cara Berpikir Positif?", "id": "Latih Rasa Syukur." },
  { "en": "Apa Yang Dilakukan Saat Frustrasi?", "id": "Ambil Jarak Sejenak." },
  { "en": "Mengapa Olahraga Bisa Redakan Emosi?", "id": "Melepaskan Hormon Endorfin." },
  { "en": "Bagaimana Cara Mengubah Perspektif?", "id": "Lihat Dari Sudut Lain." },
  { "en": "Apa Itu Validasi Emosi Diri?", "id": "Mengakui Perasaan Sendiri." },
  { "en": "Bagaimana Berhenti Terlalu Banyak Berpikir?", "id": "Alihkan Perhatian Anda." },
  { "en": "Apa Dampak Buruk Menahan Emosi?", "id": "Menumpuk Menjadi Stres." },
  { "en": "Bagaimana Melatih Kesabaran Diri?", "id": "Mulai Dari Hal Kecil." },
  { "en": "Kapan Waktu Tepat Mencari Bantuan?", "id": "Saat Terasa Berat." },
  { "en": "Bagaimana Menghadapi Kritik Tajam?", "id": "Jangan Ambil Hati." },
  { "en": "Musik Dapat Membantu Emosi?", "id": "Ya Sangat Membantu." },
  { "en": "Bagaimana Cara Memaafkan Diri?", "id": "Akui Kesalahan Belajar." },
  { "en": "Pentingkah Tidur Cukup Untuk Emosi?", "id": "Sangat Berpengaruh Besar." },
  { "en": "Bagaimana Cara Menghindari Penyesalan?", "id": "Pikirkan Konsekuensi Tindakan." },
  { "en": "Apa Itu Teknik Grounding Cemas?", "id": "Fokus Pada Lima Indra." },
  { "en": "Bagaimana Berkomunikasi Saat Emosi?", "id": "Gunakan Kata-Kata Tenang." },
  { "en": "Apa Cara Sehat Meluapkan Marah?", "id": "Dengan Berolahraga Fisik." },
  { "en": "Bagaimana Menjadi Lebih Empati?", "id": "Dengarkan Orang Lain." },
  { "en": "Apa Yang Harus Diingat Saat Marah?", "id": "Ini Akan Berlalu." },
  { "en": "Bagaimana Mengidentifikasi Pemicu Emosi?", "id": "Perhatikan Pola Reaksi." },
  { "en": "Perlukah Membatasi Media Sosial?", "id": "Ya Jaga Kesehatan Mental." },
  { "en": "Bagaimana Menghadapi Rasa Iri?", "id": "Fokus Pada Diri." },
  { "en": "Apa Fungsi Meditasi Untuk Emosi?", "id": "Melatih Ketenangan Pikiran." },
  { "en": "Bagaimana Cara Meningkatkan Resiliensi?", "id": "Belajar Dari Kegagalan." },
  { "en": "Bagaimana Mengatasi Perasaan Kesepian?", "id": "Hubungi Teman Terdekat." },
  { "en": "Berbicara Dengan Teman Membantu?", "id": "Ya Melegakan Beban." },
  { "en": "Bagaimana Menghadapi Ketidakpastian Hidup?", "id": "Fokus Hal Terkendali." },
  { "en": "Apa Itu Self-Compassion?", "id": "Baik Pada Diri." },
  { "en": "Bagaimana Cara Mengelola Ekspektasi?", "id": "Tetap Realistis Saja." },
  { "en": "Mengapa Tertawa Itu Penting?", "id": "Mengurangi Hormon Stres." },
  { "en": "Bagaimana Menghentikan Pikiran Negatif?", "id": "Tantang Pikiran Tersebut." },
  { "en": "Apa Arti Ikhlas Menerima Keadaan?", "id": "Melepaskan Kontrol Sepenuhnya." },
  { "en": "Bagaimana Membangun Mood Positif Pagi?", "id": "Awali Dengan Syukur." },
  { "en": "Apa Yang Dilakukan Saat Gugup?", "id": "Lakukan Pernapasan Kotak." },
  { "en": "Bagaimana Agar Tidak Mudah Tersinggung?", "id": "Tingkatkan Rasa Percaya Diri." },
  { "en": "Apa Manfaat Jalan Kaki?", "id": "Menjernihkan Isi Pikiran." },
  { "en": "Bagaimana Menghadapi Perasaan Bersalah?", "id": "Ambil Pelajaran Berharga." },
  { "en": "Perlukah Menangis Saat Sedih?", "id": "Ya Itu Sangat Sehat." },
  { "en": "Bagaimana Cara Tetap Tenang?", "id": "Berpikir Sebelum Bertindak." },
  { "en": "Apa Itu Afirmasi Positif?", "id": "Kalimat Positif Diri." },
  { "en": "Bagaimana Mengendalikan Impuls Diri?", "id": "Beri Jeda Lima Detik." },
  { "en": "Apa Pentingnya Mengenal Diri?", "id": "Kunci Kontrol Emosi." },
  { "en": "Bagaimana Menghadapi Rasa Takut?", "id": "Hadapi Secara Bertahap." },
  { "en": "Bisakah Makanan Mempengaruhi Emosi?", "id": "Ya Sangat Berpengaruh." },
  { "en": "Bagaimana Mengatasi Malas Bergerak?", "id": "Mulai Lima Menit." },
  { "en": "Apa Tanda Emosi Tidak Stabil?", "id": "Perubahan Mood Drastis." },
  { "en": "Bagaimana Cara Mengurangi Overthinking?", "id": "Tulis Semua Kekhawatiran." },
  { "en": "Apa Manfaat Menetapkan Batasan?", "id": "Menjaga Energi Mental." },
  { "en": "Bagaimana Cara Respon Dengan Bijak?", "id": "Dengarkan Dulu Sepenuhnya." },
  { "en": "Mengapa Perlu Waktu Untuk Sendiri?", "id": "Mengisi Ulang Energi." },
  { "en": "Bagaimana Menghadapi Perubahan Tiba-Tiba?", "id": "Bersikap Fleksibel Adaptif." },
  { "en": "Apa Yang Dimaksud Regulasi Emosi?", "id": "Kemampuan Mengelola Perasaan." },
  { "en": "Bagaimana Berhenti Menyalahkan Orang Lain?", "id": "Ambil Tanggung Jawab." },
  { "en": "Apakah Emosi Itu Bisa Menular?", "id": "Ya Tentu Saja." },
  { "en": "Bagaimana Menghadapi Hari Buruk?", "id": "Lakukan Perawatan Diri." },
  { "en": "Apa Peran Humor Atasi Stres?", "id": "Meringankan Beban Pikiran." },
  { "en": "Bagaimana Cara Fokus Pada Solusi?", "id": "Bukan Pada Masalahnya." },
  { "en": "Pentingkah Memahami Bahasa Tubuh?", "id": "Ya Mengerti Emosi." },
  { "en": "Bagaimana Menghadapi Rasa Cemburu?", "id": "Komunikasikan Perasaan Anda." },
  { "en": "Apa Manfaat Memiliki Hobi?", "id": "Sarana Pelepasan Stres." },
  { "en": "Bagaimana Menjaga Energi Positif?", "id": "Hindari Lingkungan Toksik." },
  { "en": "Apa Langkah Setelah Membuat Kesalahan?", "id": "Maafkan Diri Sendiri." },
  { "en": "Bagaimana Cara Menghargai Proses?", "id": "Nikmati Setiap Langkah." },
  { "en": "Apa Tanda Kecerdasan Emosional?", "id": "Mampu Mengelola Emosi." },
  { "en": "Bagaimana Mengelola Emosi Di Pekerjaan?", "id": "Tetap Profesional Tenang." },
  { "en": "Mengapa Jangan Membuat Keputusan Saat Emosi?", "id": "Logika Tidak Jalan." },
  { "en": "Bagaimana Menghadapi Orang Yang Sulit?", "id": "Tetapkan Batasan Jelas." },
  { "en": "Apa Itu Teknik Butterfly Hug?", "id": "Menepuk Dada Menenangkan." },
  { "en": "Bagaimana Mengatasi Kelelahan Emosional?", "id": "Istirahat Tanpa Gangguan." },
  { "en": "Pentingkah Memvalidasi Emosi Orang Lain?", "id": "Ya Membangun Hubungan." },
  { "en": "Bagaimana Menemukan Pemicu Bahagia?", "id": "Lakukan Hal Disukai." },
  { "en": "Apa Itu Jeda Kognitif?", "id": "Berhenti Dan Berpikir." },
  { "en": "Bagaimana Mengelola Rasa Gugup Berbicara?", "id": "Latihan Pernapasan Perut." },
  { "en": "Apa Dampak Alam Pada Emosi?", "id": "Memberikan Efek Menenangkan." },
  { "en": "Bagaimana Berdamai Dengan Masa Lalu?", "id": "Ambil Hikmahnya Lepaskan." },
  { "en": "Apa Cara Menghadapi Ketidakadilan?", "id": "Salurkan Secara Konstruktif." },
  { "en": "Bagaimana Tetap Optimis Saat Sulit?", "id": "Cari Sisi Positifnya." },
  { "en": "Mengapa Perlu Mengurangi Kafein?", "id": "Meningkatkan Rasa Cemas." },
  { "en": "Bagaimana Cara Melatih Otot Sabar?", "id": "Latihan Menunda Keinginan." },
  { "en": "Apa Itu Mindfulness Sehari-Hari?", "id": "Menyadari Setiap Aktivitas." },
  { "en": "Bagaimana Mengatasi Rasa Malu?", "id": "Fokus Pada Kelebihan." },
  { "en": "Pentingkah Memiliki Rutinitas Harian?", "id": "Memberi Rasa Aman." },
  { "en": "Bagaimana Menghindari Drama Tidak Perlu?", "id": "Jangan Ikut Campur." },
  { "en": "Apa Manfaat Menjadi Pendengar Baik?", "id": "Memahami Sudut Pandang." },
  { "en": "Bagaimana Menghadapi Kekehan Orang Lain?", "id": "Tingkatkan Rasa Percaya." },
  { "en": "Apa Yang Dimaksud Self-Talk Positif?", "id": "Berbicara Baik Diri." },
  { "en": "Bagaimana Cara Mengatur Prioritas?", "id": "Fokus Yang Terpenting." },
  { "en": "Kapan Harus Mengatakan Tidak?", "id": "Saat Melebihi Batas." },
  { "en": "Bagaimana Cara Mengatasi Cemas?", "id": "Fokus Pada Pernapasan." },
  { "en": "Mengapa Perlu Melepas Emosi?", "id": "Agar Tidak Terpendam." },
  { "en": "Apa Langkah Awal Kelola Marah?", "id": "Hitung Sampai Sepuluh." },
  { "en": "Bagaimana Menenangkan Hati Gelisah?", "id": "Dengarkan Musik Tenang." },
  { "en": "Apa Manfaat Menulis Perasaan?", "id": "Membantu Memproses Emosi." },
  { "en": "Bagaimana Cara Mengelola Kecewa?", "id": "Akui Perasaan Anda." },
  { "en": "Saat Gugup Harus Bagaimana?", "id": "Lakukan Peregangan Ringan." },
  { "en": "Bagaimana Menghadapi Rasa Takut?", "id": "Visualisasikan Keberhasilan Anda." },
  { "en": "Teknik Apa Untuk Redakan Panik?", "id": "Gunakan Teknik 5-4-3-2-1." },
  { "en": "Pentingkah Memahami Pemicu Stres?", "id": "Sangat Penting Dihindari." },
  { "en": "Bagaimana Cara Berpikir Jernih?", "id": "Ambil Jeda Sejenak." },
  { "en": "Apa Yang Dilakukan Saat Buntu?", "id": "Jalan-Jalan Sebentar." },
  { "en": "Mengapa Tidur Cukup Itu Penting?", "id": "Memulihkan Kondisi Emosi." },
  { "en": "Bagaimana Cara Mengubah Pola Pikir?", "id": "Latih Afirmasi Positif." },
  { "en": "Apa Itu Mendengarkan Secara Aktif?", "id": "Pahami Pesan Sepenuhnya." },
  { "en": "Bagaimana Berhenti Merasa Bersalah?", "id": "Belajar Memaafkan Diri." },
  { "en": "Apa Dampak Buruk Emosi Negatif?", "id": "Mempengaruhi Kesehatan Fisik." },
  { "en": "Bagaimana Melatih Pikiran Positif?", "id": "Syukuri Tiga Hal." },
  { "en": "Kapan Waktu Tepat Berbagi Cerita?", "id": "Saat Anda Siap." },
  { "en": "Bagaimana Menghadapi Kegagalan?", "id": "Lihat Sebagai Pembelajaran." },
  { "en": "Aromaterapi Dapat Membantu Emosi?", "id": "Ya Memberi Ketenangan." },
  { "en": "Bagaimana Cara Memaafkan Orang Lain?", "id": "Lepaskan Beban Dendam." },
  { "en": "Pentingkah Nutrisi Baik Untuk Emosi?", "id": "Sangat Mempengaruhi Mood." },
  { "en": "Bagaimana Cara Menghindari Konflik?", "id": "Pilih Kata Dengan Bijak." },
  { "en": "Apa Itu Teknik Pernapasan Diafragma?", "id": "Napas Dalam Perut." },
  { "en": "Bagaimana Berbicara Tanpa Menyakiti?", "id": "Gunakan 'Saya' Bukan 'Kamu'." },
  { "en": "Apa Cara Sehat Ekspresikan Sedih?", "id": "Menangis Jika Perlu." },
  { "en": "Bagaimana Menjadi Lebih Pengertian?", "id": "Coba Posisi Mereka." },
  { "en": "Apa Yang Harus Diingat Saat Kecewa?", "id": "Ini Bukan Akhir." },
  { "en": "Bagaimana Mengenali Tanda Kelelahan?", "id": "Kurang Energi Fokus." },
  { "en": "Perlukah Detoks Digital Rutin?", "id": "Ya Istirahatkan Pikiran." },
  { "en": "Bagaimana Menghadapi Perasaan Iri?", "id": "Fokus Pencapaian Sendiri." },
  { "en": "Apa Fungsi Seni Untuk Emosi?", "id": "Media Ekspresi Kreatif." },
  { "en": "Bagaimana Cara Meningkatkan Ketahanan?", "id": "Hadapi Tantangan Kecil." },
  { "en": "Bagaimana Mengatasi Perasaan Ditolak?", "id": "Ingat Nilai Diri." },
  { "en": "Tertawa Dengan Teman Membantu?", "id": "Ya Meningkatkan Suasana Hati." },
  { "en": "Bagaimana Menghadapi Kritik Membangun?", "id": "Terima Dengan Lapang Dada." },
  { "en": "Apa Itu Kasih Sayang Diri?", "id": "Perlakukan Diri Baik." },
  { "en": "Bagaimana Cara Mengelola Harapan?", "id": "Jaga Agar Realistis." },
  { "en": "Mengapa Humor Itu Sehat?", "id": "Melepas Ketegangan Otot." },
  { "en": "Bagaimana Menghentikan Kebiasaan Mengeluh?", "id": "Cari Solusi Praktis." },
  { "en": "Apa Arti Menerima Ketidaksempurnaan?", "id": "Menjadi Manusia Wajar." },
  { "en": "Bagaimana Membangun Pagi Produktif?", "id": "Rencanakan Malam Sebelumnya." },
  { "en": "Apa Yang Dilakukan Saat Malu?", "id": "Tarik Napas Perlahan." },
  { "en": "Bagaimana Agar Tidak Baperan?", "id": "Jangan Anggap Pribadi." },
  { "en": "Apa Manfaat Berada Di Alam?", "id": "Menurunkan Tingkat Stres." },
  { "en": "Bagaimana Menghadapi Penyesalan Mendalam?", "id": "Jadikan Pelajaran Hidup." },
  { "en": "Perlukah Menetapkan Batas Emosional?", "id": "Ya Lindungi Diri." },
  { "en": "Bagaimana Cara Tetap Sabar?", "id": "Ingat Tujuan Akhir." },
  { "en": "Apa Itu Jurnal Rasa Syukur?", "id": "Menulis Hal Disyukuri." },
  { "en": "Bagaimana Mengendalikan Keinginan Impulsif?", "id": "Tunda Selama 10 Menit." },
  { "en": "Apa Pentingnya Refleksi Diri?", "id": "Memahami Pertumbuhan Pribadi." },
  { "en": "Bagaimana Menghadapi Rasa Ragu?", "id": "Ingat Keberhasilan Lalu." },
  { "en": "Bisakah Hewan Peliharaan Membantu?", "id": "Ya Memberi Ketenangan." },
  { "en": "Bagaimana Mengatasi Kebiasaan Menunda?", "id": "Bagi Tugas Kecil." },
  { "en": "Apa Tanda Kecerdasan Emosi Tinggi?", "id": "Mampu Berempati Baik." },
  { "en": "Bagaimana Cara Mengurangi Drama?", "id": "Fokus Fakta Bukan Gosip." },
  { "en": "Apa Manfaat Menjaga Jarak Sejenak?", "id": "Mendapatkan Perspektif Baru." },
  { "en": "Bagaimana Cara Merespon Dengan Tenang?", "id": "Jangan Langsung Bereaksi." },
  { "en": "Mengapa Perlu Waktu Berkualitas Sendiri?", "id": "Mengenal Diri Lebih." },
  { "en": "Bagaimana Menghadapi Situasi Tak Terduga?", "id": "Tetap Fleksibel Terbuka." },
  { "en": "Apa Yang Dimaksud Kontrol Impuls?", "id": "Kemampuan Menahan Dorongan." },
  { "en": "Bagaimana Berhenti Membandingkan Diri?", "id": "Fokus Perjalanan Sendiri." },
  { "en": "Apakah Suasana Hati Menular?", "id": "Ya Sangat Cepat." },
  { "en": "Bagaimana Menghadapi Komentar Negatif?", "id": "Abaikan Jika Tak Relevan." },
  { "en": "Apa Peran Imajinasi Atasi Cemas?", "id": "Bayangkan Tempat Tenang." },
  { "en": "Bagaimana Cara Fokus Pada Kebaikan?", "id": "Catat Tiga Kebaikan." },
  { "en": "Pentingkah Memahami Emosi Orang Lain?", "id": "Ya Membangun Koneksi." },
  { "en": "Bagaimana Menghadapi Rasa Khawatir?", "id": "Tulis Dan Analisis." },
  { "en": "Apa Manfaat Membaca Buku?", "id": "Mengalihkan Pikiran Stres." },
  { "en": "Bagaimana Menjaga Keseimbangan Emosi?", "id": "Lakukan Aktivitas Seimbang." },
  { "en": "Apa Langkah Setelah Merasa Gagal?", "id": "Coba Lagi Berbeda." },
  { "en": "Bagaimana Cara Menghargai Hal Kecil?", "id": "Latih Perhatian Penuh." },
  { "en": "Apa Tanda Seseorang Cerdas Emosi?", "id": "Sadar Akan Perasaannya." },
  { "en": "Bagaimana Mengelola Emosi Di Rumah?", "id": "Ciptakan Suasana Tenang." },
  { "en": "Mengapa Jangan Berdebat Saat Lelah?", "id": "Emosi Mudah Tersulut." },
  { "en": "Bagaimana Menghadapi Orang Pesimis?", "id": "Beri Dukungan Positif." },
  { "en": "Apa Itu Teknik Relaksasi Progresif?", "id": "Kencangkan Kendurkan Otot." },
  { "en": "Bagaimana Mengatasi Ketakutan Ditolak?", "id": "Tingkatkan Harga Diri." },
  { "en": "Pentingkah Memvalidasi Perasaan Anak?", "id": "Ya Mengajarkan Regulasi." },
  { "en": "Bagaimana Menemukan Sumber Ketenangan?", "id": "Lakukan Meditasi Singkat." },
  { "en": "Apa Itu Jeda Emosional?", "id": "Waktu Menenangkan Diri." },
  { "en": "Bagaimana Mengelola Kecemasan Sosial?", "id": "Mulai Interaksi Kecil." },
  { "en": "Apa Dampak Senyuman Pada Diri?", "id": "Meningkatkan Mood Instan." },
  { "en": "Bagaimana Berdamai Dengan Kekurangan?", "id": "Fokus Pada Kelebihanmu." },
  { "en": "Apa Cara Menghadapi Rasa Bersalah?", "id": "Perbaiki Kesalahan Jika Bisa." },
  { "en": "Bagaimana Tetap Positif Di Lingkungan Negatif?", "id": "Batasi Interaksi Toksik." },
  { "en": "Mengapa Perlu Cukup Minum Air?", "id": "Mempengaruhi Fungsi Otak." },
  { "en": "Bagaimana Cara Melatih Empati?", "id": "Bayangkan Posisi Mereka." },
  { "en": "Apa Itu Pernapasan 4-7-8?", "id": "Tarik 4 Tahan 7 Hembuskan 8." },
  { "en": "Bagaimana Mengatasi Rasa Putus Asa?", "id": "Cari Bantuan Profesional." },
  { "en": "Pentingkah Memiliki Tujuan Hidup?", "id": "Memberi Arah Motivasi." },
  { "en": "Bagaimana Menghindari Perdebatan Sia-Sia?", "id": "Setuju Untuk Tidak Setuju." },
  { "en": "Apa Manfaat Menjadi Fleksibel?", "id": "Mudah Beradaptasi Perubahan." },
  { "en": "Bagaimana Menghadapi Perasaan Terluka?", "id": "Izinkan Diri Pulih." },
  { "en": "Apa Yang Dimaksud Respon Sadar?", "id": "Berpikir Sebelum Bertindak." },
  { "en": "Bagaimana Cara Mengurangi Iritasi?", "id": "Identifikasi Pemicu Iritasi." },
  { "en": "Kapan Harus Melepaskan Sesuatu?", "id": "Saat Tak Bisa Diubah." },
  { "en": "Bagaimana Cara Mengatasi Frustrasi?", "id": "Ubah Pendekatan Anda." },
  { "en": "Mengapa Perlu Kenali Pemicu?", "id": "Untuk Antisipasi Reaksi." },
  { "en": "Apa Langkah Awal Kelola Sedih?", "id": "Akui Kehadiran Rasa." },
  { "en": "Bagaimana Menenangkan Jiwa Resah?", "id": "Lakukan Aktivitas Kreatif." },
  { "en": "Apa Manfaat Bicara Pada Diri?", "id": "Memberi Semangat Sendiri." },
  { "en": "Bagaimana Cara Mengelola Iri Hati?", "id": "Syukuri Milik Sendiri." },
  { "en": "Saat Tertekan Harus Bagaimana?", "id": "Fokus Satu Tugas." },
  { "en": "Bagaimana Menghadapi Rasa Ragu Diri?", "id": "Ingat Prestasi Sebelumnya." },
  { "en": "Teknik Apa Untuk Redakan Gundah?", "id": "Tuliskan Semua Pikiran." },
  { "en": "Pentingkah Membangun Batasan Sehat?", "id": "Sangat Penting Dilakukan." },
  { "en": "Bagaimana Cara Berpikir Objektif?", "id": "Lihat Dari Dua Sisi." },
  { "en": "Apa Yang Dilakukan Saat Jenuh?", "id": "Cari Suasana Baru." },
  { "en": "Mengapa Dehidrasi Pengaruhi Emosi?", "id": "Menurunkan Fungsi Kognitif." },
  { "en": "Bagaimana Cara Mengubah Kebiasaan Buruk?", "id": "Mulai Dengan Langkah Kecil." },
  { "en": "Apa Itu Kecerdasan Emosional (EQ)?", "id": "Kemampuan Memahami Emosi." },
  { "en": "Bagaimana Berhenti Merasa Rendah Diri?", "id": "Fokus Pada Kelebihanmu." },
  { "en": "Apa Dampak Buruk Kurang Tidur?", "id": "Mudah Marah Iritasi." },
  { "en": "Bagaimana Melatih Otak Agar Tenang?", "id": "Dengan Latihan Meditasi." },
  { "en": "Kapan Waktu Tepat Mengambil Jeda?", "id": "Saat Emosi Memuncak." },
  { "en": "Bagaimana Menghadapi Kekecewaan Besar?", "id": "Beri Waktu Berduka." },
  { "en": "Relaksasi Otot Bisa Membantu?", "id": "Ya Melepas Ketegangan." },
  { "en": "Bagaimana Cara Melupakan Kesalahan?", "id": "Jadikan Sebagai Pelajaran." },
  { "en": "Pentingkah Asupan Gula Untuk Emosi?", "id": "Pengaruhi Mood Swing." },
  { "en": "Bagaimana Cara Menghindari Perdebatan?", "id": "Ubah Topik Pembicaraan." },
  { "en": "Apa Itu Teknik Visualisasi Positif?", "id": "Bayangkan Hasil Terbaik." },
  { "en": "Bagaimana Berbicara Tanpa Emosi?", "id": "Gunakan Nada Suara Netral." },
  { "en": "Apa Cara Sehat Ekspresikan Kecewa?", "id": "Bicarakan Secara Terbuka." },
  { "en": "Bagaimana Menjadi Pendengar Yang Baik?", "id": "Jangan Menyela Pembicaraan." },
  { "en": "Apa Yang Harus Diingat Saat Gagal?", "id": "Kegagalan Bukan Final." },
  { "en": "Bagaimana Mengenali Tanda Burnout?", "id": "Kelelahan Fisik Mental." },
  { "en": "Perlukah Batasan Penggunaan Gawai?", "id": "Ya Jaga Kesehatan Mata." },
  { "en": "Bagaimana Menghadapi Perasaan Dendam?", "id": "Fokus Pada Kedamaian." },
  { "en": "Apa Fungsi Imajinasi Untuk Tenang?", "id": "Ciptakan Tempat Damai." },
  { "en": "Bagaimana Cara Meningkatkan Optimisme?", "id": "Cari Sisi Baiknya." },
  { "en": "Bagaimana Mengatasi Perasaan Terjebak?", "id": "Cari Perspektif Baru." },
  { "en": "Mandi Air Hangat Membantu?", "id": "Ya Merelaksasi Otot." },
  { "en": "Bagaimana Menghadapi Kritik Pedas?", "id": "Ambil Yang Membangun." },
  { "en": "Apa Itu Dialog Batin Positif?", "id": "Afirmasi Diri Sendiri." },
  { "en": "Bagaimana Cara Mengelola Keinginan?", "id": "Bedakan Butuh Ingin." },
  { "en": "Mengapa Meditasi Itu Bermanfaat?", "id": "Melatih Fokus Ketenangan." },
  { "en": "Bagaimana Menghentikan Siklus Negatif?", "id": "Lakukan Sesuatu Berbeda." },
  { "en": "Apa Arti Menerima Diri Sendiri?", "id": "Hargai Kelebihan Kekurangan." },
  { "en": "Bagaimana Membangun Mood Pagi Hari?", "id": "Dengarkan Lagu Semangat." },
  { "en": "Apa Yang Dilakukan Saat Canggung?", "id": "Tersenyum Dengan Tulus." },
  { "en": "Bagaimana Agar Tidak Mudah Marah?", "id": "Pahami Pemicu Anda." },
  { "en": "Apa Manfaat Berkebun Untuk Emosi?", "id": "Menghubungkan Diri Alam." },
  { "en": "Bagaimana Menghadapi Trauma Masa Lalu?", "id": "Cari Bantuan Ahli." },
  { "en": "Perlukah Mengatakan 'Tidak' Kadang?", "id": "Ya Untuk Batasan Diri." },
  { "en": "Bagaimana Cara Tetap Fokus Bekerja?", "id": "Gunakan Teknik Pomodoro." },
  { "en": "Apa Itu Empati Pada Diri?", "id": "Memahami Perasaan Sendiri." },
  { "en": "Bagaimana Mengendalikan Reaksi Pertama?", "id": "Ambil Napas Perlahan." },
  { "en": "Apa Pentingnya Labeling Emosi?", "id": "Memberi Nama Perasaan." },
  { "en": "Bagaimana Menghadapi Rasa Bosan?", "id": "Coba Sesuatu Baru." },
  { "en": "Bisakah Memasak Meredakan Stres?", "id": "Ya Aktivitas Terapeutik." },
  { "en": "Bagaimana Mengatasi Perfeksionisme?", "id": "Tetapkan Standar Realistis." },
  { "en": "Apa Tanda Seseorang Cerdas Emosinya?", "id": "Tidak Mudah Tersinggung." },
  { "en": "Bagaimana Cara Mengurangi Kekhawatiran?", "id": "Jadwalkan Waktu Khawatir." },
  { "en": "Apa Manfaat Berdiam Diri Sejenak?", "id": "Memberi Ruang Berpikir." },
  { "en": "Bagaimana Cara Merespon Dengan Empati?", "id": "Validasi Perasaan Mereka." },
  { "en": "Mengapa Perlu Ruang Pribadi?", "id": "Memproses Emosi Sendiri." },
  { "en": "Bagaimana Menghadapi Perubahan Rencana?", "id": "Tetap Tenang Cari Solusi." },
  { "en": "Apa Yang Dimaksud Fleksibilitas Kognitif?", "id": "Kemampuan Mengubah Pikiran." },
  { "en": "Bagaimana Berhenti Terobsesi Sesuatu?", "id": "Alihkan Fokus Utama." },
  { "en": "Apakah Emosi Mempengaruhi Keputusan?", "id": "Ya Sangat Mempengaruhi." },
  { "en": "Bagaimana Menghadapi Suasana Hati Buruk?", "id": "Lakukan Perawatan Diri." },
  { "en": "Apa Peran Musik Atasi Sedih?", "id": "Mengubah Frekuensi Emosi." },
  { "en": "Bagaimana Cara Fokus Pada Sekarang?", "id": "Latih Kesadaran Penuh." },
  { "en": "Pentingkah Memahami Niat Baik Orang?", "id": "Ya Menghindari Salah Paham." },
  { "en": "Bagaimana Menghadapi Perasaan Hampa?", "id": "Terhubung Dengan Orang Lain." },
  { "en": "Apa Manfaat Menari Bebas?", "id": "Melepaskan Emosi Terpendam." },
  { "en": "Bagaimana Menjaga Ketenangan Batin?", "id": "Terima Apa Adanya." },
  { "en": "Apa Langkah Setelah Berbuat Salah?", "id": "Akui Dan Minta Maaf." },
  { "en": "Bagaimana Cara Menghargai Perbedaan?", "id": "Buka Pikiran Anda." },
  { "en": "Apa Tanda Seseorang Butuh Bantuan?", "id": "Menarik Diri Lingkungan." },
  { "en": "Bagaimana Mengelola Emosi Saat Rapat?", "id": "Fokus Pada Agenda." },
  { "en": "Mengapa Jangan Belanja Saat Emosi?", "id": "Memicu Pembelian Impulsif." },
  { "en": "Bagaimana Menghadapi Orang Yang Keras Kepala?", "id": "Sampaikan Fakta Data." },
  { "en": "Apa Itu Teknik Reframing Kognitif?", "id": "Mengubah Cara Pandang." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Penilaian?", "id": "Fokus Pada Niat Baik." },
  { "en": "Pentingkah Membangun Koneksi Sosial?", "id": "Ya Sistem Dukungan." },
  { "en": "Bagaimana Menemukan Sumber Kekuatan Diri?", "id": "Renungkan Keberhasilan Lalu." },
  { "en": "Apa Itu Pola Pikir Tetap?", "id": "Yakin Kemampuan Statis." },
  { "en": "Bagaimana Mengelola Rasa Tidak Aman?", "id": "Latih Kepercayaan Diri." },
  { "en": "Apa Dampak Kafein Pada Kecemasan?", "id": "Dapat Meningkatkan Gejala." },
  { "en": "Bagaimana Berdamai Dengan Kenyataan?", "id": "Fokus Hal Terkontrol." },
  { "en": "Apa Cara Menghadapi Gosip?", "id": "Jangan Terlibat Didalamnya." },
  { "en": "Bagaimana Tetap Tenang Di Tengah Kekacauan?", "id": "Fokus Pada Napas." },
  { "en": "Mengapa Perlu Menghidrasi Diri?", "id": "Otak Butuh Cairan." },
  { "en": "Bagaimana Cara Melatih Perspektif?", "id": "Lihat Gambaran Besar." },
  { "en": "Apa Itu Pola Pikir Bertumbuh?", "id": "Yakin Kemampuan Berkembang." },
  { "en": "Bagaimana Mengatasi Kekecewaan Terhadap Orang?", "id": "Turunkan Ekspektasi Anda." },
  { "en": "Pentingkah Memiliki Waktu Istirahat?", "id": "Ya Mengembalikan Energi." },
  { "en": "Bagaimana Menghindari Reaksi Berlebihan?", "id": "Identifikasi Pemicu Emosi." },
  { "en": "Apa Manfaat Menjadi Proaktif?", "id": "Mengambil Inisiatif Sendiri." },
  { "en": "Bagaimana Menghadapi Perasaan Tidak Berdaya?", "id": "Fokus Pada Kekuatan." },
  { "en": "Apa Yang Dimaksud Reaksi Sadar?", "id": "Respon Yang Dipikirkan." },
  { "en": "Bagaimana Cara Mengurangi Kebisingan Mental?", "id": "Lakukan Meditasi Fokus." },
  { "en": "Kapan Harus Melepaskan Kontrol?", "id": "Saat Diluar Kendali." },
  { "en": "Bagaimana Cara Mengatasi Gugup?", "id": "Atur Ulang Pernapasan." },
  { "en": "Mengapa Perlu Jeda Dari Berita?", "id": "Mengurangi Kecemasan Berlebih." },
  { "en": "Apa Langkah Awal Kelola Takut?", "id": "Kenali Sumber Ketakutan." },
  { "en": "Bagaimana Menenangkan Diri Saat Panik?", "id": "Cari Tempat Tenang." },
  { "en": "Apa Manfaat Mengamati Emosi Diri?", "id": "Menjadi Lebih Sadar." },
  { "en": "Bagaimana Cara Mengelola Rasa Malas?", "id": "Mulai Lima Menit." },
  { "en": "Saat Marah Perlukah Berteriak?", "id": "Tidak Dianjurkan Keras." },
  { "en": "Bagaimana Menghadapi Perasaan Bersalah?", "id": "Jadikan Momen Belajar." },
  { "en": "Teknik Apa Untuk Redakan Tegang?", "id": "Peregangan Otot Leher." },
  { "en": "Pentingkah Memahami Bahasa Tubuh?", "id": "Ya Cerminan Emosi." },
  { "en": "Bagaimana Cara Berpikir Rasional?", "id": "Pertanyakan Pikiran Anda." },
  { "en": "Apa Yang Dilakukan Saat Tersinggung?", "id": "Beri Jeda Sebelum Respon." },
  { "en": "Mengapa Olahraga Pagi Sangat Baik?", "id": "Meningkatkan Mood Seharian." },
  { "en": "Bagaimana Cara Melihat Sisi Terang?", "id": "Latih Rasa Syukur." },
  { "en": "Apa Itu Komunikasi Non-Violent (NVC)?", "id": "Komunikasi Berbasis Empati." },
  { "en": "Bagaimana Berhenti Merasa Tidak Cukup?", "id": "Hargai Proses Diri." },
  { "en": "Apa Dampak Kafein Berlebihan?", "id": "Meningkatkan Rasa Gelisah." },
  { "en": "Bagaimana Melatih Otot Kesabaran?", "id": "Latihan Menunggu Sesuatu." },
  { "en": "Kapan Waktu Tepat Untuk Diam?", "id": "Saat Emosi Sedang Tinggi." },
  { "en": "Bagaimana Menghadapi Harapan Tak Terpenuhi?", "id": "Evaluasi Ulang Harapan." },
  { "en": "Hidroterapi Dapat Membantu Emosi?", "id": "Ya Sangat Menenangkan." },
  { "en": "Bagaimana Cara Melepaskan Penyesalan?", "id": "Fokus Pada Saat Ini." },
  { "en": "Pentingkah Sarapan Untuk Suasana Hati?", "id": "Ya Menjaga Gula Darah." },
  { "en": "Bagaimana Cara Menghindari Gosip?", "id": "Jangan Berpartisipasi Aktif." },
  { "en": "Apa Itu Teknik Grounding Sensorik?", "id": "Fokus Pada Indra Anda." },
  { "en": "Bagaimana Menyampaikan Kritik Yang Baik?", "id": "Awali Dengan Apresiasi." },
  { "en": "Apa Cara Sehat Ekspresikan Marah?", "id": "Tulis Dalam Jurnal." },
  { "en": "Bagaimana Menjadi Rekan Kerja Baik?", "id": "Tawarkan Bantuan Tulus." },
  { "en": "Apa Yang Harus Diingat Saat Cemas?", "id": "Perasaan Ini Sementara." },
  { "en": "Bagaimana Mengenali Distorsi Kognitif?", "id": "Pikiran Yang Berlebihan." },
  { "en": "Perlukah Waktu Tanpa Gawai?", "id": "Ya Untuk Kejernihan Mental." },
  { "en": "Bagaimana Menghadapi Perasaan Dikhianati?", "id": "Izinkan Diri Merasakannya." },
  { "en": "Apa Fungsi Menggambar Untuk Emosi?", "id": "Saluran Ekspresi Non-Verbal." },
  { "en": "Bagaimana Cara Meningkatkan Ketangguhan?", "id": "Bangun Jaringan Dukungan." },
  { "en": "Bagaimana Mengatasi Perasaan Tertinggal?", "id": "Fokus Jalur Sendiri." },
  { "en": "Mendengarkan Musik Klasik Membantu?", "id": "Ya Menurunkan Tekanan Darah." },
  { "en": "Bagaimana Menghadapi Umpan Balik Negatif?", "id": "Pisahkan Fakta Opini." },
  { "en": "Apa Itu Welas Asih Diri?", "id": "Memperlakukan Diri Baik." },
  { "en": "Bagaimana Cara Mengelola Impian?", "id": "Jadikan Tujuan Realistis." },
  { "en": "Mengapa Kontak Mata Itu Penting?", "id": "Membangun Koneksi Emosional." },
  { "en": "Bagaimana Menghentikan Pemikiran Katastropik?", "id": "Tanyakan 'Terus Kenapa?'." },
  { "en": "Apa Arti Menerima Yang Tak Terkendali?", "id": "Melepaskan Beban Pikiran." },
  { "en": "Bagaimana Memulai Hari Dengan Tenang?", "id": "Jangan Langsung Cek Ponsel." },
  { "en": "Apa Yang Dilakukan Saat Ragu?", "id": "Kumpulkan Informasi Lebih." },
  { "en": "Bagaimana Agar Tidak Mudah Curiga?", "id": "Asumsikan Niat Baik." },
  { "en": "Apa Manfaat Memelihara Tanaman?", "id": "Memberi Rasa Tenang." },
  { "en": "Bagaimana Menghadapi Kenangan Buruk?", "id": "Proses Dengan Bantuan Ahli." },
  { "en": "Perlukah Menolak Permintaan Orang Lain?", "id": "Ya Jaga Energi Anda." },
  { "en": "Bagaimana Cara Tetap Tenang Saat Macet?", "id": "Dengarkan Podcast Audio." },
  { "en": "Apa Itu Menjadi Hadir Sepenuhnya?", "id": "Fokus Momen Sekarang." },
  { "en": "Bagaimana Mengendalikan Belanja Impulsif?", "id": "Buat Daftar Belanja." },
  { "en": "Apa Pentingnya Menamai Perasaan?", "id": "Memvalidasi Pengalaman Anda." },
  { "en": "Bagaimana Menghadapi Kejenuhan Rutinitas?", "id": "Selipkan Aktivitas Baru." },
  { "en": "Bisakah Warna Mempengaruhi Suasana Hati?", "id": "Ya Tentu Saja Bisa." },
  { "en": "Bagaimana Mengatasi Sikap Menunda-nunda?", "id": "Gunakan Aturan Dua Menit." },
  { "en": "Apa Tanda Kematangan Emosional Seseorang?", "id": "Bertanggung Jawab Penuh." },
  { "en": "Bagaimana Cara Mengurangi Pikiran Resah?", "id": "Lakukan Aktivitas Fisik." },
  { "en": "Apa Manfaat Membantu Orang Lain?", "id": "Meningkatkan Perasaan Bahagia." },
  { "en": "Bagaimana Cara Merespon Dengan Sabar?", "id": "Tarik Napas Dulu." },
  { "en": "Mengapa Perlu Waktu Untuk Hobi?", "id": "Menyeimbangkan Hidup Anda." },
  { "en": "Bagaimana Menghadapi Konflik Keluarga?", "id": "Dengarkan Semua Pihak." },
  { "en": "Apa Yang Dimaksud Keseimbangan Emosional?", "id": "Tidak Mudah Terguncang." },
  { "en": "Bagaimana Berhenti Mengkritik Diri?", "id": "Ganti Dengan Pujian." },
  { "en": "Apakah Postur Tubuh Mempengaruhi Emosi?", "id": "Ya Sangat Berpengaruh." },
  { "en": "Bagaimana Menghadapi Orang Yang Sinis?", "id": "Tanggapi Dengan Positif." },
  { "en": "Apa Peran Tidur Siang Singkat?", "id": "Memulihkan Energi Mental." },
  { "en": "Bagaimana Cara Fokus Pada Kemajuan?", "id": "Bukan Pada Kesempurnaan." },
  { "en": "Pentingkah Memahami Sudut Pandang Lain?", "id": "Ya Untuk Empati." },
  { "en": "Bagaimana Menghadapi Perasaan Kosong?", "id": "Cari Makna Tujuan." },
  { "en": "Apa Manfaat Berjemur Sinar Matahari?", "id": "Meningkatkan Vitamin D." },
  { "en": "Bagaimana Menjaga Optimisme Jangka Panjang?", "id": "Rayakan Kemenangan Kecil." },
  { "en": "Apa Langkah Setelah Emosi Stabil?", "id": "Cari Solusi Logis." },
  { "en": "Bagaimana Cara Menghargai Diri Sendiri?", "id": "Kenali Keunikan Anda." },
  { "en": "Apa Tanda Seseorang Manipulatif?", "id": "Membuat Anda Ragu." },
  { "en": "Bagaimana Mengelola Emosi Saat Lelah?", "id": "Prioritaskan Istirahat Anda." },
  { "en": "Mengapa Jangan Memendam Perasaan?", "id": "Dapat Menjadi Penyakit." },
  { "en": "Bagaimana Menghadapi Orang Yang Pamer?", "id": "Fokus Pada Diri." },
  { "en": "Apa Itu Teknik 'Thought Stopping'?", "id": "Hentikan Pikiran Negatif." },
  { "en": "Bagaimana Mengatasi Ketakutan Gagal?", "id": "Lihat Sebagai Kesempatan." },
  { "en": "Pentingkah Memiliki Lingkaran Sosial?", "id": "Ya Sistem Pendukung." },
  { "en": "Bagaimana Menemukan Pemicu Rasa Senang?", "id": "Eksplorasi Minat Baru." },
  { "en": "Apa Itu Pola Pikir Hitam-Putih?", "id": "Melihat Sesuatu Ekstrem." },
  { "en": "Bagaimana Mengelola Kekecewaan Diri?", "id": "Terima Ketidaksempurnaan Diri." },
  { "en": "Apa Dampak Senyum Pada Otak?", "id": "Melepaskan Hormon Dopamin." },
  { "en": "Bagaimana Berdamai Dengan Ketidakpastian?", "id": "Fokus Pada Iman." },
  { "en": "Apa Cara Menghadapi Sarkasme?", "id": "Tanggapi Secara Harfiah." },
  { "en": "Bagaimana Tetap Tenang Saat Debat?", "id": "Fokus Pada Poin Utama." },
  { "en": "Mengapa Perlu Rutinitas Pagi?", "id": "Mengatur Mood Seharian." },
  { "en": "Bagaimana Cara Melatih Otak Bahagia?", "id": "Fokus Pada Hal Positif." },
  { "en": "Apa Itu Batasan Digital Sehat?", "id": "Matikan Notifikasi Ponsel." },
  { "en": "Bagaimana Mengatasi Perasaan Terintimidasi?", "id": "Ingat Nilai Diri Anda." },
  { "en": "Pentingkah Memiliki Panutan Positif?", "id": "Ya Memberi Inspirasi." },
  { "en": "Bagaimana Menghindari Kelelahan Keputusan?", "id": "Sederhanakan Pilihan Anda." },
  { "en": "Apa Manfaat Menjadi Asertif?", "id": "Menghargai Diri Sendiri." },
  { "en": "Bagaimana Menghadapi Perasaan Terasing?", "id": "Cari Komunitas Baru." },
  { "en": "Apa Yang Dimaksud Reaktivitas Emosional?", "id": "Respon Cepat Berlebihan." },
  { "en": "Bagaimana Cara Mengurangi Sikap Sinis?", "id": "Cari Kebaikan Orang." },
  { "en": "Kapan Harus Meminta Bantuan?", "id": "Saat Beban Terlalu Berat." },
  { "en": "Bagaimana Cara Mengatasi Putus Asa?", "id": "Fokus Pada Harapan." },
  { "en": "Mengapa Perlu Mengenali Nilai Diri?", "id": "Dasar Kepercayaan Diri." },
  { "en": "Apa Langkah Awal Kelola Cemburu?", "id": "Akui Perasaan Tersebut." },
  { "en": "Bagaimana Menenangkan Hati Yang Hancur?", "id": "Beri Waktu Menyembuhkan." },
  { "en": "Apa Manfaat Menertawakan Diri Sendiri?", "id": "Mengurangi Beban Perfeksionisme." },
  { "en": "Bagaimana Cara Mengelola Rasa Malu?", "id": "Ingat Semua Buat Salah." },
  { "en": "Saat Emosi Apa Yang Diperhatikan?", "id": "Sensasi Pada Tubuh." },
  { "en": "Bagaimana Menghadapi Perasaan Terabaikan?", "id": "Komunikasikan Kebutuhan Anda." },
  { "en": "Teknik Apa Untuk Redakan Gelisah?", "id": "Lakukan Aktivitas Fisik." },
  { "en": "Pentingkah Memahami Pola Emosi?", "id": "Untuk Prediksi Reaksi." },
  { "en": "Bagaimana Cara Berpikir Fleksibel?", "id": "Terbuka Opsi Berbeda." },
  { "en": "Apa Yang Dilakukan Saat Dikecewakan?", "id": "Kelola Ekspektasi Anda." },
  { "en": "Mengapa Paparan Sinar Matahari Pagi?", "id": "Atur Ulang Ritme Sirkadian." },
  { "en": "Bagaimana Cara Melihat Peluang?", "id": "Dalam Setiap Kesulitan." },
  { "en": "Apa Itu Batasan Dalam Hubungan?", "id": "Menjaga Kesehatan Mental." },
  { "en": "Bagaimana Berhenti Merasa Jadi Korban?", "id": "Ambil Kendali Hidup." },
  { "en": "Apa Dampak Gula Bagi Mood?", "id": "Menyebabkan Energi Naik Turun." },
  { "en": "Bagaimana Melatih Pikiran Agar Fokus?", "id": "Singkirkan Semua Gangguan." },
  { "en": "Kapan Waktu Tepat Bernegosiasi?", "id": "Saat Kedua Pihak Tenang." },
  { "en": "Bagaimana Menghadapi Ketidakadilan Dunia?", "id": "Fokus Pada Kontribusimu." },
  { "en": "Membersihkan Ruangan Bisa Membantu?", "id": "Ya Menciptakan Keteraturan." },
  { "en": "Bagaimana Cara Melepaskan Kemarahan?", "id": "Lakukan Olahraga Intensitas Tinggi." },
  { "en": "Pentingkah Nutrisi Seimbang Bagi Otak?", "id": "Sangat Mempengaruhi Fungsi." },
  { "en": "Bagaimana Cara Menghindari Salah Paham?", "id": "Klarifikasi Pesan Diterima." },
  { "en": "Apa Itu Teknik Pernapasan Terpandu?", "id": "Ikuti Instruksi Relaksasi." },
  { "en": "Bagaimana Menyampaikan Perasaan Sulit?", "id": "Pilih Waktu Tepat." },
  { "en": "Apa Cara Sehat Ekspresikan Rindu?", "id": "Hubungi Orang Tersebut." },
  { "en": "Bagaimana Menjadi Teman Yang Suportif?", "id": "Dengarkan Tanpa Menghakimi." },
  { "en": "Apa Yang Harus Diingat Saat Terluka?", "id": "Luka Membutuhkan Waktu." },
  { "en": "Bagaimana Mengenali Kelelahan Mental?", "id": "Sulit Berkonsentrasi Penuh." },
  { "en": "Perlukah Puasa Media Sosial?", "id": "Ya Untuk Kesehatan Jiwa." },
  { "en": "Bagaimana Menghadapi Perasaan Benci?", "id": "Pahami Akar Perasaan." },
  { "en": "Apa Fungsi Merajut Untuk Emosi?", "id": "Aktivitas Meditatif Berulang." },
  { "en": "Bagaimana Cara Meningkatkan Spiritualitas?", "id": "Terhubung Dengan Keyakinan." },
  { "en": "Bagaimana Mengatasi Perasaan Terisolasi?", "id": "Ikut Dalam Komunitas." },
  { "en": "Berbagi Makanan Dengan Teman Membantu?", "id": "Ya Membangun Ikatan." },
  { "en": "Bagaimana Menghadapi Perbedaan Pendapat?", "id": "Hargai Perspektif Berbeda." },
  { "en": "Apa Itu Menghargai Batasan Diri?", "id": "Tahu Kapan Berhenti." },
  { "en": "Bagaimana Cara Mengelola Keingintahuan?", "id": "Salurkan Secara Positif." },
  { "en": "Mengapa Postur Tegak Itu Penting?", "id": "Meningkatkan Rasa Percaya Diri." },
  { "en": "Bagaimana Menghentikan Pikiran Obsesif?", "id": "Alihkan Ke Aktivitas Lain." },
  { "en": "Apa Arti Menerima Pujian Tulus?", "id": "Menghargai Pengakuan Orang." },
  { "en": "Bagaimana Memulai Hari Tanpa Stres?", "id": "Bangun Sedikit Lebih Awal." },
  { "en": "Apa Yang Dilakukan Saat Bimbang?", "id": "Tuliskan Pro Kontranya." },
  { "en": "Bagaimana Agar Tidak Mudah Menghakimi?", "id": "Ingat Setiap Orang Berjuang." },
  { "en": "Apa Manfaat Punya Hewan Peliharaan?", "id": "Memberi Kasih Sayang." },
  { "en": "Bagaimana Menghadapi Mimpi Buruk?", "id": "Tenangkan Diri Kembali." },
  { "en": "Perlukah Menjadwalkan Waktu Khawatir?", "id": "Ya Agar Tidak Berlebihan." },
  { "en": "Bagaimana Cara Tetap Tenang Saat Ujian?", "id": "Fokus Pada Satu Soal." },
  { "en": "Apa Itu Memisahkan Fakta Dari Emosi?", "id": "Melihat Situasi Objektif." },
  { "en": "Bagaimana Mengendalikan Pengeluaran Emosional?", "id": "Terapkan Aturan 24 Jam." },
  { "en": "Apa Pentingnya Vokabulari Emosi?", "id": "Memahami Nuansa Perasaan." },
  { "en": "Bagaimana Menghadapi Perasaan Stagnan?", "id": "Tetapkan Tujuan Kecil Baru." },
  { "en": "Bisakah Aroma Kopi Membantu Mood?", "id": "Ya Memberi Efek Stimulan." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Sukses?", "id": "Fokus Pada Prosesnya." },
  { "en": "Apa Tanda Hubungan Emosional Sehat?", "id": "Saling Memberi Dukungan." },
  { "en": "Bagaimana Cara Mengurangi Iritabilitas?", "id": "Pastikan Tidur Anda Cukup." },
  { "en": "Apa Manfaat Menjadi Sukarelawan?", "id": "Memberi Makna Tujuan." },
  { "en": "Bagaimana Cara Merespon Dengan Bijaksana?", "id": "Pikirkan Dampak Jangka Panjang." },
  { "en": "Mengapa Perlu Waktu Tanpa Agenda?", "id": "Memberi Ruang Spontanitas." },
  { "en": "Bagaimana Menghadapi Rekan Kerja Sulit?", "id": "Batasi Interaksi Pribadi." },
  { "en": "Apa Yang Dimaksud Keterbukaan Emosional?", "id": "Berani Menunjukkan Kerentanan." },
  { "en": "Bagaimana Berhenti Mengulang Kesalahan?", "id": "Identifikasi Pola Perilaku." },
  { "en": "Apakah Lingkungan Fisik Mempengaruhi Emosi?", "id": "Ya Sangat Berpengaruh." },
  { "en": "Bagaimana Menghadapi Orang Yang Meremehkan?", "id": "Buktikan Dengan Tindakan." },
  { "en": "Apa Peran Doa Atau Meditasi?", "id": "Memberikan Ketenangan Batin." },
  { "en": "Bagaimana Cara Fokus Pada Proses?", "id": "Bukan Pada Hasil Akhir." },
  { "en": "Pentingkah Merayakan Pencapaian Kecil?", "id": "Ya Membangun Momentum." },
  { "en": "Bagaimana Menghadapi Rasa Ingin Tahu Negatif?", "id": "Fokus Pada Privasi." },
  { "en": "Apa Manfaat Pijat Refleksi?", "id": "Melepaskan Ketegangan Fisik." },
  { "en": "Bagaimana Menjaga Harapan Tetap Hidup?", "id": "Ingat Keajaiban Kecil." },
  { "en": "Apa Langkah Setelah Kehilangan Motivasi?", "id": "Ingat Kembali Alasanmu." },
  { "en": "Bagaimana Cara Menghargai Waktu?", "id": "Hidup Pada Saat Ini." },
  { "en": "Apa Tanda Seseorang Jujur Emosional?", "id": "Ekspresi Wajah Selaras." },
  { "en": "Bagaimana Mengelola Emosi Saat Sakit?", "id": "Fokus Pada Penyembuhan." },
  { "en": "Mengapa Jangan Berjanji Saat Senang?", "id": "Cenderung Terlalu Optimis." },
  { "en": "Bagaimana Menghadapi Orang Yang Banyak Mengeluh?", "id": "Tawarkan Solusi Singkat." },
  { "en": "Apa Itu Teknik 'Anchoring' Dalam NLP?", "id": "Ciptakan Pemicu Tenang." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Komitmen?", "id": "Mulai Dari Komitmen Kecil." },
  { "en": "Pentingkah Memiliki Mentor Kehidupan?", "id": "Ya Memberi Perspektif." },
  { "en": "Bagaimana Menemukan Pemicu Stres Tersembunyi?", "id": "Lakukan Refleksi Harian." },
  { "en": "Apa Itu Distorsi 'Mental Filter'?", "id": "Fokus Pada Hal Negatif." },
  { "en": "Bagaimana Mengelola Rasa Bersalah Berlebihan?", "id": "Pisahkan Tanggung Jawabmu." },
  { "en": "Apa Dampak Dehidrasi Pada Otak?", "id": "Menurunkan Mood Fokus." },
  { "en": "Bagaimana Berdamai Dengan Impermanensi?", "id": "Sadari Semua Berubah." },
  { "en": "Apa Cara Menghadapi Pembicaraan Sulit?", "id": "Siapkan Poin Utama." },
  { "en": "Bagaimana Tetap Tenang Saat Terlambat?", "id": "Informasikan Pihak Terkait." },
  { "en": "Mengapa Perlu Rutinitas Malam?", "id": "Mempersiapkan Tidur Nyenyak." },
  { "en": "Bagaimana Cara Melatih Otak Optimis?", "id": "Tantang Pikiran Pesimis." },
  { "en": "Apa Itu Batasan Waktu Layar Sehat?", "id": "Kurangi Sebelum Tidur." },
  { "en": "Bagaimana Mengatasi Perasaan Tidak Dihargai?", "id": "Hargai Diri Sendiri." },
  { "en": "Pentingkah Tertawa Setiap Hari?", "id": "Ya Obat Stres Alami." },
  { "en": "Bagaimana Menghindari Kelelahan Empati?", "id": "Tetapkan Batasan Emosional." },
  { "en": "Apa Manfaat Menulis Tangan?", "id": "Memperlambat Proses Berpikir." },
  { "en": "Bagaimana Menghadapi Perasaan Nelangsa?", "id": "Lakukan Aktivitas Menyenangkan." },
  { "en": "Apa Yang Dimaksud Ketahanan Emosional?", "id": "Kemampuan Bangkit Kembali." },
  { "en": "Bagaimana Cara Mengurangi Reaksi Impulsif?", "id": "Terapkan Aturan 90 Detik." },
  { "en": "Kapan Harus Melepaskan Hubungan?", "id": "Saat Lebih Banyak Sakit." },
  { "en": "Bagaimana Cara Mengatasi Rasa Benci?", "id": "Cari Akar Masalahnya." },
  { "en": "Mengapa Perlu Validasi Perasaan Diri?", "id": "Bentuk Penerimaan Diri." },
  { "en": "Apa Langkah Awal Kelola Khawatir?", "id": "Bedakan Fakta Fiksi." },
  { "en": "Bagaimana Menenangkan Pikiran Yang Kacau?", "id": "Fokus Pada Satu Hal." },
  { "en": "Apa Manfaat Berbicara Dengan Lembut?", "id": "Menurunkan Tensi Situasi." },
  { "en": "Bagaimana Cara Mengelola Rasa Tertekan?", "id": "Delegasikan Tugas Anda." },
  { "en": "Saat Gugup Apa Yang Dilakukan?", "id": "Ubah Postur Jadi Tegap." },
  { "en": "Bagaimana Menghadapi Perasaan Tidak Aman?", "id": "Latih Kepercayaan Diri." },
  { "en": "Teknik Apa Redakan Ketegangan Rahang?", "id": "Pijat Area Rahang." },
  { "en": "Pentingkah Mengenali Distorsi Pikiran?", "id": "Ya Agar Lebih Objektif." },
  { "en": "Bagaimana Cara Berpikir Jangka Panjang?", "id": "Lihat Gambaran Besarnya." },
  { "en": "Apa Yang Dilakukan Saat Merasa Sendirian?", "id": "Hubungi Sistem Pendukung." },
  { "en": "Mengapa Mandi Air Dingin Membantu?", "id": "Mereset Sistem Saraf." },
  { "en": "Bagaimana Cara Melihat Hikmah Musibah?", "id": "Cari Pelajaran Berharga." },
  { "en": "Apa Itu 'Opposite Action' Technique?", "id": "Lakukan Kebalikan Dorongan." },
  { "en": "Bagaimana Berhenti Memikirkan Hal Buruk?", "id": "Lakukan Aktivitas Menarik." },
  { "en": "Apa Dampak Kafein Pada Tidur?", "id": "Mengganggu Kualitas Tidur." },
  { "en": "Bagaimana Melatih Otot Optimisme?", "id": "Tulis Tiga Hal Baik." },
  { "en": "Kapan Waktu Tepat Mengalah?", "id": "Saat Bukan Isu Prinsip." },
  { "en": "Bagaimana Menghadapi Ekspektasi Orang Tua?", "id": "Komunikasikan Keinginan Anda." },
  { "en": "Berjalan Tanpa Alas Kaki Membantu?", "id": "Ya Teknik Grounding Alami." },
  { "en": "Bagaimana Cara Melepaskan Rasa Sakit Hati?", "id": "Proses Memaafkan Sepenuhnya." },
  { "en": "Pentingkah Pola Makan Teratur?", "id": "Ya Jaga Stabilitas Gula." },
  { "en": "Bagaimana Cara Menolak Dengan Sopan?", "id": "Berikan Alasan Singkat." },
  { "en": "Apa Itu Latihan Pernapasan Pursed-Lip?", "id": "Hembuskan Lewat Bibir Mengerucut." },
  { "en": "Bagaimana Menyampaikan Umpan Balik Kritis?", "id": "Fokus Pada Perilaku." },
  { "en": "Apa Cara Sehat Ekspresikan Hasrat?", "id": "Salurkan Ke Hobi Kreatif." },
  { "en": "Bagaimana Membangun Kepercayaan Kembali?", "id": "Dengan Konsistensi Tindakan." },
  { "en": "Apa Yang Harus Diingat Saat Putus Asa?", "id": "Badai Pasti Berlalu." },
  { "en": "Bagaimana Mengenali Tanda Stres Kronis?", "id": "Sakit Kepala Terus-Menerus." },
  { "en": "Perlukah Jadwal Istirahat Dari Pekerjaan?", "id": "Ya Mencegah Kelelahan." },
  { "en": "Bagaimana Menghadapi Perasaan Ditinggalkan?", "id": "Fokus Pengembangan Diri." },
  { "en": "Apa Fungsi Bernyanyi Untuk Emosi?", "id": "Melepaskan Hormon Endorfin." },
  { "en": "Bagaimana Cara Meningkatkan Kesadaran Diri?", "id": "Lakukan Jurnal Harian." },
  { "en": "Bagaimana Mengatasi Perasaan Terjebak Rutinitas?", "id": "Coba Rute Berbeda." },
  { "en": "Memeluk Pohon Dapat Membantu?", "id": "Ya Koneksi Dengan Alam." },
  { "en": "Bagaimana Menghadapi Agresi Pasif?", "id": "Tanyakan Maksud Sebenarnya." },
  { "en": "Apa Itu Mempraktikkan Kerentanan Sehat?", "id": "Berbagi Perasaan Terpilih." },
  { "en": "Bagaimana Cara Mengelola Impulsivitas?", "id": "Tunda Keputusan Besar." },
  { "en": "Mengapa Menatap Langit Itu Menenangkan?", "id": "Memberi Perspektif Luas." },
  { "en": "Bagaimana Menghentikan Dialog Batin Kritis?", "id": "Ganti Dengan Kalimat Baik." },
  { "en": "Apa Arti Menerima Ketidaknyamanan?", "id": "Bagian Dari Pertumbuhan." },
  { "en": "Bagaimana Membangun Rutinitas Malam Tenang?", "id": "Baca Buku Fisik." },
  { "en": "Apa Yang Dilakukan Saat Krisis Kepercayaan?", "id": "Evaluasi Bukti Nyata." },
  { "en": "Bagaimana Agar Tidak Mudah Iri?", "id": "Fokus Perjalanan Sendiri." },
  { "en": "Apa Manfaat Terapi Seni Kreatif?", "id": "Ekspresikan Yang Tak Terucap." },
  { "en": "Bagaimana Menghadapi Rasa Kehilangan?", "id": "Izinkan Diri Berduka." },
  { "en": "Perlukah Mengatur Notifikasi Ponsel?", "id": "Ya Kurangi Gangguan." },
  { "en": "Bagaimana Cara Tenang Sebelum Pidato?", "id": "Lakukan Power Posing." },
  { "en": "Apa Itu Memisahkan Diri Dari Emosi?", "id": "Amati Tanpa Terlibat." },
  { "en": "Bagaimana Mengendalikan Emosi Saat Belanja?", "id": "Gunakan Uang Tunai." },
  { "en": "Apa Pentingnya Memahami Niat Diri?", "id": "Dasar Perilaku Sadar." },
  { "en": "Bagaimana Menghadapi Perasaan Muak?", "id": "Ambil Jarak Sejenak." },
  { "en": "Bisakah Musik Sedih Membantu?", "id": "Ya Memvalidasi Perasaan." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Perubahan?", "id": "Fokus Pada Manfaatnya." },
  { "en": "Apa Tanda Kecerdasan Sosial Tinggi?", "id": "Membaca Situasi Sosial." },
  { "en": "Bagaimana Cara Mengurangi Beban Mental?", "id": "Tulis Semua Tugas Anda." },
  { "en": "Apa Manfaat Berbuat Baik Diam-Diam?", "id": "Meningkatkan Kepuasan Batin." },
  { "en": "Bagaimana Cara Merespon Tuduhan Palsu?", "id": "Tetap Tenang Klarifikasi." },
  { "en": "Mengapa Perlu 'Me Time' Terjadwal?", "id": "Investasi Kesehatan Mental." },
  { "en": "Bagaimana Menghadapi Atasan Yang Sulit?", "id": "Jaga Komunikasi Profesional." },
  { "en": "Apa Yang Dimaksud Kelincahan Emosional?", "id": "Merespon Emosi Fleksibel." },
  { "en": "Bagaimana Berhenti Terjebak Masa Lalu?", "id": "Fokus Ciptakan Masa Depan." },
  { "en": "Apakah Aroma Hujan Mempengaruhi Mood?", "id": "Ya Memberi Efek Rileks." },
  { "en": "Bagaimana Menghadapi Orang Yang Iri?", "id": "Tetaplah Rendah Hati." },
  { "en": "Apa Peran Humor Dalam Konflik?", "id": "Mencairkan Suasana Tegang." },
  { "en": "Bagaimana Cara Fokus Saat Tegang?", "id": "Gunakan Teknik Pernapasan." },
  { "en": "Pentingkah Merapikan Tempat Tidur Pagi?", "id": "Memberi Rasa Pencapaian." },
  { "en": "Bagaimana Menghadapi Perasaan Canggung?", "id": "Akui Dan Tertawalah." },
  { "en": "Apa Manfaat Terapi Tertawa?", "id": "Mengurangi Hormon Stres." },
  { "en": "Bagaimana Menjaga Kewarasan Di Medsos?", "id": "Ikuti Akun Positif." },
  { "en": "Apa Langkah Setelah Disakiti Teman?", "id": "Komunikasikan Perasaan Anda." },
  { "en": "Bagaimana Cara Menghargai Proses Belajar?", "id": "Nikmati Setiap Langkahnya." },
  { "en": "Apa Tanda Seseorang Pendengar Aktif?", "id": "Mengajukan Pertanyaan Relevan." },
  { "en": "Bagaimana Mengelola Emosi Saat PMS?", "id": "Lakukan Olahraga Ringan." },
  { "en": "Mengapa Jangan Balas Pesan Saat Marah?", "id": "Potensi Menimbulkan Penyesalan." },
  { "en": "Bagaimana Menghadapi Orang Tidak Sabaran?", "id": "Tetap Tenang Fokus." },
  { "en": "Apa Itu Teknik 'Cognitive Reappraisal'?", "id": "Menilai Ulang Situasi." },
  { "en": "Bagaimana Mengatasi Ketakutan Ketinggian?", "id": "Dengan Terapi Paparan." },
  { "en": "Pentingkah Memiliki Komunitas Pendukung?", "id": "Ya Tempat Berbagi Aman." },
  { "en": "Bagaimana Menemukan Pemicu Rasa Damai?", "id": "Renungkan Momen Tenang." },
  { "en": "Apa Itu Distorsi 'Overgeneralization'?", "id": "Satu Gagal Semua Gagal." },
  { "en": "Bagaimana Mengelola Rasa Cemburu Sosial?", "id": "Batasi Penggunaan Medsos." },
  { "en": "Apa Dampak Cahaya Biru Gawai?", "id": "Menghambat Produksi Melatonin." },
  { "en": "Bagaimana Berdamai Dengan Ekspektasi Gagal?", "id": "Lihat Sebagai Pembelajaran." },
  { "en": "Apa Cara Menghadapi Manipulasi Emosional?", "id": "Kenali Taktiknya Tetapkan Batas." },
  { "en": "Bagaimana Tetap Tenang Saat Presentasi?", "id": "Kuasai Materi Sepenuhnya." },
  { "en": "Mengapa Perlu Menulis Tujuan?", "id": "Memberi Kejelasan Arah." },
  { "en": "Bagaimana Cara Melatih Otak Positif?", "id": "Fokus Pada Solusi." },
  { "en": "Apa Itu Batasan Emosional Sehat?", "id": "Tidak Menyerap Emosi Orang." },
  { "en": "Bagaimana Mengatasi Perasaan Terjebak?", "id": "Ubah Satu Hal Kecil." },
  { "en": "Pentingkah Humor Menertawakan Situasi?", "id": "Ya Mengurangi Ketegangan." },
  { "en": "Bagaimana Menghindari Kelelahan Mental?", "id": "Ambil Istirahat Cukup." },
  { "en": "Apa Manfaat Memasak Makanan Sendiri?", "id": "Prosesnya Sangat Meditatif." },
  { "en": "Bagaimana Menghadapi Perasaan Apatis?", "id": "Lakukan Aktivitas Fisik." },
  { "en": "Apa Yang Dimaksud Skala Emosi?", "id": "Menilai Intensitas Perasaan." },
  { "en": "Bagaimana Cara Mengurangi Sifat Perfeksionis?", "id": "Tetapkan Batas Waktu." },
  { "en": "Kapan Harus Melepaskan Dendam?", "id": "Demi Kedamaian Diri." },
  { "en": "Bagaimana Cara Mengatasi Perasaan Hampa?", "id": "Cari Tujuan Baru." },
  { "en": "Mengapa Perlu Menerima Ketidaksempurnaan?", "id": "Sumber Ketenangan Sejati." },
  { "en": "Apa Langkah Awal Kelola Iri?", "id": "Hentikan Perbandingan Sosial." },
  { "en": "Bagaimana Menenangkan Jiwa Yang Rapuh?", "id": "Lakukan Perawatan Diri." },
  { "en": "Apa Manfaat Menatap Awan Bergerak?", "id": "Melatih Penerimaan Perubahan." },
  { "en": "Bagaimana Cara Mengelola Rasa Curiga?", "id": "Fokus Pada Fakta." },
  { "en": "Saat Bingung Apa Yang Dilakukan?", "id": "Tuliskan Semua Pilihan." },
  { "en": "Bagaimana Menghadapi Perasaan Gagal?", "id": "Lihat Sebagai Umpan Balik." },
  { "en": "Teknik Apa Redakan Ketegangan Mata?", "id": "Istirahatkan Pandangan Jauh." },
  { "en": "Pentingkah Memahami Bias Kognitif?", "id": "Ya Pengaruhi Persepsi." },
  { "en": "Bagaimana Cara Berpikir Lebih Kritis?", "id": "Pertanyakan Asumsi Awal." },
  { "en": "Apa Yang Dilakukan Saat Merasa Ditolak?", "id": "Ingat Nilai Intrinsik." },
  { "en": "Mengapa Berkumur Air Dingin Membantu?", "id": "Stimulasi Saraf Vagus." },
  { "en": "Bagaimana Cara Melihat Sisi Positif?", "id": "Cari Satu Hal Baik." },
  { "en": "Apa Itu Batasan Dalam Komunikasi?", "id": "Menentukan Topik Tabu." },
  { "en": "Bagaimana Berhenti Merasa Terbebani?", "id": "Belajar Mengatakan 'Tidak'." },
  { "en": "Apa Dampak Alkohol Pada Emosi?", "id": "Menekan Sistem Saraf." },
  { "en": "Bagaimana Melatih Otot Ketangguhan?", "id": "Hadapi Ketidaknyamanan Kecil." },
  { "en": "Kapan Waktu Tepat Minta Maaf?", "id": "Segera Setelah Sadar." },
  { "en": "Bagaimana Menghadapi Tekanan Dari Teman?", "id": "Berpegang Pada Nilaimu." },
  { "en": "Menggenggam Es Batu Bisa Membantu?", "id": "Ya Alihkan Fokus Nyeri." },
  { "en": "Bagaimana Cara Melepaskan Kekecewaan?", "id": "Sesuaikan Kembali Harapan." },
  { "en": "Pentingkah Siklus Tidur Yang Konsisten?", "id": "Sangat Penting Dilakukan." },
  { "en": "Bagaimana Cara Memulai Percakapan Sulit?", "id": "Nyatakan Niat Baik." },
  { "en": "Apa Itu Latihan Kesadaran Rasa?", "id": "Nikmati Makanan Perlahan." },
  { "en": "Bagaimana Menyampaikan Kebutuhan Tanpa Menuntut?", "id": "Gunakan Kalimat 'Saya Merasa'." },
  { "en": "Apa Cara Sehat Ekspresikan Gairah?", "id": "Salurkan Ke Proyek." },
  { "en": "Bagaimana Memvalidasi Perasaan Pasangan?", "id": "Ucapkan 'Aku Mengerti'." },
  { "en": "Apa Yang Diingat Saat Merasa Lelah?", "id": "Istirahat Bukan Menyerah." },
  { "en": "Bagaimana Mengenali Tanda Kelelahan Empati?", "id": "Merasa Mati Rasa." },
  { "en": "Perlukah Batas Waktu Berdebat?", "id": "Ya Agar Tetap Sehat." },
  { "en": "Bagaimana Menghadapi Perasaan Tidak Layak?", "id": "Tulis Daftar Kelebihan." },
  { "en": "Apa Fungsi Mendengarkan Suara Alam?", "id": "Menurunkan Hormon Kortisol." },
  { "en": "Bagaimana Cara Meningkatkan Regulasi Diri?", "id": "Latih Menunda Kepuasan." },
  { "en": "Bagaimana Mengatasi Perasaan Terintimidasi?", "id": "Fokus Pada Napas." },
  { "en": "Meniup Bunga Dandelion Membantu?", "id": "Ya Latihan Pernapasan Alami." },
  { "en": "Bagaimana Menghadapi Orang Yang Defensif?", "id": "Gunakan Bahasa Netral." },
  { "en": "Apa Itu Momen Hening Untuk Diri?", "id": "Waktu Tanpa Gangguan." },
  { "en": "Bagaimana Cara Mengelola Keimpulsifan Finansial?", "id": "Buat Anggaran Ketat." },
  { "en": "Mengapa Merasakan Tekstur Itu Penting?", "id": "Teknik Grounding Sensorik." },
  { "en": "Bagaimana Menghentikan Asumsi Negatif?", "id": "Cari Bukti Sebaliknya." },
  { "en": "Apa Arti Menerima Batasan Diri?", "id": "Tahu Kemampuan Sendiri." },
  { "en": "Bagaimana Membangun Awal Hari Positif?", "id": "Hindari Berita Negatif." },
  { "en": "Apa Yang Dilakukan Saat Merasa Mundur?", "id": "Ingat Kemajuan Sebelumnya." },
  { "en": "Bagaimana Agar Tidak Mudah Terprovokasi?", "id": "Jangan Beri Reaksi." },
  { "en": "Apa Manfaat Terapi Warna (Chromotherapy)?", "id": "Warna Pengaruhi Mood." },
  { "en": "Bagaimana Menghadapi Perasaan Bersalah Ibu?", "id": "Anda Sudah Cukup Baik." },
  { "en": "Perlukah Memisahkan Pekerjaan Dan Rumah?", "id": "Ya Untuk Keseimbangan." },
  { "en": "Bagaimana Cara Tenang Saat Wawancara?", "id": "Lakukan Riset Mendalam." },
  { "en": "Apa Itu Mengamati Pikiran Berlalu?", "id": "Tidak Melekat Padanya." },
  { "en": "Bagaimana Mengendalikan Emosi Saat Diet?", "id": "Cari Camilan Sehat." },
  { "en": "Apa Pentingnya Memahami Tujuan Hidup?", "id": "Memberi Arah Emosional." },
  { "en": "Bagaimana Menghadapi Perasaan Terlupakan?", "id": "Inisiatif Menghubungi Duluan." },
  { "en": "Bisakah Aroma Tertentu Memicu Tenang?", "id": "Ya Seperti Lavender." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Kegelapan?", "id": "Gunakan Lampu Tidur." },
  { "en": "Apa Tanda Seseorang Beracun (Toxic)?", "id": "Menguras Energi Anda." },
  { "en": "Bagaimana Cara Mengurangi Reaksi Terkejut?", "id": "Latih Kesadaran Lingkungan." },
  { "en": "Apa Manfaat Memberi Pujian Tulus?", "id": "Meningkatkan Mood Keduanya." },
  { "en": "Bagaimana Cara Merespon Kritik Publik?", "id": "Ambil Yang Relevan." },
  { "en": "Mengapa Perlu Waktu Untuk Bermain?", "id": "Melepaskan Stres Kreativitas." },
  { "en": "Bagaimana Menghadapi Anggota Keluarga Negatif?", "id": "Batasi Durasi Interaksi." },
  { "en": "Apa Yang Dimaksud Jeda Strategis?", "id": "Waktu Untuk Berpikir." },
  { "en": "Bagaimana Berhenti Mencari Validasi Eksternal?", "id": "Validasi Diri Sendiri." },
  { "en": "Apakah Fase Bulan Mempengaruhi Emosi?", "id": "Beberapa Orang Merasakannya." },
  { "en": "Bagaimana Menghadapi Orang Pasif-Agresif?", "id": "Tanggapi Secara Langsung." },
  { "en": "Apa Peran Ritme Dalam Ketenangan?", "id": "Gerakan Berulang Menenangkan." },
  { "en": "Bagaimana Cara Fokus Pada Solusi Kreatif?", "id": "Lakukan Brainstorming Bebas." },
  { "en": "Pentingkah Mengetahui Bahasa Cinta Diri?", "id": "Ya Untuk Perawatan Diri." },
  { "en": "Bagaimana Menghadapi Perasaan Tidak Penting?", "id": "Ingat Kontribusi Unikmu." },
  { "en": "Apa Manfaat Menulis Surat Kemarahan?", "id": "Luapkan Tanpa Mengirim." },
  { "en": "Bagaimana Menjaga Keseimbangan Kerja-Hidup?", "id": "Tetapkan Jam Kerja Jelas." },
  { "en": "Apa Langkah Setelah Membuat Keputusan Buruk?", "id": "Ambil Pelajaran Lanjutkan." },
  { "en": "Bagaimana Cara Menghargai Perbedaan Generasi?", "id": "Dengarkan Pengalaman Mereka." },
  { "en": "Apa Tanda Seseorang Memiliki Empati?", "id": "Mampu Merasakan Perasaanmu." },
  { "en": "Bagaimana Mengelola Emosi Saat Belajar?", "id": "Gunakan Teknik Jeda." },
  { "en": "Mengapa Jangan Mengambil Keputusan Saat Lapar?", "id": "Gula Darah Rendah." },
  { "en": "Bagaimana Menghadapi Orang Yang Suka Menyela?", "id": "Gunakan Isyarat Tangan." },
  { "en": "Apa Itu Teknik 'Leaves on a Stream'?", "id": "Biarkan Pikiran Mengalir." },
  { "en": "Bagaimana Mengatasi Ketakutan Ruang Sempit?", "id": "Latih Relaksasi Pernapasan." },
  { "en": "Pentingkah Memiliki Lingkaran Kepercayaan?", "id": "Ya Sangat Penting." },
  { "en": "Bagaimana Menemukan Pemicu Rasa Syukur?", "id": "Perhatikan Detail Kecil." },
  { "en": "Apa Itu Bias 'Sunk Cost Fallacy'?", "id": "Terjebak Investasi Lalu." },
  { "en": "Bagaimana Mengelola Kekecewaan Romantis?", "id": "Fokus Pada Penyembuhan." },
  { "en": "Apa Dampak Ruangan Berantakan?", "id": "Menciptakan Stres Visual." },
  { "en": "Bagaimana Berdamai Dengan Tubuh Sendiri?", "id": "Fokus Pada Fungsinya." },
  { "en": "Apa Cara Menghadapi Komentar Tubuh?", "id": "Abaikan Atau Edukasi." },
  { "en": "Bagaimana Tetap Tenang Saat Anak Tantrum?", "id": "Validasi Emosi Mereka." },
  { "en": "Mengapa Perlu Merayakan Kegagalan?", "id": "Tanda Anda Mencoba." },
  { "en": "Bagaimana Cara Melatih Respon Tenang?", "id": "Visualisasikan Skenario Sulit." },
  { "en": "Apa Itu Batasan Intelektual Sehat?", "id": "Setuju Untuk Berbeda." },
  { "en": "Bagaimana Mengatasi Perasaan Tergantikan?", "id": "Fokus Keunikan Diri." },
  { "en": "Pentingkah Memiliki Mantra Pribadi?", "id": "Ya Pengingat Kekuatan." },
  { "en": "Bagaimana Menghindari Kelelahan Pengasuhan?", "id": "Minta Bantuan Pasangan." },
  { "en": "Apa Manfaat Memeluk Diri Sendiri?", "id": "Memberi Rasa Aman." },
  { "en": "Bagaimana Menghadapi Perasaan Gamang?", "id": "Ambil Satu Langkah Kecil." },
  { "en": "Apa Yang Dimaksud Titik Jenuh Emosi?", "id": "Kapasitas Emosi Penuh." },
  { "en": "Bagaimana Cara Mengurangi Kebiasaan Menggerutu?", "id": "Ganti Dengan Syukur." },
  { "en": "Kapan Harus Melepaskan Ekspektasi?", "id": "Saat Menyakiti Anda." },
  { "en": "Bagaimana Cara Mengatasi Perasaan Kalah?", "id": "Fokus Pada Usaha." },
  { "en": "Mengapa Perlu Melepaskan Kontrol Penuh?", "id": "Sumber Ketenangan Utama." },
  { "en": "Apa Langkah Awal Kelola Frustasi?", "id": "Identifikasi Sumber Masalah." },
  { "en": "Bagaimana Menenangkan Pikiran Sebelum Tidur?", "id": "Tulis Kekhawatiran Anda." },
  { "en": "Apa Manfaat Menatap Lilin Menyala?", "id": "Melatih Fokus Pikiran." },
  { "en": "Bagaimana Cara Mengelola Rasa Terintimidasi?", "id": "Ingat Kekuatan Diri." },
  { "en": "Saat Cemas Apa Sinyal Tubuh?", "id": "Telapak Tangan Berkeringat." },
  { "en": "Bagaimana Menghadapi Perasaan Terasingkan?", "id": "Cari Komunitas Baru." },
  { "en": "Teknik Apa Redakan Sakit Kepala Tegang?", "id": "Pijat Pelipis Lembut." },
  { "en": "Pentingkah Memahami Arketipe Diri?", "id": "Ya Mengenal Pola Diri." },
  { "en": "Bagaimana Cara Berpikir Dengan Jernih?", "id": "Ambil Udara Segar." },
  { "en": "Apa Dilakukan Saat Merasa Takut Salah?", "id": "Kesalahan Adalah Belajar." },
  { "en": "Mengapa Berendam Kaki Air Hangat?", "id": "Melancarkan Sirkulasi Darah." },
  { "en": "Bagaimana Cara Melihat Keindahan Rutinitas?", "id": "Latih Perhatian Penuh." },
  { "en": "Apa Itu Menerima Emosi Tanpa Penilaian?", "id": "Mengamati Seperti Awan." },
  { "en": "Bagaimana Berhenti Merasa Perlu Membuktikan?", "id": "Nilaimu Tidak Eksternal." },
  { "en": "Apa Dampak Makanan Cepat Saji?", "id": "Menurunkan Energi Mood." },
  { "en": "Bagaimana Melatih Otot Penerimaan?", "id": "Latih Dengan Hal Kecil." },
  { "en": "Kapan Waktu Tepat Mengubah Topik?", "id": "Saat Percakapan Buntu." },
  { "en": "Bagaimana Menghadapi Perasaan Terlalu Sensitif?", "id": "Lihat Sebagai Kekuatan." },
  { "en": "Menyusun Puzzle Bisa Membantu?", "id": "Ya Melatih Kesabaran." },
  { "en": "Bagaimana Cara Melepaskan Ekspektasi Sosial?", "id": "Fokus Pada Nilai Pribadi." },
  { "en": "Pentingkah Waktu Transisi Antar Aktivitas?", "id": "Ya Mereset Kondisi Mental." },
  { "en": "Bagaimana Cara Memberi Kritik Membangun?", "id": "Sertakan Solusi Alternatif." },
  { "en": "Apa Itu Latihan Kesadaran Suara?", "id": "Dengarkan Semua Suara." },
  { "en": "Bagaimana Negosiasi Tanpa Emosi Berlebih?", "id": "Fokus Pada Tujuan Bersama." },
  { "en": "Apa Cara Sehat Ekspresikan Kegembiraan?", "id": "Bagikan Dengan Orang Lain." },
  { "en": "Bagaimana Membangun Kembali Rasa Aman?", "id": "Mulai Dari Diri Sendiri." },
  { "en": "Apa Diingat Saat Merasa Rendah?", "id": "Perasaan Ini Akan Berlalu." },
  { "en": "Bagaimana Mengenali Tanda Stres Finansial?", "id": "Cemas Saat Membayar." },
  { "en": "Perlukah Jeda Antara Pesan Teks?", "id": "Ya Hindari Reaksi Cepat." },
  { "en": "Bagaimana Menghadapi Perasaan Tak Berarti?", "id": "Lakukan Satu Kebaikan." },
  { "en": "Apa Fungsi Membentuk Tanah Liat?", "id": "Media Grounding Taktil." },
  { "en": "Bagaimana Cara Meningkatkan Intuisi Emosional?", "id": "Perhatikan Firasat Anda." },
  { "en": "Bagaimana Mengatasi Perasaan Terjebak Opini?", "id": "Fokus Pada Fakta Nyata." },
  { "en": "Mengamati Ikan Di Akuarium Membantu?", "id": "Ya Efeknya Menenangkan." },
  { "en": "Bagaimana Menghadapi Orang Yang Sinis?", "id": "Tanggapi Dengan Kebaikan." },
  { "en": "Apa Itu Monolog Batin Yang Sehat?", "id": "Seperti Berbicara Teman." },
  { "en": "Bagaimana Cara Mengelola Keinginan Balas Dendam?", "id": "Fokus Energi Positif." },
  { "en": "Mengapa Melihat Foto Lama Membantu?", "id": "Mengingatkan Momen Bahagia." },
  { "en": "Bagaimana Menghentikan Labeling Diri Negatif?", "id": "Anda Bukan Pikiranmu." },
  { "en": "Apa Arti Menerima Dualitas Kehidupan?", "id": "Ada Baik Dan Buruk." },
  { "en": "Bagaimana Membangun Malam Yang Memulihkan?", "id": "Matikan Gawai Satu Jam." },
  { "en": "Apa Dilakukan Saat Kehilangan Arah?", "id": "Kembali Ke Nilai Inti." },
  { "en": "Bagaimana Agar Tidak Mudah Membandingkan?", "id": "Ingat Tiap Orang Unik." },
  { "en": "Apa Manfaat Terapi Musik Aktif?", "id": "Mainkan Alat Musik." },
  { "en": "Bagaimana Menghadapi Perasaan Kehilangan Identitas?", "id": "Eksplorasi Minat Baru." },
  { "en": "Perlukah Mengajarkan Emosi Pada Anak?", "id": "Sangat Penting Dilakukan." },
  { "en": "Bagaimana Cara Tenang Sebelum Pertemuan Penting?", "id": "Tinjau Ulang Agenda." },
  { "en": "Apa Itu Berjarak Dari Pikiran?", "id": "Mengamati Tanpa Percaya." },
  { "en": "Bagaimana Mengendalikan Emosi Saat lapar?", "id": "Makan Camilan Bergizi." },
  { "en": "Apa Pentingnya Belas Kasih (Compassion)?", "id": "Menghubungkan Dengan Sesama." },
  { "en": "Bagaimana Menghadapi Perasaan Terbebani Informasi?", "id": "Batasi Sumber Informasi." },
  { "en": "Bisakah Suara Hujan Membantu Tidur?", "id": "Ya Menciptakan White Noise." },
  { "en": "Bagaimana Mengatasi Ketakutan Diri Sendiri?", "id": "Hadapi Dengan Perlahan." },
  { "en": "Apa Tanda Lingkungan Kerja Sehat?", "id": "Komunikasi Terbuka Jujur." },
  { "en": "Bagaimana Cara Mengurangi Sensitivitas Berlebih?", "id": "Latih Batasan Energi." },
  { "en": "Apa Manfaat Memelihara Jurnal Mimpi?", "id": "Memahami Bawah Sadar." },
  { "en": "Bagaimana Cara Merespon Pujian Palsu?", "id": "Ucapkan Terima Kasih." },
  { "en": "Mengapa Perlu Waktu Untuk Tidak Melakukan Apapun?", "id": "Memulihkan Energi Kreatif." },
  { "en": "Bagaimana Menghadapi Rekan Kerja Manipulatif?", "id": "Dokumentasikan Semua Interaksi." },
  { "en": "Apa Yang Dimaksud Koherensi Jantung?", "id": "Sinkronisasi Ritme Jantung." },
  { "en": "Bagaimana Berhenti Meromantisasi Masa Lalu?", "id": "Ingat Juga Buruknya." },
  { "en": "Apakah Cuaca Mempengaruhi Suasana Hati?", "id": "Ya Sangat Berpengaruh." },
  { "en": "Bagaimana Menghadapi Orang Yang Selalu Benar?", "id": "Tidak Perlu Berdebat." },
  { "en": "Apa Peran Imajinasi Dalam Penyembuhan?", "id": "Visualisasikan Diri Sehat." },
  { "en": "Bagaimana Cara Fokus Pada Napas?", "id": "Rasakan Udara Masuk." },
  { "en": "Pentingkah Mengetahui Pemicu Orang Lain?", "id": "Ya Untuk Menghindari Konflik." },
  { "en": "Bagaimana Menghadapi Perasaan Terintimidasi Sukses Orang?", "id": "Jadikan Sebagai Inspirasi." },
  { "en": "Apa Manfaat Menulis Fiksi Kreatif?", "id": "Mengeksplorasi Emosi Kompleks." },
  { "en": "Bagaimana Menjaga Semangat Saat Gagal?", "id": "Ingat Tujuan Jangka Panjang." },
  { "en": "Apa Langkah Setelah Emosi Tervalidasi?", "id": "Cari Langkah Selanjutnya." },
  { "en": "Bagaimana Cara Menghargai Tubuh Sendiri?", "id": "Syukuri Apa Fungsinya." },
  { "en": "Apa Tanda Seseorang Cerdas Secara Emosional?", "id": "Mengelola Hubungan Sehat." },
  { "en": "Bagaimana Mengelola Emosi Saat Di Jalan?", "id": "Putar Musik Menenangkan." },
  { "en": "Mengapa Jangan Membuat Resolusi Saat Sedih?", "id": "Cenderung Tidak Realistis." },
  { "en": "Bagaimana Menghadapi Teman Yang Selalu Negatif?", "id": "Batasi Waktu Bersama." },
  { "en": "Apa Itu Teknik Menamai Emosi ('Naming It')?", "id": "Ucapkan 'Ini Kecemasan'." },
  { "en": "Bagaimana Mengatasi Ketakutan Akan Keramaian?", "id": "Mulai Dari Tempat Kecil." },
  { "en": "Pentingkah Memiliki Ritual Harian?", "id": "Ya Memberi Struktur." },
  { "en": "Bagaimana Menemukan Pemicu Kreativitas?", "id": "Coba Hal-Hal Baru." },
  { "en": "Apa Itu Bias Negativitas (Negativity Bias)?", "id": "Fokus Pada Hal Buruk." },
  { "en": "Bagaimana Mengelola Kekecewaan Pada Diri?", "id": "Latih Welas Asih." },
  { "en": "Apa Dampak Tidur Terlalu Larut?", "id": "Mengganggu Regulasi Emosi." },
  { "en": "Bagaimana Berdamai Dengan Pilihan Sulit?", "id": "Percaya Keputusan Terbaik." },
  { "en": "Apa Cara Menghadapi Kritik Daring?", "id": "Jangan Dianggap Pribadi." },
  { "en": "Bagaimana Tetap Tenang Saat Terjebak Lift?", "id": "Atur Pernapasan Anda." },
  { "en": "Mengapa Perlu Merayakan Prosesnya?", "id": "Bukan Hanya Hasilnya." },
  { "en": "Bagaimana Cara Melatih Otak Fleksibel?", "id": "Pelajari Keterampilan Baru." },
  { "en": "Apa Itu Batasan Fisik Yang Sehat?", "id": "Menjaga Ruang Pribadi." },
  { "en": "Bagaimana Mengatasi Perasaan Tidak Diinginkan?", "id": "Ciptakan Lingkaran Positif." },
  { "en": "Pentingkah Menjadi Contoh Emosi Anak?", "id": "Sangat Penting Sekali." },
  { "en": "Bagaimana Menghindari Kelelahan Zoom (Zoom Fatigue)?", "id": "Jadwalkan Jeda Visual." },
  { "en": "Apa Manfaat Menonton Film Komedi?", "id": "Memicu Tawa Spontan." },
  { "en": "Bagaimana Menghadapi Perasaan 'Imposter Syndrome'?", "id": "Catat Semua Pencapaian." },
  { "en": "Apa Yang Dimaksud Resonansi Emosional?", "id": "Merasakan Emosi Bersama." },
  { "en": "Bagaimana Cara Mengurangi Sifat Sarkastik?", "id": "Berlatih Berbicara Tulus." },
  { "en": "Kapan Harus Melepaskan Hubungan Beracun?", "id": "Saat Merusak Kedamaianmu." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
