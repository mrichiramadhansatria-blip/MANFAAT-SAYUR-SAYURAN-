<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manfaat Ajaib Sayuran Hijau dan Lainnya</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>🌿 Manfaat Ajaib Beberapa Sayuran Pilihan 🥕</h1>
        <p>Ketahui kekuatan super yang tersembunyi dalam setiap gigitan!</p>
    </header>

    <main>
        <div class="card-container">
            <section class="vegetable-card" id="wortel">
                <h2>Wortel (Carrot)</h2>
                <div class="content">
                    <p>Wortel dikenal luas karena kandungan **Beta-Karoten** yang tinggi, yang diubah menjadi Vitamin A dalam tubuh. Vitamin A sangat penting untuk kesehatan mata, fungsi kekebalan tubuh, dan pertumbuhan sel.</p>
                    <ul>
                        <li><span class="highlight">Kesehatan Mata:</span> Kaya akan lutein dan zeaxanthin yang melindungi retina.</li>
                        <li><span class="highlight">Antioksidan Kuat:</span> Membantu melawan radikal bebas dan mengurangi risiko kanker tertentu.</li>
                        <li><span class="highlight">Pencernaan Sehat:</span> Sumber serat yang baik untuk menjaga keteraturan usus.</li>
                    </ul>
                </div>
            </section>

            <section class="vegetable-card" id="kentang">
                <h2>Kentang (Potato)</h2>
                <div class="content">
                    <p>Sering dianggap sebagai karbohidrat biasa, kentang sebenarnya adalah sumber nutrisi yang padat, terutama jika dimakan bersama kulitnya. Kentang kaya akan kalium, Vitamin C, dan Vitamin B6.</p>
                    <ul>
                        <li><span class="highlight">Sumber Energi:</span> Menyediakan karbohidrat kompleks sebagai bahan bakar utama tubuh.</li>
                        <li><span class="highlight">Tekanan Darah:</span> Kandungan **Kalium**nya lebih tinggi dari pisang, penting untuk mengatur tekanan darah.</li>
                        <li><span class="highlight">Kekebalan Tubuh:</span> Menyumbang asupan Vitamin C, antioksidan penting.</li>
                    </ul>
                </div>
            </section>

            <section class="vegetable-card" id="brokoli">
                <h2>Brokoli (Broccoli)</h2>
                <div class="content">
                    <p>Brokoli adalah sayuran "superfood" dari keluarga *cruciferous*. Ia mengandung senyawa **sulforaphane**, yang telah diteliti memiliki sifat anti-kanker dan mendetoksifikasi.</p>
                    <ul>
                        <li><span class="highlight">Detoksifikasi:</span> Membantu hati dalam proses detoksifikasi racun.</li>
                        <li><span class="highlight">Kesehatan Jantung:</span> Kaya akan serat, kalium, dan antioksidan yang mendukung fungsi jantung.</li>
                        <li><span class="highlight">Tulang Kuat:</span> Sumber Vitamin K dan Kalsium yang sangat baik.</li>
                    </ul>
                </div>
            </section>

            <section class="vegetable-card" id="sawi">
                <h2>Sawi (Mustard Greens)</h2>
                <div class="content">
                    <p>Sawi adalah sayuran hijau berdaun dengan rasa pedas ringan. Ia menawarkan dosis besar Vitamin K dan A, serta antioksidan yang melindungi sel-sel tubuh dari kerusakan.</p>
                    <ul>
                        <li><span class="highlight">Vitamin K:</span> Penting untuk pembekuan darah yang tepat dan kesehatan tulang.</li>
                        <li><span class="highlight">Peradangan:</span> Mengandung senyawa yang membantu mengurangi peradangan kronis.</li>
                        <li><span class="highlight">Sistem Kekebalan:</span> Tinggi Vitamin C untuk meningkatkan pertahanan tubuh.</li>
                    </ul>
                </div>
            </section>

            <section class="vegetable-card" id="bayam">
                <h2>Bayam (Spinach)</h2>
                <div class="content">
                    <p>Bayam terkenal karena kandungan zat besi (meskipun penyerapannya lebih rendah dari daging) dan merupakan sumber Vitamin K, Vitamin A, Vitamin C, dan **Folat** yang sangat baik. Bayam adalah pembangkit tenaga gizi.</p>
                    <ul>
                        <li><span class="highlight">Pembentukan Darah:</span> Sumber folat dan zat besi yang mendukung produksi sel darah merah.</li>
                        <li><span class="highlight">Kesehatan Otak:</span> Antioksidan dalam bayam memperlambat penurunan fungsi kognitif.</li>
                        <li><span class="highlight">Penguatan Otot:</span> Mengandung senyawa yang dapat meningkatkan efisiensi otot.</li>
                    </ul>
                </div>
            </section>
        </div>
    </main>

    <footer>
        <p>Nikmati sayuran Anda untuk hidup yang lebih sehat! 🌱</p>
    </footer>
