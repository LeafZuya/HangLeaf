<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hangman Indonesia</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            padding: 30px;
            max-width: 900px;
            width: 100%;
            text-align: center;
        }

        h1 {
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 2.5rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .subtitle {
            color: #7f8c8d;
            margin-bottom: 30px;
            font-size: 1.1rem;
        }

        .game-area {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
            margin-bottom: 30px;
        }

        .hangman-container {
            flex: 1;
            min-width: 300px;
            background: #f8f9fa;
            border-radius: 15px;
            padding: 20px;
            box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.1);
        }

        .hangman {
            position: relative;
            height: 300px;
            margin: 0 auto;
            width: 250px;
        }

        /* Tiang gantungan yang lebih rapi */
        .pole {
            position: absolute;
            background: #8B4513;
        }

        .base {
            bottom: 0;
            left: 30px;
            width: 120px;
            height: 15px;
            border-radius: 5px;
        }

        .vertical {
            bottom: 15px;
            left: 85px;
            width: 12px;
            height: 250px;
            border-radius: 5px;
        }

        .top {
            top: 15px;
            left: 85px;
            width: 100px;
            height: 12px;
            border-radius: 5px;
        }

        .rope {
            top: 27px;
            left: 185px;
            width: 4px;
            height: 40px;
            background: #8B0000;
            border-radius: 2px;
        }

        /* Boneka yang lebih manusiawi */
        .body-part {
            position: absolute;
            display: none;
        }

        .head {
            top: 67px;
            left: 173px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: #FFDBAC;
            border: 3px solid #2c3e50;
        }

        .face {
            position: absolute;
        }

        .eye {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #2c3e50;
        }

        .eye.left {
            top: 80px;
            left: 185px;
        }

        .eye.right {
            top: 80px;
            left: 200px;
        }

        .mouth {
            top: 95px;
            left: 192px;
            width: 12px;
            height: 6px;
            border-radius: 0 0 6px 6px;
            background: #e74c3c;
        }

        .body {
            top: 117px;
            left: 185px;
            width: 25px;
            height: 70px;
            background: #3498db;
            border-radius: 10px;
        }

        .left-arm, .right-arm {
            top: 130px;
            width: 50px;
            height: 12px;
            background: #3498db;
            border-radius: 6px;
        }

        .left-arm {
            left: 135px;
            transform: rotate(45deg);
        }

        .right-arm {
            left: 210px;
            transform: rotate(-45deg);
        }

        .left-leg, .right-leg {
            top: 187px;
            width: 50px;
            height: 15px;
            background: #2980b9;
            border-radius: 7px;
        }

        .left-leg {
            left: 140px;
            transform: rotate(30deg);
        }

        .right-leg {
            left: 210px;
            transform: rotate(-30deg);
        }

        .game-info {
            flex: 1;
            min-width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .word-display {
            font-size: 2rem;
            letter-spacing: 10px;
            margin: 20px 0;
            font-weight: bold;
            color: #2c3e50;
            min-height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hint {
            background: #e74c3c;
            color: white;
            padding: 12px 15px;
            border-radius: 10px;
            margin: 15px 0;
            font-size: 1rem;
            line-height: 1.4;
        }

        .wrong-letters {
            margin: 15px 0;
            min-height: 30px;
        }

        .wrong-letters span {
            color: #e74c3c;
            font-weight: bold;
            font-size: 1.2rem;
        }

        .message {
            font-size: 1.5rem;
            font-weight: bold;
            margin: 15px 0;
            min-height: 40px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .win {
            color: #27ae60;
        }

        .lose {
            color: #e74c3c;
        }

        .keyboard {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
            margin: 20px 0;
        }

        .key {
            width: 40px;
            height: 40px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .key:hover {
            background: #2980b9;
            transform: translateY(-2px);
        }

        .key:active {
            transform: translateY(0);
        }

        .key:disabled {
            background: #bdc3c7;
            cursor: not-allowed;
            transform: none;
        }

        .key.correct {
            background: #27ae60;
        }

        .key.wrong {
            background: #e74c3c;
        }

        .controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 12px 20px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        .btn-primary {
            background: #3498db;
            color: white;
        }

        .btn-success {
            background: #27ae60;
            color: white;
        }

        .btn-danger {
            background: #e74c3c;
            color: white;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }

        .btn:active {
            transform: translateY(0);
        }

        .category {
            background: #f1c40f;
            color: #2c3e50;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin: 10px 0;
            display: inline-block;
        }

        .score {
            font-size: 1.2rem;
            margin: 10px 0;
            color: #2c3e50;
        }

        .score span {
            font-weight: bold;
            color: #e74c3c;
        }

        .difficulty {
            margin: 10px 0;
        }

        .difficulty select {
            padding: 8px 15px;
            border-radius: 8px;
            border: 2px solid #3498db;
            font-size: 1rem;
            background: white;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            .game-area {
                flex-direction: column;
            }
            
            .hangman-container, .game-info {
                min-width: 100%;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .word-display {
                font-size: 1.5rem;
                letter-spacing: 5px;
            }
            
            .controls {
                flex-direction: column;
                align-items: center;
            }
            
            .btn {
                width: 200px;
                justify-content: center;
            }
        }

        /* Animasi */
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .bounce {
            animation: bounce 0.5s ease;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }

        .shake {
            animation: shake 0.3s ease;
        }

        @keyframes hang {
            0% { transform: rotate(0deg); }
            25% { transform: rotate(5deg); }
            50% { transform: rotate(-5deg); }
            75% { transform: rotate(3deg); }
            100% { transform: rotate(0deg); }
        }

        .hang-animation {
            animation: hang 0.5s ease;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1><i class="fas fa-gamepad"></i> HANGMAN INDONESIA</h1>
        <p class="subtitle">Tebak kata bahasa Indonesia sebelum si boneka tergantung!</p>
        
        <div class="score">Nyawa: <span id="lives">6</span> | Skor: <span id="score">0</span> | Streak: <span id="streak">0</span></div>
        
        <div class="difficulty">
            <select id="difficulty">
                <option value="easy">Mudah (Kata Pendek)</option>
                <option value="medium" selected>Sedang</option>
                <option value="hard">Sulit (Kata Panjang)</option>
            </select>
        </div>
        
        <div class="game-area">
            <div class="hangman-container">
                <div class="hangman">
                    <!-- Tiang gantungan -->
                    <div class="pole base"></div>
                    <div class="pole vertical"></div>
                    <div class="pole top"></div>
                    <div class="pole rope"></div>
                    
                    <!-- Bagian tubuh boneka yang lebih manusiawi -->
                    <div class="body-part head"></div>
                    <div class="face eye left"></div>
                    <div class="face eye right"></div>
                    <div class="face mouth"></div>
                    <div class="body-part body"></div>
                    <div class="body-part left-arm"></div>
                    <div class="body-part right-arm"></div>
                    <div class="body-part left-leg"></div>
                    <div class="body-part right-leg"></div>
                </div>
            </div>
            
            <div class="game-info">
                <div class="category" id="category">Kategori</div>
                <div class="hint" id="hint">Petunjuk akan muncul di sini</div>
                <div class="word-display" id="wordDisplay">_ _ _ _ _ _</div>
                <div class="wrong-letters">Huruf salah: <span id="wrongLetters">-</span></div>
                <div class="message" id="message"></div>
                
                <div class="keyboard" id="keyboard">
                    <!-- Keyboard akan diisi oleh JavaScript -->
                </div>
                
                <div class="controls">
                    <button class="btn btn-primary" id="hintBtn">
                        <i class="fas fa-lightbulb"></i> Petunjuk
                    </button>
                    <button class="btn btn-success" id="newGameBtn">
                        <i class="fas fa-redo"></i> Game Baru
                    </button>
                    <button class="btn btn-danger" id="resetBtn">
                        <i class="fas fa-trash"></i> Reset
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Database kata-kata Indonesia yang diperbanyak
        const wordsDatabase = [
            {
                category: "Kata Gaul",
                words: [
                    { word: "BAUC", hint: "Bawaannya caper" },
                    { word: "GABUT", hint: "Kondisi tidak ada kerjaan" },
                    { word: "KEPO", hint: "Rasa ingin tahu yang berlebihan" },
                    { word: "MAGER", hint: "Malas gerak" },
                    { word: "YGY", hint: "Ya guys ya" },
                    { word: "SANTUY", hint: "Santai saja" },
                    { word: "GERCEP", hint: "Gerak cepat" },
                    { word: "BUCIN", hint: "Budak cinta" },
                    { word: "AFK", hint: "Away from keyboard" },
                    { word: "GG", hint: "Good game" },
                    { word: "OTW", hint: "On the way" },
                    { word: "BTW", hint: "By the way" }
                ]
            },
            {
                category: "Makanan Indonesia",
                words: [
                    { word: "RENDANG", hint: "Makanan khas Padang yang terkenal" },
                    { word: "SATE", hint: "Daging tusuk dengan bumbu kacang" },
                    { word: "NASIGORENG", hint: "Makanan nasional Indonesia" },
                    { word: "GADO", hint: "Salad Indonesia dengan bumbu kacang" },
                    { word: "SOTO", hint: "Sup tradisional Indonesia" },
                    { word: "BAKSO", hint: "Bola daging kenyal" },
                    { word: "PEMPEK", hint: "Makanan khas Palembang" },
                    { word: "GUDEG", hint: "Makanan khas Yogyakarta" },
                    { word: "RAWON", hint: "Sup daging hitam khas Jawa Timur" },
                    { word: "SOPBUNTUT", hint: "Sup ekor sapi" },
                    { word: "KETOPRAK", hint: "Makanan dari tahu dan lontong" },
                    { word: "LUMPIA", hint: "Makanan khas Semarang" }
                ]
            },
            {
                category: "Kota di Indonesia",
                words: [
                    { word: "JAKARTA", hint: "Ibu kota Indonesia" },
                    { word: "BANDUNG", hint: "Kota kembang" },
                    { word: "SURABAYA", hint: "Kota pahlawan" },
                    { word: "YOGYAKARTA", hint: "Kota pelajar dan budaya" },
                    { word: "MEDAN", hint: "Kota terbesar di Sumatera" },
                    { word: "MAKASSAR", hint: "Kota di Sulawesi Selatan" },
                    { word: "DENPASAR", hint: "Ibu kota Bali" },
                    { word: "SEMARANG", hint: "Kota lumpia" },
                    { word: "PALEMBANG", hint: "Kota pempek" },
                    { word: "BALIKPAPAN", hint: "Kota minyak di Kalimantan" },
                    { word: "MANADO", hint: "Kota di ujung Sulawesi Utara" },
                    { word: "BANJARMASIN", hint: "Kota seribu sungai" }
                ]
            },
            {
                category: "Ilmu Pengetahuan Alam",
                words: [
                    { word: "FOTOSINTESIS", hint: "Proses tumbuhan membuat makanan" },
                    { word: "GRAVITASI", hint: "Gaya tarik bumi" },
                    { word: "ELEKTRON", hint: "Partikel bermuatan negatif" },
                    { word: "MITOSIS", hint: "Pembelahan sel" },
                    { word: "EKOSISTEM", hint: "Sistem hubungan antara makhluk hidup" },
                    { word: "EVOLUSI", hint: "Perubahan makhluk hidup secara bertahap" },
                    { word: "KROMOSOM", hint: "Pembawa gen dalam sel" },
                    { word: "FOTON", hint: "Partikel cahaya" },
                    { word: "BIODIVERSITAS", hint: "Keanekaragaman hayati" },
                    { word: "METAMORFOSIS", hint: "Perubahan bentuk pada hewan" },
                    { word: "SELULOSA", hint: "Komponen utama dinding sel tumbuhan" },
                    { word: "OSMOSIS", hint: "Perpindahan air melalui membran" }
                ]
            },
            {
                category: "Ilmu Pengetahuan Sosial",
                words: [
                    { word: "DEMOKRASI", hint: "Sistem pemerintahan dari rakyat" },
                    { word: "EKONOMI", hint: "Ilmu tentang produksi dan konsumsi" },
                    { word: "GLOBALISASI", hint: "Proses mendunia" },
                    { word: "BUDAYA", hint: "Hasil cipta, rasa, dan karsa manusia" },
                    { word: "SEJARAH", hint: "Ilmu tentang masa lalu" },
                    { word: "SOSIOLOGI", hint: "Ilmu tentang masyarakat" },
                    { word: "GEOGRAFI", hint: "Ilmu tentang bumi dan permukaannya" },
                    { word: "ANTROPOLOGI", hint: "Ilmu tentang manusia dan kebudayaannya" },
                    { word: "ARKEOLOGI", hint: "Ilmu tentang peninggalan purbakala" },
                    { word: "PSIKOLOGI", hint: "Ilmu tentang perilaku dan mental" },
                    { word: "FILSAFAT", hint: "Ilmu tentang hakikat keberadaan" },
                    { word: "POLITIK", hint: "Ilmu tentang pemerintahan" }
                ]
            },
            {
                category: "Geografi Indonesia",
                words: [
                    { word: "KALIMANTAN", hint: "Pulau terbesar ketiga di dunia" },
                    { word: "PAPUA", hint: "Pulau dengan gunung tertinggi di Indonesia" },
                    { word: "SUMATERA", hint: "Pulau dengan danau Toba" },
                    { word: "JAWA", hint: "Pulau dengan penduduk terpadat" },
                    { word: "SULAWESI", hint: "Pulau bentuknya seperti huruf K" },
                    { word: "BALI", hint: "Pulau dewata" },
                    { word: "MALUKU", hint: "Kepulauan rempah-rempah" },
                    { word: "NUSATENGGARA", hint: "Kepulauan di antara Bali dan Timor" },
                    { word: "KRAKATAU", hint: "Gunung api di Selat Sunda" },
                    { word: "BROMO", hint: "Gunung di Jawa Timur yang terkenal" },
                    { word: "MERAPI", hint: "Gunung paling aktif di Jawa" },
                    { word: "TORAJ", hint: "Daerah dengan rumah tongkonan" }
                ]
            },
            {
                category: "Teknologi & Komputer",
                words: [
                    { word: "KOMPUTER", hint: "Alat elektronik untuk memproses data" },
                    { word: "INTERNET", hint: "Jaringan global" },
                    { word: "SMARTPHONE", hint: "Telepon pintar" },
                    { word: "APLIKASI", hint: "Program komputer" },
                    { word: "DIGITAL", hint: "Berbasis angka" },
                    { word: "CLOUD", hint: "Penyimpanan online" },
                    { word: "STARTUP", hint: "Perusahaan rintisan" },
                    { word: "PLATFORM", hint: "Tempat berbagai layanan" },
                    { word: "ALGORITMA", hint: "Langkah-langkah penyelesaian masalah" },
                    { word: "DATABASE", hint: "Basis data" },
                    { word: "PROGRAMMING", hint: "Pemrograman" },
                    { word: "ARTIFICIALINTELLIGENCE", hint: "Kecerdasan buatan" }
                ]
            },
            {
                category: "Sejarah Indonesia",
                words: [
                    { word: "PROKLAMASI", hint: "Pembacaan teks kemerdekaan" },
                    { word: "SUMPAHPEMUDA", hint: "Ikrar pemuda tahun 1928" },
                    { word: "G30SPKI", hint: "Peristiwa tahun 1965" },
                    { word: "REFORMASI", hint: "Periode setelah tahun 1998" },
                    { word: "COLOMBIN", hint: "Rencana pembunuhan Soekarno" },
                    { word: "TRITURA", hint: "Tiga tuntutan rakyat" },
                    { word: "PERMESTA", hint: "Pemberontakan di Sulawesi" },
                    { word: "DIKTATOR", hint: "Pemerintahan otoriter" },
                    { word: "REVOLUSI", hint: "Perubahan besar-besaran" },
                    { word: "KOLONIAL", hint: "Masa penjajahan" },
                    { word: "NASIONALIS", hint: "Paham kebangsaan" },
                    { word: "KEMERDEKAAN", hint: "Kebebasan dari penjajahan" }
                ]
            },
            {
                category: "Hewan & Tumbuhan",
                words: [
                    { word: "KOMODO", hint: "Reptil purba dari NTT" },
                    { word: "HARIMAU", hint: "Kucing besar belang" },
                    { word: "GAJAH", hint: "Hewan besar berbelalai" },
                    { word: "ORANGUTAN", hint: "Kera besar dari Kalimantan" },
                    { word: "CENDRAWASIH", hint: "Burung surga dari Papua" },
                    { word: "BADAK", hint: "Hewan bercula" },
                    { word: "ANOAA", hint: "Hewan endemik Sulawesi" },
                    { word: "KAKAKTUA", hint: "Burung yang bisa meniru suara" },
                    { word: "RAFFLESIA", hint: "Bunga terbesar di dunia" },
                    { word: "ANGGREK", hint: "Bunga nasional Indonesia" },
                    { word: "POHONJATI", hint: "Pohon penghasil kayu berkualitas" },
                    { word: "BANGKA", hint: "Hewan mirip babi dari Sulawesi" }
                ]
            },
            {
                category: "Olahraga",
                words: [
                    { word: "BADMINTON", hint: "Olahraga dengan raket dan kok" },
                    { word: "SEPAKBOLA", hint: "Olahraga paling populer di dunia" },
                    { word: "BULUTANGKIS", hint: "Nama lain badminton" },
                    { word: "PENCAKSILAT", hint: "Seni bela diri Indonesia" },
                    { word: "ATLETIK", hint: "Olahraga lari, lompat, lempar" },
                    { word: "RENANG", hint: "Olahraga air" },
                    { word: "VOLI", hint: "Olahraga dengan bola besar" },
                    { word: "BASKE", hint: "Olahraga dengan ring dan bola" },
                    { word: "TENIS", hint: "Olahraga dengan raket dan bola kecil" },
                    { word: "SILAT", hint: "Beladiri tradisional" },
                    { word: "PANAHAN", hint: "Olahraga dengan busur dan anak panah" },
                    { word: "SELANCAR", hint: "Olahraga di atas ombak" }
                ]
            }
        ];

        // Variabel game
        let currentWord = "";
        let currentHint = "";
        let currentCategory = "";
        let displayedWord = [];
        let wrongLetters = [];
        let lives = 6;
        let score = 0;
        let streak = 0;
        let gameOver = false;
        let usedHint = false;
        let difficulty = "medium";

        // Elemen DOM
        const wordDisplayElement = document.getElementById('wordDisplay');
        const hintElement = document.getElementById('hint');
        const categoryElement = document.getElementById('category');
        const wrongLettersElement = document.getElementById('wrongLetters');
        const messageElement = document.getElementById('message');
        const livesElement = document.getElementById('lives');
        const scoreElement = document.getElementById('score');
        const streakElement = document.getElementById('streak');
        const keyboardElement = document.getElementById('keyboard');
        const hintBtn = document.getElementById('hintBtn');
        const newGameBtn = document.getElementById('newGameBtn');
        const resetBtn = document.getElementById('resetBtn');
        const difficultySelect = document.getElementById('difficulty');

        // Filter kata berdasarkan kesulitan
        function filterWordsByDifficulty(words, difficulty) {
            return words.filter(wordObj => {
                const length = wordObj.word.length;
                if (difficulty === "easy") return length <= 5;
                if (difficulty === "medium") return length > 5 && length <= 8;
                if (difficulty === "hard") return length > 8;
                return true;
            });
        }

        // Inisialisasi game
        function initGame() {
            difficulty = difficultySelect.value;
            
            // Pilih kategori dan kata secara acak
            const randomCategory = wordsDatabase[Math.floor(Math.random() * wordsDatabase.length)];
            currentCategory = randomCategory.category;
            
            // Filter kata berdasarkan kesulitan
            const filteredWords = filterWordsByDifficulty(randomCategory.words, difficulty);
            const randomWordObj = filteredWords[Math.floor(Math.random() * filteredWords.length)];
            
            currentWord = randomWordObj.word.toUpperCase();
            currentHint = randomWordObj.hint;

            // Reset variabel game
            displayedWord = Array(currentWord.length).fill('_');
            wrongLetters = [];
            lives = 6;
            gameOver = false;
            usedHint = false;

            // Update tampilan
            updateDisplay();
            createKeyboard();
            updateHangman();

            // Reset pesan
            messageElement.textContent = "";
            messageElement.className = "message";

            // Enable tombol hint
            hintBtn.disabled = false;
        }

        // Update tampilan
        function updateDisplay() {
            wordDisplayElement.textContent = displayedWord.join(' ');
            hintElement.textContent = currentHint;
            categoryElement.textContent = currentCategory;
            wrongLettersElement.textContent = wrongLetters.length > 0 ? wrongLetters.join(', ') : '-';
            livesElement.textContent = lives;
            scoreElement.textContent = score;
            streakElement.textContent = streak;
        }

        // Buat keyboard
        function createKeyboard() {
            keyboardElement.innerHTML = '';
            const alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';

            for (let letter of alphabet) {
                const key = document.createElement('button');
                key.className = 'key';
                key.textContent = letter;
                key.addEventListener('click', () => handleGuess(letter));
                keyboardElement.appendChild(key);
            }
        }

        // Handle tebakan huruf
        function handleGuess(letter) {
            if (gameOver) return;

            const keyElement = [...keyboardElement.children].find(
                key => key.textContent === letter
            );

            if (keyElement.disabled) return;

            keyElement.disabled = true;

            if (currentWord.includes(letter)) {
                // Tebakan benar
                keyElement.classList.add('correct');
                keyElement.classList.add('bounce');

                // Update displayed word
                for (let i = 0; i < currentWord.length; i++) {
                    if (currentWord[i] === letter) {
                        displayedWord[i] = letter;
                    }
                }

                // Cek jika menang
                if (!displayedWord.includes('_')) {
                    winGame();
                }
            } else {
                // Tebakan salah
                keyElement.classList.add('wrong');
                keyElement.classList.add('shake');
                wrongLetters.push(letter);
                lives--;

                // Animasi boneka
                document.querySelector('.hangman').classList.add('hang-animation');
                setTimeout(() => {
                    document.querySelector('.hangman').classList.remove('hang-animation');
                }, 500);

                // Update gambar hangman
                updateHangman();

                // Cek jika kalah
                if (lives === 0) {
                    loseGame();
                }
            }

            updateDisplay();
        }

        // Update gambar hangman
        function updateHangman() {
            const bodyParts = document.querySelectorAll('.body-part');
            const faceParts = document.querySelectorAll('.face');
            const wrongCount = 6 - lives;

            // Reset semua bagian tubuh
            bodyParts.forEach(part => part.style.display = 'none');
            faceParts.forEach(part => part.style.display = 'none');

            // Tampilkan bagian tubuh berdasarkan kesalahan
            if (wrongCount >= 1) {
                document.querySelector('.head').style.display = 'block';
            }
            if (wrongCount >= 2) {
                document.querySelector('.body').style.display = 'block';
            }
            if (wrongCount >= 3) {
                document.querySelector('.left-arm').style.display = 'block';
            }
            if (wrongCount >= 4) {
                document.querySelector('.right-arm').style.display = 'block';
            }
            if (wrongCount >= 5) {
                document.querySelector('.left-leg').style.display = 'block';
            }
            if (wrongCount >= 6) {
                document.querySelector('.right-leg').style.display = 'block';
                document.querySelectorAll('.face').forEach(face => face.style.display = 'block');
            }
        }

        // Menang game
        function winGame() {
            gameOver = true;
            messageElement.textContent = "Selamat! Kamu menang! 🎉";
            messageElement.className = "message win";
            
            // Tambah skor
            let points = currentWord.length * 10;
            if (!usedHint) points += 20; // Bonus jika tidak pakai hint
            if (lives === 6) points += 30; // Bonus jika tidak salah sama sekali
            score += points;
            
            // Update streak
            streak++;

            updateDisplay();
            disableAllKeys();
        }

        // Kalah game
        function loseGame() {
            gameOver = true;
            messageElement.textContent = `Game Over! Kata yang benar: ${currentWord}`;
            messageElement.className = "message lose";
            
            // Reset streak
            streak = 0;
            
            // Tampilkan kata yang benar
            displayedWord = currentWord.split('');
            updateDisplay();
            disableAllKeys();
        }

        // Nonaktifkan semua tombol keyboard
        function disableAllKeys() {
            const keys = document.querySelectorAll('.key');
            keys.forEach(key => key.disabled = true);
        }

        // Beri petunjuk
        function giveHint() {
            if (gameOver || usedHint) return;

            // Cari huruf yang belum ditebak
            const unrevealedIndices = [];
            for (let i = 0; i < currentWord.length; i++) {
                if (displayedWord[i] === '_') {
                    unrevealedIndices.push(i);
                }
            }

            if (unrevealedIndices.length > 0) {
                // Pilih satu huruf acak yang belum terbuka
                const randomIndex = unrevealedIndices[Math.floor(Math.random() * unrevealedIndices.length)];
                const hintLetter = currentWord[randomIndex];
                
                // Reveal huruf tersebut
                for (let i = 0; i < currentWord.length; i++) {
                    if (currentWord[i] === hintLetter) {
                        displayedWord[i] = hintLetter;
                    }
                }

                // Nonaktifkan tombol huruf yang di-reveal
                const keyElement = [...keyboardElement.children].find(
                    key => key.textContent === hintLetter
                );
                if (keyElement) {
                    keyElement.disabled = true;
                    keyElement.classList.add('correct');
                }

                usedHint = true;
                hintBtn.disabled = true;

                // Cek jika menang setelah hint
                if (!displayedWord.includes('_')) {
                    winGame();
                }

                updateDisplay();
            }
        }

        // Event listeners
        hintBtn.addEventListener('click', giveHint);
        newGameBtn.addEventListener('click', initGame);
        resetBtn.addEventListener('click', () => {
            score = 0;
            streak = 0;
            initGame();
        });
        difficultySelect.addEventListener('change', initGame);

        // Event listener untuk keyboard fisik
        document.addEventListener('keydown', (e) => {
            if (gameOver) return;
            
            const key = e.key.toUpperCase();
            if (/^[A-Z]$/.test(key)) {
                handleGuess(key);
            }
        });

        // Mulai game pertama
        initGame();
    </script>
</body>
</html>
