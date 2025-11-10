<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Pernikahan - Rizal & Anisa</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Google Fonts (Cormorant Garamond for elegance, Inter for readability) -->
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- Load Tone.js for background music -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        /* Palet Warna & Font */
        :root {
            --color-primary: #B77C44; /* Emas (Gold/Amber) */
            --color-secondary: #F5EFE6; /* Krem Pucat (Pale Beige) */
            --color-text: #3C3C3C; /* Abu Tua */
            --font-display: 'Cormorant Garamond', serif;
            --font-body: 'Inter', sans-serif;
        }
        body {
            font-family: var(--font-body);
            color: var(--color-text);
            background-color: var(--color-secondary);
            overflow-x: hidden;
        }
        .font-title {
            font-family: var(--font-display);
            font-weight: 700;
        }
        .cover-bg {
            /* Placeholder Aesthetic Image - Please replace with your photo */
            background-image: url('https://placehold.co/1080x1620/D4B79A/5B3F2A?text=Foto+Sampul+Rizal+%26+Anisa');
            background-size: cover;
            background-position: center;
            height: 100vh;
            position: relative;
        }
        .btn-primary {
            @apply bg-white text-gray-800 font-bold py-3 px-8 rounded-full shadow-xl hover:bg-gray-100 transition transform hover:scale-105 border border-gray-200 tracking-wider;
        }
        .accent-border {
            border-bottom: 1px solid var(--color-primary);
        }
        .divider-icon {
            color: var(--color-primary);
            font-size: 2.5rem;
            margin: 2rem 0;
            opacity: 0.7;
        }
        .section-box {
            @apply bg-white p-8 sm:p-12 rounded-2xl shadow-xl transition duration-500 ease-in-out hover:shadow-2xl;
        }
        /* Style untuk Canvas Fireworks */
        #fireworks-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
            opacity: 0;
            transition: opacity 2s;
        }
        #fireworks-canvas.active {
            opacity: 1;
        }
    </style>