</body>
</html>
/* Import font dari Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');

:root {
    /* Palet Warna */
    --color-primary: #4CAF50; /* Hijau Segar */
    --color-secondary: #FFC107; /* Kuning Cerah */
    --color-background: #F0F4C3; /* Hijau Lemon Muda sebagai Background */
    --color-text: #333333; /* Abu-abu Gelap untuk Teks */
    --color-card-bg: #FFFFFF; /* Putih untuk Kartu */
    --color-shadow: rgba(0, 0, 0, 0.1);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    line-height: 1.6;
    color: var(--color-text);
    background-color: var(--color-background);
    /* Gradient Background yang Menarik */
    background-image: linear-gradient(135deg, var(--color-background) 0%, #A5D6A7 100%);
    min-height: 100vh;
    padding: 20px;
}

/* --- ANIMASI KEYFRAMES --- */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

@keyframes pulseHighlight {
    0% { background-color: transparent; }
    50% { background-color: var(--color-secondary); }
    100% { background-color: transparent; }
}
/* ------------------------- */

/* HEADER */
header {
    text-align: center;
    margin-bottom: 40px;
    padding: 20px;
    background-color: var(--color-card-bg);
    border-radius: 15px;
    box-shadow: 0 4px 15px var(--color-shadow);
    animation: fadeIn 1s ease-out; /* Animasi Header */
}

header h1 {
    color: var(--color-primary);
    font-size: 2.5em;
    margin-bottom: 5px;
}

header p {
    font-style: italic;
    color: #666;
}

/* KARTU SAYURAN */
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 30px;
    justify-content: center;
}

.vegetable-card {
    background-color: var(--color-card-bg);
    border-radius: 15px;
    box-shadow: 0 6px 20px var(--color-shadow);
    padding: 30px;
    flex: 1 1 300px; /* Fleksibel, minimal lebar 300px */
    max-width: 400px;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    animation: fadeIn 1s ease-out;
}

.vegetable-card:hover {
    transform: translateY(-10px) scale(1.02); /* Efek Hover (Animasi Ringan) */
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.vegetable-card h2 {
    color: var(--color-primary);
    border-bottom: 3px solid var(--color-secondary);
    padding-bottom: 10px;
    margin-bottom: 15px;
    font-size: 1.8em;
}

.vegetable-card p {
    margin-bottom: 15px;
}

.vegetable-card ul {
    list-style-type: none;
    padding-left: 0;
}

.vegetable-card ul li {
    padding: 8px 0;
    border-bottom: 1px dashed #E0E0E0;
    position: relative;
    padding-left: 20px;
}

.vegetable-card ul li::before {
    content: "⭐"; /* Icon sebagai bullet point */
    position: absolute;
    left: 0;
}

.highlight {
    font-weight: 600;
    padding: 2px 5px;
    border-radius: 4px;
    /* Animasi pada teks highlight saat hover di kartu */
    display: inline-block;
}

.vegetable-card:hover .highlight {
    animation: pulseHighlight 2s infinite alternate;
}

/* FOOTER */
footer {
    text-align: center;
    margin-top: 40px;
    padding: 15px;
    background-color: var(--color-primary);
    color: white;
    border-radius: 10px;
    font-weight: 600;
    animation: fadeIn 1s ease-out 0.5s both;
}

/* Responsif untuk layar yang lebih kecil */
@media (max-width: 768px) {
    header h1 {
        font-size: 2em;
    }

    .card-container {
        gap: 20px;
    }

    .vegetable-card {
        padding: 20px;
        flex: 1 1 100%; /* Kartu menjadi penuh di layar kecil */
    }
}
