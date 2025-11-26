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


  { "en": "Apa Itu Turbin Pelton?", "id": "Turbin Impuls Untuk Head Tinggi." },
  { "en": "Apa Itu Turbin Francis?", "id": "Turbin Reaksi Head Menengah." },
  { "en": "Apa Itu Turbin Kaplan?", "id": "Turbin Baling Baling Head Rendah." },
  { "en": "Apa Itu Turbin Crossflow?", "id": "Turbin Aliran Silang Efisiensi Datar." },
  { "en": "Apa Itu Head Efektif PLTA?", "id": "Tinggi Jatuh Air Bersih Dikurangi Rugi." },
  { "en": "Apa Itu Water Hammer?", "id": "Lonjakan Tekanan Air Tiba Tiba." },
  { "en": "Apa Fungsi Surge Tank?", "id": "Meredam Tekanan Water Hammer." },
  { "en": "Apa Itu Cavitation Pada Turbin?", "id": "Gelembung Udara Menggerus Logam Sudu." },
  { "en": "Apa Itu Penstock PLTA?", "id": "Pipa Pesat Penyalur Air Tekanan." },
  { "en": "Apa Itu Draft Tube?", "id": "Pipa Buang Di Bawah Turbin." },
  { "en": "Apa Fungsi Trash Rack?", "id": "Menyaring Sampah Masuk Intake." },
  { "en": "Apa Itu Governor PLTA?", "id": "Pengatur Debit Air Masuk Turbin." },
  { "en": "Apa Itu Run Of River?", "id": "PLTA Tanpa Bendungan Penampung Besar." },
  { "en": "Apa Itu Pumped Storage Hydro?", "id": "Baterai Air Raksasa Dua Arah." },
  { "en": "Apa Itu MPPT P&O?", "id": "Perturb And Observe Algorithm." },
  { "en": "Apa Itu MPPT Incremental Conductance?", "id": "Algoritma Pelacak Daya Cepat Akurat." },
  { "en": "Apa Itu Fill Factor PV?", "id": "Rasio Kualitas Kurva Daya Panel." },
  { "en": "Apa Itu Bypass Diode Panel?", "id": "Jalur Pintas Saat Sel Tertutup Bayangan." },
  { "en": "Apa Itu Blocking Diode?", "id": "Mencegah Arus Balik Malam Hari." },
  { "en": "Apa Itu Solar Irradiance?", "id": "Intensitas Cahaya Matahari Per Luas." },
  { "en": "Apa Itu Peak Sun Hours?", "id": "Jam Efektif Matahari Penuh Sehari." },
  { "en": "Apa Itu Temperature Coefficient Power?", "id": "Penurunan Daya Saat Panel Panas." },
  { "en": "Apa Itu Anti-Islanding Protection?", "id": "Inverter Mati Saat Grid Padam." },
  { "en": "Apa Itu Grid Tie Inverter?", "id": "Inverter Sinkron Dengan Jala Jala." },
  { "en": "Apa Itu Hybrid Inverter?", "id": "Bisa Baterai Dan Grid Bersamaan." },
  { "en": "Apa Itu Micro Inverter?", "id": "Inverter Kecil Per Satu Panel." },
  { "en": "Apa Itu String Inverter?", "id": "Inverter Untuk Rangkaian Seri Panel." },
  { "en": "Apa Itu Charging Mode 1?", "id": "Colokan Rumah Tanpa Komunikasi." },
  { "en": "Apa Itu Charging Mode 2?", "id": "Kabel Bawaan Dengan Kotak Kontrol." },
  { "en": "Apa Itu Charging Mode 3?", "id": "Stasiun Pengisian AC Wallbox Khusus." },
  { "en": "Apa Itu Charging Mode 4?", "id": "Pengisian Cepat DC Fast Charging." },
  { "en": "Apa Itu Connector Type 2?", "id": "Konektor Standar Eropa 7 Pin." },
  { "en": "Apa Itu Connector CCS 2?", "id": "Combo AC Dan DC Eropa." },
  { "en": "Apa Itu CHAdeMO?", "id": "Standar DC Charging Jepang." },
  { "en": "Apa Itu Control Pilot Signal?", "id": "Komunikasi PWM Mobil Dan Charger." },
  { "en": "Apa Itu Proximity Pilot Signal?", "id": "Deteksi Kabel Terhubung Dengan Aman." },
  { "en": "Apa Itu State Of Charge (SOC)?", "id": "Persentase Sisa Energi Baterai." },
  { "en": "Apa Itu State Of Health (SOH)?", "id": "Kondisi Kesehatan Baterai Jangka Panjang." },
  { "en": "Apa Itu Depth Of Discharge (DOD)?", "id": "Persentase Kapasitas Yang Terpakai." },
  { "en": "Apa Itu C-Rate Baterai?", "id": "Kecepatan Cas Discas Relatif Kapasitas." },
  { "en": "Apa Itu Voltage Sag?", "id": "Penurunan Tegangan Sesaat." },
  { "en": "Apa Itu Voltage Swell?", "id": "Kenaikan Tegangan Sesaat." },
  { "en": "Apa Itu Flicker Pst?", "id": "Indeks Kedipan Jangka Pendek." },
  { "en": "Apa Itu Flicker Plt?", "id": "Indeks Kedipan Jangka Panjang." },
  { "en": "Apa Itu THD Tegangan?", "id": "Total Harmonic Distortion Voltage." },
  { "en": "Apa Itu TDD Arus?", "id": "Total Demand Distortion Current." },
  { "en": "Apa Itu K-Factor Trafo?", "id": "Rating Tahan Panas Akibat Harmonisa." },
  { "en": "Apa Itu Passive Harmonic Filter?", "id": "Filter LC Penala Frekuensi Tertentu." },
  { "en": "Apa Itu Active Harmonic Filter?", "id": "Inverter Penyuntik Arus Lawan Harmonisa." },
  { "en": "Apa Itu Transient Overvoltage?", "id": "Lonjakan Tegangan Sangat Cepat." },
  { "en": "Apa Itu Notch Filter?", "id": "Membuang Satu Frekuensi Spesifik." },
  { "en": "Apa Itu Ground Loop?", "id": "Arus Putar Akibat Beda Ground." },
  { "en": "Apa Itu Galvanic Isolation?", "id": "Pemisahan Listrik Input Output." },
  { "en": "Apa Itu Optocoupler?", "id": "Isolator Sinyal Menggunakan Cahaya." },
  { "en": "Apa Itu Relay Latching?", "id": "Relay Mengunci Posisi Tanpa Listrik." },
  { "en": "Apa Itu Contactor AC3?", "id": "Kategori Beban Motor Induksi." },
  { "en": "Apa Itu Contactor AC1?", "id": "Kategori Beban Resistif Pemanas." },
  { "en": "Apa Itu Thermal Overload Relay?", "id": "Pelindung Motor Dari Panas Berlebih." },
  { "en": "Apa Itu Phase Failure Relay?", "id": "Deteksi Hilang Salah Satu Fasa." },
  { "en": "Apa Itu Soft Starter?", "id": "Pengasut Motor Tegangan Bertahap." },
  { "en": "Apa Itu VFD (Variable Frequency Drive)?", "id": "Pengatur Kecepatan Motor AC." },
  { "en": "Apa Itu Braking Resistor VFD?", "id": "Pembuang Energi Pengereman Motor." },
  { "en": "Apa Itu DC Injection Braking?", "id": "Pengereman Suntik Arus Searah." },
  { "en": "Apa Itu Carrier Frequency?", "id": "Frekuensi Switching PWM Inverter." },
  { "en": "Apa Itu PID Controller?", "id": "Proportional Integral Derivative." },
  { "en": "Apa Itu Setpoint PID?", "id": "Nilai Target Yang Diinginkan." },
  { "en": "Apa Itu Process Variable PV?", "id": "Nilai Aktual Dari Sensor." },
  { "en": "Apa Itu Overshoot?", "id": "Lonjakan Melebihi Target Sesaat." },
  { "en": "Apa Itu Steady State Error?", "id": "Selisih Akhir Target Dan Aktual." },
  { "en": "Apa Itu PLC Scan Time?", "id": "Waktu Eksekusi Satu Siklus Program." },
  { "en": "Apa Itu Watchdog Timer PLC?", "id": "Reset Sistem Jika Program Macet." },
  { "en": "Apa Itu HMI (Human Machine Interface)?", "id": "Layar Sentuh Operator Mesin." },
  { "en": "Apa Itu SCADA System?", "id": "Sistem Kendali Dan Monitor Jarak Jauh." },
  { "en": "Apa Itu RTU (Remote Terminal Unit)?", "id": "Alat Pengumpul Data Lapangan." },
  { "en": "Apa Itu Protocol Modbus?", "id": "Standar Komunikasi Serial Industri." },
  { "en": "Apa Itu Protocol Profibus?", "id": "Standar Fieldbus Kecepatan Tinggi." },
  { "en": "Apa Itu Protocol Ethernet/IP?", "id": "Protokol Industri Berbasis Ethernet." },
  { "en": "Apa Itu OPC UA?", "id": "Standar Pertukaran Data Lintas Platform." },
  { "en": "Apa Itu MQTT Protocol?", "id": "Protokol IoT Ringan Publish Subscribe." },
  { "en": "Apa Itu Lockout Tagout (LOTO)?", "id": "Prosedur Isolasi Energi Berbahaya." },
  { "en": "Apa Itu Arc Flash Boundary?", "id": "Batas Aman Ledakan Busur Listrik." },
  { "en": "Apa Itu PPE (Personal Protective Equipment)?", "id": "Alat Pelindung Diri." },
  { "en": "Apa Itu Insulated Tools?", "id": "Alat Kerja Tahan Tegangan 1000V." },
  { "en": "Apa Itu Grounding Stick?", "id": "Tongkat Pembuang Muatan Sisa." },
  { "en": "Apa Itu Step Voltage?", "id": "Tegangan Antara Dua Kaki." },
  { "en": "Apa Itu Touch Voltage?", "id": "Tegangan Antara Tangan Kaki." },
  { "en": "Apa Itu Equipotential Bonding?", "id": "Menyamakan Potensial Semua Logam." },
  { "en": "Apa Itu Earth Tester?", "id": "Alat Ukur Tahanan Tanah." },
  { "en": "Apa Itu Megger Test?", "id": "Uji Tahanan Isolasi Kabel." },
  { "en": "Apa Itu Hipot Test?", "id": "Uji Ketahanan Tegangan Tinggi." },
  { "en": "Apa Itu Contact Resistance Test?", "id": "Ukur Hambatan Kontak Breaker." },
  { "en": "Apa Itu TTR Test?", "id": "Uji Rasio Lilitan Trafo." },
  { "en": "Apa Itu Dissolved Gas Analysis?", "id": "Analisis Gas Dalam Minyak Trafo." },
  { "en": "Apa Itu Partial Discharge?", "id": "Kebocoran Listrik Kecil Dalam Isolasi." },
  { "en": "Apa Itu Thermography?", "id": "Deteksi Titik Panas Dengan Kamera." },
  { "en": "Apa Itu SAIDI Index?", "id": "Durasi Padam Rata Rata Pelanggan." },
  { "en": "Apa Itu SAIFI Index?", "id": "Frekuensi Padam Rata Rata Pelanggan." },
  { "en": "Apa Itu CAIDI Index?", "id": "Durasi Rata Rata Per Gangguan." },
  { "en": "Apa Itu ASAI Index?", "id": "Indeks Ketersediaan Layanan Rata Rata." },
  { "en": "Apa Itu ENS (Energy Not Supplied)?", "id": "Total Energi Yang Tidak Tersalurkan." },
  { "en": "Apa Itu AENS Index?", "id": "Rata Rata Energi Tak Tersalurkan." },
  { "en": "Apa Itu MAIFI Index?", "id": "Frekuensi Gangguan Sesaat Rata Rata." },
  { "en": "Apa Itu Momentary Interruption?", "id": "Padam Kurang Dari 5 Menit." },
  { "en": "Apa Itu Sustained Interruption?", "id": "Padam Lebih Dari 5 Menit." },
  { "en": "Apa Itu CEMI Index?", "id": "Pelanggan Mengalami Gangguan Berulang Kali." },
  { "en": "Apa Itu Ampacity Kabel?", "id": "Kapasitas Hantar Arus Maksimal Kabel." },
  { "en": "Apa Itu Derating Factor Kabel?", "id": "Faktor Penurunan Kapasitas Hantar Arus." },
  { "en": "Apa Itu Cable Trench?", "id": "Parit Kabel Beton Bawah Tanah." },
  { "en": "Apa Itu Direct Buried Cable?", "id": "Kabel Ditanam Langsung Di Tanah." },
  { "en": "Apa Itu Cable Duct Bank?", "id": "Kumpulan Pipa Pelindung Kabel Tanah." },
  { "en": "Apa Itu Manhole Kabel?", "id": "Lubang Masuk Orang Perawatan Kabel." },
  { "en": "Apa Itu Pulling Tension Kabel?", "id": "Gaya Tarik Maksimal Saat Instalasi." },
  { "en": "Apa Itu Bending Radius Kabel?", "id": "Radius Tekukan Kabel Paling Aman." },
  { "en": "Apa Itu Cable Sheath Bonding?", "id": "Metode Grounding Pelindung Kabel." },
  { "en": "Apa Itu Single Point Bonding?", "id": "Grounding Sheath Di Satu Ujung." },
  { "en": "Apa Itu Cross Bonding Sheath?", "id": "Silang Grounding Kurangi Arus Sirkulasi." },
  { "en": "Apa Itu Depletion Mode MOSFET?", "id": "Transistor Nyala Tanpa Tegangan Gate." },
  { "en": "Apa Itu Enhancement Mode MOSFET?", "id": "Transistor Butuh Tegangan Gate Nyala." },
  { "en": "Apa Itu Threshold Voltage Vth?", "id": "Tegangan Minimal Gate Membuka Kanal." },
  { "en": "Apa Itu Saturation Region MOSFET?", "id": "Arus Konstan Walau Tegangan Naik." },
  { "en": "Apa Itu Ohmic Region MOSFET?", "id": "Berperilaku Seperti Resistor Variabel." },
  { "en": "Apa Itu Body Effect MOSFET?", "id": "Perubahan Vth Akibat Tegangan Source." },
  { "en": "Apa Itu Channel Length Modulation?", "id": "Panjang Kanal Berubah Akibat Tegangan." },
  { "en": "Apa Itu Subthreshold Conduction?", "id": "Arus Bocor Di Bawah Vth." },
  { "en": "Apa Itu Gate Oxide Breakdown?", "id": "Kerusakan Isolator Gate Akibat Tegangan." },
  { "en": "Apa Itu Hot Carrier Injection?", "id": "Elektron Enerjik Merusak Oksida Gate." },
  { "en": "Apa Itu Distributed Control System?", "id": "Sistem Kontrol Tersebar Skala Besar." },
  { "en": "Apa Itu Remote I/O?", "id": "Input Output Jarak Jauh." },
  { "en": "Apa Itu Fieldbus Terminator?", "id": "Resistor Ujung Kabel Data." },
  { "en": "Apa Itu Daisy Chain Topology?", "id": "Topologi Jaringan Seri Berantai." },
  { "en": "Apa Itu Star Topology?", "id": "Topologi Jaringan Pusat Satu Switch." },
  { "en": "Apa Itu Ring Topology?", "id": "Topologi Jaringan Cincin Tertutup." },
  { "en": "Apa Itu Mesh Topology?", "id": "Setiap Node Terhubung Satu Sama Lain." },
  { "en": "Apa Itu Bus Topology?", "id": "Satu Kabel Utama Banyak Cabang." },
  { "en": "Apa Itu Token Ring Network?", "id": "Akses Jaringan Bergiliran Token." },
  { "en": "Apa Itu CSMA/CD Protocol?", "id": "Deteksi Tabrakan Data Ethernet Lama." },
  { "en": "Apa Itu Triplen Harmonics?", "id": "Harmonisa Kelipatan Tiga." },
  { "en": "Apa Itu Interharmonics?", "id": "Frekuensi Bukan Kelipatan Bulat." },
  { "en": "Apa Itu Subharmonics?", "id": "Frekuensi Di Bawah Frekuensi Dasar." },
  { "en": "Apa Itu Notch Filter?", "id": "Filter Pembuang Satu Frekuensi." },
  { "en": "Apa Itu Low Pass Filter?", "id": "Meloloskan Frekuensi Rendah." },
  { "en": "Apa Itu High Pass Filter?", "id": "Meloloskan Frekuensi Tinggi." },
  { "en": "Apa Itu Band Pass Filter?", "id": "Meloloskan Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Active Power Filter?", "id": "Kompensasi Harmonisa Secara Elektronik." },
  { "en": "Apa Itu Passive Power Filter?", "id": "Kompensasi Harmonisa Menggunakan LC." },
  { "en": "Apa Itu Displacement Power Factor?", "id": "Faktor Daya Gelombang Fundamental." },
  { "en": "Apa Itu Distortion Power Factor?", "id": "Faktor Daya Akibat Harmonisa." },
  { "en": "Apa Itu True Power Factor?", "id": "Total Faktor Daya Nyata." },
  { "en": "Apa Itu Geomagnetic Induced Current?", "id": "Arus DC Akibat Badai Matahari." },
  { "en": "Apa Itu Black Start Capability?", "id": "Kemampuan Nyala Tanpa Grid." },
  { "en": "Apa Itu Islanding Mode Operation?", "id": "Operasi Terpisah Dari Grid Utama." },
  { "en": "Apa Itu Load Shedding Scheme?", "id": "Pelepasan Beban Otomatis Saat Darurat." },
  { "en": "Apa Itu Under Frequency Relay?", "id": "Relay Deteksi Frekuensi Turun." },
  { "en": "Apa Itu ROCOF Relay?", "id": "Relay Laju Perubahan Frekuensi." },
  { "en": "Apa Itu Vector Shift Relay?", "id": "Relay Deteksi Pergeseran Fasa." },
  { "en": "Apa Itu Synchrocheck Relay?", "id": "Cek Syarat Sinkronisasi Paralel." },
  { "en": "Apa Itu Auto Recloser Relay?", "id": "Menutup Breaker Otomatis Setelah Trip." },
  { "en": "Apa Itu Sectionalizer?", "id": "Pemisah Seksi Jaringan Otomatis." },
  { "en": "Apa Itu Fault Indicator?", "id": "Indikator Lokasi Gangguan Kabel." },
  { "en": "Apa Itu Loop Automation?", "id": "Otomatisasi Jaringan Distribusi Lingkar." },
  { "en": "Apa Itu Distribution Management System?", "id": "Sistem Manajemen Jaringan Distribusi." },
  { "en": "Apa Itu Outage Management System?", "id": "Sistem Manajemen Pemadaman Listrik." },
  { "en": "Apa Itu Geographic Information System?", "id": "Sistem Informasi Geografis Aset." },
  { "en": "Apa Itu Asset Management System?", "id": "Sistem Manajemen Aset Fisik." },
  { "en": "Apa Itu Predictive Maintenance?", "id": "Perawatan Berbasis Prediksi Kondisi." },
  { "en": "Apa Itu Condition Based Maintenance?", "id": "Perawatan Berbasis Kondisi Aktual." },
  { "en": "Apa Itu Reliability Centered Maintenance?", "id": "Perawatan Berbasis Keandalan Aset." },
  { "en": "Apa Itu Root Cause Analysis?", "id": "Analisis Akar Penyebab Masalah." },
  { "en": "Apa Itu Failure Mode Analysis?", "id": "Analisis Mode Kegagalan Komponen." },
  { "en": "Apa Itu Mean Time Between Failure?", "id": "Waktu Rata Rata Antar Kerusakan." },
  { "en": "Apa Itu Mean Time To Repair?", "id": "Waktu Rata Rata Perbaikan." },
  { "en": "Apa Itu Availability System?", "id": "Persentase Waktu Sistem Tersedia." },
  { "en": "Apa Itu Bathtub Curve?", "id": "Kurva Laju Kegagalan Komponen." },
  { "en": "Apa Itu Infant Mortality?", "id": "Kegagalan Awal Masa Pakai." },
  { "en": "Apa Itu Wear Out Period?", "id": "Periode Kegagalan Akibat Usia." },
  { "en": "Apa Itu Burn In Test?", "id": "Uji Nyala Deteksi Cacat Dini." },
  { "en": "Apa Itu Accelerated Life Test?", "id": "Uji Umur Dipercepat Lingkungan Ekstrem." },
  { "en": "Apa Itu HASS Testing?", "id": "Highly Accelerated Stress Screening." },
  { "en": "Apa Itu HALT Testing?", "id": "Highly Accelerated Life Test." },
  { "en": "Apa Itu Vibration Testing?", "id": "Uji Ketahanan Terhadap Getaran." },
  { "en": "Apa Itu Shock Testing?", "id": "Uji Ketahanan Terhadap Benturan." },
  { "en": "Apa Itu Thermal Cycling Test?", "id": "Uji Perubahan Suhu Berulang." },
  { "en": "Apa Itu Humidity Testing?", "id": "Uji Ketahanan Terhadap Kelembaban." },
  { "en": "Apa Itu Salt Spray Test?", "id": "Uji Ketahanan Korosi Garam." },
  { "en": "Apa Itu IP Rating Test?", "id": "Uji Ketahanan Air Dan Debu." },
  { "en": "Apa Itu EMC Testing?", "id": "Uji Kompatibilitas Elektromagnetik." },
  { "en": "Apa Itu Safety Testing?", "id": "Uji Keselamatan Pengguna Alat." },
  { "en": "Apa Itu Functional Testing?", "id": "Uji Fungsi Operasi Alat." },
  { "en": "Apa Itu End Of Line Test?", "id": "Uji Akhir Jalur Produksi." },
  { "en": "Apa Itu Factory Acceptance Test?", "id": "Uji Terima Di Pabrik." },
  { "en": "Apa Itu Site Acceptance Test?", "id": "Uji Terima Di Lokasi." },
  { "en": "Apa Itu Commissioning?", "id": "Proses Uji Coba Operasional Awal." },
  { "en": "Apa Itu Decommissioning?", "id": "Proses Penghentian Operasi Aset." },
  { "en": "Apa Itu Incidence Matrix?", "id": "Matriks Hubungan Node Dan Cabang." },
  { "en": "Apa Itu Cut Set Matrix?", "id": "Himpunan Pemotong Graf Jaringan." },
  { "en": "Apa Itu Tie Set Matrix?", "id": "Himpunan Loop Tertutup Graf." },
  { "en": "Apa Itu Teorema Tellegen?", "id": "Daya Total Rangkaian Adalah 0." },
  { "en": "Apa Itu Reciprocity Theorem?", "id": "Respon Sama Jika Sumber Ditukar." },
  { "en": "Apa Itu Superposition Principle?", "id": "Jumlah Respon Tiap Sumber Bebas." },
  { "en": "Apa Itu Millman Theorem?", "id": "Tegangan Ekuivalen Sumber Paralel." },
  { "en": "Apa Itu Maximum Power Transfer?", "id": "Impedansi Beban Sama Dengan Sumber." },
  { "en": "Apa Itu Source Transformation?", "id": "Ubah Sumber Tegangan Ke Arus." },
  { "en": "Apa Itu Nodal Analysis?", "id": "Analisis Tegangan Titik Simpul." },
  { "en": "Apa Itu Mesh Analysis?", "id": "Analisis Arus Loop Tertutup." },
  { "en": "Apa Itu Supernode Analysis?", "id": "Sumber Tegangan Antara Dua Node." },
  { "en": "Apa Itu Supermesh Analysis?", "id": "Sumber Arus Antara Dua Loop." },
  { "en": "Apa Itu Dependent Source?", "id": "Sumber Dikendalikan Tegangan Atau Arus." },
  { "en": "Apa Itu Independent Source?", "id": "Sumber Nilai Tetap Bebas." },
  { "en": "Apa Itu Thevenin Resistance?", "id": "Hambatan Ekuivalen Dilihat Dari Terminal." },
  { "en": "Apa Itu Norton Current?", "id": "Arus Ekuivalen Hubung Singkat." },
  { "en": "Apa Itu Transient Response?", "id": "Respon Sesaat Sebelum Stabil." },
  { "en": "Apa Itu Steady State Response?", "id": "Respon Akhir Setelah Waktu Lama." },
  { "en": "Apa Itu Time Constant RC?", "id": "Waktu Pengisian Kapasitor 63 Persen." },
  { "en": "Apa Itu Time Constant RL?", "id": "Waktu Arus Induktor 63 Persen." },
  { "en": "Apa Itu Overdamped System?", "id": "Sistem Lambat Tanpa Osilasi." },
  { "en": "Apa Itu Underdamped System?", "id": "Sistem Cepat Dengan Osilasi." },
  { "en": "Apa Itu Critically Damped?", "id": "Sistem Tercepat Tanpa Osilasi." },
  { "en": "Apa Itu Resonance Frequency?", "id": "Reaktansi Induktif Sama Dengan Kapasitif." },
  { "en": "Apa Itu Quality Factor Q?", "id": "Rasio Energi Simpan Dan Buang." },
  { "en": "Apa Itu Bandwidth Rangkaian?", "id": "Lebar Frekuensi Daya Setengah." },
  { "en": "Apa Itu Half Power Point?", "id": "Titik Daya Turun 3 dB." },
  { "en": "Apa Itu Selectivity Rangkaian?", "id": "Kemampuan Memilah Frekuensi Resonansi." },
  { "en": "Apa Itu Passband Filter?", "id": "Rentang Frekuensi Yang Dilewatkan." },
  { "en": "Apa Itu Stopband Filter?", "id": "Rentang Frekuensi Yang Diredam." },
  { "en": "Apa Itu Cutoff Frequency?", "id": "Batas Antara Passband Dan Stopband." },
  { "en": "Apa Itu Active Filter?", "id": "Filter Menggunakan Op-Amp Penguat." },
  { "en": "Apa Itu Passive Filter?", "id": "Filter Hanya Komponen RLC." },
  { "en": "Apa Itu Butterworth Filter?", "id": "Filter Respon Frekuensi Datar." },
  { "en": "Apa Itu Chebyshev Filter?", "id": "Filter Cutoff Curam Ada Ripple." },
  { "en": "Apa Itu Bessel Filter?", "id": "Filter Respon Fasa Linear." },
  { "en": "Apa Itu Elliptic Filter?", "id": "Filter Cutoff Paling Curam." },
  { "en": "Apa Itu Order Of Filter?", "id": "Tingkat Kecuraman Penurunan Gain." },
  { "en": "Apa Itu Decibel (dB)?", "id": "Skala Logaritmik Perbandingan Daya." },
  { "en": "Apa Itu Bode Plot?", "id": "Grafik Respon Frekuensi Sistem." },
  { "en": "Apa Itu Gain Margin?", "id": "Batas Penguatan Sebelum Tidak Stabil." },
  { "en": "Apa Itu Phase Margin?", "id": "Batas Fasa Sebelum Tidak Stabil." },
  { "en": "Apa Itu Nyquist Plot?", "id": "Grafik Polar Respon Frekuensi." },
  { "en": "Apa Itu Root Locus?", "id": "Tempat Kedudukan Akar Karakteristik." },
  { "en": "Apa Itu Routh Hurwitz Criterion?", "id": "Metode Cek Kestabilan Tanpa Akar." },
  { "en": "Apa Itu State Space Model?", "id": "Model Sistem Persamaan Diferensial Matriks." },
  { "en": "Apa Itu State Variable?", "id": "Variabel Penentu Kondisi Sistem." },
  { "en": "Apa Itu Controllability?", "id": "Kemampuan Mengendalikan State Sistem." },
  { "en": "Apa Itu Observability?", "id": "Kemampuan Mengamati State Sistem." },
  { "en": "Apa Itu Feedback Control?", "id": "Kendali Berdasarkan Umpan Balik Output." },
  { "en": "Apa Itu Feedforward Control?", "id": "Kendali Berdasarkan Gangguan Input." },
  { "en": "Apa Itu Proportional Gain Kp?", "id": "Penguatan Sesuai Besar Error." },
  { "en": "Apa Itu Integral Gain Ki?", "id": "Penguatan Sesuai Akumulasi Error." },
  { "en": "Apa Itu Derivative Gain Kd?", "id": "Penguatan Sesuai Laju Error." },
  { "en": "Apa Itu Steady State Error?", "id": "Kesalahan Nilai Akhir Sistem." },
  { "en": "Apa Itu Rise Time Tr?", "id": "Waktu Naik 10 Ke 90 Persen." },
  { "en": "Apa Itu Settling Time Ts?", "id": "Waktu Stabil Dalam Toleransi." },
  { "en": "Apa Itu Overshoot Mp?", "id": "Lonjakan Melebihi Nilai Akhir." },
  { "en": "Apa Itu Peak Time Tp?", "id": "Waktu Mencapai Puncak Overshoot." },
  { "en": "Apa Itu System Type?", "id": "Jumlah Integrator Dalam Loop Terbuka." },
  { "en": "Apa Itu Static Error Constant?", "id": "Konstanta Kesalahan Posisi Kecepatan Akselerasi." },
  { "en": "Apa Itu Lag Compensator?", "id": "Perbaiki Steady State Error." },
  { "en": "Apa Itu Lead Compensator?", "id": "Perbaiki Respon Transien Sistem." },
  { "en": "Apa Itu Digital Control System?", "id": "Sistem Kendali Sinyal Diskrit." },
  { "en": "Apa Itu Z-Transform?", "id": "Transformasi Laplace Sinyal Diskrit." },
  { "en": "Apa Itu Sample And Hold?", "id": "Menahan Nilai Analog Sesaat." },
  { "en": "Apa Itu Quantization Error?", "id": "Kesalahan Konversi Analog Digital." },
  { "en": "Apa Itu Aliasing Effect?", "id": "Frekuensi Tinggi Menjadi Rendah Palsu." },
  { "en": "Apa Itu Nyquist Rate?", "id": "Frekuensi Sampling Minimal Dua Kali." },
  { "en": "Apa Itu Anti Aliasing Filter?", "id": "Filter Low Pass Sebelum Sampling." },
  { "en": "Apa Itu Digital Signal Processor?", "id": "Mikroprosesor Khusus Olah Sinyal." },
  { "en": "Apa Itu FPGA?", "id": "Field Programmable Gate Array." },
  { "en": "Apa Itu ASIC?", "id": "Application Specific Integrated Circuit." },
  { "en": "Apa Itu Microcontroller?", "id": "Komputer Kecil Dalam Satu Chip." },
  { "en": "Apa Itu Microprocessor?", "id": "Unit Pemroses Pusat Komputer." },
  { "en": "Apa Itu Harvard Architecture?", "id": "Memori Program Dan Data Terpisah." },
  { "en": "Apa Itu Von Neumann Architecture?", "id": "Memori Program Dan Data Gabung." },
  { "en": "Apa Itu RISC?", "id": "Reduced Instruction Set Computer." },
  { "en": "Apa Itu CISC?", "id": "Complex Instruction Set Computer." },
  { "en": "Apa Itu Pipelining?", "id": "Eksekusi Instruksi Bertahap Paralel." },
  { "en": "Apa Itu Interrupt Service Routine?", "id": "Program Penangan Sinyal Interupsi." },
  { "en": "Apa Itu Polling?", "id": "Cek Status Perangkat Berulang." },
  { "en": "Apa Itu DMA (Direct Memory Access)?", "id": "Transfer Data Tanpa Bebani CPU." },
  { "en": "Apa Itu UART?", "id": "Universal Asynchronous Receiver Transmitter." },
  { "en": "Apa Itu SPI?", "id": "Serial Peripheral Interface." },
  { "en": "Apa Itu I2C?", "id": "Inter Integrated Circuit." },
  { "en": "Apa Itu CAN Bus?", "id": "Controller Area Network." },
  { "en": "Apa Itu PWM (Pulse Width Modulation)?", "id": "Modulasi Lebar Pulsa Sinyal." },
  { "en": "Apa Itu ADC (Analog Digital Converter)?", "id": "Pengubah Sinyal Analog Ke Digital." },
  { "en": "Apa Itu DAC (Digital Analog Converter)?", "id": "Pengubah Sinyal Digital Ke Analog." },
  { "en": "Apa Itu Resolution ADC?", "id": "Jumlah Bit Hasil Konversi." },
  { "en": "Apa Itu Sampling Rate?", "id": "Jumlah Sampel Per Detik." },
  { "en": "Apa Itu LSB (Least Significant Bit)?", "id": "Bit Nilai Terkecil Digital." },
  { "en": "Apa Itu MSB (Most Significant Bit)?", "id": "Bit Nilai Terbesar Digital." },
  { "en": "Apa Itu Baud Rate?", "id": "Kecepatan Simbol Komunikasi Serial." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Cek Kesalahan Sederhana." },
  { "en": "Apa Itu Full Duplex?", "id": "Komunikasi Dua Arah Bersamaan." },
  { "en": "Apa Itu Half Duplex?", "id": "Komunikasi Dua Arah Bergantian." },
  { "en": "Apa Itu Finite State Machine (FSM)?", "id": "Model Matematika Komputasi Berbasis Status." },
  { "en": "Apa Itu Mealy Machine?", "id": "Output Tergantung State Dan Input." },
  { "en": "Apa Itu Moore Machine?", "id": "Output Hanya Tergantung State Saat Ini." },
  { "en": "Apa Itu State Diagram?", "id": "Grafik Transisi Antar Status Sistem." },
  { "en": "Apa Itu State Transition Table?", "id": "Tabel Logika Pindah Status FSM." },
  { "en": "Apa Itu Next State Logic?", "id": "Logika Penentu Status Berikutnya." },
  { "en": "Apa Itu Output Logic FSM?", "id": "Logika Penentu Sinyal Keluar FSM." },
  { "en": "Apa Itu One Hot Encoding?", "id": "Satu Bit Aktif Per State." },
  { "en": "Apa Itu Binary Encoding FSM?", "id": "State Diwakili Angka Biner." },
  { "en": "Apa Itu Gray Code Encoding?", "id": "Hanya Satu Bit Berubah." },
  { "en": "Apa Itu Cascode Configuration?", "id": "Penguat Bertingkat Common Emitter Base." },
  { "en": "Apa Kelebihan Cascode Amplifier?", "id": "Bandwidth Lebar Dan Isolasi Tinggi." },
  { "en": "Apa Itu Differential Pair?", "id": "Dua Transistor Penguat Selisih Sinyal." },
  { "en": "Apa Itu Long Tailed Pair?", "id": "Nama Lain Differential Pair." },
  { "en": "Apa Itu Current Mirror?", "id": "Menyalin Arus Referensi Ke Output." },
  { "en": "Apa Itu Wilson Current Mirror?", "id": "Cermin Arus Impedansi Output Tinggi." },
  { "en": "Apa Itu Widlar Current Source?", "id": "Sumber Arus Kecil Resistor Hemat." },
  { "en": "Apa Itu Bandgap Reference?", "id": "Referensi Tegangan Stabil Terhadap Suhu." },
  { "en": "Berapa Tegangan Bandgap Silikon?", "id": "Sekitar 1,25 Volt." },
  { "en": "Apa Itu TFT (Thin Film Transistor)?", "id": "Transistor Pengendali Piksel Layar." },
  { "en": "Apa Itu LCD IPS Panel?", "id": "Layar Sudut Pandang Lebar." },
  { "en": "Apa Itu LCD TN Panel?", "id": "Layar Respon Cepat Murah." },
  { "en": "Apa Itu OLED Organic Layer?", "id": "Lapisan Organik Pemancar Cahaya Sendiri." },
  { "en": "Apa Itu AMOLED?", "id": "Active Matrix Organic LED." },
  { "en": "Apa Itu PMOLED?", "id": "Passive Matrix Organic LED." },
  { "en": "Apa Itu Refresh Rate Layar?", "id": "Frekuensi Pembaruan Gambar Per Detik." },
  { "en": "Apa Itu Pixel Pitch?", "id": "Jarak Antar Pusat Piksel." },
  { "en": "Apa Itu Resolution PPI?", "id": "Pixels Per Inch Kepadatan Layar." },
  { "en": "Apa Itu Backlight Bleeding?", "id": "Cahaya Bocor Pinggir Layar LCD." },
  { "en": "Apa Itu Dead Pixel?", "id": "Piksel Mati Tidak Menyala." },
  { "en": "Apa Itu Stuck Pixel?", "id": "Piksel Macet Satu Warna." },
  { "en": "Apa Itu Seven Segment Common Anode?", "id": "Kaki Positif Digabung Jadi Satu." },
  { "en": "Apa Itu Seven Segment Common Cathode?", "id": "Kaki Negatif Digabung Jadi Satu." },
  { "en": "Apa Itu Multiplexing Display?", "id": "Menyalakan Digit Bergantian Cepat." },
  { "en": "Apa Itu Dot Matrix Display?", "id": "Tampilan Matriks Titik LED." },
  { "en": "Apa Itu MAX7219 Driver?", "id": "IC Driver Display LED Matriks." },
  { "en": "Apa Itu TM1637 Driver?", "id": "IC Driver Seven Segment Serial." },
  { "en": "Apa Itu Character LCD 16x2?", "id": "Layar Teks 16 Kolom 2 Baris." },
  { "en": "Apa Itu Contrast Potentiometer LCD?", "id": "Pengatur Ketajaman Tulisan LCD." },
  { "en": "Apa Itu Backlight Anode Cathode?", "id": "Pin Lampu Latar Belakang LCD." },
  { "en": "Apa Itu Bode Plot Gain?", "id": "Grafik Penguatan Terhadap Frekuensi." },
  { "en": "Apa Itu Bode Plot Phase?", "id": "Grafik Fasa Terhadap Frekuensi." },
  { "en": "Apa Itu Corner Frequency?", "id": "Titik Tekuk Grafik Bode." },
  { "en": "Apa Itu Decade Frequency?", "id": "Kelipatan Sepuluh Frekuensi." },
  { "en": "Apa Itu Octave Frequency?", "id": "Kelipatan Dua Frekuensi." },
  { "en": "Apa Itu Dominant Pole?", "id": "Kutub Penentu Respon Sistem." },
  { "en": "Apa Itu Zero Dalam Sistem?", "id": "Akar Pembilang Fungsi Transfer." },
  { "en": "Apa Itu Pole Dalam Sistem?", "id": "Akar Penyebut Fungsi Transfer." },
  { "en": "Sistem Tidak Stabil Jika?", "id": "Pole Ada Di Sebelah Kanan." },
  { "en": "Sistem Stabil Jika?", "id": "Semua Pole Di Sebelah Kiri." },
  { "en": "Apa Itu Marginally Stable?", "id": "Pole Tepat Di Sumbu Imajiner." },
  { "en": "Apa Itu Routh Array?", "id": "Tabel Analisis Kestabilan Routh." },
  { "en": "Apa Itu Root Locus Plot?", "id": "Pergerakan Pole Saat Gain Berubah." },
  { "en": "Apa Itu Nyquist Stability Criterion?", "id": "Metode Kestabilan Plot Polar." },
  { "en": "Apa Itu Nichols Chart?", "id": "Grafik Gain Terhadap Fasa Loop." },
  { "en": "Apa Itu Lead Compensator?", "id": "Mempercepat Respon Transien Sistem." },
  { "en": "Apa Itu Lag Compensator?", "id": "Mengurangi Error Steady State." },
  { "en": "Apa Itu Lead-Lag Compensator?", "id": "Gabungan Kecepatan Dan Akurasi." },
  { "en": "Apa Itu Controller Tuning?", "id": "Menyetel Parameter PID Agar Stabil." },
  { "en": "Apa Itu Process Reaction Curve?", "id": "Respon Step Open Loop Sistem." },
  { "en": "Apa Itu Ultimate Gain Ziegler Nichols?", "id": "Gain Saat Sistem Mulai Osilasi." },
  { "en": "Apa Itu Ultimate Period?", "id": "Waktu Satu Gelombang Osilasi Kritis." },
  { "en": "Apa Itu Kelvin Connection?", "id": "Koneksi 4 Kabel Ukur Presisi." },
  { "en": "Apa Itu Guard Ring PCB?", "id": "Jalur Ground Keliling Sinyal Sensitif." },
  { "en": "Apa Fungsi Guard Ring?", "id": "Mencegah Arus Bocor Permukaan." },
  { "en": "Apa Itu Shielding Can?", "id": "Kaleng Logam Penutup Rangkaian RF." },
  { "en": "Apa Itu Triboelectric Effect?", "id": "Listrik Statis Akibat Gesekan." },
  { "en": "Apa Itu ESD Event?", "id": "Pelepasan Muatan Listrik Tiba Tiba." },
  { "en": "Apa Itu Human Body Model (HBM)?", "id": "Standar Uji ESD Tubuh Manusia." },
  { "en": "Apa Itu Machine Model (MM)?", "id": "Standar Uji ESD Mesin Logam." },
  { "en": "Apa Itu Charged Device Model (CDM)?", "id": "Standar Uji Komponen Bermuatan." },
  { "en": "Apa Itu Latent Defect ESD?", "id": "Kerusakan Tersembunyi Muncul Nanti." },
  { "en": "Apa Itu Catastrophic Failure ESD?", "id": "Kerusakan Mati Total Seketika." },
  { "en": "Apa Itu Ionizer Blower?", "id": "Kipas Penetral Muatan Udara." },
  { "en": "Apa Itu Wrist Strap Tester?", "id": "Alat Cek Gelang Anti Statis." },
  { "en": "Apa Itu Static Dissipative Mat?", "id": "Alas Meja Tahanan Menengah." },
  { "en": "Apa Itu Conductive Floor?", "id": "Lantai Pengalir Muatan Statis." },
  { "en": "Apa Itu Surface Resistance Ohm/Square?", "id": "Satuan Hambatan Permukaan Material." },
  { "en": "Apa Itu EMI Conducted Emission?", "id": "Noise Keluar Lewat Kabel Power." },
  { "en": "Apa Itu EMI Radiated Emission?", "id": "Noise Keluar Lewat Udara." },
  { "en": "Apa Itu EMI Susceptibility?", "id": "Ketahanan Alat Terhadap Noise Luar." },
  { "en": "Apa Itu TEM Cell?", "id": "Ruang Uji EMI Skala Kecil." },
  { "en": "Apa Itu LISN?", "id": "Line Impedance Stabilization Network." },
  { "en": "Fungsi LISN Adalah?", "id": "Standarisasi Impedansi Sumber Saat Uji." },
  { "en": "Apa Itu Quasi Peak Detector?", "id": "Detektor EMI Berbobot Pulsa." },
  { "en": "Apa Itu Average Detector?", "id": "Detektor Rata Rata Sinyal EMI." },
  { "en": "Apa Itu CISPR Standard?", "id": "Standar Internasional Gangguan Radio." },
  { "en": "Apa Itu FCC Part 15?", "id": "Aturan Interferensi Radio Amerika." },
  { "en": "Apa Itu CE EMC Directive?", "id": "Aturan Interferensi Radio Eropa." },
  { "en": "Apa Itu Ferrite Bead Impedance?", "id": "Impedansi Resistif Frekuensi Tinggi." },
  { "en": "Apa Itu Feedthrough Capacitor?", "id": "Kapasitor Tembus Dinding Shielding." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Induktor Kembar Redam Noise Bersama." },
  { "en": "Apa Itu Differential Mode Choke?", "id": "Induktor Tunggal Redam Noise Fasa." },
  { "en": "Apa Itu Snubber Circuit?", "id": "Peredam Lonjakan Tegangan Switching." },
  { "en": "Apa Itu Flyback Diode?", "id": "Dioda Pengaman Beban Induktif." },
  { "en": "Apa Itu Varistor MOV?", "id": "Resistor Variabel Pelindung Surja." },
  { "en": "Apa Itu Gas Discharge Tube (GDT)?", "id": "Tabung Gas Pelindung Petir." },
  { "en": "Apa Itu TVS Diode?", "id": "Dioda Pelindung Transien Cepat." },
  { "en": "Apa Itu Incident Energy Arc Flash?", "id": "Total Energi Panas Pada Jarak Kerja." },
  { "en": "Apa Itu Working Distance Arc Flash?", "id": "Jarak Wajah Pekerja Ke Sumber Api." },
  { "en": "Apa Itu Arc Flash PPE Category 1?", "id": "Perlindungan Minimal 4 Kalori." },
  { "en": "Apa Itu Arc Flash PPE Category 2?", "id": "Perlindungan Minimal 8 Kalori." },
  { "en": "Apa Itu Arc Flash PPE Category 3?", "id": "Perlindungan Minimal 25 Kalori." },
  { "en": "Apa Itu Arc Flash PPE Category 4?", "id": "Perlindungan Minimal 40 Kalori." },
  { "en": "Apa Itu Arc Suppression Coil?", "id": "Koil Pemadam Busur Gangguan Tanah." },
  { "en": "Apa Itu Light Detection Relay?", "id": "Relay Deteksi Cahaya Kilat Busur." },
  { "en": "Apa Itu Maintenance Mode Switch?", "id": "Sakelar Pengurang Waktu Trip Saat Kerja." },
  { "en": "Apa Fungsi Maintenance Mode Switch?", "id": "Menurunkan Energi Insiden Arc Flash." },
  { "en": "Apa Itu Bolted Fault Current?", "id": "Arus Hubung Singkat Sambungan Baut." },
  { "en": "Apa Itu Arcing Fault Current?", "id": "Arus Hubung Singkat Lewat Udara." },
  { "en": "Mana Lebih Besar Bolted Atau Arcing?", "id": "Bolted Fault Current Lebih Besar." },
  { "en": "Apa Itu Blast Pressure Wave?", "id": "Gelombang Tekanan Ledakan Busur." },
  { "en": "Apa Itu Shrapnel Hazard?", "id": "Bahaya Serpihan Logam Terlempar." },
  { "en": "Apa Itu High Impedance Busbar Protection?", "id": "Proteksi Busbar Stabil CT Jenuh." },
  { "en": "Apa Itu Low Impedance Busbar Protection?", "id": "Proteksi Busbar Algoritma Digital." },
  { "en": "Apa Itu Check Zone Busbar?", "id": "Zona Verifikasi Sebelum Trip Busbar." },
  { "en": "Apa Itu CT Supervision?", "id": "Deteksi Kabel CT Putus." },
  { "en": "Apa Itu Trip Circuit Supervision?", "id": "Pantau Kesiapan Jalur Trip Breaker." },
  { "en": "Apa Itu Breaker Failure Protection 50BF?", "id": "Trip Breaker Lain Jika Macet." },
  { "en": "Apa Itu Pole Discrepancy Relay?", "id": "Posisi Kutub Breaker Tidak Sama." },
  { "en": "Apa Itu Auto Reclose Dead Time?", "id": "Waktu Tunggu Sebelum Tutup Kembali." },
  { "en": "Apa Itu Reclaim Time Recloser?", "id": "Waktu Reset Setelah Reclose Sukses." },
  { "en": "Apa Itu Synchrocheck Relay 25?", "id": "Cek Fasa Tegangan Sebelum Paralel." },
  { "en": "Apa Itu Voltage Transformer Fuse Failure?", "id": "Deteksi Sekering PT Putus." },
  { "en": "Apa Itu Directional Earth Fault?", "id": "Proteksi Gangguan Tanah Berarah." },
  { "en": "Apa Itu Wattmetric Protection?", "id": "Proteksi Gangguan Tanah Sistem Resistan." },
  { "en": "Apa Itu Neutral Displacement Voltage?", "id": "Tegangan Netral Bergeser Saat Gangguan." },
  { "en": "Apa Itu Zero Sequence Voltage?", "id": "Tegangan Urutan Nol." },
  { "en": "Apa Itu Smart Transmitter?", "id": "Sensor Dengan Mikroprosesor Dan Komunikasi." },
  { "en": "Apa Itu Hart Protocol Modulation?", "id": "Frequency Shift Keying 1200 2200Hz." },
  { "en": "Apa Itu Damping Value Transmitter?", "id": "Peredam Fluktuasi Pembacaan Sinyal." },
  { "en": "Apa Itu Lower Range Limit (LRL)?", "id": "Batas Bawah Kemampuan Sensor." },
  { "en": "Apa Itu Upper Range Limit (URL)?", "id": "Batas Atas Kemampuan Sensor." },
  { "en": "Apa Itu Turndown Ratio?", "id": "Rasio Rentang Maksimal Dan Minimal." },
  { "en": "Apa Itu Sensor Drift?", "id": "Pergeseran Nilai Ukur Seiring Waktu." },
  { "en": "Apa Itu Wet Leg Level Measurement?", "id": "Pipa Referensi Isi Cairan Penuh." },
  { "en": "Apa Itu Dry Leg Level Measurement?", "id": "Pipa Referensi Isi Gas Kosong." },
  { "en": "Apa Itu Capillary Tube Diaphragm?", "id": "Pipa Kapiler Minyak Penghubung Sensor." },
  { "en": "Apa Itu Fill Fluid Kapiler?", "id": "Minyak Silikon Tahan Suhu." },
  { "en": "Apa Itu Mounting Position Effect?", "id": "Error Akibat Posisi Pasang Miring." },
  { "en": "Apa Itu Coriolis Flow Density?", "id": "Ukur Massa Jenis Cairan Langsung." },
  { "en": "Apa Itu Empty Pipe Detection?", "id": "Alarm Pipa Kosong Magmeter." },
  { "en": "Apa Itu Electrode Cleaning Circuit?", "id": "Pembersih Elektroda Magmeter Otomatis." },
  { "en": "Apa Itu Low Flow Cutoff?", "id": "Nolkan Sinyal Aliran Sangat Kecil." },
  { "en": "Apa Itu K-Factor Flowmeter?", "id": "Jumlah Pulsa Per Satuan Volume." },
  { "en": "Apa Itu Straight Run Requirement?", "id": "Jarak Pipa Lurus Sebelum Sensor." },
  { "en": "Apa Itu Flow Straightener?", "id": "Alat Perata Aliran Turbulensi." },
  { "en": "Apa Itu Vortex Shedding Bar?", "id": "Batang Pembuat Pusaran Vortex." },
  { "en": "Apa Itu Ultrasonic Transit Time?", "id": "Beda Waktu Suara Hulu Hilir." },
  { "en": "Apa Itu Ultrasonic Doppler Flow?", "id": "Pantulan Suara Partikel Bergerak." },
  { "en": "Apa Itu Thermal Mass Flow?", "id": "Ukur Aliran Berdasarkan Pendinginan Sensor." },
  { "en": "Apa Itu Rotameter Float?", "id": "Benda Apung Indikator Aliran." },
  { "en": "Apa Itu Orifice Plate Beta Ratio?", "id": "Rasio Diameter Lubang Dan Pipa." },
  { "en": "Apa Itu Vena Contracta?", "id": "Titik Aliran Tersempit Setelah Orifice." },
  { "en": "Apa Itu Pressure Recovery?", "id": "Kembalinya Tekanan Setelah Melewati Sensor." },
  { "en": "Apa Itu Cavitation Pada Valve?", "id": "Gelembung Uap Pecah Merusak Logam." },
  { "en": "Apa Itu Flashing Pada Valve?", "id": "Cairan Berubah Jadi Uap Permanen." },
  { "en": "Apa Itu Choked Flow?", "id": "Aliran Maksimal Tidak Bisa Naik." },
  { "en": "Apa Itu Valve Cv (Flow Coefficient)?", "id": "Kapasitas Aliran Air Katup." },
  { "en": "Apa Itu Linear Valve Characteristic?", "id": "Bukaan Sebanding Dengan Aliran." },
  { "en": "Apa Itu Equal Percentage Valve?", "id": "Kenaikan Aliran Persentase Sama." },
  { "en": "Apa Itu Quick Opening Valve?", "id": "Aliran Besar Di Bukaan Awal." },
  { "en": "Apa Itu Valve Positioner?", "id": "Alat Pengatur Posisi Batang Katup." },
  { "en": "Apa Itu I/P Converter?", "id": "Pengubah Arus Ke Tekanan Angin." },
  { "en": "Apa Itu Solenoid Valve Namur?", "id": "Standar Dudukan Katup Pneumatik." },
  { "en": "Apa Itu Limit Switch Box?", "id": "Kotak Indikator Posisi Katup." },
  { "en": "Apa Itu Air Filter Regulator?", "id": "Penyaring Dan Pengatur Tekanan Angin." },
  { "en": "Apa Itu Actuator Spring Return?", "id": "Menutup Otomatis Saat Angin Hilang." },
  { "en": "Apa Itu Actuator Double Acting?", "id": "Butuh Angin Untuk Buka Tutup." },
  { "en": "Apa Itu Fail Safe Open?", "id": "Katup Terbuka Saat Tenaga Hilang." },
  { "en": "Apa Itu Fail Safe Close?", "id": "Katup Tertutup Saat Tenaga Hilang." },
  { "en": "Apa Itu Partial Stroke Test?", "id": "Uji Gerak Katup Sedikit Saja." },
  { "en": "Apa Itu Emergency Shutdown Valve?", "id": "Katup Penutup Cepat Saat Bahaya." },
  { "en": "Apa Itu Fire Safe Valve?", "id": "Katup Tahan Bocor Saat Terbakar." },
  { "en": "Apa Itu Fugitive Emission?", "id": "Kebocoran Gas Dari Batang Katup." },
  { "en": "Apa Itu Gland Packing Valve?", "id": "Penyegel Batang Katup." },
  { "en": "Apa Itu Valve Bonnet?", "id": "Tutup Atas Badan Katup." },
  { "en": "Apa Itu Butterfly Valve Wafer?", "id": "Katup Tipis Diapit Flange." },
  { "en": "Apa Itu Butterfly Valve Lug?", "id": "Katup Dengan Lubang Baut Sendiri." },
  { "en": "Apa Itu Ball Valve Trunnion?", "id": "Bola Katup Ditopang Atas Bawah." },
  { "en": "Apa Itu Ball Valve Floating?", "id": "Bola Katup Mengambang Tekan Seal." },
  { "en": "Apa Itu Gate Valve Rising Stem?", "id": "Batang Naik Saat Katup Buka." },
  { "en": "Apa Itu Globe Valve Flow Path?", "id": "Aliran Belok Huruf Z." },
  { "en": "Apa Itu Check Valve Swing?", "id": "Piringan Ayun Penahan Arus Balik." },
  { "en": "Apa Itu Check Valve Lift?", "id": "Piringan Naik Turun Penahan Balik." },
  { "en": "Apa Itu Diaphragm Valve?", "id": "Katup Membran Untuk Cairan Kotor." },
  { "en": "Apa Itu Pinch Valve?", "id": "Katup Jepit Selang Karet." },
  { "en": "Apa Itu Knife Gate Valve?", "id": "Katup Pisau Pemotong Aliran Padat." },
  { "en": "Apa Itu Needle Valve?", "id": "Katup Jarum Pengatur Aliran Kecil." },
  { "en": "Apa Itu Relief Valve?", "id": "Katup Buang Tekanan Berlebih." },
  { "en": "Apa Itu Safety Valve?", "id": "Katup Pengaman Tekanan Buka Cepat." },
  { "en": "Apa Itu Bursting Disc?", "id": "Piringan Pecah Pengaman Tekanan Sekali Pakai." },
  { "en": "Apa Itu Steam Trap?", "id": "Pembuang Air Kondensat Uap." },
  { "en": "Apa Itu Strainer Y-Type?", "id": "Saringan Kotoran Bentuk Y." },
  { "en": "Apa Itu Sight Glass?", "id": "Kaca Intip Aliran Pipa." },
  { "en": "Apa Itu Expansion Joint?", "id": "Sambungan Fleksibel Pemuaian Pipa." },
  { "en": "Apa Itu Flange Rating ANSI 150?", "id": "Kelas Tekanan Flange Standar." },
  { "en": "Apa Itu Smart Street Light?", "id": "Lampu Jalan Otomatis Hemat Energi." },
  { "en": "Apa Itu LoRaWAN Gateway?", "id": "Gerbang Data Sensor Jarak Jauh." },
  { "en": "Apa Itu Smart Bin Sensor?", "id": "Sensor Deteksi Penuh Tempat Sampah." },
  { "en": "Apa Itu Smart Parking Sensor?", "id": "Deteksi Kehadiran Mobil Di Parkiran." },
  { "en": "Apa Itu ANPR Camera?", "id": "Kamera Baca Plat Nomor Otomatis." },
  { "en": "Apa Itu Adaptive Traffic Light?", "id": "Lampu Merah Sesuai Kepadatan Jalan." },
  { "en": "Apa Itu Smart Water Meter?", "id": "Meteran Air Digital Kirim Data." },
  { "en": "Apa Itu Leakage Detection System?", "id": "Sistem Deteksi Kebocoran Pipa Air." },
  { "en": "Apa Itu SCADA Water Treatment?", "id": "Kendali Pengolahan Air Terpusat." },
  { "en": "Apa Itu PLC Pump Station?", "id": "Kontrol Pompa Air Otomatis." },
  { "en": "Apa Itu VSD Pump Control?", "id": "Pompa Kecepatan Variabel Hemat Energi." },
  { "en": "Apa Itu Soft Starter Pump?", "id": "Mulai Pompa Halus Tanpa Kejut." },
  { "en": "Apa Itu Pressure Transmitter Output?", "id": "Sinyal Arus 4 Sampai 20mA." },
  { "en": "Apa Itu Level Transmitter Ultrasonic?", "id": "Ukur Tinggi Air Tanpa Sentuh." },
  { "en": "Apa Itu Electromagnetic Flow Meter?", "id": "Ukur Debit Air Pipa Penuh." },
  { "en": "Apa Itu Dissolved Oxygen Sensor?", "id": "Ukur Kadar Oksigen Terlarut Air." },
  { "en": "Apa Itu pH Sensor Calibration?", "id": "Kalibrasi Menggunakan Cairan Buffer." },
  { "en": "Apa Satuan Conductivity Sensor?", "id": "Siemens Per Centimeter." },
  { "en": "Apa Satuan Turbidity Sensor?", "id": "NTU Nephelometric Turbidity Unit." },
  { "en": "Apa Itu Chlorine Analyzer?", "id": "Ukur Kadar Klorin Sisa Air." },
  { "en": "Apa Itu Data Logger Water?", "id": "Perekam Kualitas Air Terus Menerus." },
  { "en": "Apa Itu Telemetry System?", "id": "Kirim Data Sensor Jarak Jauh." },
  { "en": "Apa Itu GPRS Modem Logger?", "id": "Kirim Data Lewat Sinyal Seluler." },
  { "en": "Apa Itu Solar Powered Logger?", "id": "Perekam Data Tenaga Surya Mandiri." },
  { "en": "Apa Itu Battery Backup Logger?", "id": "Cadangan Daya Saat Matahari Hilang." },
  { "en": "Apa Itu IP68 Enclosure?", "id": "Tahan Rendaman Air Terus Menerus." },
  { "en": "Apa Itu Submersible Pump Motor?", "id": "Motor Pompa Celup Tahan Air." },
  { "en": "Apa Itu Mechanical Seal Pump?", "id": "Penyegel Poros Pompa Anti Bocor." },
  { "en": "Apa Itu Cavitation Pump?", "id": "Gelembung Udara Rusak Sudu Pompa." },
  { "en": "Apa Itu NPSH Required?", "id": "Tekanan Hisap Minimal Agar Aman." },
  { "en": "Apa Itu Pump Efficiency Curve?", "id": "Grafik Efisiensi Terhadap Debit Air." },
  { "en": "Apa Itu System Head Curve?", "id": "Grafik Hambatan Pipa Terhadap Aliran." },
  { "en": "Apa Itu Operating Point Pump?", "id": "Titik Temu Kurva Pompa Sistem." },
  { "en": "Apa Itu Affinity Laws Pump?", "id": "Hukum Hubungan Kecepatan Dan Daya." },
  { "en": "Apa Itu Parallel Pump Operation?", "id": "Menambah Debit Air Sistem Sama." },
  { "en": "Apa Itu Series Pump Operation?", "id": "Menambah Tekanan Air Sistem Sama." },
  { "en": "Apa Itu Jockey Pump?", "id": "Pompa Penjaga Tekanan Pipa Hydrant." },
  { "en": "Apa Itu Fire Pump Controller?", "id": "Panel Kontrol Pompa Pemadam Kebakaran." },
  { "en": "Apa Itu Diesel Fire Pump?", "id": "Pompa Pemadam Mesin Diesel Cadangan." },
  { "en": "Apa Itu Pressure Switch Setting?", "id": "Atur Tekanan Start Stop Pompa." },
  { "en": "Apa Itu Expansion Tank?", "id": "Meredam Lonjakan Tekanan Air Panas." },
  { "en": "Apa Itu Pressure Reducing Valve?", "id": "Menurunkan Tekanan Air Pipa Utama." },
  { "en": "Apa Itu Pressure Relief Valve?", "id": "Membuang Tekanan Berlebih Ke Saluran." },
  { "en": "Apa Itu Air Release Valve?", "id": "Membuang Udara Jebakan Dalam Pipa." },
  { "en": "Apa Itu Foot Valve Strainer?", "id": "Klep Dan Saringan Ujung Hisap." },
  { "en": "Apa Itu Gate Valve?", "id": "Katup Buka Tutup Penuh." },
  { "en": "Apa Itu Butterfly Valve?", "id": "Katup Pengatur Aliran Ringan Tipis." },
  { "en": "Apa Itu Check Valve?", "id": "Mencegah Aliran Balik Air." },
  { "en": "Apa Itu Y-Strainer?", "id": "Saringan Kotoran Bentuk Huruf Y." },
  { "en": "Apa Itu Flange Connection?", "id": "Standar Sambungan Baut Pipa." },
  { "en": "Apa Itu ANSI Class 150?", "id": "Kelas Tekanan Flange Standar Amerika." },
  { "en": "Apa Itu PN16 Flange Rating?", "id": "Tekanan Nominal 16 Bar Eropa." },
  { "en": "Apa Itu HDPE Pipe?", "id": "Pipa Plastik Polietilen Padat." },
  { "en": "Apa Itu PVC Pipe?", "id": "Pipa Plastik Polivinil Klorida Umum." },
  { "en": "Apa Itu Galvanized Steel Pipe?", "id": "Pipa Besi Lapis Seng Karat." },
  { "en": "Apa Itu Stainless Steel Pipe?", "id": "Pipa Baja Tahan Karat Higienis." },
  { "en": "Apa Itu Pipe Friction Loss?", "id": "Rugi Tekanan Akibat Gesekan Dinding." },
  { "en": "Apa Itu Reynolds Number?", "id": "Angka Penentu Jenis Aliran Cairan." },
  { "en": "Apa Itu Laminar Flow?", "id": "Aliran Halus Teratur Lapis Lapis." },
  { "en": "Apa Itu Turbulent Flow?", "id": "Aliran Acak Berpusar Cepat." },
  { "en": "Apa Itu Water Hammer Effect?", "id": "Pukulan Air Akibat Tutup Cepat." },
  { "en": "Apa Itu Surge Vessel?", "id": "Tangki Peredam Pukulan Air Besar." },
  { "en": "Apa Itu Inverter Efficiency Curve?", "id": "Grafik Efisiensi Terhadap Beban Daya." },
  { "en": "Apa Itu Maximum Efficiency Point?", "id": "Titik Efisiensi Tertinggi Inverter." },
  { "en": "Apa Itu Euro Efficiency Rating?", "id": "Bobot Efisiensi Kondisi Cuaca Eropa." },
  { "en": "Apa Itu CEC Efficiency Rating?", "id": "Bobot Efisiensi Standar California." },
  { "en": "Apa Itu Standby Power Consumption?", "id": "Daya Terpakai Saat Inverter Diam." },
  { "en": "Apa Itu Night Time Consumption?", "id": "Daya Diambil Inverter Malam Hari." },
  { "en": "Apa Itu MPPT Voltage Range?", "id": "Rentang Tegangan Kerja Maksimum Power." },
  { "en": "Apa Itu Start Up Voltage?", "id": "Tegangan Minimal Inverter Mulai Operasi." },
  { "en": "Apa Itu Max DC Input?", "id": "Batas Tegangan Masukan Panel Surya." },
  { "en": "Apa Itu Max Input Current?", "id": "Batas Arus Masukan String Panel." },
  { "en": "Apa Itu Number Of Trackers?", "id": "Jumlah Jalur Pelacak Daya Terpisah." },
  { "en": "Apa Itu String Per MPPT?", "id": "Jumlah Paralel String Satu Tracker." },
  { "en": "Apa Itu DC Switch Disconnector?", "id": "Sakelar Pemutus Arus DC Manual." },
  { "en": "Apa Itu AC Output Current?", "id": "Arus Keluaran Ke Jala Jala." },
  { "en": "Apa Itu Power Factor Output?", "id": "Faktor Daya Keluaran Inverter." },
  { "en": "Apa Itu THD Current Output?", "id": "Total Distorsi Harmonisa Arus Keluaran." },
  { "en": "Apa Itu Grid Connection Standard?", "id": "Aturan Sambungan Ke Jaringan Listrik." },
  { "en": "Apa Itu Anti Islanding Protection?", "id": "Proteksi Mati Saat Grid Padam." },
  { "en": "Apa Itu DC Injection Monitoring?", "id": "Pantau Komponen DC Arus Output." },
  { "en": "Apa Itu Ground Fault Monitoring?", "id": "Pantau Kebocoran Arus Ke Tanah." },
  { "en": "Apa Itu Residual Current Monitoring?", "id": "Pantau Arus Sisa Tidak Seimbang." },
  { "en": "Apa Itu Insulation Resistance Check?", "id": "Cek Tahanan Isolasi Sebelum Start." },
  { "en": "Apa Itu Over Voltage Protection?", "id": "Proteksi Tegangan Lebih Sisi DC/AC." },
  { "en": "Apa Itu Under Voltage Protection?", "id": "Proteksi Tegangan Kurang Sisi Grid." },
  { "en": "Apa Itu Over Frequency Protection?", "id": "Proteksi Frekuensi Tinggi Sisi Grid." },
  { "en": "Apa Itu Under Frequency Protection?", "id": "Proteksi Frekuensi Rendah Sisi Grid." },
  { "en": "Apa Itu Active Cooling Fan?", "id": "Pendingin Kipas Aktif Suhu Tinggi." },
  { "en": "Apa Itu Passive Cooling Heatsink?", "id": "Pendingin Sirip Alami Tanpa Kipas." },
  { "en": "Apa Itu IP65 Inverter Rating?", "id": "Tahan Debu Dan Semprotan Air." },
  { "en": "Apa Itu Noise Emission Level?", "id": "Tingkat Kebisingan Suara Inverter." },
  { "en": "Apa Itu Warranty Period Standard?", "id": "Garansi Standar Pabrik Inverter." },
  { "en": "Apa Itu Monitoring Interface Type?", "id": "Jenis Koneksi Data Inverter." },
  { "en": "Apa Itu WiFi Monitoring Stick?", "id": "Modul Data Nirkabel Ke Router." },
  { "en": "Apa Itu RS485 Modbus Interface?", "id": "Koneksi Kabel Data Ke Logger." },
  { "en": "Apa Itu Ethernet LAN Port?", "id": "Koneksi Kabel Jaringan Ke Router." },
  { "en": "Apa Itu 4G GPRS Dongle?", "id": "Koneksi Data Seluler Ke Cloud." },
  { "en": "Apa Itu Cloud Monitoring Portal?", "id": "Website Pantau Data Jarak Jauh." },
  { "en": "Apa Itu Mobile App Monitoring?", "id": "Aplikasi HP Pantau Data Inverter." },
  { "en": "Apa Itu Traction Sheave Lift?", "id": "Katrol Penggerak Utama Kabel Lift." },
  { "en": "Apa Fungsi Counterweight Lift?", "id": "Menyeimbangkan Berat Kabin Motor." },
  { "en": "Berapa Berat Counterweight Ideal?", "id": "Berat Kabin Tambah Setengah Beban." },
  { "en": "Apa Itu Overspeed Governor Lift?", "id": "Pendeteksi Kecepatan Jatuh Berlebih." },
  { "en": "Apa Itu Safety Gear Lift?", "id": "Rem Mekanis Cengkeram Rel." },
  { "en": "Apa Itu ARD (Automatic Rescue Device)?", "id": "Baterai Darurat Antar Lantai Terdekat." },
  { "en": "Apa Itu Regenerative Drive Lift?", "id": "Menghasilkan Listrik Saat Turun Penuh." },
  { "en": "Apa Itu Buffer Lift?", "id": "Peredam Benturan Di Dasar Lorong." },
  { "en": "Apa Itu Leveling Accuracy?", "id": "Akurasi Posisi Lantai Berhenti." },
  { "en": "Apa Itu Door Operator?", "id": "Motor Penggerak Pintu Kabin." },
  { "en": "Apa Itu Light Curtain Pintu?", "id": "Sensor Cahaya Anti Jepit Pintu." },
  { "en": "Apa Itu Load Weighing Device?", "id": "Sensor Berat Mencegah Overload." },
  { "en": "Apa Itu Traveling Cable?", "id": "Kabel Fleksibel Ke Kabin Bergerak." },
  { "en": "Apa Itu Machine Room Less (MRL)?", "id": "Lift Tanpa Ruang Mesin Atas." },
  { "en": "Apa Itu Escalator Comb Plate?", "id": "Plat Gigi Sisir Pijakan." },
  { "en": "Apa Itu Escalator Handrail Drive?", "id": "Motor Penggerak Pegangan Tangan." },
  { "en": "Apa Itu Step Chain Eskalator?", "id": "Rantai Penarik Anak Tangga." },
  { "en": "Apa Itu Skirt Brush Eskalator?", "id": "Sikat Pencegah Kaki Terjepit Samping." },
  { "en": "Apa Itu Emergency Stop Button?", "id": "Tombol Merah Hentikan Mesin." },
  { "en": "Apa Itu Robot DOF?", "id": "Degrees Of Freedom Derajat Kebebasan." },
  { "en": "Robot 6 Axis Memiliki?", "id": "Enam Sendi Gerak Putar." },
  { "en": "Apa Itu End Effector?", "id": "Alat Kerja Di Ujung Robot." },
  { "en": "Apa Itu Robot Gripper?", "id": "Tangan Penjepit Benda Kerja." },
  { "en": "Apa Itu Teach Pendant?", "id": "Remote Kontrol Pemrograman Robot." },
  { "en": "Apa Itu Forward Kinematics?", "id": "Hitung Posisi Dari Sudut Sendi." },
  { "en": "Apa Itu Inverse Kinematics?", "id": "Hitung Sudut Sendi Dari Posisi." },
  { "en": "Apa Itu Robot Payload?", "id": "Beban Maksimal Yang Bisa Diangkat." },
  { "en": "Apa Itu Robot Repeatability?", "id": "Akurasi Kembali Ke Titik Sama." },
  { "en": "Apa Itu Cobot (Collaborative Robot)?", "id": "Robot Aman Bekerja Dengan Manusia." },
  { "en": "Apa Itu SCARA Robot?", "id": "Robot Lengan Horizontal Cepat." },
  { "en": "Apa Itu Delta Robot?", "id": "Robot Laba Laba Pick Place." },
  { "en": "Apa Itu Cartesian Robot?", "id": "Robot Gerak Linier XYZ." },
  { "en": "Apa Itu Machine Vision?", "id": "Inspeksi Visual Dengan Kamera Komputer." },
  { "en": "Apa Itu CCD Sensor?", "id": "Sensor Gambar Kualitas Tinggi." },
  { "en": "Apa Itu CMOS Sensor?", "id": "Sensor Gambar Cepat Hemat Daya." },
  { "en": "Apa Itu Global Shutter?", "id": "Tangkap Seluruh Gambar Bersamaan." },
  { "en": "Apa Itu Rolling Shutter?", "id": "Tangkap Gambar Baris Per Baris." },
  { "en": "Global Shutter Bagus Untuk?", "id": "Objek Bergerak Cepat." },
  { "en": "Apa Itu Frame Rate (FPS)?", "id": "Jumlah Gambar Per Detik." },
  { "en": "Apa Itu Exposure Time?", "id": "Lama Rana Kamera Terbuka." },
  { "en": "Apa Itu Gain Kamera?", "id": "Penguatan Sinyal Cahaya Digital." },
  { "en": "Apa Itu Region Of Interest (ROI)?", "id": "Area Khusus Yang Diproses Kamera." },
  { "en": "Apa Itu Blob Detection?", "id": "Deteksi Kumpulan Piksel Warna Sama." },
  { "en": "Apa Itu Edge Detection?", "id": "Deteksi Garis Tepi Objek." },
  { "en": "Apa Itu OCR (Optical Character Recognition)?", "id": "Membaca Tulisan Huruf Angka." },
  { "en": "Apa Itu Barcode Reader?", "id": "Membaca Kode Garis 1D." },
  { "en": "Apa Itu QR Code Reader?", "id": "Membaca Kode Matriks 2D." },
  { "en": "Apa Itu Telecentric Lens?", "id": "Lensa Tanpa Efek Perspektif Jarak." },
  { "en": "Apa Itu Ring Light Illuminator?", "id": "Lampu Cincin Cahaya Rata." },
  { "en": "Apa Itu Backlight Vision?", "id": "Cahaya Belakang Untuk Siluet." },
  { "en": "Apa Itu Structured Light?", "id": "Proyeksi Pola Garis Ukur 3D." },
  { "en": "Apa Itu LiDAR (Light Detection Ranging)?", "id": "Radar Laser Pemetaan Jarak." },
  { "en": "Apa Itu Time Of Flight (ToF)?", "id": "Ukur Jarak Waktu Pantul Cahaya." },
  { "en": "Apa Itu Point Cloud?", "id": "Kumpulan Titik Data 3 Dimensi." },
  { "en": "Apa Itu SLAM (Simultaneous Localization Mapping)?", "id": "Robot Memetakan Sambil Bergerak." },
  { "en": "Apa Itu IMU (Inertial Measurement Unit)?", "id": "Sensor Gabungan Gyroscope Accelerometer." },
  { "en": "Apa Itu Kalman Filter?", "id": "Algoritma Estimasi Posisi Akurat." },
  { "en": "Apa Itu PWM Servo Motor?", "id": "Sinyal Lebar Pulsa 1ms-2ms." },
  { "en": "Frekuensi Standar Servo RC?", "id": "50 Hertz." },
  { "en": "Apa Itu Deadband Servo?", "id": "Toleransi Posisi Tanpa Gerak." },
  { "en": "Apa Itu Stall Torque Servo?", "id": "Kekuatan Tahan Maksimal Servo." },
  { "en": "Apa Itu Optical Encoder Disk?", "id": "Piringan Berlubang Sensor Putaran." },
  { "en": "Apa Itu Gray Code Disk?", "id": "Kode Biner Satu Bit Berubah." },
  { "en": "Apa Itu Quadrature Output A B?", "id": "Sinyal Beda Fasa 90 Derajat." },
  { "en": "Apa Itu Index Pulse Z?", "id": "Sinyal Satu Kali Per Putaran." },
  { "en": "Apa Itu Fiber Optic Gyroscope (FOG)?", "id": "Gyro Presisi Berbasis Cahaya Laser." },
  { "en": "Apa Itu Ring Laser Gyroscope?", "id": "Gyro Laser Pesawat Terbang." },
  { "en": "Apa Itu Sagnac Effect?", "id": "Pergeseran Fasa Cahaya Putaran." },
  { "en": "Apa Itu MEMS Accelerometer?", "id": "Sensor Getaran Chip Mikro." },
  { "en": "Apa Itu Piezoelectric Buzzer?", "id": "Penghasil Suara Keramik Tipis." },
  { "en": "Apa Itu Electret Microphone?", "id": "Mikrofon Kapasitor Butuh Tegangan." },
  { "en": "Apa Itu Speaker Voice Coil?", "id": "Kumparan Kawat Penggerak Membran." },
  { "en": "Apa Itu Impedansi Speaker 8 Ohm?", "id": "Hambatan Listrik Coil Speaker." },
  { "en": "Apa Itu Crossover Network?", "id": "Pemisah Frekuensi Suara Speaker." },
  { "en": "Apa Itu Tweeter Speaker?", "id": "Speaker Khusus Nada Tinggi." },
  { "en": "Apa Itu Woofer Speaker?", "id": "Speaker Khusus Nada Rendah." },
  { "en": "Apa Itu Subwoofer?", "id": "Speaker Nada Bass Sangat Rendah." },
  { "en": "Apa Itu Bass Reflex Port?", "id": "Lubang Angin Box Speaker." },
  { "en": "Apa Itu Acoustic Suspension?", "id": "Box Speaker Tertutup Rapat." },
  { "en": "Apa Itu Thiele Small Parameters?", "id": "Parameter Fisik Driver Speaker." },
  { "en": "Apa Itu Sensitivity dB/W/m?", "id": "Keras Suara 1 Watt 1 Meter." },
  { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Ukuran Cacat Sinyal Audio." },
  { "en": "Apa Itu Signal To Noise Ratio (SNR)?", "id": "Perbandingan Suara Asli Dan Desis." },
  { "en": "Apa Itu Dynamic Range Audio?", "id": "Jarak Suara Terpelan Dan Terkeras." },
  { "en": "Apa Itu Phantom Power 48V?", "id": "Suplai Daya Mikrofon Kondensor." },
  { "en": "Apa Itu Balanced Audio Cable?", "id": "Kabel Tiga Kawat Anti Noise." },
  { "en": "Konektor XLR Digunakan Untuk?", "id": "Audio Profesional Balanced." },
  { "en": "Konektor RCA Digunakan Untuk?", "id": "Audio Rumahan Unbalanced." },
  { "en": "Apa Itu Ground Loop Hum?", "id": "Suara Dengung 50Hz Audio." },
  { "en": "Apa Itu DI Box (Direct Injection)?", "id": "Ubah Impedansi Gitar Ke Mixer." },
  { "en": "Apa Itu Gain Staging?", "id": "Mengatur Level Sinyal Tiap Alat." },
  { "en": "Apa Itu Clipping Audio?", "id": "Sinyal Terpotong Karena Overload." },
  { "en": "Apa Itu Headroom Audio?", "id": "Ruang Sinyal Sebelum Clipping." },
  { "en": "Apa Itu Sample Rate 44.1kHz?", "id": "Standar Kualitas CD Audio." },
  { "en": "Apa Itu Bit Depth 16-bit?", "id": "Resolusi Dinamika CD Audio." },
  { "en": "Apa Itu Bit Depth 24-bit?", "id": "Resolusi Audio Studio Rekaman." },
  { "en": "Apa Itu Nyquist Frequency Audio?", "id": "22.05kHz Untuk CD Audio." },
  { "en": "Apa Itu Cortex-M0 Processor?", "id": "Prosesor ARM Hemat Daya Murah." },
  { "en": "Apa Itu Cortex-M4 Processor?", "id": "Prosesor ARM Dengan Unit DSP." },
  { "en": "Apa Itu Cortex-M7 Processor?", "id": "Prosesor ARM Kinerja Tinggi." },
  { "en": "Apa Itu NVIC Interrupt Controller?", "id": "Pengelola Interupsi Prioritas ARM." },
  { "en": "Apa Itu SysTick Timer?", "id": "Timer Sistem Detak OS." },
  { "en": "Apa Itu Memory Protection Unit?", "id": "Pelindung Akses Memori Ilegal." },
  { "en": "Apa Itu Floating Point Unit?", "id": "Unit Hitung Bilangan Koma Hardware." },
  { "en": "Apa Itu AHB (Advanced High-performance Bus)?", "id": "Bus Data Kecepatan Tinggi Chip." },
  { "en": "Apa Itu APB (Advanced Peripheral Bus)?", "id": "Bus Data Periferal Hemat Daya." },
  { "en": "Apa Itu DMA Controller?", "id": "Transfer Memori Tanpa CPU." },
  { "en": "Apa Itu I2S (Inter-IC Sound)?", "id": "Protokol Data Audio Digital Serial." },
  { "en": "Apa Itu PCM Audio Data?", "id": "Modulasi Kode Pulsa Audio Mentah." },
  { "en": "Apa Itu PDM Microphone Interface?", "id": "Modulasi Kerapatan Pulsa Mikrofon Digital." },
  { "en": "Apa Itu CAN-FD Protocol?", "id": "CAN Bus Dengan Data Cepat." },
  { "en": "Apa Itu LIN Bus Master?", "id": "Pengendali Jaringan Mobil Sederhana." },
  { "en": "Apa Itu FlexRay Bus?", "id": "Jaringan Mobil Real Time Cepat." },
  { "en": "Apa Itu MOST Bus?", "id": "Jaringan Multimedia Serat Optik Mobil." },
  { "en": "Apa Itu Automotive Ethernet?", "id": "Ethernet Khusus Kabel Tunggal Mobil." },
  { "en": "Apa Itu OBD-II Port?", "id": "Konektor Diagnostik Mobil Standar." },
  { "en": "Apa Itu ECU (Electronic Control Unit)?", "id": "Komputer Pengendali Sistem Mobil." },
  { "en": "Apa Itu BCM (Body Control Module)?", "id": "Pengendali Lampu Pintu Jendela Mobil." },
  { "en": "Apa Itu TCM (Transmission Control Module)?", "id": "Pengendali Transmisi Gigi Otomatis." },
  { "en": "Apa Itu ABS Control Module?", "id": "Pengendali Rem Anti Terkunci." },
  { "en": "Apa Itu Airbag Control Module?", "id": "Pengendali Ledakan Kantong Udara." },
  { "en": "Apa Itu Tire Pressure Sensor (TPMS)?", "id": "Sensor Tekanan Angin Ban Nirkabel." },
  { "en": "Apa Itu Keyless Entry System?", "id": "Masuk Mobil Tanpa Kunci Fisik." },
  { "en": "Apa Itu Immobilizer System?", "id": "Pencegah Mesin Hidup Tanpa Chip." },
  { "en": "Apa Itu Alternator Smart Charging?", "id": "Pengisian Aki Variabel Hemat BBM." },
  { "en": "Apa Itu Start Stop System?", "id": "Mesin Mati Saat Mobil Berhenti." },
  { "en": "Apa Itu Hybrid Powertrain?", "id": "Gabungan Mesin Bensin Dan Listrik." },
  { "en": "Apa Itu Mild Hybrid System?", "id": "Motor Listrik Bantu Mesin Bensin." },
  { "en": "Apa Itu Plug-in Hybrid (PHEV)?", "id": "Bisa Cas Listrik Dan Bensin." },
  { "en": "Apa Itu BEV (Battery Electric Vehicle)?", "id": "Kendaraan Listrik Murni Baterai." },
  { "en": "Apa Itu FCEV (Fuel Cell Vehicle)?", "id": "Kendaraan Listrik Hidrogen." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Pengereman Hasilkan Listrik Masuk Baterai." },
  { "en": "Apa Itu Traction Inverter?", "id": "Pengubah DC Baterai Ke AC Motor." },
  { "en": "Apa Itu DC-DC Converter EV?", "id": "Turunkan Tegangan Tinggi Ke 12V." },
  { "en": "Apa Itu Battery Thermal Management?", "id": "Pendingin Pemanas Baterai Cairan." },
  { "en": "Apa Itu High Voltage Interlock?", "id": "Loop Keamanan Kabel Tegangan Tinggi." },
  { "en": "Apa Itu Service Disconnect Switch?", "id": "Pemutus Manual Baterai Saat Servis." },
  { "en": "Apa Itu Pre-charge Circuit?", "id": "Resistor Pengisi Kapasitor Inverter Awal." },
  { "en": "Apa Itu Contactor HV Battery?", "id": "Relay Utama Pemutus Daya Baterai." },
  { "en": "Apa Itu Pyro Fuse EV?", "id": "Sekering Ledak Putus Cepat Darurat." },
  { "en": "Apa Itu Insulation Monitoring Device?", "id": "Deteksi Kebocoran Arus Ke Sasis." },
  { "en": "Apa Itu Resolver Motor Sensor?", "id": "Sensor Posisi Rotor Tahan Panas." },
  { "en": "Apa Itu EMI Filter EV?", "id": "Penyaring Gangguan Frekuensi Tinggi Mobil." },
  { "en": "Apa Itu Shielded HV Cable?", "id": "Kabel Oranye Dengan Anyaman Pelindung." },
  { "en": "Apa Itu Busbar Battery Pack?", "id": "Plat Tembaga Penghubung Sel Baterai." },
  { "en": "Apa Itu Cell Monitor Circuit?", "id": "Chip Pemantau Tegangan Suhu Sel." },
  { "en": "Apa Itu Cell Balancing Circuit?", "id": "Penyeimbang Muatan Antar Sel Baterai." },
  { "en": "Apa Itu State Of Health (SOH)?", "id": "Persentase Sisa Umur Pakai Baterai." },
  { "en": "Apa Itu State Of Charge (SOC)?", "id": "Persentase Sisa Daya Baterai." },
  { "en": "Apa Itu State Of Power (SOP)?", "id": "Kemampuan Daya Maksimal Saat Ini." },
  { "en": "Apa Itu Charging Profile CC-CV?", "id": "Arus Konstan Lalu Tegangan Konstan." },
  { "en": "Apa Itu Trickle Charging?", "id": "Pengisian Arus Kecil Saat Penuh." },
  { "en": "Apa Itu Fast Charging DC?", "id": "Pengisian Cepat Arus Searah Langsung." },
  { "en": "Apa Itu AC Charging (Type 2)?", "id": "Pengisian Lambat Menggunakan Onboard Charger." },
  { "en": "Apa Itu Pilot Signal Charging?", "id": "Komunikasi Kontrol Antara Mobil Charger." },
  { "en": "Apa Itu Proximity Signal Charging?", "id": "Deteksi Kabel Tercolok Sempurna." },
  { "en": "Apa Itu Vehicle To Load (V2L)?", "id": "Mobil Menjadi Sumber Listrik 220V." },
  { "en": "Apa Itu Vehicle To Grid (V2G)?", "id": "Mobil Mengirim Listrik Ke PLN." },
  { "en": "Apa Itu Wireless Charging EV?", "id": "Pengisian Induksi Tanpa Kabel Fisik." },
  { "en": "Apa Itu Battery Swapping?", "id": "Ganti Baterai Kosong Dengan Penuh." },
  { "en": "Apa Itu Solid State Battery?", "id": "Baterai Elektrolit Padat Lebih Aman." },
  { "en": "Apa Itu Sodium Ion Battery?", "id": "Baterai Bahan Garam Murah." },
  { "en": "Apa Itu Lithium Iron Phosphate (LFP)?", "id": "Baterai Awet Tahan Panas Aman." },
  { "en": "Apa Itu Nickel Manganese Cobalt (NMC)?", "id": "Baterai Padat Energi Jarak Jauh." },
  { "en": "Apa Itu Lithium Titanate (LTO)?", "id": "Baterai Cas Sangat Cepat Awet." },
  { "en": "Apa Itu Cylindrical Cell 18650?", "id": "Sel Baterai Tabung Diameter 18mm." },
  { "en": "Apa Itu Cylindrical Cell 21700?", "id": "Sel Baterai Tabung Diameter 21mm." },
  { "en": "Apa Itu Cylindrical Cell 4680?", "id": "Sel Baterai Besar Tesla Tabung." },
  { "en": "Apa Itu Prismatic Cell?", "id": "Sel Baterai Kotak Keras Aluminium." },
  { "en": "Apa Itu Pouch Cell?", "id": "Sel Baterai Kantung Plastik Lunak." },
  { "en": "Apa Itu Battery Module?", "id": "Kumpulan Sel Dalam Satu Kotak." },
  { "en": "Apa Itu Battery Pack?", "id": "Kumpulan Modul Jadi Satu Sistem." },
  { "en": "Apa Itu Cooling Plate Battery?", "id": "Plat Pendingin Cairan Bawah Modul." },
  { "en": "Apa Itu Thermal Runaway Propagation?", "id": "Api Menjalar Antar Sel Baterai." },
  { "en": "Apa Itu Fire Barrier Battery?", "id": "Sekat Tahan Api Antar Modul." },
  { "en": "Apa Itu Venting Valve Battery?", "id": "Katup Buang Gas Tekanan Tinggi." },
  { "en": "Apa Itu Gas Sensor Battery?", "id": "Deteksi Kebocoran Elektrolit Uap." },
  { "en": "Apa Itu Second Life Battery?", "id": "Baterai Bekas Mobil Untuk Rumah." },
  { "en": "Apa Itu Battery Recycling?", "id": "Daur Ulang Logam Berharga Baterai." },
  { "en": "Apa Itu BMS Slave Unit?", "id": "Modul Monitoring Per Modul Baterai." },
  { "en": "Apa Itu BMS Master Unit?", "id": "Otak Utama Pengendali Seluruh Baterai." },
  { "en": "Apa Itu CAN Bus Isolation?", "id": "Pemisah Sinyal Data Tegangan Tinggi." },
  { "en": "Apa Itu High Voltage Safety Training?", "id": "Pelatihan Keamanan Teknisi Mobil Listrik." },
  { "en": "Apa Itu Class 0 Voltage Gloves?", "id": "Sarung Tangan Tahan 1000 Volt." },
  { "en": "Apa Itu Rescue Hook?", "id": "Tongkat Penyelamat Korban Setrum." },
  { "en": "Apa Itu Lock Out Tag Out (LOTO)?", "id": "Prosedur Kunci Keamanan Servis." },
  { "en": "Apa Itu Warning Sign HV?", "id": "Stiker Kuning Awas Tegangan Tinggi." },
  { "en": "Apa Itu Discharge Resistor?", "id": "Pembuang Sisa Muatan Kapasitor Inverter." },
  { "en": "Apa Itu Insulation Resistance Test?", "id": "Uji Kebocoran Kabel Megger." },
  { "en": "Apa Itu Equipotential Bonding Test?", "id": "Uji Koneksi Grounding Seluruh Sasis." },
  { "en": "Apa Itu IP67 Protection?", "id": "Tahan Debu Dan Rendaman Air." },
  { "en": "Apa Itu IP69K Protection?", "id": "Tahan Semprotan Air Panas Tekanan." },
  { "en": "Apa Itu Automotive Grade Component?", "id": "Komponen Elektronik Tahan Suhu Ekstrim." },
  { "en": "Apa Itu AEC-Q100 Standard?", "id": "Standar Uji Reliabilitas Chip Otomotif." },
  { "en": "Apa Itu AEC-Q200 Standard?", "id": "Standar Uji Reliabilitas Komponen Pasif." },
  { "en": "Apa Itu ISO 26262 Standard?", "id": "Standar Keamanan Fungsional Kendaraan." },
  { "en": "Apa Itu ASIL (Automotive Safety Integrity Level)?", "id": "Tingkat Resiko Keamanan Sistem Mobil." },
  { "en": "Apa Itu Sphere Gap Measurement?", "id": "Ukur Tegangan Tinggi Celah Bola." },
  { "en": "Apa Itu Rod Gap Arrester?", "id": "Celah Batang Pelindung Petir Sederhana." },
  { "en": "Apa Itu Impulse Voltage Waveform?", "id": "Bentuk Gelombang Kejut Petir Standar." },
  { "en": "Apa Itu Wavefront Time T1?", "id": "Waktu Naik Gelombang Impuls Petir." },
  { "en": "Apa Itu Wavetail Time T2?", "id": "Waktu Turun Gelombang Impuls Petir." },
  { "en": "Standar Gelombang Petir IEC?", "id": "1,2 Garis Miring 50 Mikrodetik." },
  { "en": "Standar Gelombang Switching IEC?", "id": "250 Garis Miring 2500 Mikrodetik." },
  { "en": "Apa Itu BIL Trafo 150kV?", "id": "Basic Impulse Insulation Level 650kV." },
  { "en": "Apa Itu Creepage Distance Isolator?", "id": "Jarak Rambat Arus Permukaan Isolator." },
  { "en": "Apa Itu Flashover Voltage?", "id": "Tegangan Loncat Api Lewat Udara." },
  { "en": "Apa Itu Puncture Voltage?", "id": "Tegangan Tembus Menembus Bahan Isolator." },
  { "en": "Apa Itu Corona Ring Grading?", "id": "Cincin Perata Medan Listrik Ujung." },
  { "en": "Apa Itu Partial Discharge Inception?", "id": "Tegangan Awal Munculnya Peluhatan Parsial." },
  { "en": "Apa Itu Tan Delta Tip Up?", "id": "Kenaikan Tan Delta Saat Tegangan Naik." },
  { "en": "Apa Itu VLF Withstand Test?", "id": "Uji Kabel Frekuensi Sangat Rendah." },
  { "en": "Apa Itu Resonant Test Set?", "id": "Alat Uji Tegangan Tinggi Resonansi." },
  { "en": "Apa Itu Marx Generator Stage?", "id": "Tahapan Kapasitor Pembangkit Impuls." },
  { "en": "Apa Itu Cockcroft Walton Multiplier?", "id": "Rangkaian Pengganda Tegangan DC Bertingkat." },
  { "en": "Apa Itu Van de Graaff?", "id": "Generator Elektrostatis Sabuk Berjalan." },
  { "en": "Apa Itu Tesla Coil Primary?", "id": "Kumparan Primer Resonansi Frekuensi Tinggi." },
  { "en": "Apa Itu IGBT Latch Up?", "id": "Transistor Terkunci On Tidak Bisa Mati." },
  { "en": "Apa Itu IGBT Tail Current?", "id": "Arus Sisa Saat Turn Off Lambat." },
  { "en": "Apa Itu Reverse Recovery Diode?", "id": "Arus Balik Sesaat Saat Dioda Mati." },
  { "en": "Apa Itu Schottky Diode Drop?", "id": "Tegangan Jatuh Rendah 0,3 Volt." },
  { "en": "Apa Itu Fast Recovery Diode?", "id": "Dioda Switching Cepat Minim Rugi." },
  { "en": "Apa Itu Snubber RCD?", "id": "Resistor Capacitor Diode Peredam Spike." },
  { "en": "Apa Itu Crowbar Protection?", "id": "Korsletkan Output Saat Over Voltage." },
  { "en": "Apa Itu Foldback Current Limiting?", "id": "Arus Turun Saat Hubung Singkat." },
  { "en": "Apa Itu Hysteresis Comparator?", "id": "Komparator Dengan Dua Ambang Batas." },
  { "en": "Apa Itu Schmitt Trigger Threshold?", "id": "Batas Atas Dan Bawah Pemicu." },
  { "en": "Apa Itu Darlington Pair Gain?", "id": "Perkalian Gain Dua Transistor." },
  { "en": "Apa Itu Sziklai Pair?", "id": "Pasangan Komplementer NPN Dan PNP." },
  { "en": "Apa Itu Current Mirror Ratio?", "id": "Perbandingan Arus Input Output Sama." },
  { "en": "Apa Itu Cascode Amplifier?", "id": "Penguat Bertingkat Bandwidth Lebar." },
  { "en": "Apa Itu Differential Amplifier CMRR?", "id": "Kemampuan Tolak Sinyal Mode Bersama." },
  { "en": "Apa Itu Class A Amplifier Efficiency?", "id": "Maksimal 25 Persen Atau 50 Persen." },
  { "en": "Apa Itu Class B Amplifier Crossover?", "id": "Cacat Sinyal Saat Pindah Transistor." },
  { "en": "Apa Itu Class AB Bias?", "id": "Bias Sedikit On Hilangkan Crossover." },
  { "en": "Apa Itu Class D Amplifier Efficiency?", "id": "Sangat Tinggi Di Atas 90 Persen." },
  { "en": "Apa Itu PWM Amplifier?", "id": "Penguat Menggunakan Modulasi Lebar Pulsa." },
  { "en": "Apa Itu Heat Sink Thermal Resistance?", "id": "Hambatan Buang Panas Ke Udara." },
  { "en": "Apa Itu Thermal Paste Conductivity?", "id": "Kemampuan Pasta Hantar Panas." },
  { "en": "Apa Itu Junction To Case Resistance?", "id": "Hambatan Panas Inti Ke Casing." },
  { "en": "Apa Itu Case To Ambient Resistance?", "id": "Hambatan Panas Casing Ke Udara." },
  { "en": "Apa Itu Derating Factor Suhu?", "id": "Penurunan Kemampuan Akibat Suhu Naik." },
  { "en": "Apa Itu Safe Operating Area SOA?", "id": "Area Aman Tegangan Arus Transistor." },
  { "en": "Apa Itu Modbus RTU Frame?", "id": "Paket Data Modbus Serial Biner." },
  { "en": "Apa Itu Modbus ASCII Frame?", "id": "Paket Data Modbus Karakter Teks." },
  { "en": "Apa Itu Modbus Function 01?", "id": "Baca Status Coil Output Digital." },
  { "en": "Apa Itu Modbus Function 02?", "id": "Baca Status Input Digital Diskret." },
  { "en": "Apa Itu Modbus Function 03?", "id": "Baca Nilai Holding Register Analog." },
  { "en": "Apa Itu Modbus Function 04?", "id": "Baca Nilai Input Register Analog." },
  { "en": "Apa Itu Modbus Function 05?", "id": "Tulis Satu Coil Output Digital." },
  { "en": "Apa Itu Modbus Function 06?", "id": "Tulis Satu Holding Register Analog." },
  { "en": "Apa Itu Modbus Function 15?", "id": "Tulis Banyak Coil Sekaligus." },
  { "en": "Apa Itu Modbus Function 16?", "id": "Tulis Banyak Register Sekaligus." },
  { "en": "Apa Itu Modbus CRC Error?", "id": "Kesalahan Cek Redundansi Siklik Data." },
  { "en": "Apa Itu Modbus Exception 01?", "id": "Fungsi Tidak Didukung Oleh Slave." },
  { "en": "Apa Itu Modbus Exception 02?", "id": "Alamat Data Tidak Valid." },
  { "en": "Apa Itu Modbus Exception 03?", "id": "Nilai Data Tidak Valid." },
  { "en": "Apa Itu Profibus Token Passing?", "id": "Metode Giliran Kirim Data Master." },
  { "en": "Apa Itu Profibus GSD File?", "id": "File Deskripsi Perangkat Profibus." },
  { "en": "Apa Itu Profibus Termination?", "id": "Resistor Akhir Bus Cegah Pantulan." },
  { "en": "Apa Itu Profibus Baud Rate Max?", "id": "12 Mega Bit Per Detik." },
  { "en": "Apa Itu HART Frequency Shift Keying?", "id": "Modulasi Data Digital Di Analog." },
  { "en": "Apa Itu HART Bell 202?", "id": "Standar Modulasi FSK Protokol HART." },
  { "en": "Apa Itu Foundation Fieldbus LAS?", "id": "Link Active Scheduler Pengatur Bus." },
  { "en": "Apa Itu Device Description DD?", "id": "File Driver Perangkat Fieldbus HART." },
  { "en": "Apa Itu Nyquist Plot Stability?", "id": "Titik Kritis Minus Satu Koma Nol." },
  { "en": "Apa Itu Bode Plot Phase Margin?", "id": "Jarak Fasa Ke Min 180 Derajat." },
  { "en": "Apa Itu Bode Plot Gain Margin?", "id": "Jarak Gain Ke 0 dB." },
  { "en": "Apa Itu Root Locus Stability?", "id": "Semua Pole Di Kiri Sumbu Imajiner." },
  { "en": "Apa Itu Routh Hurwitz Table?", "id": "Tabel Cek Kestabilan Tanpa Akar." },
  { "en": "Apa Itu Ziegler Nichols Tuning?", "id": "Metode Tuning PID Osilasi Kritis." },
  { "en": "Apa Itu Cohen Coon Tuning?", "id": "Metode Tuning Proses Dead Time." },
  { "en": "Apa Itu Lambda Tuning Method?", "id": "Metode Tuning Respon Lambat Stabil." },
  { "en": "Apa Itu Dead Time Process?", "id": "Waktu Tunda Sebelum Respon Muncul." },
  { "en": "Apa Itu Time Constant Tau?", "id": "Waktu Respon Capai 63 Persen." },
  { "en": "Apa Itu Steady State Error?", "id": "Selisih Nilai Akhir Dan Setpoint." },
  { "en": "Apa Itu PCB Tombstoning?", "id": "Komponen Berdiri Saat Reflow Solder." },
  { "en": "Apa Itu PCB Solder Bridge?", "id": "Timah Nyambung Antar Kaki Komponen." },
  { "en": "Apa Itu PCB Cold Joint?", "id": "Solderan Kusam Tidak Matang Sempurna." },
  { "en": "Apa Itu PCB Dry Joint?", "id": "Timah Tidak Basahi Kaki Komponen." },
  { "en": "Apa Itu PCB Voiding?", "id": "Rongga Udara Dalam Timah Solder." },
  { "en": "Apa Itu PCB Delamination?", "id": "Lapisan PCB Terkelupas Akibat Panas." },
  { "en": "Apa Itu PCB Measling?", "id": "Bercak Putih Serat Kaca PCB." },
  { "en": "Apa Itu PCB Bow And Twist?", "id": "Papan Melengkung Tidak Rata." },
  { "en": "Apa Itu Fiducial Mark PCB?", "id": "Titik Referensi Mesin Pick Place." },
  { "en": "Apa Itu Panelized PCB?", "id": "Gabungan Banyak PCB Satu Papan." },
  { "en": "Apa Itu Breakaway Tab?", "id": "Pinggiran Panel PCB Yang Dibuang." },
  { "en": "Apa Itu V-Score PCB?", "id": "Alur Potong Patah PCB Panel." },
  { "en": "Apa Itu Mouse Bites PCB?", "id": "Lubang Kecil Pemisah Panel PCB." },
  { "en": "Apa Itu Stencil Thickness?", "id": "Ketebalan Plat Cetak Pasta Solder." },
  { "en": "Apa Itu Solder Paste Type 4?", "id": "Ukuran Butir Timah Sangat Halus." },
  { "en": "Apa Itu HASL Surface Finish?", "id": "Hot Air Solder Leveling Timah." },
  { "en": "Apa Itu ENIG Surface Finish?", "id": "Electroless Nickel Immersion Gold Emas." },
  { "en": "Apa Itu OSP Surface Finish?", "id": "Organic Solderability Preservative Organik." },
  { "en": "Apa Itu Immersion Silver?", "id": "Pelapis Perak PCB Frekuensi Tinggi." },
  { "en": "Apa Itu Dry Steam Geothermal?", "id": "Pembangkit Uap Kering Langsung Sumur." },
  { "en": "Apa Itu Flash Steam Geothermal?", "id": "Pembangkit Uap Hasil Penurunan Tekanan." },
  { "en": "Apa Itu Binary Cycle Geothermal?", "id": "Menggunakan Cairan Kerja Titik Didih Rendah." },
  { "en": "Apa Itu Production Well?", "id": "Sumur Pengambil Uap Panas Bumi." },
  { "en": "Apa Itu Injection Well?", "id": "Sumur Pengembalian Air Ke Tanah." },
  { "en": "Apa Itu Condensate Water?", "id": "Air Hasil Pendinginan Uap Turbin." },
  { "en": "Apa Itu Cooling Tower Geothermal?", "id": "Menara Pendingin Siklus Air Kondensor." },
  { "en": "Apa Itu Non Condensable Gas?", "id": "Gas Ikutan Yang Tidak Mencair." },
  { "en": "Gas Apa Yang Dominan Di Geothermal?", "id": "Karbon Dioksida Dan Hidrogen Sulfida." },
  { "en": "Apa Itu Separator Geothermal?", "id": "Pemisah Uap Dan Air Panas." },
  { "en": "Apa Itu Demister Geothermal?", "id": "Penyaring Butiran Air Dalam Uap." },
  { "en": "Apa Itu Rock Muffler?", "id": "Peredam Suara Buangan Uap Liar." },
  { "en": "Apa Itu Kabel Coaxial RG-6?", "id": "Kabel Antena TV Dan Satelit." },
  { "en": "Apa Itu Kabel Coaxial RG-59?", "id": "Kabel CCTV Analog Jarak Pendek." },
  { "en": "Apa Itu Kabel Coaxial RG-58?", "id": "Kabel Radio Komunikasi 50 Ohm." },
  { "en": "Apa Itu Kabel Coaxial RG-8?", "id": "Kabel Radio Besar Minim Rugi." },
  { "en": "Apa Itu Impedansi Karakteristik 50 Ohm?", "id": "Standar Transfer Daya Maksimum RF." },
  { "en": "Apa Itu Impedansi Karakteristik 75 Ohm?", "id": "Standar Minim Rugi Sinyal Video." },
  { "en": "Apa Itu Velocity Factor Kabel?", "id": "Kecepatan Sinyal Dibanding Cahaya." },
  { "en": "Apa Itu Dielectric Foam Coax?", "id": "Isolator Busa Putih Kabel Antena." },
  { "en": "Apa Itu Kabel Cat5e?", "id": "Kabel LAN Kecepatan 1 Gigabit." },
  { "en": "Apa Itu Kabel Cat6?", "id": "Kabel LAN Frekuensi 250 MHz." },
  { "en": "Apa Itu Kabel Cat6a?", "id": "Kabel LAN Frekuensi 500 MHz." },
  { "en": "Apa Itu Kabel Cat7?", "id": "Kabel LAN Shielded Per Pasang." },
  { "en": "Apa Itu Crosstalk NEXT?", "id": "Gangguan Sinyal Di Ujung Pengirim." },
  { "en": "Apa Itu Crosstalk FEXT?", "id": "Gangguan Sinyal Di Ujung Penerima." },
  { "en": "Apa Itu Fan-In Gerbang Logika?", "id": "Jumlah Maksimal Input Gerbang." },
  { "en": "Apa Itu Fan-Out Gerbang Logika?", "id": "Jumlah Beban Output Maksimal." },
  { "en": "Apa Itu Noise Margin Digital?", "id": "Toleransi Gangguan Sinyal Logika." },
  { "en": "Apa Itu Propagation Delay?", "id": "Waktu Tunda Input Ke Output." },
  { "en": "Apa Itu Rise Time Logic?", "id": "Waktu Sinyal Naik Low High." },
  { "en": "Apa Itu Fall Time Logic?", "id": "Waktu Sinyal Turun High Low." },
  { "en": "Apa Itu Tri-State Logic?", "id": "Logika High Low Dan Hi-Z." },
  { "en": "Apa Itu Hi-Z State?", "id": "Impedansi Tinggi Seperti Putus." },
  { "en": "Apa Itu Schmitt Trigger Input?", "id": "Input Dengan Histeresis Anti Noise." },
  { "en": "Apa Itu Totem Pole Output?", "id": "Susunan Transistor Push Pull Standar." },
  { "en": "Apa Itu Open Collector Output?", "id": "Perlu Pull Up Resistor Eksternal." },
  { "en": "Apa Itu Open Drain Output?", "id": "Istilah Open Collector Untuk CMOS." },
  { "en": "Apa Itu Floating Input?", "id": "Input Tidak Terhubung Apapun." },
  { "en": "Bahaya Floating Input CMOS?", "id": "Osilasi Dan Konsumsi Daya Tinggi." },
  { "en": "Apa Itu Pull Up Resistor?", "id": "Menarik Tegangan Ke Positif." },
  { "en": "Apa Itu Pull Down Resistor?", "id": "Menarik Tegangan Ke Ground." },
  { "en": "Apa Itu Debounce Switch?", "id": "Menghilangkan Getaran Kontak Tombol." },
  { "en": "Apa Itu Logic Level Shifter?", "id": "Pengubah Tegangan Antar Logika." },
  { "en": "Apa Itu Battery Flooded Lead Acid?", "id": "Aki Basah Isi Air Zuur." },
  { "en": "Apa Itu Battery VRLA?", "id": "Valve Regulated Lead Acid." },
  { "en": "Apa Itu Battery AGM?", "id": "Absorbed Glass Mat Bebas Perawatan." },
  { "en": "Apa Itu Battery Gel?", "id": "Elektrolit Campur Silika Gel." },
  { "en": "Apa Itu Battery Deep Cycle?", "id": "Tahan Pengosongan Daya Dalam." },
  { "en": "Apa Itu Battery Starting?", "id": "Kuat Arus Sesaat Sangat Besar." },
  { "en": "Apa Itu CCA (Cold Cranking Amps)?", "id": "Arus Start Pada Suhu Dingin." },
  { "en": "Apa Itu RC (Reserve Capacity)?", "id": "Menit Tahan Tanpa Alternator." },
  { "en": "Apa Itu Battery Terminal Post?", "id": "Kepala Timbal Kutub Aki." },
  { "en": "Apa Itu Sulfation Aki?", "id": "Penumpukan Kristal Timbal Sulfat." },
  { "en": "Apa Itu Stratification Aki?", "id": "Asam Terpisah Berdasarkan Berat." },
  { "en": "Apa Itu Equalization Charge?", "id": "Cas Tegangan Tinggi Aduk Elektrolit." },
  { "en": "Apa Itu Hydrometer Aki?", "id": "Alat Ukur Berat Jenis Air." },
  { "en": "Berat Jenis Aki Penuh?", "id": "1,265 Sampai 1,280." },
  { "en": "Berat Jenis Aki Kosong?", "id": "Di Bawah 1,120." },
  { "en": "Apa Itu Battery Load Tester?", "id": "Alat Uji Beban Simulasi Starter." },
  { "en": "Apa Itu Battery Conductance Tester?", "id": "Uji Kesehatan Aki Metode AC." },
  { "en": "Apa Itu DIN Rail Mounting?", "id": "Rel Logam Standar Pasang Komponen." },
  { "en": "Ukuran Lebar DIN Rail Standar?", "id": "35 Milimeter." },
  { "en": "Apa Itu Terminal Block?", "id": "Blok Sambungan Kabel Baut." },
  { "en": "Apa Itu Ferrule Kabel?", "id": "Selongsong Ujung Kabel Serabut." },
  { "en": "Apa Itu Crimping Tool Ferrule?", "id": "Tang Press Skun Ujung Kabel." },
  { "en": "Apa Itu Cable Gland?", "id": "Pengikat Kabel Masuk Panel." },
  { "en": "Apa Itu Busbar Insulator?", "id": "Dudukan Isolasi Rel Tembaga." },
  { "en": "Apa Itu Panel Heater?", "id": "Pemanas Anti Embun Panel." },
  { "en": "Apa Itu Panel Fan Filter?", "id": "Penyaring Debu Kipas Panel." },
  { "en": "Apa Itu IP Rating Panel?", "id": "Tingkat Perlindungan Debu Air." },
  { "en": "Apa Itu IK Rating Panel?", "id": "Tingkat Ketahanan Benturan Mekanik." },
  { "en": "Apa Itu Cable Duct Wiring?", "id": "Jalur Kabel Plastik Berlubang." },
  { "en": "Apa Itu Spiral Wrap Kabel?", "id": "Pelindung Kabel Spiral Fleksibel." },
  { "en": "Apa Itu Heat Shrink Tube?", "id": "Selongsong Bakar Pelindung Sambungan." },
  { "en": "Apa Itu Label Kabel?", "id": "Penanda Identitas Ujung Kabel." },
  { "en": "Apa Itu Pilot Lamp?", "id": "Lampu Indikator Status Panel." },
  { "en": "Apa Itu Selector Switch?", "id": "Sakelar Pemilih Mode Putar." },
  { "en": "Apa Itu Emergency Stop Button?", "id": "Tombol Jamur Merah Pengunci." },
  { "en": "Apa Itu Limit Switch?", "id": "Sakelar Pembatas Gerak Mekanik." },
  { "en": "Apa Itu Proximity Sensor Inductive?", "id": "Sensor Deteksi Logam Jarak Dekat." },
  { "en": "Apa Itu Proximity Sensor Capacitive?", "id": "Sensor Deteksi Benda Non Logam." },
  { "en": "Apa Itu Photoelectric Sensor?", "id": "Sensor Deteksi Menggunakan Cahaya." },
  { "en": "Apa Itu Reflector Photo Sensor?", "id": "Cermin Pemantul Sinyal Sensor." },
  { "en": "Apa Itu Fiber Optic Sensor?", "id": "Sensor Cahaya Jarak Jauh Fleksibel." },
  { "en": "Apa Itu Rotary Encoder?", "id": "Sensor Posisi Sudut Putaran." },
  { "en": "Apa Itu Incremental Encoder?", "id": "Output Pulsa Perubahan Posisi." },
  { "en": "Apa Itu Absolute Encoder?", "id": "Output Kode Posisi Pasti." },
  { "en": "Apa Itu Solid State Relay (SSR)?", "id": "Relay Elektronik Tanpa Kontak." },
  { "en": "Apa Itu Zero Crossing SSR?", "id": "Aktif Saat Gelombang AC Nol." },
  { "en": "Apa Itu Random Turn-On SSR?", "id": "Aktif Seketika Saat Dipicu." },
  { "en": "Apa Itu Heatsink SSR?", "id": "Pendingin Wajib Relay Elektronik." },
  { "en": "Apa Itu Thermal Pad SSR?", "id": "Penghantar Panas Ke Heatsink." },
  { "en": "Apa Itu Snubber Circuit SSR?", "id": "Pelindung SSR Beban Induktif." },
  { "en": "Apa Itu Transistor Darlington?", "id": "Dua Transistor Penguatan Ganda." },
  { "en": "Apa Itu H-Bridge Circuit?", "id": "Rangkaian Kendali Arah Motor DC." },
  { "en": "Apa Itu PWM Control Motor?", "id": "Mengatur Kecepatan Dengan Lebar Pulsa." },
  { "en": "Apa Itu MQTT Sparkplug B?", "id": "Standar Interoperabilitas Data IIoT Industri." },
  { "en": "Apa Itu Node-RED?", "id": "Alat Pemrograman Visual Aliran Data." },
  { "en": "Apa Itu LoRaWAN Spreading Factor?", "id": "Pengatur Jarak Dan Kecepatan Data." },
  { "en": "Apa Itu Edge Computing?", "id": "Proses Data Di Lokasi Sumber." },
  { "en": "Apa Itu Cloud Computing?", "id": "Proses Data Di Server Internet." },
  { "en": "Apa Itu Digital Twin?", "id": "Replika Virtual Aset Fisik Realtime." },
  { "en": "Apa Itu OPC UA PubSub?", "id": "Komunikasi Publish Subscribe Real Time." },
  { "en": "Apa Itu TSN (Time Sensitive Networking)?", "id": "Ethernet Standar Waktu Nyata Deterministik." },
  { "en": "Apa Itu Gateway IoT?", "id": "Jembatan Antar Protokol Jaringan Berbeda." },
  { "en": "Apa Itu Dashboard IoT?", "id": "Tampilan Visual Data Sensor Realtime." },
  { "en": "Apa Itu IGBT Desaturation Detection?", "id": "Proteksi Arus Hubung Singkat IGBT." },
  { "en": "Apa Itu Bootstrap Circuit?", "id": "Suplai Daya Gate Driver Atas." },
  { "en": "Apa Fungsi Bootstrap Capacitor?", "id": "Menyimpan Muatan Untuk Gate Atas." },
  { "en": "Apa Itu Miller Clamp?", "id": "Mencegah Gate Nyala Parasitik Tiba-tiba." },
  { "en": "Apa Fungsi Gate Resistor?", "id": "Mengatur Kecepatan Switching Transistor." },
  { "en": "Apa Itu Thermal Runaway BJT?", "id": "Panas Menaikkan Arus Tak Terkendali." },
  { "en": "Apa Itu Safe Operating Area (SOA)?", "id": "Kurva Batas Aman Tegangan Arus." },
  { "en": "Apa Itu Reverse Recovery Time?", "id": "Waktu Pemulihan Dioda Saat Mati." },
  { "en": "Apa Itu Forward Voltage Drop?", "id": "Tegangan Jatuh Saat Arus Mengalir." },
  { "en": "Apa Itu Leakage Current?", "id": "Arus Bocor Saat Komponen Mati." },
  { "en": "Apa Itu Orbit Geostasioner?", "id": "Satelit Diam Relatif Terhadap Bumi." },
  { "en": "Apa Itu Orbit LEO?", "id": "Satelit Orbit Rendah Dekat Bumi." },
  { "en": "Apa Itu Latency Satelit GEO?", "id": "Jeda Waktu Sekitar 500 Milidetik." },
  { "en": "Apa Itu Rain Fade Ka-Band?", "id": "Pelemahan Sinyal Akibat Butiran Hujan." },
  { "en": "Apa Itu VSAT (Very Small Aperture Terminal)?", "id": "Terminal Satelit Piringan Kecil." },
  { "en": "Apa Itu BUC (Block Up Converter)?", "id": "Penguat Dan Pengubah Frekuensi Naik." },
  { "en": "Apa Itu LNB (Low Noise Block)?", "id": "Penerima Dan Pengubah Frekuensi Turun." },
  { "en": "Apa Itu Cross-Pol Isolation?", "id": "Pemisahan Sinyal Polarisasi Berbeda." },
  { "en": "Apa Itu Azimuth Antena?", "id": "Arah Hadap Horizontal Kompas Antena." },
  { "en": "Apa Itu Elevasi Antena?", "id": "Sudut Dongak Vertikal Antena." },
  { "en": "Apa Itu Arus Makrosyok?", "id": "Sengatan Listrik Melalui Kulit Luar." },
  { "en": "Apa Itu Arus Mikrosyok?", "id": "Sengatan Listrik Langsung Ke Jantung." },
  { "en": "Apa Itu Bagian Applikasi Tipe B?", "id": "Grounding Aman Untuk Tubuh Luar." },
  { "en": "Apa Itu Bagian Applikasi Tipe BF?", "id": "Floating Aman Untuk Tubuh Luar." },
  { "en": "Apa Itu Bagian Applikasi Tipe CF?", "id": "Floating Aman Untuk Jantung Langsung." },
  { "en": "Apa Itu Patient Leakage Current?", "id": "Arus Bocor Dari Alat Ke Pasien." },
  { "en": "Apa Itu Isolation Transformer Medis?", "id": "Trafo Pemisah Ground Sangat Aman." },
  { "en": "Apa Itu Defibrillator?", "id": "Alat Kejut Listrik Henti Jantung." },
  { "en": "Apa Itu ECG Lead?", "id": "Kabel Sadapan Sinyal Listrik Jantung." },
  { "en": "Apa Itu SpO2 Sensor?", "id": "Sensor Kadar Oksigen Darah Optik." },
  { "en": "Apa Itu Microstepping Stepper?", "id": "Membagi Langkah Motor Lebih Halus." },
  { "en": "Apa Itu Holding Torque?", "id": "Kekuatan Menahan Posisi Saat Diam." },
  { "en": "Apa Itu Detent Torque?", "id": "Torsi Magnet Saat Motor Mati." },
  { "en": "Apa Itu Back EMF Motor?", "id": "Tegangan Lawan Arah Putaran Motor." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Pengereman Menghasilkan Energi Listrik." },
  { "en": "Apa Itu Dynamic Braking?", "id": "Energi Rem Dibuang Ke Resistor." },
  { "en": "Apa Itu Plugging Motor?", "id": "Membalik Fasa Untuk Pengereman Cepat." },
  { "en": "Apa Itu VFD Carrier Frequency?", "id": "Frekuensi Switching PWM Inverter." },
  { "en": "Apa Itu Slip Compensation?", "id": "Menambah Frekuensi Saat Beban Berat." },
  { "en": "Apa Itu Torque Boost VFD?", "id": "Menambah Tegangan Di Frekuensi Rendah." },
  { "en": "Apa Itu Panel Bifacial?", "id": "Panel Surya Dua Sisi Aktif." },
  { "en": "Apa Itu Albedo Tanah?", "id": "Kemampuan Tanah Memantulkan Cahaya." },
  { "en": "Apa Itu Soiling Loss?", "id": "Rugi Daya Akibat Debu Panel." },
  { "en": "Apa Itu Shading Loss?", "id": "Rugi Daya Akibat Bayangan Objek." },
  { "en": "Apa Itu LID (Light Induced Degradation)?", "id": "Penurunan Daya Awal Kena Cahaya." },
  { "en": "Apa Itu PID (Potential Induced Degradation)?", "id": "Bocor Arus Tegangan Tinggi DC." },
  { "en": "Apa Itu Solar Tracker Single Axis?", "id": "Mengikuti Matahari Timur Ke Barat." },
  { "en": "Apa Itu Solar Tracker Dual Axis?", "id": "Mengikuti Matahari Vertikal Dan Horizontal." },
  { "en": "Apa Itu MPPT Efficiency?", "id": "Efisiensi Pelacakan Daya Maksimum." },
  { "en": "Apa Itu Inverter Clipping?", "id": "Memotong Daya Output Saat Berlebih." },
  { "en": "Apa Itu Dielectric Strength?", "id": "Kekuatan Menahan Tegangan Tembus." },
  { "en": "Apa Itu Permittivity?", "id": "Kemampuan Menyimpan Medan Listrik." },
  { "en": "Apa Itu Permeability?", "id": "Kemampuan Mengalirkan Medan Magnet." },
  { "en": "Apa Itu Resistivity Rho?", "id": "Hambatan Jenis Suatu Bahan." },
  { "en": "Apa Itu Superconductor?", "id": "Bahan Hambatan Nol Suhu Rendah." },
  { "en": "Apa Itu Semiconductor Bandgap?", "id": "Energi Untuk Elektron Loncat Pita." },
  { "en": "Apa Itu Piezoelectric Effect?", "id": "Tekanan Mekanik Jadi Tegangan Listrik." },
  { "en": "Apa Itu Seebeck Effect?", "id": "Beda Suhu Jadi Tegangan Listrik." },
  { "en": "Apa Itu Peltier Effect?", "id": "Arus Listrik Jadi Beda Suhu." },
  { "en": "Apa Itu Hall Effect?", "id": "Medan Magnet Jadi Beda Potensial." },
  { "en": "Apa Itu IP69K Rating?", "id": "Tahan Semprotan Air Panas Tekanan." },
  { "en": "Apa Itu NEMA 4X Enclosure?", "id": "Tahan Korosi Dan Air Hujan." },
  { "en": "Apa Itu Explosion Proof Ex d?", "id": "Tahan Ledakan Dari Dalam Box." },
  { "en": "Apa Itu Intrinsic Safety Ex i?", "id": "Energi Dibatasi Tidak Memercik." },
  { "en": "Apa Itu Safety Integrity Level (SIL)?", "id": "Tingkat Keandalan Fungsi Safety." },
  { "en": "Apa Itu Mean Time Between Failure?", "id": "Rata Rata Waktu Antar Kerusakan." },
  { "en": "Apa Itu Mean Time To Repair?", "id": "Rata Rata Waktu Perbaikan Alat." },
  { "en": "Apa Itu Availability?", "id": "Persentase Waktu Alat Siap Pakai." },
  { "en": "Apa Itu Reliability?", "id": "Peluang Alat Bekerja Tanpa Gagal." },
  { "en": "Apa Itu Bathtub Curve?", "id": "Grafik Laju Kegagalan Terhadap Waktu." },
  { "en": "Apa Itu OSI Layer 1?", "id": "Lapisan Fisik Kabel Dan Sinyal." },
  { "en": "Apa Itu OSI Layer 2?", "id": "Lapisan Data Link Mac Address." },
  { "en": "Apa Itu OSI Layer 3?", "id": "Lapisan Network IP Address." },
  { "en": "Apa Itu OSI Layer 4?", "id": "Lapisan Transport TCP UDP." },
  { "en": "Apa Itu OSI Layer 7?", "id": "Lapisan Aplikasi HTTP FTP." },
  { "en": "Apa Itu TCP Protocol?", "id": "Protokol Transfer Data Terjamin Sampai." },
  { "en": "Apa Itu UDP Protocol?", "id": "Protokol Transfer Cepat Tanpa Garansi." },
  { "en": "Apa Itu IP Address Static?", "id": "Alamat IP Tetap Manual." },
  { "en": "Apa Itu IP Address Dynamic (DHCP)?", "id": "Alamat IP Otomatis Berubah." },
  { "en": "Apa Itu Subnet Mask?", "id": "Pemisah Alamat Network Dan Host." },
  { "en": "Apa Itu PID Proportional Gain?", "id": "Respon Sebanding Besarnya Error." },
  { "en": "Apa Itu PID Integral Time?", "id": "Respon Sebanding Lamanya Error." },
  { "en": "Apa Itu PID Derivative Time?", "id": "Respon Sebanding Laju Perubahan Error." },
  { "en": "Apa Itu Process Variable (PV)?", "id": "Nilai Aktual Yang Diukur Sensor." },
  { "en": "Apa Itu Setpoint (SP)?", "id": "Nilai Target Yang Diinginkan." },
  { "en": "Apa Itu Manipulated Variable (MV)?", "id": "Output Kontrol Ke Aktuator." },
  { "en": "Apa Itu Error Signal?", "id": "Selisih Antara Setpoint Dan PV." },
  { "en": "Apa Itu Dead Time Control?", "id": "Waktu Tunda Respon Sistem." },
  { "en": "Apa Itu Overshoot Control?", "id": "Lonjakan Melebihi Target Sesaat." },
  { "en": "Apa Itu Steady State Error?", "id": "Selisih Nilai Akhir Dan Target." },
  { "en": "Apa Itu Z-Source Inverter?", "id": "Inverter Dengan Jaringan Impedansi Khusus." },
  { "en": "Apa Kelebihan Z-Source Inverter?", "id": "Bisa Buck Dan Boost Tegangan." },
  { "en": "Apa Itu Quasi Resonant Converter?", "id": "Switching Saat Gelombang Hampir Nol." },
  { "en": "Apa Itu Tank Circuit LC?", "id": "Rangkaian Resonansi Induktor Kapasitor." },
  { "en": "Apa Itu LLC Resonant Tank?", "id": "Dua Induktor Satu Kapasitor Seri." },
  { "en": "Apa Itu Phase Shifted Full Bridge?", "id": "Konverter Jembatan Penuh Geser Fasa." },
  { "en": "Apa Itu Active Clamp Forward?", "id": "Konverter Forward Efisiensi Tinggi." },
  { "en": "Apa Itu Interleaved Boost Converter?", "id": "Dua Boost Paralel Beda Fasa." },
  { "en": "Apa Itu Switched Capacitor Converter?", "id": "Pengubah Tegangan Tanpa Induktor." },
  { "en": "Apa Itu Charge Pump Circuit?", "id": "Rangkaian Pengganda Tegangan Kapasitor." },
  { "en": "Apa Itu Magnetostrictive Level Sensor?", "id": "Sensor Level Cairan Sangat Presisi." },
  { "en": "Prinsip Kerja Magnetostrictive Adalah?", "id": "Pantulan Pulsa Pada Kawat Tegang." },
  { "en": "Apa Itu Fiber Bragg Grating (FBG)?", "id": "Sensor Optik Dalam Serat Kaca." },
  { "en": "FBG Digunakan Untuk Mengukur?", "id": "Suhu Dan Regangan Struktur Bangunan." },
  { "en": "Apa Itu Lidar Time Of Flight?", "id": "Ukur Jarak Dengan Pantulan Cahaya." },
  { "en": "Apa Itu Ultrasonic Time Of Flight?", "id": "Ukur Jarak Dengan Pantulan Suara." },
  { "en": "Apa Itu Hall Effect Gear Tooth?", "id": "Sensor Kecepatan Gigi Roda Besi." },
  { "en": "Apa Itu Variable Reluctance Sensor?", "id": "Sensor Kecepatan Pasif Tanpa Daya." },
  { "en": "Apa Itu RTV Silicone Coating?", "id": "Pelapis Isolator Keramik Anti Polusi." },
  { "en": "Apa Itu Hydrophobic Surface?", "id": "Permukaan Menolak Air Membentuk Butiran." },
  { "en": "Apa Itu Composite Insulator?", "id": "Isolator Batang Fiber Karet Silikon." },
  { "en": "Apa Itu Grading Ring Isolator?", "id": "Cincin Perata Medan Listrik Ujung." },
  { "en": "Apa Itu Corona Discharge Camera?", "id": "Kamera Deteksi Sinar UV Korona." },
  { "en": "Apa Itu Dry Band Arcing?", "id": "Loncat Api Di Permukaan Basah." },
  { "en": "Apa Itu Leakage Current Monitor?", "id": "Alat Pantau Arus Bocor Arrester." },
  { "en": "Apa Itu Field Oriented Control (FOC)?", "id": "Metode Kontrol Motor Vektor Presisi." },
  { "en": "Apa Itu Direct Torque Control (DTC)?", "id": "Kontrol Torsi Langsung Tanpa Modulator." },
  { "en": "Apa Itu Clarke Transformation?", "id": "Ubah 3 Fasa Ke 2 Fasa." },
  { "en": "Apa Itu Park Transformation?", "id": "Ubah Fasa Diam Ke Berputar." },
  { "en": "Apa Itu Id Current Component?", "id": "Komponen Arus Pembentuk Fluks Magnet." },
  { "en": "Apa Itu Iq Current Component?", "id": "Komponen Arus Penghasil Torsi Motor." },
  { "en": "Apa Itu Space Vector PWM?", "id": "Teknik Modulasi Inverter Efisiensi Tinggi." },
  { "en": "Apa Itu Flux Weakening?", "id": "Kurangi Fluks Agar Putaran Naik." },
  { "en": "Apa Itu MTPA Control?", "id": "Torsi Maksimal Per Ampere Arus." },
  { "en": "Apa Itu Sliding Mode Observer?", "id": "Estimasi Posisi Rotor Tanpa Sensor." },
  { "en": "Apa Itu Back EMF Observer?", "id": "Estimasi Tegangan Balik Motor." },
  { "en": "Apa Itu PID Anti Windup?", "id": "Mencegah Akumulasi Error Saat Jenuh." },
  { "en": "Apa Itu Gain Scheduling PID?", "id": "Parameter Berubah Sesuai Titik Kerja." },
  { "en": "Apa Itu Feed Forward Control?", "id": "Antisipasi Gangguan Sebelum Terjadi." },
  { "en": "Apa Itu Cascade Control Loop?", "id": "Satu Kontroler Mengatur Kontroler Lain." },
  { "en": "Apa Itu Dead Time Compensation?", "id": "Koreksi Tunda Waktu Respon Sistem." },
  { "en": "Apa Itu H-Infinity Control?", "id": "Desain Kontroler Tahan Gangguan Ekstrem." },
  { "en": "Apa Itu Model Predictive Control?", "id": "Optimasi Kontrol Berdasarkan Prediksi Model." },
  { "en": "Apa Itu Kalman Filter?", "id": "Estimasi Data Sensor Yang Berisik." },
  { "en": "Apa Itu Battery Second Life?", "id": "Baterai Bekas Mobil Untuk Rumah." },
  { "en": "Apa Itu Battery Grading?", "id": "Memilah Kualitas Sel Baterai Pabrik." },
  { "en": "Apa Itu Battery Spot Welding?", "id": "Las Titik Plat Nikel Baterai." },
  { "en": "Apa Itu BMS Balancing Current?", "id": "Besar Arus Penyeimbang Antar Sel." },
  { "en": "Apa Itu Thermal Runaway Propagation?", "id": "Api Menjalar Dari Satu Sel." },
  { "en": "Apa Itu Battery Pack Busbar?", "id": "Plat Tembaga Penghubung Modul Baterai." },
  { "en": "Apa Itu Contactor Pre-Charge?", "id": "Relay Pengisi Kapasitor Awal." },
  { "en": "Apa Itu HV Interlock Loop?", "id": "Kabel Pengaman Konektor Tegangan Tinggi." },
  { "en": "Apa Itu Zigbee Coordinator?", "id": "Pusat Pengendali Jaringan Mesh Zigbee." },
  { "en": "Apa Itu Zigbee Router?", "id": "Penerus Sinyal Dalam Jaringan Mesh." },
  { "en": "Apa Itu Zigbee End Device?", "id": "Perangkat Akhir Hemat Daya Tidur." },
  { "en": "Apa Itu 6LoWPAN?", "id": "IPv6 Lewat Jaringan Nirkabel Kecil." },
  { "en": "Apa Itu Thread Protocol?", "id": "Protokol Rumah Pintar Berbasis IP." },
  { "en": "Apa Itu Matter Standard?", "id": "Standar Interoperabilitas Smart Home Global." },
  { "en": "Apa Itu Bluetooth Mesh?", "id": "Jaringan Bluetooth Banyak Ke Banyak." },
  { "en": "Apa Itu BLE Advertising?", "id": "Siaran Paket Data Bluetooth Low Energy." },
  { "en": "Apa Itu Beacon Technology?", "id": "Pemancar Lokasi Bluetooth Jarak Dekat." },
  { "en": "Apa Itu Network Topology Star?", "id": "Satu Pusat Banyak Cabang." },
  { "en": "Apa Itu Network Topology Mesh?", "id": "Semua Titik Saling Terhubung." },
  { "en": "Apa Itu Network Topology Tree?", "id": "Struktur Cabang Bertingkat." },
  { "en": "Apa Itu MEMS Accelerometer?", "id": "Sensor Percepatan Chip Mikro." },
  { "en": "Apa Itu MEMS Gyroscope?", "id": "Sensor Sudut Putar Chip Mikro." },
  { "en": "Apa Itu Piezoelectric Energy Harvester?", "id": "Hasilkan Listrik Dari Getaran Mekanik." },
  { "en": "Apa Itu Thermoelectric Generator?", "id": "Hasilkan Listrik Dari Beda Suhu." },
  { "en": "Apa Itu RF Energy Harvesting?", "id": "Tangkap Daya Dari Sinyal Radio." },
  { "en": "Apa Itu Wireless Power Transfer?", "id": "Kirim Daya Tanpa Kabel Fisik." },
  { "en": "Apa Itu Inductive Coupling?", "id": "Transfer Daya Medan Magnet Dekat." },
  { "en": "Apa Itu Resonant Coupling?", "id": "Transfer Daya Jarak Menengah Efisien." },
  { "en": "Apa Itu Qi Standard?", "id": "Standar Pengisian Nirkabel HP." },
  { "en": "Frekuensi Qi Wireless Charging?", "id": "100 Sampai 200 Kilo Hertz." },
  { "en": "Apa Itu NFC Coil?", "id": "Antena Komunikasi Jarak Dekat." },
  { "en": "Apa Itu RFID Tag Passive?", "id": "Tag Tanpa Baterai Tenaga Induksi." },
  { "en": "Apa Itu RFID Tag Active?", "id": "Tag Dengan Baterai Jarak Jauh." },
  { "en": "Frekuensi RFID UHF Adalah?", "id": "860 Sampai 960 Mega Hertz." },
  { "en": "Frekuensi RFID HF Adalah?", "id": "13,56 Mega Hertz." },
  { "en": "Frekuensi RFID LF Adalah?", "id": "125 Kilo Hertz." },
  { "en": "Apa Itu Antenna Gain dBi?", "id": "Penguatan Relatif Terhadap Isotropik." },
  { "en": "Apa Itu Antenna Beamwidth?", "id": "Lebar Sudut Pancaran Sinyal." },
  { "en": "Apa Itu Front To Back Ratio?", "id": "Rasio Sinyal Depan Belakang Antena." },
  { "en": "Apa Itu Polarization Mismatch?", "id": "Rugi Daya Beda Arah Antena." },
  { "en": "Apa Itu Fresnel Zone?", "id": "Area Bebas Hambatan Gelombang Radio." },
  { "en": "Apa Itu Multipath Fading?", "id": "Sinyal Rusak Akibat Pantulan Ganda." },
  { "en": "Apa Itu Line Of Sight?", "id": "Jalur Pandang Lurus Tanpa Halangan." },
  { "en": "Apa Itu Link Budget Calculation?", "id": "Hitungan Total Daya Kirim Terima." },
  { "en": "Apa Itu Receiver Sensitivity?", "id": "Batas Sinyal Terkecil Bisa Diterima." },
  { "en": "Apa Itu Noise Figure?", "id": "Ukuran Kebisingan Internal Alat." },
  { "en": "Apa Itu Path Loss?", "id": "Pelemahan Sinyal Selama Perjalanan Udara." },
  { "en": "Apa Itu Diversity Antenna?", "id": "Dua Antena Untuk Sinyal Terbaik." },
  { "en": "Apa Itu MIMO Technology?", "id": "Banyak Input Banyak Output Antena." },
  { "en": "Apa Itu Massive MIMO?", "id": "Ratusan Antena Pada Satu Base Station." },
  { "en": "Apa Itu Motor Efficiency IE1?", "id": "Standar Efisiensi Standar." },
  { "en": "Apa Itu Motor Efficiency IE2?", "id": "Standar Efisiensi Tinggi." },
  { "en": "Apa Itu Motor Efficiency IE3?", "id": "Standar Efisiensi Premium." },
  { "en": "Apa Itu Motor Efficiency IE4?", "id": "Standar Efisiensi Super Premium." },
  { "en": "Apa Itu Motor Efficiency IE5?", "id": "Standar Efisiensi Ultra Premium." },
  { "en": "Apa Itu Vektor Grup Dyn1?", "id": "Delta Star Netral Geser -30." },
  { "en": "Apa Itu Vektor Grup Dyn11?", "id": "Delta Star Netral Geser +30." },
  { "en": "Apa Itu Vektor Grup YNd1?", "id": "Star Delta Netral Geser -30." },
  { "en": "Apa Itu Vektor Grup YNd11?", "id": "Star Delta Netral Geser +30." },
  { "en": "Apa Itu Zero Sequence Impedance?", "id": "Impedansi Saat Gangguan Tanah." },
  { "en": "Apa Itu Positive Sequence Impedance?", "id": "Impedansi Saat Operasi Normal." },
  { "en": "Apa Itu Negative Sequence Impedance?", "id": "Impedansi Saat Beban Unbalance." },
  { "en": "Apa Itu Tap Changer OLTC?", "id": "Pindah Tap Saat Berbeban." },
  { "en": "Apa Itu Tap Changer DETC?", "id": "Pindah Tap Tanpa Tegangan." },
  { "en": "Apa Itu Autotransformator?", "id": "Satu Gulungan Primer Sekunder." },
  { "en": "Apa Itu Motion Control Jerk?", "id": "Perubahan Akselerasi Per Detik." },
  { "en": "Apa Itu Motion Profile S-Curve?", "id": "Gerakan Halus Minim Getaran." },
  { "en": "Apa Itu Electronic Gearing?", "id": "Sinkronisasi Rasio Kecepatan Digital." },
  { "en": "Apa Itu Electronic Camming?", "id": "Gerakan Non Linear Master Slave." },
  { "en": "Apa Itu Following Error Motion?", "id": "Selisih Posisi Aktual Dan Target." },
  { "en": "Apa Itu Torque Mode Control?", "id": "Mengatur Arus Motor Langsung." },
  { "en": "Apa Itu Velocity Mode Control?", "id": "Mengatur Kecepatan Putaran Motor." },
  { "en": "Apa Itu Position Mode Control?", "id": "Mengatur Sudut Poros Motor." },
  { "en": "Apa Itu Feed Forward Gain?", "id": "Kompensasi Error Sebelum Terjadi." },
  { "en": "Apa Itu Notch Filter Servo?", "id": "Meredam Resonansi Mekanik Mesin." },
  { "en": "Apa Itu PROFINET Class A?", "id": "Ethernet Standar Non Real Time." },
  { "en": "Apa Itu PROFINET Class B?", "id": "Ethernet Soft Real Time." },
  { "en": "Apa Itu PROFINET Class C?", "id": "Ethernet Hard Real Time IRT." },
  { "en": "Apa Itu EtherCAT Distributed Clock?", "id": "Sinkronisasi Waktu Nanodetik Slave." },
  { "en": "Apa Itu EtherCAT Processing On The Fly?", "id": "Data Diproses Saat Lewat Slave." },
  { "en": "Apa Itu Modbus TCP Port?", "id": "Port 502." },
  { "en": "Apa Itu DNP3 Event Class 1?", "id": "Data Kritis Prioritas Tinggi." },
  { "en": "Apa Itu DNP3 Event Class 2?", "id": "Data Penting Prioritas Menengah." },
  { "en": "Apa Itu DNP3 Event Class 3?", "id": "Data Rutin Prioritas Rendah." },
  { "en": "Apa Itu IEC 61850 Sampled Values?", "id": "Digitalisasi Arus Tegangan CT PT." },
  { "en": "Apa Itu PCB Material FR-1?", "id": "Kertas Fenolik Tahan Panas Rendah." },
  { "en": "Apa Itu PCB Material CEM-1?", "id": "Kertas Komposit Epoxy Glass." },
  { "en": "Apa Itu PCB Material FR-4?", "id": "Anyaman Fiber Glass Epoxy." },
  { "en": "Apa Itu PCB High Tg?", "id": "Tahan Suhu Di Atas 170C." },
  { "en": "Apa Itu PCB Dielectric Constant?", "id": "Kemampuan Simpan Medan Listrik." },
  { "en": "Apa Itu PCB Loss Tangent?", "id": "Faktor Rugi Sinyal Material." },
  { "en": "Apa Itu Microstrip Line?", "id": "Jalur Konduktor Di Luar PCB." },
  { "en": "Apa Itu Stripline?", "id": "Jalur Konduktor Di Dalam PCB." },
  { "en": "Apa Itu Differential Pair Impedance?", "id": "Biasanya 100 Ohm Atau 90 Ohm." },
  { "en": "Apa Itu Single Ended Impedance?", "id": "Biasanya 50 Ohm." },
  { "en": "Apa Itu Harmonisa Urutan 3?", "id": "Urutan Nol Zero Sequence." },
  { "en": "Apa Itu Harmonisa Urutan 5?", "id": "Urutan Negatif Negative Sequence." },
  { "en": "Apa Itu Harmonisa Urutan 7?", "id": "Urutan Positif Positive Sequence." },
  { "en": "Di Mana Harmonisa Triplen Berkumpul?", "id": "Di Kabel Netral Sistem Wye." },
  { "en": "Trafo K-Factor 4 Untuk?", "id": "Beban Elektronik 35 Persen." },
  { "en": "Trafo K-Factor 13 Untuk?", "id": "Beban Elektronik 100 Persen." },
  { "en": "Batas THD Tegangan IEEE 519?", "id": "Maksimal 5 Persen Di PCC." },
  { "en": "Apa Itu Passive Filter Tuned?", "id": "Resonansi Di Frekuensi Harmonisa." },
  { "en": "Apa Itu Active Filter Principle?", "id": "Injeksi Arus Lawan Harmonisa." },
  { "en": "Apa Fungsi Detuned Reactor?", "id": "Cegah Resonansi Kapasitor Bank." },
  { "en": "Apa Itu HV Impulse Wave Front?", "id": "1,2 Mikro Detik." },
  { "en": "Apa Itu HV Impulse Wave Tail?", "id": "50 Mikro Detik." },
  { "en": "Apa Itu Switching Impulse Front?", "id": "250 Mikro Detik." },
  { "en": "Apa Itu Switching Impulse Tail?", "id": "2500 Mikro Detik." },
  { "en": "Apa Itu Power Frequency Withstand?", "id": "Uji Tahan Tegangan 1 Menit." },
  { "en": "Apa Satuan Partial Discharge?", "id": "Pico Coulomb." },
  { "en": "Apa Itu Tan Delta Test?", "id": "Uji Kualitas Isolasi Dielektrik." },
  { "en": "Apa Penentu Jarak Creepage?", "id": "Tingkat Polusi Lokasi Isolator." },
  { "en": "Apa Penentu Jarak Clearance?", "id": "Level Tegangan Sistem." },
  { "en": "Apa Fungsi Corona Ring?", "id": "Meratakan Medan Listrik Ujung." },
  { "en": "Baterai C-Rate 1C Artinya?", "id": "Kosong Dalam 1 Jam." },
  { "en": "Baterai C-Rate 2C Artinya?", "id": "Kosong Dalam 30 Menit." },
  { "en": "Baterai C-Rate 0.5C Artinya?", "id": "Kosong Dalam 2 Jam." },
  { "en": "Baterai DoD 80 Persen Artinya?", "id": "Sisa Kapasitas 20 Persen." },
  { "en": "Apa Itu Battery Cycle Life?", "id": "Jumlah Cas Sampai Kapasitas Turun." },
  { "en": "Tegangan Nominal LiFePO4?", "id": "3,2 Volt." },
  { "en": "Tegangan Nominal NMC?", "id": "3,7 Volt." },
  { "en": "Apa Itu Float Charge Aki?", "id": "Menjaga Baterai Tetap Penuh." },
  { "en": "Apa Itu Equalize Charge Aki?", "id": "Menyamakan Tegangan Sel Baterai." },
  { "en": "Penyebab Sulfasi Aki Adalah?", "id": "Kurang Cas Atau Didiamkan Kosong." },
  { "en": "Apa Itu Voltage Follower Op-Amp?", "id": "Penguat Penyangga Gain Satu." },
  { "en": "Apa Itu Inverting Amplifier?", "id": "Sinyal Output Terbalik Fasa." },
  { "en": "Apa Itu Non-Inverting Amplifier?", "id": "Sinyal Output SeFasa Input." },
  { "en": "Apa Itu Op-Amp Comparator?", "id": "Bandingkan Dua Input Tegangan." },
  { "en": "Apa Itu Schmitt Trigger Op-Amp?", "id": "Komparator Dengan Histeresis Noise." },
  { "en": "Apa Itu Op-Amp Slew Rate?", "id": "Kecepatan Ubah Tegangan Output." },
  { "en": "Apa Itu Op-Amp CMRR?", "id": "Tolak Sinyal Mode Bersama." },
  { "en": "Apa Itu Input Offset Voltage?", "id": "Tegangan Error Input Nol." },
  { "en": "Apa Itu Gain Bandwidth Product?", "id": "Frekuensi Cutoff Kali Gain." },
  { "en": "Apa Itu Virtual Ground Op-Amp?", "id": "Titik Referensi Semu Input." },
  { "en": "Sensor RTD PT100 Adalah?", "id": "100 Ohm Pada 0 Derajat." },
  { "en": "Sensor RTD PT1000 Adalah?", "id": "1000 Ohm Pada 0 Derajat." },
  { "en": "Sensor Thermocouple Type K?", "id": "Chromel Alumel Range Luas." },
  { "en": "Sensor Thermocouple Type J?", "id": "Iron Constantan Range Menengah." },
  { "en": "Sensor Thermistor NTC Adalah?", "id": "Resistansi Turun Saat Panas." },
  { "en": "Sensor Thermistor PTC Adalah?", "id": "Resistansi Naik Saat Panas." },
  { "en": "Fungsi Sensor Load Cell?", "id": "Ukur Berat Strain Gauge." },
  { "en": "Fungsi Sensor LVDT?", "id": "Ukur Posisi Linear Induktif." },
  { "en": "Sensor Encoder Incremental?", "id": "Pulsa Relatif Gerakan Putar." },
  { "en": "Sensor Encoder Absolute?", "id": "Posisi Sudut Pasti Digital." },
  { "en": "Apa Itu Slip Motor Induksi?", "id": "Beda Kecepatan Medan Rotor." },
  { "en": "Apa Itu Slip Motor Sinkron?", "id": "Nol Tidak Ada Slip." },
  { "en": "Apa Itu Komutasi BLDC?", "id": "Elektronik Menggunakan Hall Sensor." },
  { "en": "Apa Itu Step Angle Stepper?", "id": "Sudut Per Langkah Pulsa." },
  { "en": "Apa Itu Feedback Servo?", "id": "Wajib Ada Encoder Posisi." },
  { "en": "Arus Start Motor DOL?", "id": "5 Sampai 7 Kali Nominal." },
  { "en": "Arus Start Star-Delta?", "id": "Sepertiga Dari Arus DOL." },
  { "en": "Prinsip Soft Starter Motor?", "id": "Tegangan Naik Bertahap Halus." },
  { "en": "Apa Itu GOOSE Message IEC 61850?", "id": "Sinyal Event Cepat Antar Relay." },
  { "en": "Apa Itu Sampled Values (SV)?", "id": "Data Digital Gelombang Arus Tegangan." },
  { "en": "Apa Itu Merging Unit (MU)?", "id": "Pengubah Analog CT PT Ke Digital." },
  { "en": "Apa Itu Station Bus IEC 61850?", "id": "Jaringan Komunikasi Level Kontrol Gardu." },
  { "en": "Apa Itu Process Bus IEC 61850?", "id": "Jaringan Komunikasi Level Sensor Gardu." },
  { "en": "Apa Itu IED Capability Description (ICD)?", "id": "File Deskripsi Kemampuan Bawaan IED." },
  { "en": "Apa Itu Substation Configuration Description (SCD)?", "id": "File Konfigurasi Seluruh Sistem Gardu." },
  { "en": "Apa Itu Configured IED Description (CID)?", "id": "File Setelan Khusus Satu IED." },
  { "en": "Apa Itu Report Control Block?", "id": "Pengaturan Kirim Data Ke SCADA." },
  { "en": "Apa Itu Buffered Report?", "id": "Simpan Data Saat Koneksi Putus." },
  { "en": "Apa Itu Unbuffered Report?", "id": "Data Hilang Saat Koneksi Putus." },
  { "en": "Apa Itu Time Sync PTP?", "id": "Sinkronisasi Waktu Presisi Mikro Detik." },
  { "en": "Apa Itu Parallel Redundancy Protocol (PRP)?", "id": "Duplikasi Paket Jaringan Tanpa Jeda." },
  { "en": "Apa Itu High Availability Seamless Redundancy?", "id": "Topologi Cincin Redundan Tanpa Jeda." },
  { "en": "Apa Itu Interharmonics Power Quality?", "id": "Frekuensi Bukan Kelipatan Bulat Fundamental." },
  { "en": "Apa Itu Subharmonics?", "id": "Frekuensi Di Bawah 50 Hertz." },
  { "en": "Apa Itu Voltage Notch?", "id": "Cacat Tegangan Akibat Komutasi SCR." },
  { "en": "Apa Itu DC Offset Pada AC?", "id": "Komponen Arus Searah Dalam Gelombang." },
  { "en": "Apa Itu Voltage Unbalance Factor?", "id": "Rasio Komponen Negatif Dan Positif." },
  { "en": "Apa Itu Short Term Flicker (Pst)?", "id": "Indeks Kedipan Cahaya 10 Menit." },
  { "en": "Apa Itu Long Term Flicker (Plt)?", "id": "Indeks Kedipan Cahaya 2 Jam." },
  { "en": "Apa Itu ITIC Curve?", "id": "Kurva Toleransi Peralatan Teknologi Informasi." },
  { "en": "Apa Itu SEMI F47 Curve?", "id": "Kurva Toleransi Peralatan Semikonduktor." },
  { "en": "Apa Itu Characteristic Impedance Zo?", "id": "Impedansi Saluran Transmisi Tanpa Rugi." },
  { "en": "Apa Itu Velocity of Propagation (VoP)?", "id": "Kecepatan Sinyal Dalam Kabel Data." },
  { "en": "Apa Itu Return Loss Kabel?", "id": "Ukuran Pantulan Sinyal Akibat Impedansi." },
  { "en": "Apa Itu Insertion Loss Kabel?", "id": "Pelemahan Sinyal Sepanjang Kabel." },
  { "en": "Apa Itu Near End Crosstalk (NEXT)?", "id": "Gangguan Sinyal Di Ujung Pengirim." },
  { "en": "Apa Itu Far End Crosstalk (FEXT)?", "id": "Gangguan Sinyal Di Ujung Penerima." },
  { "en": "Apa Itu Attenuation to Crosstalk Ratio?", "id": "Selisih Kekuatan Sinyal Dan Gangguan." },
  { "en": "Apa Itu Delay Skew?", "id": "Beda Waktu Tiba Antar Pasangan." },
  { "en": "Apa Itu Shielding Effectiveness?", "id": "Kemampuan Kabel Menolak Noise Luar." },
  { "en": "Apa Itu Twisted Pair Pitch?", "id": "Jarak Kisar Pilinan Kabel Data." },
  { "en": "Apa Itu Plenum Rated Cable?", "id": "Kabel Tahan Api Ruang Plafon." },
  { "en": "Apa Itu Riser Rated Cable?", "id": "Kabel Jalur Vertikal Antar Lantai." },
  { "en": "Apa Itu Restricted Earth Fault (REF)?", "id": "Proteksi Gangguan Tanah Terbatas Trafo." },
  { "en": "Apa Itu High Impedance REF?", "id": "Menggunakan Resistor Stabilisasi Seri." },
  { "en": "Apa Itu Low Impedance REF?", "id": "Menggunakan Algoritma Digital Komparasi." },
  { "en": "Apa Itu CT Saturation Detection?", "id": "Deteksi Inti CT Jenuh Magnet." },
  { "en": "Apa Itu Harmonic Restraint Differential?", "id": "Cegah Trip Saat Inrush Trafo." },
  { "en": "Apa Itu Vector Shift Protection?", "id": "Deteksi Perubahan Fasa Tiba Tiba." },
  { "en": "Apa Itu ROCOF Protection?", "id": "Deteksi Laju Perubahan Frekuensi Cepat." },
  { "en": "Apa Itu Directional Overcurrent 67?", "id": "Proteksi Arus Lebih Berarah." },
  { "en": "Apa Itu Directional Power 32?", "id": "Proteksi Daya Balik Generator." },
  { "en": "Apa Itu Negative Sequence 46?", "id": "Proteksi Beban Tidak Seimbang Motor." },
  { "en": "Apa Itu Thermal Overload 49?", "id": "Proteksi Panas Berdasarkan Model Arus." },
  { "en": "Apa Itu Breaker Failure 50BF?", "id": "Trip Cadangan Jika Breaker Macet." },
  { "en": "Apa Itu Trip Circuit Supervision 74?", "id": "Pantau Kesehatan Jalur Kabel Trip." },
  { "en": "Apa Itu Lockout Relay 86?", "id": "Kunci Sistem Wajib Reset Manual." },
  { "en": "Apa Itu Differential Busbar 87B?", "id": "Proteksi Hubung Singkat Rel Daya." },
  { "en": "Apa Itu Check Zone Busbar?", "id": "Verifikasi Tambahan Sebelum Trip Busbar." },
  { "en": "Apa Itu End Fault Protection?", "id": "Proteksi Daerah Mati Antara Breaker." },
  { "en": "Apa Itu Stub Protection?", "id": "Proteksi Sisa Saluran Saat Terbuka." },
  { "en": "Apa Itu Auto Recloser 79?", "id": "Menutup Breaker Otomatis Setelah Gangguan." },
  { "en": "Apa Itu Dead Time Recloser?", "id": "Waktu Tunggu Sebelum Tutup Kembali." },
  { "en": "Apa Itu Reclaim Time Recloser?", "id": "Waktu Reset Jika Reclose Sukses." },
  { "en": "Apa Itu Synchrocheck 25?", "id": "Cek Kesamaan Fasa Sebelum Paralel." },
  { "en": "Apa Itu Under Frequency 81U?", "id": "Proteksi Load Shedding Frekuensi Rendah." },
  { "en": "Apa Itu Over Fluxing 24?", "id": "Proteksi Tegangan Per Hertz Tinggi." },
  { "en": "Apa Itu Rotor Earth Fault 64R?", "id": "Deteksi Kebocoran Tanah Lilitan Rotor." },
  { "en": "Apa Itu Stator Earth Fault 64S?", "id": "Deteksi Kebocoran Tanah Lilitan Stator." },
  { "en": "Apa Itu 100% Stator Earth Fault?", "id": "Proteksi Seluruh Lilitan Termasuk Netral." },
  { "en": "Apa Itu Inadvertent Energization?", "id": "Generator Mati Tiba Tiba Bertegangan." },
  { "en": "Apa Itu Pole Slipping 78?", "id": "Lepas Sinkronisasi Rotor Dan Stator." },
  { "en": "Apa Itu Out Of Step Protection?", "id": "Nama Lain Pole Slipping Protection." },
  { "en": "Apa Itu Loss Of Field 40?", "id": "Hilangnya Arus Penguat Medan Rotor." },
  { "en": "Apa Itu VT Fuse Failure?", "id": "Deteksi Sekering Trafo Tegangan Putus." },
  { "en": "Apa Itu CT Circuit Supervision?", "id": "Deteksi Kabel Trafo Arus Putus." },
  { "en": "Apa Itu Communication Aided Protection?", "id": "Proteksi Dibantu Sinyal Jarak Jauh." },
  { "en": "Apa Itu Permissive Transfer Trip?", "id": "Trip Jika Kedua Ujung Setuju." },
  { "en": "Apa Itu Blocking Scheme?", "id": "Sinyal Tahan Trip Dari Lawan." },
  { "en": "Apa Itu Direct Transfer Trip?", "id": "Kirim Perintah Trip Tanpa Syarat." },
  { "en": "Apa Itu Line Differential 87L?", "id": "Bandingkan Arus Ujung Ke Ujung." },
  { "en": "Apa Itu Phase Comparison Protection?", "id": "Bandingkan Sudut Fasa Ujung Saluran." },
  { "en": "Apa Itu Power Swing Blocking?", "id": "Cegah Trip Saat Ayunan Daya." },
  { "en": "Apa Itu Switch On To Fault?", "id": "Trip Seketika Saat Menutup Breaker." },
  { "en": "Apa Itu Zone Selective Interlocking?", "id": "Koordinasi Waktu Trip Logika Cepat." },
  { "en": "Apa Itu Arc Flash Detection?", "id": "Sensor Cahaya Kilat Busur Api." },
  { "en": "Apa Itu High Impedance Fault?", "id": "Gangguan Tanah Arus Sangat Kecil." },
  { "en": "Apa Itu Incipient Fault Detection?", "id": "Deteksi Gangguan Awal Berkembang Lambat." },
  { "en": "Apa Itu Fault Locator?", "id": "Hitung Jarak Lokasi Gangguan Kabel." },
  { "en": "Apa Itu Disturbance Recorder?", "id": "Perekam Gelombang Saat Terjadi Gangguan." },
  { "en": "Apa Itu Sequence of Events?", "id": "Catatan Urutan Waktu Kejadian Milidetik." },
  { "en": "Apa Itu Digital Input Debounce?", "id": "Filter Getaran Sinyal Masukan Digital." },
  { "en": "Apa Itu Output Relay Latching?", "id": "Relay Keluaran Mengunci Posisi." },
  { "en": "Apa Itu Watchdog Contact?", "id": "Indikasi Kesehatan Internal Relay Proteksi." },
  { "en": "Apa Itu IRIG-B Time Code?", "id": "Standar Sinyal Waktu GPS Gardu." },
  { "en": "Apa Itu SNTP Time Sync?", "id": "Sinkronisasi Waktu Lewat Jaringan LAN." },
  { "en": "Apa Itu Fiber Optic Port?", "id": "Port Komunikasi Data Cahaya." },
  { "en": "Apa Itu Redundant Power Supply?", "id": "Dua Sumber Daya Cadangan Alat." },
  { "en": "Apa Itu HMI Front Panel?", "id": "Layar Tombol Di Muka Relay." },
  { "en": "Apa Itu Test Plug Handle?", "id": "Alat Isolasi Sirkuit Untuk Pengujian." },
  { "en": "Apa Itu Shorting Link CT?", "id": "Jumper Pengaman Arus Saat Buka." },
  { "en": "Apa Itu IP54 Protection Class?", "id": "Tahan Debu Dan Semprotan Air." },
  { "en": "Apa Itu EMC Compliance?", "id": "Ketahanan Terhadap Gangguan Elektromagnetik." },
  { "en": "Apa Itu Vibration Test IEC?", "id": "Uji Ketahanan Getaran Mekanik Alat." },
  { "en": "Apa Itu Bump Test?", "id": "Uji Guncangan Mekanik Berulang." },
  { "en": "Apa Itu KNX Bus Voltage?", "id": "29 Volt DC Nominal." },
  { "en": "Apa Itu DALI Bus Voltage?", "id": "Sekitar 16 Volt DC." },
  { "en": "Apa Itu Twisted Pair KNX?", "id": "Kabel Data Hijau Standar." },
  { "en": "Apa Itu Group Address KNX?", "id": "Alamat Logika Fungsi Kontrol." },
  { "en": "Apa Itu Physical Address KNX?", "id": "Alamat Unik Perangkat Keras." },
  { "en": "Apa Itu ETS Software?", "id": "Software Komisioning Sistem KNX." },
  { "en": "Apa Itu DALI Short Address?", "id": "Alamat Unik Lampu 0-63." },
  { "en": "Apa Itu DALI Group Address?", "id": "Pengelompokan Lampu Hingga 16." },
  { "en": "Apa Itu Scene DALI?", "id": "Preset Level Cahaya Tersimpan." },
  { "en": "Apa Itu Gateway KNX DALI?", "id": "Penghubung Protokol Gedung Lampu." },
  { "en": "Apa Itu BACnet MS/TP?", "id": "Protokol Gedung Lewat Serial RS485." },
  { "en": "Apa Itu BACnet IP?", "id": "Protokol Gedung Lewat Ethernet." },
  { "en": "Apa Itu LonWorks Neuron ID?", "id": "ID Unik Chip Echelon." },
  { "en": "Apa Itu Modbus RTU Parity?", "id": "Cek Error Ganjil Genap None." },
  { "en": "Apa Itu Modbus TCP Port?", "id": "Port 502 Standar IANA." },
  { "en": "Apa Itu Profinet Conformance Class?", "id": "Tingkat Fitur Jaringan Siemens." },
  { "en": "Apa Itu GSDML File?", "id": "Deskripsi Perangkat Profinet XML." },
  { "en": "Apa Itu EDS File?", "id": "Deskripsi Perangkat DeviceNet EthernetIP." },
  { "en": "Apa Itu CIP Motion?", "id": "Profil Gerak Lewat EthernetIP." },
  { "en": "Apa Itu Sercos III?", "id": "Bus Gerak Real Time Ethernet." },
  { "en": "Apa Itu Powerlink Protocol?", "id": "Ethernet Real Time Open Source." },
  { "en": "Apa Itu EtherCAT Slave Controller?", "id": "Chip Khusus Proses Data Cepat." },
  { "en": "Apa Itu Distributed Clock EtherCAT?", "id": "Sinkronisasi Waktu Presisi Nanodetik." },
  { "en": "Apa Itu Isochronous Mode?", "id": "Sinkronisasi Siklus PLC Dan Drive." },
  { "en": "Apa Itu Jitter Komunikasi?", "id": "Variasi Waktu Kedatangan Data." },
  { "en": "Apa Itu Cycle Time Bus?", "id": "Waktu Satu Putaran Data." },
  { "en": "Apa Itu Bandwidth Usage?", "id": "Persentase Kapasitas Jaringan Terpakai." },
  { "en": "Apa Itu Network Topology Ring?", "id": "Kabel Membentuk Lingkaran Redundan." },
  { "en": "Apa Itu Network Topology Star?", "id": "Kabel Terpusat Ke Switch." },
  { "en": "Apa Itu Network Topology Line?", "id": "Kabel Sambung Menyambung Seri." },
  { "en": "Apa Itu Daisy Chain Wiring?", "id": "Istilah Lain Topologi Line." },
  { "en": "Apa Itu Termination Resistor?", "id": "Peredam Pantulan Sinyal Ujung." },
  { "en": "Apa Itu Shield Grounding?", "id": "Pembumian Pelindung Kabel Data." },
  { "en": "Apa Itu Ground Loop Noise?", "id": "Arus Gangguan Beda Potensial Tanah." },
  { "en": "Apa Itu Equipotential Bonding?", "id": "Menyamakan Potensial Grounding Sistem." },
  { "en": "Apa Itu EMC Gland?", "id": "Gland Kabel Kontak Shield 360." },
  { "en": "Apa Itu Ferrite Core?", "id": "Cincin Magnet Peredam Frekuensi Tinggi." },
  { "en": "Apa Itu Twisted Pair Cable?", "id": "Kabel Pilin Tolak Noise Induksi." },
  { "en": "Apa Itu Characteristic Impedance?", "id": "Impedansi Saluran Transmisi Kabel." },
  { "en": "Apa Itu Return Loss Cable?", "id": "Sinyal Pantul Akibat Cacat Kabel." },
  { "en": "Apa Itu Attenuation Cable?", "id": "Pelemahan Sinyal Sepanjang Kabel." },
  { "en": "Apa Itu NEXT Crosstalk?", "id": "Gangguan Sinyal Ujung Pengirim." },
  { "en": "Apa Itu Cat 6 Cable?", "id": "Kabel Ethernet Gigabit 250MHz." },
  { "en": "Apa Itu Cat 6A Cable?", "id": "Kabel Ethernet 10 Gigabit 500MHz." },
  { "en": "Apa Itu Cat 7 Cable?", "id": "Kabel Shielded Pasangan Individu." },
  { "en": "Apa Itu Fiber Optic Multimode?", "id": "Inti Besar Jarak Pendek." },
  { "en": "Apa Itu Fiber Optic Single Mode?", "id": "Inti Kecil Jarak Jauh." },
  { "en": "Apa Itu SFP Transceiver?", "id": "Modul Optik Plug And Play." },
  { "en": "Apa Itu MPO Connector?", "id": "Konektor Multi Serat Optik Padat." },
  { "en": "Apa Itu OTDR Trace?", "id": "Grafik Pantulan Cahaya Kabel Optik." },
  { "en": "Apa Itu Fusion Splicing?", "id": "Menyambung Optik Dengan Las Kaca." },
  { "en": "Apa Itu Macrobend Loss?", "id": "Rugi Cahaya Akibat Tekukan Kabel." },
  { "en": "Apa Itu Microbend Loss?", "id": "Rugi Cahaya Tekanan Fisik Kecil." },
  { "en": "Apa Itu Optical Power Budget?", "id": "Perhitungan Total Rugi Daya Cahaya." },
  { "en": "Apa Itu Receiver Sensitivity?", "id": "Daya Cahaya Minimal Diterima Alat." },
  { "en": "Apa Itu WDM Technology?", "id": "Kirim Banyak Warna Satu Kabel." },
  { "en": "Apa Itu CWDM?", "id": "WDM Jarak Kanal Lebar Murah." },
  { "en": "Apa Itu DWDM?", "id": "WDM Jarak Kanal Sempit Padat." },
  { "en": "Apa Itu PON (Passive Optical Network)?", "id": "Jaringan Fiber Ke Rumah Pasif." },
  { "en": "Apa Itu OLT (Optical Line Terminal)?", "id": "Pusat Sentral Jaringan PON." },
  { "en": "Apa Itu ONU (Optical Network Unit)?", "id": "Modem Fiber Di Sisi Pelanggan." },
  { "en": "Apa Itu Splitter Ratio?", "id": "Pembagian Cahaya Satu Ke Banyak." },
  { "en": "Apa Itu Motor Servo Inertia?", "id": "Kelembaman Rotor Motor Servo." },
  { "en": "Apa Itu Inertia Ratio?", "id": "Rasio Beban Dan Motor Ideal." },
  { "en": "Apa Itu Torque Density?", "id": "Kekuatan Torsi Per Volume Motor." },
  { "en": "Apa Itu Cogging Torque?", "id": "Torsi Denyut Akibat Magnet Rotor." },
  { "en": "Apa Itu Torque Ripple?", "id": "Fluktuasi Torsi Saat Berputar." },
  { "en": "Apa Itu Back EMF Constant?", "id": "Tegangan Balik Per Kecepatan." },
  { "en": "Apa Itu Torque Constant?", "id": "Torsi Per Ampere Arus." },
  { "en": "Apa Itu Resolver Feedback?", "id": "Sensor Posisi Tahan Panas Getaran." },
  { "en": "Apa Itu Absolute Encoder?", "id": "Posisi Tetap Tahu Saat Mati." },
  { "en": "Apa Itu Incremental Encoder?", "id": "Perlu Homing Saat Baru Nyala." },
  { "en": "Apa Itu Multi Turn Encoder?", "id": "Menghitung Jumlah Putaran Penuh." },
  { "en": "Apa Itu Biss Interface?", "id": "Protokol Serial Encoder Terbuka Cepat." },
  { "en": "Apa Itu EnDat Interface?", "id": "Protokol Serial Encoder Heidenhain." },
  { "en": "Apa Itu SSI Interface?", "id": "Synchronous Serial Interface Encoder." },
  { "en": "Apa Itu Hall Sensor Commutation?", "id": "Deteksi Kutub Magnet Untuk Switching." },
  { "en": "Apa Itu Field Oriented Control?", "id": "Kontrol Vektor Presisi Motor AC." },
  { "en": "Apa Itu Flux Weakening?", "id": "Putaran Tinggi Torsi Rendah." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Mengembalikan Energi Saat Pengereman." },
  { "en": "Apa Itu Dynamic Braking?", "id": "Membuang Energi Ke Resistor Panas." },
  { "en": "Apa Itu DC Injection Braking?", "id": "Menahan Poros Dengan Arus DC." },
  { "en": "Apa Itu Safe Torque Off?", "id": "Fungsi Safety Memutus Torsi." },
  { "en": "Apa Itu Safe Stop 1?", "id": "Berhenti Terkendali Lalu Putus Daya." },
  { "en": "Apa Itu Safe Operating Stop?", "id": "Menahan Posisi Dengan Daya Aktif." },
  { "en": "Apa Itu Safely Limited Speed?", "id": "Membatasi Kecepatan Maksimal Aman." },
  { "en": "Apa Itu DC Bus Voltage?", "id": "Tegangan Kapasitor Utama Inverter." },
  { "en": "Apa Itu PWM Carrier Frequency?", "id": "Frekuensi Switching Transistor Inverter." },
  { "en": "Apa Itu dv/dt Filter?", "id": "Mengurangi Lonjakan Tegangan Output." },
  { "en": "Apa Itu Sinusoidal Filter?", "id": "Mengubah PWM Menjadi Sinus Murni." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Meredam Arus Bocor Bearing Motor." },
  { "en": "Apa Itu EMC Filter Input?", "id": "Mencegah Noise Masuk Jala Jala." },
  { "en": "Apa Itu Harmonics THD?", "id": "Total Distorsi Gelombang Arus Tegangan." },
  { "en": "Apa Itu Line Reactor?", "id": "Induktor Peredam Harmonisa Input." },
  { "en": "Apa Itu Active Front End?", "id": "Inverter Input Regeneratif Rendah Harmonisa." },
  { "en": "Apa Itu Matrix Converter?", "id": "Konverter AC AC Tanpa DC Link." },
  { "en": "Apa Itu Cycloconverter?", "id": "Pengubah Frekuensi AC AC Langsung." },
  { "en": "Apa Itu Load Commutated Inverter?", "id": "Inverter Thyristor Motor Daya Besar." },
  { "en": "Apa Itu Voltage Source Inverter?", "id": "Inverter Sumber Tegangan Kapasitor DC." },
  { "en": "Apa Itu Current Source Inverter?", "id": "Inverter Sumber Arus Induktor DC." },
  { "en": "Apa Itu Transformasi Laplace?", "id": "Ubah Domain Waktu Ke Frekuensi Kompleks." },
  { "en": "Apa Itu Deret Fourier?", "id": "Urai Sinyal Periodik Jadi Sinusoidal." },
  { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Hitung Spektrum Frekuensi." },
  { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Output Terhadap Input Laplace." },
  { "en": "Apa Itu Zero State Response?", "id": "Respon Sistem Tanpa Energi Awal." },
  { "en": "Apa Itu Zero Input Response?", "id": "Respon Sistem Hanya Energi Awal." },
  { "en": "Apa Itu State Estimation Power System?", "id": "Filter Error Data Pengukuran Meter." },
  { "en": "Apa Itu Contingency Analysis N-1?", "id": "Simulasi Lepas Satu Elemen Grid." },
  { "en": "Apa Itu Optimal Power Flow?", "id": "Aliran Daya Dengan Biaya Termurah." },
  { "en": "Apa Itu Bus Admittance Matrix?", "id": "Matriks Y-Bus Sistem Tenaga." },
  { "en": "Apa Itu Jacobian Matrix Load Flow?", "id": "Matriks Turunan Parsial Newton Raphson." },
  { "en": "Apa Itu Swing Bus?", "id": "Penyeimbang Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu Partial Discharge Detection?", "id": "Sensor UHF Atau Akustik Ultrasonik." },
  { "en": "Apa Itu Tan Delta Diagnosis?", "id": "Ukur Rugi Dielektrik Isolasi Trafo." },
  { "en": "Apa Itu Dissolved Gas Analysis Key Gas?", "id": "Identifikasi Jenis Gangguan Internal Trafo." },
  { "en": "Apa Itu Breakdown Voltage Oil Standard?", "id": "Minimal 30 kV Per 2,5mm." },
  { "en": "Apa Itu Impulse Test Waveform?", "id": "1,2 Garis Miring 50 Mikrodetik." },
  { "en": "Apa Itu Creepage Distance Standard?", "id": "Jarak Rambat Sesuai Polusi Lingkungan." },
  { "en": "Apa Fungsi Corona Ring?", "id": "Meratakan Distribusi Medan Listrik Ujung." },
  { "en": "Apa Kelebihan GIS Substation?", "id": "Ukuran Kecil Dan Bebas Perawatan." },
  { "en": "Apa Sifat Gas SF6?", "id": "Isolator Gas Elektronegatif Sangat Baik." },
  { "en": "Apa Fungsi SCADA RTU?", "id": "Mengirim Data Lapangan Ke Master." },
  { "en": "Apa Itu PLC Scan Time?", "id": "Waktu Satu Siklus Eksekusi Program." },
  { "en": "Apa Itu PID Ziegler Nichols?", "id": "Metode Osilasi Mencari Parameter Kritis." },
  { "en": "Apa Itu Industrial Robot 6 Axis?", "id": "Robot Lengan Enam Derajat Kebebasan." },
  { "en": "Apa Itu Machine Vision OCR?", "id": "Membaca Karakter Teks Secara Otomatis." },
  { "en": "Apa Fungsi Lidar Sensor?", "id": "Pemetaan Navigasi Robot Otonom." },
  { "en": "Apa Itu Encoder Quadrature Signal?", "id": "Dua Sinyal Beda Fasa 90." },
  { "en": "Apa Itu Servo Motor Feedback?", "id": "Wajib Ada Sensor Posisi Encoder." },
  { "en": "Apa Itu Stepper Motor Microstepping?", "id": "Membagi Langkah Menjadi Lebih Halus." },
  { "en": "Apa Efek VFD Carrier Frequency?", "id": "Suara Motor Halus Tapi Panas." },
  { "en": "Apa Efek Pemanasan Harmonisa?", "id": "Panas Berlebih Pada Trafo Kabel." },
  { "en": "Apa Itu Power Factor Correction Capacitor?", "id": "Mengurangi Arus Reaktif Dari Sumber." },
  { "en": "Apa Itu Active Harmonic Filter?", "id": "Inverter Penghilang Arus Harmonisa Beban." },
  { "en": "Apa Itu Battery SOC Estimation?", "id": "Perkiraan Sisa Kapasitas Baterai Persen." },
  { "en": "Apa Itu Battery SOH Definition?", "id": "Kesehatan Baterai Dibanding Kondisi Baru." },
  { "en": "Apa Itu BMS Passive Balancing?", "id": "Buang Energi Sel Tinggi Resistor." },
  { "en": "Apa Itu BMS Active Balancing?", "id": "Pindah Energi Antar Sel Baterai." },
  { "en": "Apa Fungsi Solar Panel MPPT?", "id": "Melacak Titik Daya Maksimum Panel." },
  { "en": "Apa Itu Inverter Anti Islanding?", "id": "Mati Saat Jaringan PLN Padam." },
  { "en": "Apa Standar Tahanan Grounding?", "id": "Di Bawah 5 Ohm Untuk Umum." },
  { "en": "Apa Bahaya Step Voltage?", "id": "Tegangan Antara Dua Kaki Melangkah." },
  { "en": "Apa Bahaya Touch Voltage?", "id": "Tegangan Antara Tangan Dan Kaki." },
  { "en": "Apa Itu Rolling Sphere Method?", "id": "Metode Desain Proteksi Petir Bola." },
  { "en": "Apa Itu Surge Arrester MOV?", "id": "Metal Oxide Varistor Tahan Lonjakan." },
  { "en": "Apa Itu PUE Data Center?", "id": "Efektivitas Penggunaan Daya Pusat Data." },
  { "en": "Apa Itu UPS Double Conversion?", "id": "Listrik Selalu Lewat Baterai Inverter." },
  { "en": "Apa Itu Static Transfer Switch?", "id": "Pindah Sumber Daya Tanpa Jeda." },
  { "en": "Apa Itu Generator Droop Control?", "id": "Berbagi Beban Paralel Secara Proporsional." },
  { "en": "Apa Itu Generator Isochronous Control?", "id": "Frekuensi Tetap Walau Beban Berubah." },
  { "en": "Apa Itu Excitation System AVR?", "id": "Mengatur Tegangan Output Generator Stabil." },
  { "en": "Apa Itu Reverse Power Relay?", "id": "Mencegah Generator Berputar Jadi Motor." },
  { "en": "Apa Itu Loss Of Field Relay?", "id": "Proteksi Hilang Arus Penguat Medan." },
  { "en": "Apa Itu Negative Sequence Relay?", "id": "Proteksi Beban Tidak Seimbang Generator." },
  { "en": "Apa Itu Transformer Differential Relay?", "id": "Proteksi Hubung Singkat Internal Trafo." },
  { "en": "Apa Fungsi Buchholz Relay?", "id": "Deteksi Gas Akibat Gangguan Internal." },
  { "en": "Apa Itu Restricted Earth Fault?", "id": "Proteksi Gangguan Tanah Belitan Terbatas." },
  { "en": "Apa Itu Distance Relay Zone 1?", "id": "Trip Instan 80 Persen Saluran." },
  { "en": "Apa Itu Distance Relay Zone 2?", "id": "Trip Tunda Sisa Saluran Depan." },
  { "en": "Apa Itu Power Line Carrier?", "id": "Komunikasi Lewat Kabel Tegangan Tinggi." },
  { "en": "Apa Itu Optical Ground Wire?", "id": "Kabel Tanah Berisi Serat Optik." },
  { "en": "Apa Itu Substation Automation IEC 61850?", "id": "Standar Komunikasi Digital Gardu Induk." },
  { "en": "Apa Fungsi GOOSE Message?", "id": "Kirim Sinyal Trip Cepat Ethernet." },
  { "en": "Apa Fungsi Sampled Values?", "id": "Kirim Data Analog Arus Tegangan." },
  { "en": "Apa Fungsi Merging Unit?", "id": "Antarmuka CT PT Ke Digital." },
  { "en": "Apa Itu Time Synchronization PTP?", "id": "Sinkronisasi Waktu Presisi Mikro Detik." },
  { "en": "Apa Itu Cybersecurity IEC 62443?", "id": "Standar Keamanan Sistem Kontrol Industri." },
  { "en": "Apa Itu Industrial Firewall?", "id": "Pembatas Akses Jaringan Otomasi Pabrik." },
  { "en": "Apa Itu Air Gap Security?", "id": "Pemisahan Fisik Jaringan Tanpa Kabel." },
  { "en": "Apa Itu Modbus TCP Port?", "id": "Port 502 Standar Komunikasi Modbus." },
  { "en": "Apa Itu DNP3 Protocol Usage?", "id": "Telemetri Jarak Jauh Gardu Induk." },
  { "en": "Apa Itu MQTT Protocol Usage?", "id": "Kirim Data IoT Ringan Cepat." },
  { "en": "Apa Itu LoRaWAN Range?", "id": "Komunikasi Data Jarak Jauh Hemat." },
  { "en": "Apa Itu NB-IoT Connectivity?", "id": "Internet Of Things Jaringan Seluler." },
  { "en": "Apa Manfaat Edge Computing?", "id": "Proses Data Cepat Di Lokasi." },
  { "en": "Apa Manfaat Cloud Computing?", "id": "Penyimpanan Data Besar Dan Analisis." },
  { "en": "Apa Itu 5G Low Latency?", "id": "Respon Cepat Untuk Kontrol Realtime." },
  { "en": "Apa Itu Fiber Optic Single Mode?", "id": "Jarak Jauh Inti Kaca Kecil." },
  { "en": "Apa Itu Fiber Optic Multi Mode?", "id": "Jarak Pendek Inti Kaca Besar." },
  { "en": "Apa Fungsi OTDR?", "id": "Deteksi Lokasi Putus Kabel Optik." },
  { "en": "Berapa Batas Splicing Loss?", "id": "Maksimal 0,1 dB Per Sambungan." },
  { "en": "Apa Itu Link Budget Calculation?", "id": "Hitung Total Redaman Daya Sinyal." },
  { "en": "Apa Itu Antenna Gain dBi?", "id": "Penguatan Sinyal Dibanding Antena Isotropik." },
  { "en": "Berapa Nilai VSWR Ideal?", "id": "Satu Banding Satu Tanpa Pantulan." },
  { "en": "Apa Itu Return Loss?", "id": "Daya Yang Kembali Ke Sumber." },
  { "en": "Apa Itu Impedance Matching 50 Ohm?", "id": "Transfer Daya Maksimum Sistem RF." },
  { "en": "Apa Itu Skin Effect Depth?", "id": "Arus Mengalir Di Permukaan Konduktor." },
  { "en": "Apa Itu Proximity Effect Cable?", "id": "Arus Berkumpul Akibat Kabel Berdekatan." },
  { "en": "Apa Karakteristik Superkonduktor?", "id": "Hambatan Nol Pada Suhu Kritis." },
  { "en": "Apa Itu Semiconductor Bandgap?", "id": "Energi Elektron Pindah Pita Valensi." },
  { "en": "Apa Itu PN Junction Diode?", "id": "Pertemuan Semikonduktor Positif Dan Negatif." },
  { "en": "Apa Mode Kerja Transistor BJT?", "id": "Cutoff Saturation Dan Active Region." },
  { "en": "Apa Fungsi Tegangan Gate MOSFET?", "id": "Pengendali Kanal Arus Drain Source." },
  { "en": "Bagaimana Kecepatan Switching IGBT?", "id": "Lebih Lambat Dari MOSFET." },
  { "en": "Apa Itu Thyristor Latching Current?", "id": "Arus Minimal Agar Tetap On." },
  { "en": "Apa Fungsi Triac?", "id": "Pengendali Daya AC Dua Arah." },
  { "en": "Apa Itu Diode Bridge Rectifier?", "id": "Penyearah Gelombang Penuh Empat Dioda." },
  { "en": "Apa Efek Capacitor ESR?", "id": "Panas Akibat Hambatan Seri Internal." },
  { "en": "Apa Itu Inductor Saturation Current?", "id": "Nilai Induktansi Turun Saat Arus Besar." },
  { "en": "Apa Warna Toleransi Resistor Emas?", "id": "Toleransi Lima Persen." },
  { "en": "Apa Itu Commutation Failure High Voltage Direct Current?", "id": "Gagal Memadamkan Thyristor Saat Inversi." },
  { "en": "Apa Itu Voltage Dependent Current Limit?", "id": "Batas Arus Turun Saat Tegangan Turun." },
  { "en": "Apa Itu Power Oscillation Damping?", "id": "Meredam Ayunan Daya Antar Area." },
  { "en": "Apa Itu Subsynchronous Resonance?", "id": "Interaksi Turbin Dan Kapasitor Seri." },
  { "en": "Apa Itu Torsional Interaction?", "id": "Getaran Mekanik Poros Akibat Listrik." },
  { "en": "Apa Itu Induction Generator Effect?", "id": "Generator Sinkron Berperilaku Seperti Induksi." },
  { "en": "Apa Itu Grid Code Compliance?", "id": "Memenuhi Aturan Sambungan Jaringan." },
  { "en": "Apa Itu Fault Ride Through Capability?", "id": "Tetap Terhubung Saat Gangguan Sesaat." },
  { "en": "Apa Itu Zero Voltage Ride Through?", "id": "Tahan Tegangan Nol Sesaat." },
  { "en": "Apa Itu High Voltage Ride Through?", "id": "Tahan Lonjakan Tegangan Sesaat." },
  { "en": "Apa Itu Reactive Power Capability Curve?", "id": "Batas Operasi Daya Reaktif Generator." },
  { "en": "Apa Itu Under Excitation Limiter?", "id": "Mencegah Generator Lepas Sinkron." },
  { "en": "Apa Itu Over Excitation Limiter?", "id": "Mencegah Panas Berlebih Rotor." },
  { "en": "Apa Itu Stator Current Limiter?", "id": "Mencegah Panas Berlebih Stator." },
  { "en": "Apa Itu Volts Per Hertz Limiter?", "id": "Mencegah Jenuh Inti Trafo." },
  { "en": "Apa Itu System Integrity Protection Scheme?", "id": "Proteksi Luas Mencegah Blackout." },
  { "en": "Apa Itu Under Frequency Load Shedding?", "id": "Lepas Beban Saat Frekuensi Turun." },
  { "en": "Apa Itu Under Voltage Load Shedding?", "id": "Lepas Beban Saat Tegangan Turun." },
  { "en": "Apa Itu Special Protection Scheme?", "id": "Skema Proteksi Kondisi Khusus." },
  { "en": "Apa Itu Wide Area Monitoring System?", "id": "Pantau Grid Luas Dengan PMU." },
  { "en": "Apa Itu Phasor Data Concentrator?", "id": "Pengumpul Data Dari Banyak PMU." },
  { "en": "Apa Itu Angle Stability Limit?", "id": "Batas Sudut Rotor Sebelum Lepas." },
  { "en": "Apa Itu Voltage Stability Limit?", "id": "Batas Daya Sebelum Tegangan Runtuh." },
  { "en": "Apa Itu Thermal Stability Limit?", "id": "Batas Arus Panas Kabel Transmisi." },
  { "en": "Apa Itu Dynamic Line Rating?", "id": "Kapasitas Kabel Sesuai Suhu Realtime." },
  { "en": "Apa Itu Sagging Conductor?", "id": "Lendutan Kabel Akibat Panas." },
  { "en": "Apa Itu Galloping Conductor?", "id": "Getaran Kabel Amplitudo Besar." },
  { "en": "Apa Itu Aeolian Vibration?", "id": "Getaran Kabel Frekuensi Tinggi Angin." },
  { "en": "Apa Itu Stockbridge Damper?", "id": "Alat Peredam Getaran Kabel." },
  { "en": "Apa Itu Spacer Damper?", "id": "Pemisah Kabel Bundle Redam Getar." },
  { "en": "Apa Itu Grading Ring Isolator?", "id": "Cincin Perata Medan Listrik Isolator." },
  { "en": "Apa Itu Corona Ring?", "id": "Cincin Mencegah Pendaran Korona." },
  { "en": "Apa Itu Arcing Horn?", "id": "Tanduk Logam Jalur Busur Api." },
  { "en": "Apa Itu Tower Footing Resistance?", "id": "Tahanan Tanah Kaki Menara." },
  { "en": "Apa Itu Counterpoise Earthing?", "id": "Kawat Tanah Paralel Saluran." },
  { "en": "Apa Itu Shield Wire?", "id": "Kawat Pelindung Petir Di Atas." },
  { "en": "Apa Itu Optical Ground Wire (OPGW)?", "id": "Kawat Tanah Berisi Fiber Optik." },
  { "en": "Apa Itu All Dielectric Self Supporting?", "id": "Kabel Fiber Optik Tanpa Logam." },
  { "en": "Apa Itu Composite Core Conductor?", "id": "Kabel Inti Komposit Ringan Kuat." },
  { "en": "Apa Itu High Temperature Low Sag?", "id": "Kabel Tahan Panas Lendutan Rendah." },
  { "en": "Apa Itu Gapless Surge Arrester?", "id": "Arrester Tanpa Celah Udara Seri." },
  { "en": "Apa Itu Metal Oxide Varistor?", "id": "Komponen Utama Arrester Modern." },
  { "en": "Apa Itu Discharge Counter?", "id": "Menghitung Jumlah Kerja Arrester." },
  { "en": "Apa Itu Leakage Current Monitor?", "id": "Pantau Kesehatan Arrester Online." },
  { "en": "Apa Itu Third Harmonic Leakage?", "id": "Indikator Penuaan Blok Varistor." },
  { "en": "Apa Itu Thermal Image Monitoring?", "id": "Deteksi Hotspot Sambungan Kabel." },
  { "en": "Apa Itu Dissolved Gas Analysis?", "id": "Deteksi Dini Gangguan Trafo Minyak." },
  { "en": "Apa Itu Duval Triangle?", "id": "Metode Diagnosa Jenis Gangguan Gas." },
  { "en": "Apa Itu Rogers Ratio?", "id": "Metode Rasio Gas Diagnosa Trafo." },
  { "en": "Apa Itu Furan Analysis?", "id": "Cek Degradasi Kertas Isolasi Trafo." },
  { "en": "Apa Itu Degree Of Polymerization?", "id": "Ukuran Kekuatan Mekanik Kertas." },
  { "en": "Apa Itu Moisture In Oil?", "id": "Kadar Air Dalam Minyak Trafo." },
  { "en": "Apa Itu Breakdown Voltage Test?", "id": "Uji Tegangan Tembus Minyak." },
  { "en": "Apa Itu Interfacial Tension Test?", "id": "Uji Tegangan Permukaan Minyak Air." },
  { "en": "Apa Itu Tan Delta Test?", "id": "Uji Faktor Daya Isolasi." },
  { "en": "Apa Itu Power Factor Tip Up?", "id": "Kenaikan Tan Delta Tegangan Tinggi." },
  { "en": "Apa Itu Recovery Voltage Measurement?", "id": "Uji Polarisasi Kertas Isolasi." },
  { "en": "Apa Itu Frequency Response Analysis?", "id": "Deteksi Pergeseran Mekanik Lilitan." },
  { "en": "Apa Itu Partial Discharge Measurement?", "id": "Deteksi Peluhatan Listrik Lokal." },
  { "en": "Apa Itu Acoustic Partial Discharge?", "id": "Deteksi Suara Ultrasonik PD." },
  { "en": "Apa Itu Ultra High Frequency PD?", "id": "Deteksi Gelombang Radio PD." },
  { "en": "Apa Itu Transient Earth Voltage?", "id": "Deteksi PD Permukaan Panel Metal." },
  { "en": "Apa Itu Contact Resistance Measurement?", "id": "Uji Hambatan Kontak Pemutus." },
  { "en": "Apa Itu Dynamic Contact Resistance?", "id": "Rekam Hambatan Saat Kontak Gerak." },
  { "en": "Apa Itu Breaker Timing Test?", "id": "Ukur Waktu Buka Tutup Kontak." },
  { "en": "Apa Itu Coil Signature Analysis?", "id": "Analisis Grafik Arus Koil Trip." },
  { "en": "Apa Itu Vacuum Bottle Integrity?", "id": "Uji Kevakuman Botol Pemutus Vakum." },
  { "en": "Apa Itu Sulfur Hexafluoride Purity?", "id": "Cek Kemurnian Gas Isolasi SF6." },
  { "en": "Apa Itu Sulfur Hexafluoride Dew Point?", "id": "Titik Embun Kelembaban Gas SF6." },
  { "en": "Apa Itu Decomposition Products SF6?", "id": "Zat Racun Sisa Busur Api." },
  { "en": "Apa Itu Current Transformer Saturation Curve?", "id": "Grafik Hubungan Tegangan Arus Eksitasi." },
  { "en": "Apa Itu Knee Point Voltage?", "id": "Titik Jenuh Inti Trafo Arus." },
  { "en": "Apa Itu Remanence Flux CT?", "id": "Sisa Magnetisme Inti Trafo Arus." },
  { "en": "Apa Itu Instrument Security Factor?", "id": "Batas Aman Arus Meter Analog." },
  { "en": "Apa Itu Accuracy Limit Factor?", "id": "Batas Akurasi CT Proteksi." },
  { "en": "Apa Itu Burden Current Transformer?", "id": "Beban Impedansi Sekunder CT." },
  { "en": "Apa Itu Class X Current Transformer?", "id": "CT Khusus Diferensial Impedansi Tinggi." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus Tanpa Inti Besi." },
  { "en": "Apa Itu Optical Current Transformer?", "id": "Sensor Arus Efek Faraday." },
  { "en": "Apa Itu Optical Voltage Transformer?", "id": "Sensor Tegangan Efek Pockels." },
  { "en": "Apa Itu Merging Unit?", "id": "Antarmuka Analog Ke Digital IEC61850." },
  { "en": "Apa Itu Process Bus?", "id": "Jaringan Data Sensor Ke Relay." },
  { "en": "Apa Itu Station Bus?", "id": "Jaringan Data Antar Relay SCADA." },
  { "en": "Apa Itu Sampled Values?", "id": "Data Digital Gelombang Arus Tegangan." },
  { "en": "Apa Itu GOOSE Message?", "id": "Sinyal Event Cepat Antar Relay." },
  { "en": "Apa Itu Precision Time Protocol?", "id": "Sinkronisasi Waktu Ethernet Mikrotik." },
  { "en": "Apa Itu Parallel Redundancy Protocol?", "id": "Kirim Data Dua Jalur Bersamaan." },
  { "en": "Apa Itu High Availability Seamless Redundancy?", "id": "Topologi Cincin Data Tanpa Putus." },
  { "en": "Apa Itu Role Based Access Control?", "id": "Hak Akses Sesuai Jabatan User." },
  { "en": "Apa Itu Security Event Logging?", "id": "Catatan Kejadian Keamanan Sistem." },
  { "en": "Apa Itu Firmware Signing?", "id": "Verifikasi Keaslian Update Perangkat." },
  { "en": "Apa Itu Supply Chain Security?", "id": "Keamanan Rantai Pasok Perangkat Keras." },
  { "en": "Apa Itu Vulnerability Management?", "id": "Pengelolaan Celah Keamanan Sistem." },
  { "en": "Apa Itu Patch Management?", "id": "Proses Update Perbaikan Software." },
  { "en": "Apa Itu Network Segmentation?", "id": "Memisahkan Jaringan Menjadi Zona Aman." },
  { "en": "Apa Itu Demilitarized Zone (DMZ)?", "id": "Area Netral Antara IT OT." },
  { "en": "Apa Itu Data Diode?", "id": "Alat Komunikasi Satu Arah Fisik." },
  { "en": "Apa Itu Intrusion Detection System?", "id": "Pendeteksi Serangan Jaringan Pasif." },
  { "en": "Apa Itu Intrusion Prevention System?", "id": "Pencegah Serangan Jaringan Aktif." },
  { "en": "Apa Itu Telegrapher's Equations?", "id": "Persamaan Gelombang Tegangan Arus Saluran." },
  { "en": "Apa Itu Propagation Constant Gamma?", "id": "Ukuran Perubahan Amplitudo Dan Fasa." },
  { "en": "Apa Itu Attenuation Constant Alpha?", "id": "Bagian Real Dari Konstanta Propagasi." },
  { "en": "Apa Itu Phase Constant Beta?", "id": "Bagian Imajiner Dari Konstanta Propagasi." },
  { "en": "Apa Itu Lossless Line Condition?", "id": "Resistansi Dan Konduktansi Nol." },
  { "en": "Apa Itu Distortionless Line?", "id": "Sinyal Tidak Cacat Sepanjang Saluran." },
  { "en": "Apa Itu Group Velocity?", "id": "Kecepatan Rambat Paket Gelombang." },
  { "en": "Apa Itu Phase Velocity?", "id": "Kecepatan Rambat Fasa Gelombang." },
  { "en": "Apa Itu Quarter Wave Transformer?", "id": "Penyesuai Impedansi Seperempat Gelombang." },
  { "en": "Apa Itu Stub Matching Single?", "id": "Satu Potongan Kabel Penyesuai Impedansi." },
  { "en": "Apa Itu Stub Matching Double?", "id": "Dua Potongan Kabel Jarak Tertentu." },
  { "en": "Apa Itu Dual Active Bridge?", "id": "Konverter DC DC Isolasi Dua Arah." },
  { "en": "Apa Itu Phase Shift Modulation?", "id": "Mengatur Daya Dengan Geser Fasa." },
  { "en": "Apa Itu LLC Resonant Converter?", "id": "Konverter Efisiensi Tinggi Soft Switching." },
  { "en": "Apa Itu Synchronous Rectification?", "id": "Ganti Dioda Output Dengan MOSFET." },
  { "en": "Apa Itu Interleaved Boost Converter?", "id": "Dua Boost Paralel Kurangi Ripple." },
  { "en": "Apa Itu Totem Pole PFC?", "id": "Koreksi Faktor Daya Tanpa Bridge." },
  { "en": "Apa Itu Bidirectional DC-DC Converter?", "id": "Konverter Arus Bolak Balik Baterai." },
  { "en": "Apa Itu Wireless Power Transfer Resonance?", "id": "Transfer Daya Frekuensi Resonansi Sama." },
  { "en": "Apa Itu Qi Wireless Standard?", "id": "Standar Pengisian Induktif Gadget." },
  { "en": "Apa Itu Robot Singularity?", "id": "Posisi Robot Macet Kehilangan Gerak." },
  { "en": "Apa Itu Jacobian Matrix Robot?", "id": "Matriks Kecepatan Sendi Dan Ujung." },
  { "en": "Apa Itu Forward Kinematics?", "id": "Hitung Posisi Ujung Dari Sudut." },
  { "en": "Apa Itu Delta Robot?", "id": "Robot Paralel Kecepatan Tinggi." },
  { "en": "Apa Itu Microshock Current?", "id": "Sengatan Listrik Langsung Ke Jantung." },
  { "en": "Apa Itu Macroshock Current?", "id": "Sengatan Listrik Melalui Kulit Luar." },
  { "en": "Apa Itu Applied Part Type B?", "id": "Bagian Alat Terhubung Grounding." },
  { "en": "Apa Itu Applied Part Type BF?", "id": "Bagian Alat Floating Tubuh Luar." },
  { "en": "Apa Itu Applied Part Type CF?", "id": "Bagian Alat Floating Jantung Langsung." },
  { "en": "Apa Itu Defibrillator Monophasic?", "id": "Kejut Jantung Satu Arah Arus." },
  { "en": "Apa Itu Defibrillator Biphasic?", "id": "Kejut Jantung Dua Arah Arus." },
  { "en": "Apa Itu Electrosurgical Unit (ESU)?", "id": "Pisau Bedah Listrik Frekuensi Tinggi." },
  { "en": "Apa Itu Pulse Oximeter?", "id": "Ukur Oksigen Darah Cahaya Merah." },
  { "en": "Apa Itu Photoplethysmogram (PPG)?", "id": "Sinyal Optik Volume Darah." },
  { "en": "Apa Itu ECG 12 Lead?", "id": "Rekam Jantung Dari 12 Sudut." },
  { "en": "Apa Itu EEG Brainwave?", "id": "Rekam Sinyal Listrik Otak." },
  { "en": "Apa Itu EMG Muscle Signal?", "id": "Rekam Sinyal Listrik Otot." },
  { "en": "Apa Itu MRI Quenching?", "id": "Hilangnya Superkonduktivitas Magnet MRI." },
  { "en": "Apa Itu Ionizing Radiation?", "id": "Radiasi Energi Tinggi Pengion Atom." },
  { "en": "Apa Itu EMI Radiated Immunity?", "id": "Ketahanan Alat Terhadap Gelombang Radio." },
  { "en": "Apa Itu EMI Conducted Immunity?", "id": "Ketahanan Alat Terhadap Noise Kabel." },
  { "en": "Apa Itu Burst Transient Test?", "id": "Uji Gangguan Cepat Berulang." },
  { "en": "Apa Itu Surge Immunity Test?", "id": "Uji Lonjakan Energi Tinggi Petir." },
  { "en": "Apa Itu ESD Immunity Test?", "id": "Uji Ketahanan Listrik Statis." },
  { "en": "Apa Itu Coupling Decoupling Network?", "id": "Alat Injeksi Noise Ke Kabel." },
  { "en": "Apa Itu Anechoic Chamber?", "id": "Ruang Kedap Pantulan Gelombang." },
  { "en": "Apa Itu TEM Cell?", "id": "Alat Uji EMI Ukuran Kecil." },
  { "en": "Apa Itu Near Field Probe?", "id": "Pelacak Sumber Noise Jarak Dekat." },
  { "en": "Apa Itu Smart Grid Self Healing?", "id": "Jaringan Pulih Otomatis Dari Gangguan." },
  { "en": "Apa Itu Demand Response Program?", "id": "Insentif Mengurangi Beban Saat Puncak." },
  { "en": "Apa Itu Virtual Power Plant?", "id": "Agregasi Pembangkit Kecil Tersebar." },
  { "en": "Apa Itu Microgrid Controller?", "id": "Otak Pengendali Jaringan Mandiri." },
  { "en": "Apa Itu Vehicle To Grid?", "id": "Mobil Listrik Suplai Energi Grid." },
  { "en": "Apa Itu Phasor Measurement Unit?", "id": "Alat Ukur Vektor Tegangan Sinkron." },
  { "en": "Apa Itu Wide Area Monitoring?", "id": "Sistem Pantau Grid Skala Besar." },
  { "en": "Apa Itu Smart Meter AMI?", "id": "Meteran Infrastruktur Komunikasi Canggih." },
  { "en": "Apa Itu Distribution Management System?", "id": "Software Pengelola Jaringan Distribusi." },
  { "en": "Apa Itu Outage Management System?", "id": "Software Manajemen Pemadaman Listrik." },
  { "en": "Apa Itu Supercapacitor Energy Storage?", "id": "Penyimpan Energi Daya Tinggi Cepat." },
  { "en": "Apa Itu Flywheel Energy Storage?", "id": "Penyimpan Energi Kinetik Putaran." },
  { "en": "Apa Itu Compressed Air Storage?", "id": "Simpan Energi Udara Tekanan Tinggi." },
  { "en": "Apa Itu Pumped Hydro Storage?", "id": "Simpan Energi Air Bendungan Atas." },
  { "en": "Apa Itu Solid State Battery?", "id": "Baterai Elektrolit Padat Aman." },
  { "en": "Apa Itu Flow Battery?", "id": "Baterai Elektrolit Cair Tangki Luar." },
  { "en": "Apa Itu Hydrogen Fuel Cell?", "id": "Pembangkit Listrik Gas Hidrogen." },
  { "en": "Apa Itu Green Hydrogen?", "id": "Hidrogen Dari Elektrolisis Energi Terbarukan." },
  { "en": "Apa Itu Electrolyzer PEM?", "id": "Pemecah Air Membran Polimer." },
  { "en": "Apa Itu FPGA Lookup Table?", "id": "Blok Logika Dasar Memori FPGA." },
  { "en": "Apa Itu FPGA Flip Flop?", "id": "Penyimpan Satu Bit Data FPGA." },
  { "en": "Apa Itu VHDL Language?", "id": "Bahasa Deskripsi Perangkat Keras." },
  { "en": "Apa Itu Verilog Language?", "id": "Bahasa Deskripsi Perangkat Keras C." },
  { "en": "Apa Itu Synthesis Tool?", "id": "Penerjemah Kode Ke Gerbang Logika." },
  { "en": "Apa Itu Place And Route?", "id": "Menempatkan Logika Dan Kabel FPGA." },
  { "en": "Apa Itu Bitstream File?", "id": "File Biner Konfigurasi FPGA." },
  { "en": "Apa Itu JTAG Interface?", "id": "Antarmuka Debug Dan Program Chip." },
  { "en": "Apa Itu Boundary Scan Test?", "id": "Uji Koneksi Kaki IC JTAG." },
  { "en": "Apa Itu Soft Core Processor?", "id": "Prosesor Dibuat Dari Logika FPGA." },
  { "en": "Apa Itu Hard Core Processor?", "id": "Prosesor Fisik Tertanam Di FPGA." },
  { "en": "Apa Itu Clock Domain Crossing?", "id": "Transfer Data Antar Clock Berbeda." },
  { "en": "Apa Itu Metastability FPGA?", "id": "Kondisi Sinyal Tidak Stabil Sementara." },
  { "en": "Apa Itu FIFO Buffer?", "id": "Memori Antrian Masuk Keluar." },
  { "en": "Apa Itu DSP Slice FPGA?", "id": "Blok Perkalian Cepat Hardware." },
  { "en": "Apa Itu Block RAM FPGA?", "id": "Memori Internal Besar Dalam Chip." },
  { "en": "Apa Itu SerDes Transceiver?", "id": "Serializer Deserializer Kecepatan Tinggi." },
  { "en": "Apa Itu LVDS Signaling?", "id": "Sinyal Diferensial Tegangan Rendah." },
  { "en": "Apa Itu Pull Up Resistor?", "id": "Menarik Sinyal Ke Tegangan Positif." },
  { "en": "Apa Itu Pull Down Resistor?", "id": "Menarik Sinyal Ke Ground." },
  { "en": "Apa Itu Open Drain Output?", "id": "Output Perlu Resistor Pull Up." },
  { "en": "Apa Itu Push Pull Output?", "id": "Output Aktif High Dan Low." },
  { "en": "Apa Itu Tri-State Buffer?", "id": "Output Bisa Impedansi Tinggi Putus." },
  { "en": "Apa Itu SPICE Simulation?", "id": "Program Simulasi Rangkaian Elektronika." },
  { "en": "Apa Itu Netlist SPICE?", "id": "Deskripsi Teks Koneksi Komponen." },
  { "en": "Apa Itu Transient Analysis?", "id": "Simulasi Respon Terhadap Waktu." },
  { "en": "Apa Itu AC Sweep Analysis?", "id": "Simulasi Respon Terhadap Frekuensi." },
  { "en": "Apa Itu DC Sweep Analysis?", "id": "Simulasi Variasi Tegangan DC." },
  { "en": "Apa Itu Monte Carlo Analysis?", "id": "Simulasi Toleransi Komponen Acak." },
  { "en": "Apa Itu Worst Case Analysis?", "id": "Simulasi Kondisi Ekstrem Komponen." },
  { "en": "Apa Itu Fourier Analysis SPICE?", "id": "Hitung Spektrum Frekuensi Sinyal." },
  { "en": "Apa Itu Convergence Error?", "id": "Gagal Menemukan Solusi Matematika." },
  { "en": "Apa Itu Initial Condition?", "id": "Tegangan Awal Kapasitor Induktor." },
  { "en": "Apa Itu Subcircuit SPICE?", "id": "Blok Rangkaian Dalam Rangkaian." },
  { "en": "Apa Itu Parasitic Extraction?", "id": "Simulasi Efek Kabel PCB." },
  { "en": "Apa Itu Wafer Stepper?", "id": "Mesin Cetak Pola Chip." },
  { "en": "Apa Itu Photoresist Material?", "id": "Bahan Peka Cahaya Lithography." },
  { "en": "Apa Itu Etching Anisotropic?", "id": "Mengikis Tegak Lurus Ke Bawah." },
  { "en": "Apa Itu Etching Isotropic?", "id": "Mengikis Ke Segala Arah." },
  { "en": "Apa Itu Ion Implantation?", "id": "Menembakkan Ion Doping Ke Wafer." },
  { "en": "Apa Itu Chemical Vapor Deposition?", "id": "Menumbuhkan Lapisan Tipis Gas." },
  { "en": "Apa Itu Sputtering Deposition?", "id": "Menumbuhkan Logam Dengan Plasma." },
  { "en": "Apa Itu Chemical Mechanical Polishing?", "id": "Memoles Wafer Sampai Rata." },
  { "en": "Apa Itu Cleanroom Class 1?", "id": "Sangat Bersih Debu Terkontrol." },
  { "en": "Apa Itu HEPA Filter Efficiency?", "id": "Menyaring 99,97 Persen Partikel." },
  { "en": "Apa Itu Wafer Probing?", "id": "Tes Elektrik Chip Di Wafer." },
  { "en": "Apa Itu Pantograph Arcing?", "id": "Percikan Api Kontak Listrik Kereta." },
  { "en": "Apa Itu Catenary Uplift?", "id": "Kabel Terangkat Akibat Tekanan Pantograf." },
  { "en": "Apa Itu Zigzag Stagger LAA?", "id": "Kabel Kontak Dibuat Berkelok." },
  { "en": "Tujuan Zigzag Stagger Adalah?", "id": "Agar Pantograf Aus Merata." },
  { "en": "Apa Itu Hard Spot Catenary?", "id": "Titik Kaku Kabel LAA." },
  { "en": "Akibat Hard Spot Adalah?", "id": "Pantograf Memantul Dan Arcing." },
  { "en": "Apa Itu Neutral Section Kereta?", "id": "Pemisah Fasa Listrik Gardu." },
  { "en": "Apa Itu Automatic Tensioning Device?", "id": "Penjaga Kekencangan Kabel LAA." },
  { "en": "Apa Itu Balance Weight Anchor?", "id": "Pemberat Penarik Kabel LAA." },
  { "en": "Apa Itu Return Conductor Rail?", "id": "Kabel Arus Balik Tiang LAA." },
  { "en": "Apa Itu Impedance Bond Rail?", "id": "Pemisah Sinyal Dan Arus Traksi." },
  { "en": "Apa Itu Rail Potential Voltage?", "id": "Tegangan Rel Terhadap Tanah." },
  { "en": "Apa Itu Stray Current Corrosion?", "id": "Karat Pipa Akibat Arus Bocor." },
  { "en": "Apa Itu Traction Substation?", "id": "Gardu Penyuplai Listrik Kereta." },
  { "en": "Apa Itu Scott-T Transformer?", "id": "Ubah 3 Fasa Ke 2 Fasa." },
  { "en": "Apa Itu Regenerative Braking Limit?", "id": "Batas Daya Terima Jaringan." },
  { "en": "Apa Itu Rheostatic Braking Chopper?", "id": "Pembuang Energi Rem Ke Resistor." },
  { "en": "Apa Itu Partial Discharge Inception?", "id": "Tegangan Awal Munculnya PD." },
  { "en": "Apa Itu Partial Discharge Extinction?", "id": "Tegangan PD Berhenti Muncul." },
  { "en": "Apa Itu Treeing Breakdown?", "id": "Jalur Karbon Ranting Pohon." },
  { "en": "Apa Itu Water Treeing?", "id": "Degradasi Isolasi Akibat Air." },
  { "en": "Apa Itu Electrical Treeing?", "id": "Degradasi Isolasi Akibat Listrik." },
  { "en": "Apa Itu Tracking Resistance?", "id": "Tahan Terhadap Jejak Arus Permukaan." },
  { "en": "Apa Itu CTI (Comparative Tracking Index)?", "id": "Ukuran Ketahanan Tracking Material." },
  { "en": "Apa Itu Dielectric Absorption Ratio?", "id": "Rasio Megger 60 Detik 30 Detik." },
  { "en": "Apa Itu Polarization Index (PI)?", "id": "Rasio Megger 10 Menit 1 Menit." },
  { "en": "Apa Itu Loss Tangent Delta?", "id": "Faktor Kerugian Energi Dielektrik." },
  { "en": "Apa Itu Space Charge?", "id": "Muatan Terjebak Dalam Isolator." },
  { "en": "Apa Itu Surface Flashover?", "id": "Loncat Api Lewat Permukaan." },
  { "en": "Apa Itu Corona Inception Voltage?", "id": "Tegangan Mulai Pendaran Korona." },
  { "en": "Apa Itu PID Integral Action?", "id": "Menghilangkan Error Steady State." },
  { "en": "Apa Itu PID Derivative Action?", "id": "Meredam Overshoot Respon Cepat." },
  { "en": "Apa Itu PID Proportional Band?", "id": "Kebalikan Dari Gain Proporsional." },
  { "en": "Apa Itu Loop Tuning?", "id": "Mencari Parameter PID Optimal." },
  { "en": "Apa Itu Process Variable Lag?", "id": "Keterlambatan Respon Sensor." },
  { "en": "Apa Itu Dead Time Process?", "id": "Waktu Tunda Sebelum Respon." },
  { "en": "Apa Itu Setpoint Ramp?", "id": "Perubahan Target Bertahap Halus." },
  { "en": "Apa Itu Cascade Control?", "id": "Satu PID Mengatur PID Lain." },
  { "en": "Apa Itu Feedforward Control?", "id": "Kompensasi Gangguan Sebelum Error." },
  { "en": "Apa Itu Split Range Control?", "id": "Satu Output Dua Aktuator." },
  { "en": "Apa Itu Bump Test?", "id": "Uji Respon Step Manual." },
  { "en": "Apa Itu Self Tuning Regulator?", "id": "Kontroler Adaptasi Parameter Otomatis." },
  { "en": "Apa Itu Gain Scheduling?", "id": "Gain Berubah Sesuai Kondisi." },
  { "en": "Apa Itu Smith Predictor?", "id": "Kontroler Untuk Dead Time Besar." },
  { "en": "Apa Itu Internal Model Control?", "id": "Kontrol Berbasis Model Matematika." },
  { "en": "Apa Itu Wireless Power Transfer?", "id": "Kirim Daya Tanpa Kabel." },
  { "en": "Apa Itu Resonant Coupling?", "id": "Transfer Daya Jarak Menengah." },
  { "en": "Apa Itu Qi Wireless Standard?", "id": "Standar Charging HP Induktif." },
  { "en": "Apa Itu WPT Efficiency?", "id": "Efisiensi Transfer Daya Nirkabel." },
  { "en": "Apa Itu Foreign Object Detection?", "id": "Deteksi Logam Asing Di Charger." },
  { "en": "Apa Itu Microwave Power Transfer?", "id": "Kirim Daya Jarak Jauh." },
  { "en": "Apa Itu Rectenna?", "id": "Antena Penyearah Gelombang Mikro." },
  { "en": "Apa Itu Energy Harvesting?", "id": "Panen Energi Dari Lingkungan." },
  { "en": "Apa Itu Piezoelectric Harvester?", "id": "Panen Energi Dari Getaran." },
  { "en": "Apa Itu Thermoelectric Harvester?", "id": "Panen Energi Dari Panas." },
  { "en": "Apa Itu RF Energy Harvesting?", "id": "Panen Energi Sinyal Radio." },
  { "en": "Apa Itu Triboelectric Harvester?", "id": "Panen Energi Gesekan Material." },
  { "en": "Apa Itu Microgrid Islanding?", "id": "Operasi Mandiri Lepas Grid." },
  { "en": "Apa Itu Virtual Inertia?", "id": "Inersia Buatan Dari Inverter." },
  { "en": "Apa Itu Droop Control Microgrid?", "id": "Berbagi Beban Tanpa Komunikasi." },
  { "en": "Apa Itu Peer to Peer Energy?", "id": "Jual Beli Listrik Langsung." },
  { "en": "Apa Itu Blockchain Energy Trading?", "id": "Transaksi Listrik Terdesentralisasi Aman." },
  { "en": "Apa Itu Demand Response?", "id": "Pengurangan Beban Saat Puncak." },
  { "en": "Apa Itu Smart Meter Gateway?", "id": "Pintu Komunikasi Meter Cerdas." },
  { "en": "Apa Itu HES (Head End System)?", "id": "Pusat Data Meter Cerdas." },
  { "en": "Apa Itu MDMS?", "id": "Meter Data Management System." },
  { "en": "Apa Itu PLC (Power Line Carrier)?", "id": "Komunikasi Data Kabel Listrik." },
  { "en": "Apa Itu Broadband PLC?", "id": "PLC Kecepatan Tinggi Internet." },
  { "en": "Apa Itu Narrowband PLC?", "id": "PLC Kecepatan Rendah Metering." },
  { "en": "Apa Itu G3-PLC Standard?", "id": "Standar PLC Tahan Noise." },
  { "en": "Apa Itu Prime PLC Standard?", "id": "Standar PLC Eropa Metering." },
  { "en": "Apa Itu LoRaWAN Metering?", "id": "Meteran Listrik Radio Jarak Jauh." },
  { "en": "Apa Itu NB-IoT Metering?", "id": "Meteran Listrik Jaringan Seluler." },
  { "en": "Apa Itu Optical Port Probe?", "id": "Alat Baca Meter Inframerah." },
  { "en": "Apa Itu DLMS/COSEM Protocol?", "id": "Bahasa Standar Meter Energi." },
  { "en": "Apa Itu OBIS Code?", "id": "Kode Identifikasi Data Meter." }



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