</head>
<body class="selection:bg-amber-100 selection:text-amber-800">

    <!-- Canvas untuk Efek Kembang Api -->
    <canvas id="fireworks-canvas"></canvas>

    <!-- Halaman Sampul (Cover) -->
    <div id="coverPage" class="cover-bg fixed inset-0 z-50">
        <div class="absolute inset-0 bg-black/45 flex flex-col items-center justify-center p-6 text-center">
            <p class="text-white text-base sm:text-lg mb-4 font-title italic tracking-widest opacity-80">The Wedding of</p>
            <h1 class="font-title text-7xl sm:text-9xl text-white mb-6">R&A</h1>
            <p class="text-white text-xl sm:text-3xl font-title tracking-widest">Rizal & Anisa</p>
            
            <p class="text-white text-sm mt-10 mb-4 opacity-70">Kepada Yth. Bapak/Ibu/Saudara/i</p>
            <!-- Nama Tamu akan diletakkan di sini, bisa dikosongkan/diisi dari URL -->
            <p id="guestName" class="text-white text-xl sm:text-2xl font-bold font-title mb-12">Tamu Undangan</p>

            <button onclick="openInvitation()" class="btn-primary">
                <span class="inline-flex items-center">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" viewBox="0 0 20 20" fill="currentColor">
                        <path d="M10 12a2 2 0 100-4 2 2 0 000 4z" />
                        <path fill-rule="evenodd" d="M.458 10C1.732 5.943 5.522 3 10 3s8.268 2.943 9.542 7c-1.274 4.057-5.064 7-9.542 7S1.732 14.057.458 10zM14 10a4 4 0 11-8 0 4 4 0 018 0z" clip-rule="evenodd" />
                    </svg>
                    Buka Undangan
                </span>
            </button>
        </div>
    </div>

    <!-- Isi Undangan (Main Content) -->
    <div id="mainContent" class="min-h-screen py-16 transition-opacity duration-1000 opacity-0 hidden">
        <div class="max-w-4xl mx-auto px-6 sm:px-8 space-y-20">

            <!-- Bagian 1: Ayat Suci & Salam -->
            <section class="text-center">
                <p class="text-sm italic mb-6">
                    "Dan di antara tanda-tanda kebesaran-Nya ialah Dia menciptakan untukmu pasangan-pasangan dari jenismu sendiri, agar kamu cenderung dan merasa tenteram kepadanya, dan Dia menjadikan di antaramu rasa kasih dan sayang. Sungguh, pada yang demikian itu benar-benar terdapat tanda-tanda (kebesaran Allah) bagi kaum yang berpikir." - QS. Ar-Rum: 21
                </p>
                <h2 class="font-title text-4xl text-stone-800 mt-8">Bismillahirrahmanirrahim</h2>
            </section>

            <!-- Bagian 2: Nama Mempelai -->
            <section class="text-center section-box">
                <p class="text-lg mb-1 opacity-70">Kami Mengundang Anda untuk Menjadi Saksi</p>
                <h3 class="font-title text-4xl text-stone-800 mb-6 border-b pb-2 inline-block accent-border">Pernikahan Suci</h3>
                
                <div class="grid md:grid-cols-3 items-center mt-12">
                    <!-- Mempelai Pria -->
                    <div class="mb-8 md:mb-0">
                        <h4 class="font-title text-5xl sm:text-6xl text-stone-800">M RIZAL</h4>
                        <p class="text-sm opacity-60">(RIZAL)</p>
                        <p class="mt-4 text-sm leading-relaxed text-stone-600">
                            Putra ke-2 dari <br> Bapak M Amin & Ibu Ratnawati
                        </p>
                    </div>

                    <!-- Amperstand -->
                    <div class="divider-icon text-center">
                        <span class="font-title text-7xl" style="color:var(--color-primary)">&</span>
                    </div>
                    
                    <!-- Mempelai Wanita -->
                    <div>
                        <h4 class="font-title text-5xl sm:text-6xl text-stone-800">Anisa Fitri Kumala Dewi</h4>
                        <p class="text-sm opacity-60">(Anisa)</p>
                        <p class="mt-4 text-sm leading-relaxed text-stone-600">
                            Putri Pertama dari <br> Bapak Kumadi & Ibu Ruli Handayani
                        </p>
                    </div>
                </div>
            </section>

            <!-- Bagian 3: Hitungan Mundur -->
            <section class="text-center">
                <h2 class="font-title text-3xl text-stone-800 mb-8">Menghitung Hari</h2>
                <div id="countdown" class="flex justify-center text-stone-700">
                    <!-- Countdown boxes will be generated here by JavaScript -->
                </div>
            </section>

            <!-- Bagian 4: Rangkaian Acara -->
            <section class="text-center">
                <h2 class="font-title text-3xl text-stone-800 mb-10 border-b pb-2 inline-block accent-border">Waktu & Tempat</h2>

                <div class="grid md:grid-cols-2 gap-8">
                    <!-- Card Akad Nikah -->
                    <div class="section-box text-left">
                        <h4 class="font-title text-3xl text-stone-800 mb-3" style="color:var(--color-primary)">Akad Nikah</h4>
                        <p class="text-2xl font-bold mb-1">30 Nov 2025</p>
                        <p class="text-lg text-stone-600 mb-4">Pukul 08:00 Pagi</p>
                        <p class="text-sm italic mb-4">
                            Bertempat di: <br>
                            Jl Jelawat GG 8, Samarinda
                        </p>
                        <a href="https://maps.app.goo.gl/rcCctWhSW8aDc82Z6" target="_blank" class="bg-stone-800 text-white py-2 px-4 rounded-lg text-sm hover:bg-stone-700 transition inline-flex items-center">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-2" viewBox="0 0 20 20" fill="currentColor">
                                <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
                            </svg>
                            Buka Google Maps
                        </a>
                    </div>

                    <!-- Card Resepsi -->
                    <div class="section-box text-left">
                        <h4 class="font-title text-3xl text-stone-800 mb-3" style="color:var(--color-primary)">Resepsi Pernikahan</h4>
                        <p class="text-2xl font-bold mb-1">30 Nov 2025</p>
                        <p class="text-lg text-stone-600 mb-4">Pukul 10:00 - 22:00 WITA</p>
                        <p class="text-sm italic mb-4">
                            Bertempat di: <br>
                            Jl Jelawat GG 8, Samarinda
                        </p>
                        <a href="https://maps.app.goo.gl/rcCctWhSW8aDc82Z6" target="_blank" class="bg-stone-800 text-white py-2 px-4 rounded-lg text-sm hover:bg-stone-700 transition inline-flex items-center">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-2" viewBox="0 0 20 20" fill="currentColor">
                                <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
                            </svg>
                            Buka Google Maps
                        </a>
                    </div>
                </div>
            </section>

            <!-- Bagian 5: Keluarga Turut Mengundang -->
            <section class="text-center">
                <h2 class="font-title text-3xl text-stone-800 mb-10 border-b pb-2 inline-block accent-border">Keluarga Turut Mengundang</h2>

                <div class="grid md:grid-cols-2 gap-10 text-left section-box">
                    <!-- Pihak Mempelai Pria -->
                    <div>
                        <h3 class="font-bold text-lg mb-3" style="color:var(--color-primary)">Pihak Mempelai Pria</h3>
                        <ul class="space-y-2 text-sm text-stone-600">
                            <li>Bapak Parenrengi & Ibu Kasmawati</li>
                            <li>Bapak Sukarno & Ibu Nengsi</li>
                            <li>Bapak Wawan & Ibu Mirna</li>
                            <li>Bapak Aco & Ibu Juwita</li>
                        </ul>
                    </div>
                    
                    <!-- Pihak Mempelai Wanita -->
                    <div>
                        <h3 class="font-bold text-lg mb-3" style="color:var(--color-primary)">Pihak Mempelai Wanita</h3>
                        <ul class="space-y-2 text-sm text-stone-600">
                            <li>Bapak Rendi & Ibu Sumini</li>
                            <li>Bapak Sunar & Ibu Wiwik</li>
                            <li>Bapak Selamet & Ibu Mbahyun</li>
                            <li>Bapak Ipul & Ibu Mba Septi</li>
                            <li>Bapak Supomo & Ibu Sanira</li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- Bagian 6: Penutup -->
            <section class="text-center pb-20">
                <h2 class="font-title text-3xl text-stone-800 mb-6">Penutup & Doa</h2>
                <p class="text-sm italic leading-relaxed mb-10">
                    Atas kehadiran dan do'a restu Bapak/Ibu/Saudara/i sekalian, kami mengucapkan terima kasih. Semoga Allah SWT senantiasa melimpahkan rahmat-Nya kepada kita semua.
                </p>

                <p class="text-lg text-stone-800 font-bold mb-4">Wassalamualaikum Warahmatullahi Wabarakatuh.</p>
                <p class="font-title text-5xl sm:text-6xl" style="color:var(--color-primary)">Rizal & Anisa</p>
            </section>

        </div>
    </div>

    <script>
        // --- KONFIGURASI DAN LOGIKA UTAMA UNDANGAN ---
        const TARGET_DATE = new Date('2025-11-30T08:00:00').getTime();
        let backgroundMusic;
        let isPlaying = false;

        // 1. Fungsi Inisialisasi Musik Latar (Tone.js)
        function setupMusic() {
            // Membuat simple drone/pad sound yang elegan
            backgroundMusic = new Tone.Synth({
                oscillator: { type: "sine" },
                envelope: {
                    attack: 2,
                    decay: 1,
                    sustain: 0.5,
                    release: 4
                },
            }).toDestination();
            
            // Loop melodi sederhana
            const loop = new Tone.Loop(time => {
                if (isPlaying) {
                    backgroundMusic.triggerAttackRelease("C4", "8n", time);
                    backgroundMusic.triggerAttackRelease("E4", "8n", time + 0.5);
                    backgroundMusic.triggerAttackRelease("G4", "8n", time + 1);
                }
            }, "2n");
            
            Tone.Transport.start();
            loop.start(0);
        }

        // 2. Fungsi Pembuka Undangan
        async function openInvitation() {
            // Memulai audio context (Tone.js)
            await Tone.start();
            
            // Memulai musik
            isPlaying = true;

            const cover = document.getElementById('coverPage');
            const mainContent = document.getElementById('mainContent');
            const fireworksCanvas = document.getElementById('fireworks-canvas');

            // 1. Efek Fireworks
            fireworksCanvas.classList.add('active');
            setTimeout(() => {
                fireworksCanvas.classList.remove('active');
            }, 3000); // Tampilkan 3 detik

            // 2. Transisi Halaman
            cover.classList.add('opacity-0');
            
            setTimeout(() => {
                cover.style.display = 'none';
                mainContent.classList.remove('hidden');
                
                // Tampilkan konten utama dengan transisi
                setTimeout(() => {
                    mainContent.classList.remove('opacity-0');
                    // Mulai countdown setelah konten terbuka
                    setInterval(updateCountdown, 1000);
                }, 50);
            }, 1000); 
        }

        // 3. Fungsi Hitungan Mundur
        function updateCountdown() {
            const now = new Date().getTime();
            const distance = TARGET_DATE - now;
            const countdownEl = document.getElementById("countdown");

            if (distance < 0) {
                countdownEl.innerHTML = '<p class="text-2xl font-title" style="color:var(--color-primary)">Acara Sudah Dimulai!</p>';
                return;
            }

            const units = [
                { label: 'Hari', value: Math.floor(distance / (1000 * 60 * 60 * 24)) },
                { label: 'Jam', value: Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)) },
                { label: 'Menit', value: Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60)) },
                { label: 'Detik', value: Math.floor((distance % (1000 * 60)) / 1000) }
            ];

            countdownEl.innerHTML = units.map(unit => `
                <div class="bg-white/70 backdrop-blur-sm p-3 rounded-xl shadow-lg border border-white/50 w-20 flex flex-col items-center mx-1 sm:mx-2">
                    <span class="text-3xl font-bold font-title" style="color:var(--color-primary)">${String(unit.value).padStart(2, '0')}</span>
                    <span class="text-xs mt-1 text-stone-600">${unit.label}</span>
                </div>
            `).join('');
        }

        // --- FIREWORKS CANVAS LOGIC (Sederhana) ---
        const canvas = document.getElementById('fireworks-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor(x, y, color) {
                this.x = x;
                this.y = y;
                this.color = color;
                this.radius = Math.random() * 2 + 1;
                this.velocity = {
                    x: (Math.random() - 0.5) * 4,
                    y: (Math.random() - 0.5) * 4
                };
                this.alpha = 1;
                this.friction = 0.99;
                this.gravity = 0.05;
            }

            update() {
                this.velocity.x *= this.friction;
                this.velocity.y *= this.friction;
                this.velocity.y += this.gravity;
                this.x += this.velocity.x;
                this.y += this.velocity.y;
                this.alpha -= 0.01;
            }

            draw() {
                ctx.save();
                ctx.globalAlpha = this.alpha;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2, false);
                ctx.fillStyle = this.color;
                ctx.fill();
                ctx.restore();
            }
        }

        function createExplosion(x, y, color) {
            const particleCount = 30;
            for (let i = 0; i < particleCount; i++) {
                particles.push(new Particle(x, y, color));
            }
        }

        function animateFireworks() {
            requestAnimationFrame(animateFireworks);
            ctx.fillStyle = 'rgba(245, 239, 230, 0.05)'; // Background colour with trail effect
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            if (canvas.classList.contains('active')) {
                // Tembakkan kembang api secara acak selama 3 detik
                if (Math.random() < 0.05) {
                    const x = Math.random() * canvas.width;
                    const y = Math.random() * canvas.height / 2;
                    const colors = ['#B77C44', '#FFFFFF', '#D9C4A2', '#8B4513'];
                    const color = colors[Math.floor(Math.random() * colors.length)];
                    createExplosion(x, y, color);
                }
            }
            
            particles.forEach((particle, index) => {
                if (particle.alpha <= 0.1) {
                    particles.splice(index, 1);
                } else {
                    particle.update();
                    particle.draw();
                }
            });
        }
        
        // --- INISIALISASI ---
        window.onload = function() {
            // Setup musik saat dokumen dimuat (agar siap saat tombol diklik)
            setupMusic(); 
            // Update hitungan mundur di awal
            updateCountdown(); 
            // Mulai loop animasi kembang api
            animateFireworks();
        }
    </script>
</body>
</html>
