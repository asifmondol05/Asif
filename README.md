<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ASIF IPTV</title>
    
    <!-- প্রিমিয়াম ফন্ট এবং আইকন প্যাক -->
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --neon-blue: #00f0ff;
            --neon-pink: #ff007f;
            --neon-purple: #8b5cf6;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #030308;
            color: #f1f5f9;
            height: 100vh;
            overflow: hidden;
        }

        .cyber-font {
            font-family: 'Orbitron', sans-serif;
        }

        /* প্রিমিয়াম আল্ট্রা স্লিক গ্লাস ইফেক্ট */
        .glass-panel {
            background: rgba(8, 8, 20, 0.65);
            border: 1px solid rgba(255, 255, 255, 0.03);
        }

        /* গ্লোয়িং এবং পালস ইফেক্ট */
        .neon-glow-cyan {
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.15);
        }

        .neon-glow-pink {
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.35);
        }

        .neon-glow-telegram {
            box-shadow: 0 0 20px rgba(14, 165, 233, 0.3);
        }

        /* কাস্টম স্ক্রোলবার */
        .custom-scrollbar::-webkit-scrollbar {
            width: 4px;
            height: 4px;
        }

        .custom-scrollbar::-webkit-scrollbar-track {
            background: transparent;
        }

        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: rgba(139, 92, 246, 0.2);
            border-radius: 10px;
        }

        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: var(--neon-pink);
        }

        /* লাক্সারি চ্যানেল কার্ড ডিজাইন */
        .premium-card {
            background: linear-gradient(135deg, rgba(20, 20, 45, 0.5) 0%, rgba(10, 10, 25, 0.8) 100%);
            border: 1px solid rgba(255, 255, 255, 0.03);
            transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .premium-card:hover {
            transform: translateY(-4px) scale(1.02);
            border-color: rgba(0, 240, 255, 0.35);
            box-shadow: 0 10px 25px rgba(0, 240, 255, 0.1);
        }

        /* লাইভ সিগন্যাল ডট */
        .live-dot {
            animation: live-pulse 1.8s infinite;
        }

        @keyframes live-pulse {
            0% { transform: scale(0.95); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 1; }
            100% { transform: scale(0.95); opacity: 0.5; }
        }

        /* ভিউ স্লাইডার এনিমেশন */
        .view-transition {
            transition: transform 0.4s cubic-bezier(0.77, 0, 0.175, 1);
        }

        /* কুইক ওভারলে ট্রানজিশন (স্মুথ হাইড অ্যান্ড শো) */
        .player-controls-overlay {
            transition: opacity 0.4s cubic-bezier(0.25, 0.8, 0.25, 1), visibility 0.4s;
        }

        /* রিয়েলিস্টিক লাক্সারি কালার প্যালেট */
        .logo-sports { background: linear-gradient(135deg, #f59e0b 0%, #ea580c 100%); }
        .logo-news { background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%); }
        .logo-movies { background: linear-gradient(135deg, #ec4899 0%, #d946ef 100%); }
        .logo-entertainment { background: linear-gradient(135deg, #6366f1 0%, #4f46e5 100%); }
        .logo-music { background: linear-gradient(135deg, #10b981 0%, #059669 100%); }
        .logo-infotainment { background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%); }
        .logo-religious { background: linear-gradient(135deg, #14b8a6 0%, #0d9488 100%); }
        .logo-default { background: linear-gradient(135deg, #475569 0%, #334155 100%); }
    </style>
</head>
<body class="w-screen h-screen overflow-hidden select-none">

    <!-- মেইন ট্রানজিশন উইন্ডো -->
    <div id="viewWrapper" class="w-[200vw] h-full flex view-transition">

        <!-- ================= ভিউ ১: হোম ক্যাটালগ ================= -->
        <div class="w-screen h-full flex flex-col p-4 md:p-6 space-y-4 overflow-hidden">
            
            <!-- টপ বার -->
            <div class="flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-pink-500 to-violet-600 flex items-center justify-center shadow-lg shadow-purple-500/20">
                        <i class="fa-solid fa-play text-white text-base"></i>
                    </div>
                    <div>
                        <h1 class="cyber-font text-lg md:text-xl font-black tracking-widest text-white">ASIF <span class="text-cyan-400">FLUX</span></h1>
                        <p class="text-[8px] uppercase tracking-[0.3em] text-slate-500 font-bold">Premium IPTV Hub</p>
                    </div>
                </div>

                <!-- হোম পেজে একটু বড় সাইজের টেলিগ্রাম বাটন -->
                <div class="flex items-center gap-3">
                    <a href="https://t.me/Asif_X_D" target="_blank" class="flex items-center gap-2 bg-gradient-to-r from-pink-600 to-indigo-600 hover:opacity-90 text-white text-[11px] font-bold px-4 py-2.5 rounded-xl border border-pink-400/20 shadow-md neon-glow-pink transition-all">
                        <i class="fab fa-telegram-plane text-xs"></i> CONTACT TELEGRAM
                    </a>
                    <div class="hidden sm:flex items-center gap-2 bg-slate-900/60 px-3.5 py-1.5 rounded-xl border border-slate-800">
                        <span class="h-1.5 w-1.5 bg-green-400 rounded-full live-dot shadow-[0_0_8px_#4ade80]"></span>
                        <span class="text-[8px] font-bold text-green-400 uppercase tracking-widest">Active</span>
                    </div>
                </div>
            </div>

            <!-- সার্চ ও কাউন্ট -->
            <div class="flex items-center justify-between gap-3 shrink-0">
                <div class="relative flex-1">
                    <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                    <input type="text" id="channelSearch" placeholder="প্রিয় চ্যানেল খুঁজুন..." 
                           class="w-full bg-slate-900/30 p-3.5 pl-11 rounded-2xl border border-slate-800/80 focus:border-cyan-500 focus:outline-none text-white text-xs transition-all font-semibold">
                </div>
                <span class="bg-indigo-500/10 border border-indigo-500/20 text-indigo-400 px-3.5 py-2.5 rounded-xl text-xs font-bold shrink-0" id="totalCount">0 Channels</span>
            </div>

            <!-- ক্যাটাগরি স্লাইডার -->
            <div class="category-slider flex gap-2 overflow-x-auto pb-1 scrollbar-none custom-scrollbar shrink-0" id="categorySlider">
                <!-- প্রোগ্রাম্যাটিকভাবে তৈরি হবে -->
            </div>

            <!-- চ্যানেল তালিকা গ্রিড -->
            <div class="flex-1 overflow-y-auto pr-1 custom-scrollbar" id="channelGridContainer">
                <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-3 pb-8" id="channelGrid">
                    <!-- প্রিমিয়াম কাস্টম কার্ড বসবে এখানে -->
                </div>
            </div>
        </div>

        <!-- ================= ভিউ ২: আল্ট্রা থিয়েটার প্লেয়ার ================= -->
        <div class="w-screen h-full flex flex-col p-3 md:p-6 space-y-3.5 overflow-hidden bg-[#020205]">
            
            <!-- ব্যাক কন্ট্রোল ও চ্যানেল আইডেন্টিটি -->
            <div class="flex items-center justify-between shrink-0">
                <button onclick="backToCatalog()" class="flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white px-3.5 py-2 rounded-xl border border-slate-800 transition-all text-xs font-bold">
                    <i class="fa-solid fa-arrow-left"></i> হোম
                </button>
                
                <!-- প্রিমিয়াম স্টাইলিশ টেলিগ্রাম বাটন ভিডিও প্লেয়ার স্ক্রিনেও রাখা হলো -->
                <div class="flex items-center gap-3">
                    <a href="https://t.me/Asif_X_D" target="_blank" class="flex items-center gap-2 bg-sky-500/10 hover:bg-sky-500/20 text-sky-400 text-[11px] font-bold px-4 py-2.5 rounded-xl border border-sky-400/20 shadow-md neon-glow-telegram transition-all">
                        <i class="fab fa-telegram-plane"></i> CONTACT MY  TELEGRAM
                    </a>
                    <div class="flex items-center gap-3">
                        <div class="flex flex-col text-right">
                            <span class="text-[8px] text-pink-500 font-extrabold uppercase tracking-widest">এখন চলছে</span>
                            <h2 class="text-xs font-bold text-slate-300" id="playerChannelName">Star Sports</h2>
                        </div>
                        <div class="w-8 h-8 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center text-pink-500" id="playerChannelLogo">
                            <i class="fa-solid fa-tv"></i>
                        </div>
                    </div>
                </div>
            </div>

            <!-- আল্ট্রা প্রিমিয়াম রিকনফিগারেবল প্লেয়ার বক্স (ভিডিও স্ক্রিনটা একটু সরু/ছোট করার জন্য ম্যাক্সিমাম উইন্ডো ফিট করা হয়েছে) -->
            <!-- এখানে ক্লিক করলে কন্ট্রোল বাটনগুলো শো/হাইড হবে -->
            <div class="relative flex-1 max-h-[48vh] sm:max-h-[55vh] md:max-h-[60vh] rounded-2xl md:rounded-3xl overflow-hidden bg-black neon-glow-cyan mx-auto w-full lg:max-w-[85%] cursor-pointer group" id="playerContainer" onclick="togglePlayerControls()">
                
                <!-- ভিডিও উইন্ডো এবং স্কেলিং কন্টেইনার (সহজ ট্রানজিশন) -->
                <div class="w-full h-full flex items-center justify-center overflow-hidden relative" id="videoScaleWrapper" style="transform: scale(1.0); transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);">
                    <video id="video" autoplay playsinline webkit-playsinline crossorigin="anonymous" class="w-full h-full object-contain"></video>
                </div>

                <!-- কুইক রি-সাইজ কন্ট্রোল বাটন (অটো-হাইড ওভারলে অন্তর্ভুক্ত) -->
                <div id="topOverlayControls" class="player-controls-overlay opacity-0 invisible absolute top-4 right-4 flex flex-col gap-2 pointer-events-auto">
                    <!-- জুম টগল বাটন -->
                    <button onclick="cycleVideoScale(); event.stopPropagation();" class="w-9 h-9 rounded-xl bg-slate-950/95 border border-slate-800 text-white hover:bg-cyan-500/20 hover:border-cyan-400 transition-all flex flex-col items-center justify-center" title="ভিডিও বড়/ছোট করুন">
                        <i class="fa-solid fa-magnifying-glass-plus text-[10px]"></i>
                        <span id="zoomIndicatorText" class="text-[6px] font-bold mt-0.5 font-mono">1.0x</span>
                    </button>
                    <!-- এসপেক্ট ফিট বাটন -->
                    <button onclick="cycleVideoFit(); event.stopPropagation();" class="w-9 h-9 rounded-xl bg-slate-950/95 border border-slate-800 text-white hover:bg-pink-500/20 hover:border-pink-400 transition-all flex flex-col items-center justify-center" title="ফিট টাইপ পরিবর্তন">
                        <i class="fa-solid fa-arrows-alt text-[10px]"></i>
                        <span id="fitIndicatorText" class="text-[6px] font-bold mt-0.5 uppercase">Fit</span>
                    </button>
                </div>

                <!-- মিনি বটম ওভারলে (সাউন্ড এবং প্লে - অটো-হাইড ওভারলে অন্তর্ভুক্ত) -->
                <div id="bottomOverlayControls" class="player-controls-overlay opacity-0 invisible absolute bottom-4 left-4 right-4 bg-slate-950/95 p-2 rounded-xl border border-slate-800 flex items-center justify-between pointer-events-auto" onclick="event.stopPropagation();">
                    <div class="flex items-center gap-2">
                        <button class="w-7 h-7 rounded-lg bg-white/5 hover:bg-white/10 text-white flex items-center justify-center transition-all text-[10px]" id="playBtn">
                            <i class="fas fa-pause"></i>
                        </button>
                        <div class="text-[8px] leading-tight">
                            <span class="block text-slate-500 uppercase tracking-widest font-extrabold">সম্প্রচার</span>
                            <span class="text-green-400 font-bold" id="videoStatus">সরাসরি চলছে</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button class="w-7 h-7 rounded-lg bg-white/5 hover:bg-white/10 text-white flex items-center justify-center transition-all text-[10px]" id="muteBtn" title="মিউট">
                            <i class="fas fa-volume-up"></i>
                        </button>
                        <button class="w-7 h-7 rounded-lg bg-white/5 hover:bg-white/10 text-white flex items-center justify-center transition-all text-[10px]" id="fullscreenBtn" title="ফুলস্ক্রিন">
                            <i class="fas fa-expand"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- নিচে মিনিমাইজড স্ট্যাটাস এবং চ্যানেল EPG -->
            <div class="glass-panel p-3 rounded-xl flex items-center justify-between gap-3 shrink-0 text-xs text-slate-400 mx-auto w-full lg:max-w-[85%]">
                <div class="flex items-center gap-2.5">
                    <div id="activeChannelLogo" class="w-8 h-8 rounded-lg flex items-center justify-center text-white text-sm shadow-md font-bold">
                        <i class="fa-solid fa-satellite-dish"></i>
                    </div>
                    <span class="font-bold text-slate-300 text-[11px]" id="currentChannel">Titanium Stream</span>
                </div>
                <div class="text-right">
                    <span id="epgTitle" class="text-white font-bold block text-[10px] sm:text-[11px]">লাইভ ফিড রানিং</span>
                    <span id="epgTime" class="text-[8px] sm:text-[9px] text-slate-500 font-mono">Continuous Stream</span>
                </div>
            </div>

            <!-- ================= নিচে বড় ফাঁকা জায়গায় নতুন প্রিমিয়াম টেলিগ্রাম ব্যানার ================= -->
            <div class="flex-1 flex items-center justify-center p-2 mx-auto w-full lg:max-w-[85%]">
                <a href="https://t.me/Asif_X_D" target="_blank" class="w-full p-6 rounded-2xl bg-gradient-to-r from-slate-950 via-slate-900 to-slate-950 border border-indigo-500/20 hover:border-pink-500/40 transition-all flex flex-col sm:flex-row items-center justify-between gap-4 shadow-xl shadow-indigo-500/5 group">
                    <div class="flex items-center gap-4 text-center sm:text-left">
                        <div class="w-12 h-12 rounded-full bg-sky-500/10 flex items-center justify-center text-sky-400 text-xl group-hover:scale-110 transition-transform">
                            <i class="fab fa-telegram-plane"></i>
                        </div>
                        <div>
                            <h3 class="text-white font-extrabold text-sm sm:text-base tracking-wide uppercase group-hover:text-pink-500 transition-colors"> CONTACT MY Telegram</h3>
                            <p class="text-[10px] sm:text-xs text-slate-400 font-medium mt-0.5">Click here to get instant server updates and live protocols!</p>
                        </div>
                    </div>
                    <button class="bg-indigo-600 group-hover:bg-pink-600 text-white text-xs font-bold px-5 py-2.5 rounded-xl flex items-center gap-2 shadow-lg shadow-indigo-600/20 transition-all shrink-0">
                        JOIN NOW <i class="fa-solid fa-arrow-right text-[10px]"></i>
                    </button>
                </a>
            </div>

        </div>

    </div>

    <!-- স্ক্রিপ্ট লজিক -->
    <script>
        /* প্রিমিয়াম আইপিটিভি চ্যানেলের তালিকা */
        const channels = [
            // SPORTS
            { id: 20, name: "Willow SPORTS HD", category: "Sports", icon: "fa-solid fa-baseball-bat-ball", url: "https://playztv-apps.pages.dev/willow/index.m3u8" },
            { id: 21, name: "Willow SPORTS HD 2", category: "Sports", icon: "fa-solid fa-trophy", url: "https://plu002.myturn1.top:8088/live/webcricwillow/playlist.m3u8?vidictid=205971486117&id=120375&pk=9c8e54189c8a70e36dcd6ca1f00f31819343370c6df9a46c3ab89fa9a01178f4d6b3a4c210225da881160994286604bb82a8d6aee68b18a78a60b7d15f2db9a8" },
            { id: 22, name: "STARZ PLAY CRICKET HD", category: "Sports", icon: "fa-solid fa-medal", url: "https://001.cdnplayer.eu/live/csstream1/chunklist.m3u8?vidictid=205975416942&id=1001&pk=7f8e4b472823abfd6317fd43833f7b54aa4d9d81241c3a5f42f06a04425d6bd7" },
            { id: 23, name: "DD Sports HD", category: "Sports", icon: "fa-solid fa-satellite", url: "https://cdn-6.pishow.tv/live/13/13_2.m3u8" },
            { id: 24, name: "Star Sports 1 HD", category: "Sports", icon: "fa-solid fa-circle-play", url: "https://starsportshindiii.pages.dev/720p.m3u8" },
            { id: 25, name: "Star Sports Select 1 HD", category: "Sports", icon: "fa-solid fa-ranking-star", url: "http://172.16.29.2:8090/hls/StarSportsSelect1HD.m3u8" },
            { id: 26, name: "Star Sports Select 2 HD", category: "Sports", icon: "fa-solid fa-star-half-stroke", url: "http://172.16.29.2:8090/hls/StarSportsSelect2HD.m3u8" },
            { id: 27, name: "SONY SPORTS 1", category: "Sports", icon: "fa-solid fa-football", url: "https://edge2.roarzone.net:8447/roarzone/edge3/sony_sports_1_hd/tracks-v1a1/mono.m3u8" },
            { id: 28, name: "SONY SPORTS 2", category: "Sports", icon: "fa-solid fa-basketball", url: "https://stream.ottplus.bd/live/ten_2_hd_abr/live/ten_2_hd_720/chunks.m3u8" },
            { id: 29, name: "SONY SPORTS 5", category: "Sports", icon: "fa-solid fa-table-tennis-paddle-ball", url: "https://stream.ottplus.bd/live/ten_5_hd_abr/live/ten_5_hd_720/chunks.m3u8" },
            { id: 30, name: "EURO SPORTS HD", category: "Sports", icon: "fa-solid fa-earth-europe", url: "https://stream.ottplus.bd/live/euro_sports_hd_abr/live/euro_sports_hd/chunks.m3u8" },
            { id: 31, name: "TEN CRICKET HD", category: "Sports", icon: "fa-solid fa-bowling-ball", url: "https://edge2.roarzone.net:8447/roarzone/edge3/ten_cricket/tracks-v1a1/mono.m3u8" },
            { id: 32, name: "PREMIER LEAGUE", category: "Sports", icon: "fa-solid fa-crown", url: "https://ml-pull-hwc.myco.io/PROMO/hls/index.m3u8" },
            { id: 33, name: "LALIGA", category: "Sports", icon: "fa-solid fa-futbol", url: "https://d3bb58xoj568xi.cloudfront.net/v1/manifest/3722c60a815c199d9c0ef36c5b73da68a62b09d1/cc-don7i7nmbho0q/1711a619-b417-413d-b073-e226df10b3ab/2.m3u8" },
            { id: 34, name: "T SPORTS HD", category: "Sports", icon: "fa-solid fa-shirt", url: "https://playztv-apps.pages.dev/tsports/index.m3u8" },
            { id: 35, name: "PTV SPORTS HD", category: "Sports", icon: "fa-solid fa-flag", url: "https://playztv-apps.pages.dev/ptvsports/index.m3u8" },
            { id: 36, name: "A SPORTS HD", category: "Sports", icon: "fa-solid fa-font-awesome", url: "https://playztv-apps.pages.dev/asports/index.m3u8" },
            { id: 37, name: "A SPOR HD", category: "Sports", icon: "fa-solid fa-shield-halved", url: "https://rnttwmjcin.turknet.ercdn.net/lcpmvefbyo/aspor/aspor_1080p.m3u8" },
            { id: 38, name: "BEIN SPORTS XTRA", category: "Sports", icon: "fa-solid fa-circle-nodes", url: "https://bein-esp-xumo.amagi.tv/playlistR480p.m3u8" },
            { id: 39, name: "REAL MADRID", category: "Sports", icon: "fa-solid fa-chess-queen", url: "https://rmtv.akamaized.net/hls/live/2043154/rmtv-en-web/bitrate_3.m3u8" },

            // NEWS
            { id: 1, name: "Channel 24 HD", category: "News", icon: "fa-solid fa-newspaper", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1703/output/index.m3u8" },
            { id: 2, name: "Ekhon HD", category: "News", icon: "fa-solid fa-clock-rotate-left", url: "https://tvsen6.aynaott.com/ekhontv/tracks-v1a1/mono.ts.m3u8" },
            { id: 3, name: "Independent TV", category: "News", icon: "fa-solid fa-handshake", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1704/output/index.m3u8" },
            { id: 4, name: "Somoy TV HD", category: "News", icon: "fa-solid fa-hourglass-half", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1702/output/index.m3u8" },
            { id: 5, name: "Ekattor TV HD", category: "News", icon: "fa-solid fa-eye", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1705/output/index.m3u8" },
            { id: 6, name: "ATN NEWS HD", category: "News", icon: "fa-solid fa-globe", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1706/output/index.m3u8" },
            { id: 7, name: "DESH TV HD", category: "News", icon: "fa-solid fa-house-chimney", url: "https://playztv-apps.pages.dev/desh-tv/index.m3u8" },
            { id: 8, name: "News 24 HD", category: "News", icon: "fa-solid fa-hashtag", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1708/output/index.m3u8" },
            { id: 9, name: "Star News HD", category: "News", icon: "fa-solid fa-bolt-lightning", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1710/output/index.m3u8" },
            { id: 10, name: "DBC NEWS HD", category: "News", icon: "fa-solid fa-quote-left", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1728/output/index.m3u8" },
            { id: 11, name: "Boishakhi TV HD", category: "News", icon: "fa-solid fa-cloud-sun", url: "https://boishakhi.sonarbanglatv.com/boishakhi/boishakhitv/index.m3u8" },
            { id: 12, name: "Al Jazeera HD", category: "News", icon: "fa-solid fa-network-wired", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1721/output/index.m3u8" },
            { id: 13, name: "Zee 24 Ghanta HD", category: "News", icon: "fa-solid fa-microphone", url: "https://tvsen6.aynaott.com/zee24/tracks-v1a1/mono.ts.m3u8" },
            { id: 14, name: "Kalkata HD", category: "News", icon: "fa-solid fa-map-location-dot", url: "https://vglivessai.akamaized.net/sg/v1/manifest/611d79b11b77e2f571934fd80ca1413453772ac7/d4017753-7155-4cee-8755-10f1b3eb6d77/10439024-e442-429e-a279-4cf6ae3b26ef/2.m3u8" },
            { id: 15, name: "TV9 Bangla HD", category: "News", icon: "fa-solid fa-compass", url: "https://dyjmyiv3bp2ez.cloudfront.net/pub-iotv9banaen8yq/liveabr/pub-iotv9banaen8yq/live_720p/chunks.m3u8" },
            { id: 16, name: "R. Bangla HD", category: "News", icon: "fa-solid fa-podcast", url: "https://tvsen5.aynaott.com/R_Bangla/tracks-v1a1/mono.ts.m3u8" },
            { id: 17, name: "ABP Bangla HD", category: "News", icon: "fa-solid fa-radio", url: "https://d2l4ar6y3mrs4k.cloudfront.net/live-streaming/ananda-livetv/master_1280.m3u8" },

            // BANGLA ENTERTAINMENT
            { id: 40, name: "Deepto TV HD", category: "Entertainment", icon: "fa-solid fa-tv", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1711/output/index.m3u8" },
            { id: 41, name: "Banglavision HD", category: "Entertainment", icon: "fa-solid fa-glasses", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1715/output/index.m3u8" },
            { id: 42, name: "NTV HD", category: "Entertainment", icon: "fa-solid fa-masks-theater", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1716/output/index.m3u8" },
            { id: 43, name: "BTV HD", category: "Entertainment", icon: "fa-solid fa-circle-dot", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1709/output/index.m3u8" },
            { id: 44, name: "Maasranga HD", category: "Entertainment", icon: "fa-solid fa-shrimp", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1722/output/index.m3u8" },
            { id: 45, name: "Channel I HD", category: "Entertainment", icon: "fa-solid fa-tree", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1723/output/index.m3u8" },
            { id: 46, name: "Channel 9 HD", category: "Entertainment", icon: "fa-solid fa-cube", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1729/output/index.m3u8" },
            { id: 47, name: "Thhikana HD", category: "Entertainment", icon: "fa-solid fa-map-pin", url: "https://5dd3981940faa.streamlock.net/thikanatv/thikanatv/chunklist_w989362254.m3u8" },
            { id: 48, name: "BANGLA TV HD", category: "Entertainment", icon: "fa-solid fa-tower-broadcast", url: "https://tvsen6.aynaott.com/banglatv/tracks-v1a1/mono.m3u8" },
            { id: 49, name: "BANGLA TV UK", category: "Entertainment", icon: "fa-solid fa-paper-plane", url: "https://abal-ch---er-baccha-kamrul.torongoplus.workers.dev/?url=https%3A%2F%2Fcdn.ghuddi.live%2Ftvapp%2FBangla_TV_EU_New%2FTranscoded%2FBangla_TV_EU_1080p%2Fchunks.m3u8" },
            { id: 50, name: "EKUSHEY TV HD", category: "Entertainment", icon: "fa-solid fa-yin-yang", url: "https://tvsen6.aynaott.com/etv/index.m3u8" },
            { id: 51, name: "DURANTO TV HD", category: "Entertainment", icon: "fa-solid fa-face-smile", url: "https://tvsen5.aynaott.com/durontotv/index.m3u8" },
            { id: 52, name: "ATN BANGLA HD", category: "Entertainment", icon: "fa-solid fa-feather-pointed", url: "https://playztv-apps.pages.dev/atn-bangla/index.m3u8" },
            { id: 53, name: "RTV HD", category: "Entertainment", icon: "fa-solid fa-heart", url: "https://playztv-apps.pages.dev/rtv/index.m3u8" },
            { id: 54, name: "MY TV HD", category: "Entertainment", icon: "fa-solid fa-user-astronaut", url: "https://playztv-apps.pages.dev/my-tv/index.m3u8" },
            { id: 55, name: "ASIAN TV HD", category: "Entertainment", icon: "fa-solid fa-puzzle-piece", url: "https://playztv-apps.pages.dev/asian-tv/index.m3u8" },
            { id: 56, name: "MOHONA TV HD", category: "Entertainment", icon: "fa-solid fa-droplet", url: "https://playztv-apps.pages.dev/mohona-tv/index.m3u8" },
            { id: 57, name: "GAZI TV", category: "Entertainment", icon: "fa-solid fa-chess-rook", url: "https://app.ncare.live/live-orgin/gazibdz.stream/playlist.m3u8" },
            { id: 58, name: "BIJOY TV HD", category: "Entertainment", icon: "fa-solid fa-award", url: "https://playztv-apps.pages.dev/bijoy-tv/index.m3u8" },
            { id: 59, name: "SRK TV HD", category: "Entertainment", icon: "fa-solid fa-gem", url: "https://srknowapp.ncare.live/srktvhlswodrm/srktv.stream/playlist.m3u8" },
            { id: 60, name: "Channel S HD", category: "Entertainment", icon: "fa-solid fa-paperclip", url: "https://app.ncare.live/live-orgin/channels.stream/playlist.m3u8" },
            { id: 61, name: "Rajdhani TV HD", category: "Entertainment", icon: "fa-solid fa-landmark", url: "https://stream.shariarsuvo.com/hls6/rajdhaniweb.m3u8" },
            { id: 62, name: "Green TV HD", category: "Entertainment", icon: "fa-solid fa-leaf", url: "https://app.ncare.live/c3VydmVyX8RpbEU9Mi8xNy8yMDE0GIDU6RgzQ6NTAgdEoaeFzbF92YWxIZTO0U0ezN1IzMyfvcGVMZEJCTEFWeVN3PTOmdFsaWRtaW51aiPhnPTI2/greentv.stream/live-orgin/greentv.stream/chunks.m3u8" },
            { id: 63, name: "NRB TV HD", category: "Entertainment", icon: "fa-solid fa-hashtag", url: "https://app.ncare.live/live-orgin/nrb-eu.stream/playlist.m3u8" },
            { id: 64, name: "NEXUS TV HD", category: "Entertainment", icon: "fa-solid fa-infinity", url: "https://tvsen6.aynaott.com/nexustv/tracks-v1a1/mono.ts.m3u8" },
            { id: 65, name: "GLOBAL TV HD", category: "Entertainment", icon: "fa-solid fa-globe", url: "https://tvsen6.aynaott.com/globaltvhd/index.m3u8" },
            { id: 66, name: "SA TV HD", category: "Entertainment", icon: "fa-solid fa-camera-retro", url: "https://tvsen6.aynaott.com/satv/index.m3u8" },
            { id: 67, name: "Star Jalsha HD", category: "Entertainment", icon: "fa-solid fa-fire", url: "https://tvsen3.aynaott.com/n64PH4YL/tracks-v1a1/mono.ts.m3u8" },
            { id: 68, name: "Zee Bangla HD", category: "Entertainment", icon: "fa-solid fa-clapperboard", url: "https://padmaonline.duckdns.org:8088/ZeeBanglaHD/tracks-v1a1/mono.m3u8" },
            { id: 69, name: "Colors Bangla HD", category: "Entertainment", icon: "fa-solid fa-palette", url: "https://padmaonline.duckdns.org:8088/ColorsBanglaHD/tracks-v1a1/mono.m3u8" },
            { id: 70, name: "Enter 10 Bangla HD", category: "Entertainment", icon: "fa-solid fa-bolt", url: "https://live-bangla.akamaized.net/liveabr/pub-iobanglakp3sff/live_720p/chunks.m3u8" },
            { id: 71, name: "Rongeen TV", category: "Entertainment", icon: "fa-solid fa-rainbow", url: "https://server.thelegitpro.in/rongeentv/rongeentv/tracks-v1a1/mono.m3u8" },
            { id: 72, name: "Khusbo Bangla TV", category: "Entertainment", icon: "fa-solid fa-wind", url: "https://cdn-4.pishow.tv/live/1473/1473_1.m3u8" },
            { id: 73, name: "DD Bangla TV", category: "Entertainment", icon: "fa-solid fa-square-rss", url: "https://d3qs3d2rkhfqrt.cloudfront.net/out/v1/7ff57cc9046b4c188b51a0d506f36e7f/index_3.m3u8" },

            // HINDI ENTERTAINMENT
            { id: 80, name: "Shemaroo Tv", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-tv", url: "https://cdn-3.pishow.tv/live/230/230_1.m3u8" },
            { id: 81, name: "Tamasha Life HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-face-laugh-beam", url: "https://cdn21lhr.tamashaweb.com:8087/jazzauth/Tamasha-Life-HD-abr/live/Tamasha-Life-HD-H/chunks.m3u8" },
            { id: 82, name: "ARY DIGITAL HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-film", url: "https://ml-pull-dvc-myco.io:2096/ARY_DIGITAL/index.m3u8" },
            { id: 83, name: "Aur Life HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-sun", url: "https://s3.ideationtec.live/Aur_Life/Aur_Life.m3u8" },
            { id: 84, name: "Green Entertainment HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-leaf", url: "https://ml-pull-dvc-myco.io:2096/GREEN_ENTERTAINMENT/index.m3u8" },
            { id: 85, name: "HUM HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-users", url: "https://ml-pull-dvc-myco.io:2096/HUM_ENTERTAINMENT/index.m3u8" },
            { id: 86, name: "PTV NATIONAL", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-flag", url: "https://cdn24lhr.tamashaweb.com:8087/jazzauth/PTVNational-abr/live/193H/chunks.m3u8" },
            { id: 87, name: "AAN TV HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-video", url: "https://cdn24lhr.tamashaweb.com:8087/jazzauth/AAN-TV-abr/live/vsat-aantv-M/chunks.m3u8" },
            { id: 88, name: "HUM SITARY HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-star", url: "https://cdn23lhr.tamashaweb.com:8087/jazzauth/HumSitaray-abr/live/157-4M/chunks.m3u8" },
            { id: 89, name: "GEO HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-g", url: "https://ml-pull-dvc-myco.io:2096/GEO_ENTERTAINEMNT/index.m3u8" },
            { id: 90, name: "VENUS HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-wand-magic-sparkles", url: "http://maxotts.maxdigitaltv.com/x-media/C54/master.m3u8" },
            { id: 91, name: "BOL HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-bullhorn", url: "https://ml-pull-dvc-myco.io:2096/BOL_ENTERTAINMENT/index.m3u8" },
            { id: 92, name: "EXPRESS HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-truck-fast", url: "https://ml-pull-dvc-myco.io:2096/EXPRESS_ENTERTAINMENT/index.m3u8" },
            { id: 93, name: "SAB HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-face-grin-tears", url: "https://ml-pull-dvc-myco.io:2096/SAB_ENTERTAINMENT/index.m3u8" },
            { id: 94, name: "LTN FAMILY HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-people-roof", url: "https://s3.ideationtec.live/LTN_Family_HD/LTN_Family_HD.m3u8" },
            { id: 95, name: "AAJ HD", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-newspaper", url: "https://s2.ideationtec.live/AAJ_Entertainment/AAJ_Entertainment.m3u8" },
            { id: 96, name: "HI DOST", category: "HINDI ENTERTAINMENT", icon: "fa-solid fa-child", url: "https://cdn-1.pishow.tv/live/224/master.m3u8" },

            // MOVIES
            { id: 100, name: "Sony Max HD", category: "Movies", icon: "fa-solid fa-clapperboard", url: "https://padmaonline.duckdns.org:8088/SonyMaxHD/tracks-v1a1/mono.m3u8" },
            { id: 101, name: "Sony Max", category: "Movies", icon: "fa-solid fa-film", url: "https://edge2.roarzone.net:8447/roarzone/edge3/sony_max/tracks-v1a1/mono.m3u8" },
            { id: 102, name: "Sony Max 2", category: "Movies", icon: "fa-solid fa-compact-disc", url: "https://edge2.roarzone.net:8447/roarzone/edge3/sonymax_2/tracks-v1a1/mono.m3u8" },
            { id: 103, name: "ZEE CINEMA HD", category: "Movies", icon: "fa-solid fa-video", url: "https://stream.ottplus.bd/live/zee_cinema_hd_abr/live/zee_cinema_hd_720/chunks.m3u8" },
            { id: 104, name: "ZEE ACTION", category: "Movies", icon: "fa-solid fa-gun", url: "https://stream.ottplus.bd/live/zee_action_abr/live/zee_action_720/chunks.m3u8" },
            { id: 105, name: "ZEE BOLLYWOOD", category: "Movies", icon: "fa-solid fa-guitar", url: "https://edge2.roarzone.net:8447/roarzone/edge3/zee_bollywood/tracks-v1a1/mono.m3u8" },
            { id: 106, name: "ZEE CAFE", category: "Movies", icon: "fa-solid fa-mug-hot", url: "https://edge2.roarzone.net:8447/roarzone/edge3/zee_cafe_hd/tracks-v1a1/mono.m3u8" },
            { id: 107, name: "AND PICTURES", category: "Movies", icon: "fa-solid fa-image", url: "https://stream.ottplus.bd/live/and_picture_hd_abr/live/and_picture_hd_720/chunks.m3u8" },
            { id: 108, name: "STAR GOLD HD", category: "Movies", icon: "fa-solid fa-award", url: "https://proxyserver2.nurmd2006-official.workers.dev/?url=http://maxotts.maxdigitaltv.com/x-media/C103/master.m3u8" },
            { id: 109, name: "Mix Hollywood HD", category: "Movies", icon: "fa-solid fa-ticket", url: "https://ml-pull-hwc.myco.io/MixTV/hls/index.m3u8" },
            { id: 110, name: "Crimes HD", category: "Movies", icon: "fa-solid fa-handcuffs", url: "https://nomawnoijl.gpcdn.net/akash/crimes/chunks.m3u8" },
            { id: 111, name: "Goldmine", category: "Movies", icon: "fa-solid fa-wallet", url: "https://cdn-2.pishow.tv/live/1459/master.m3u8" },
            { id: 112, name: "Goldmine Movies", category: "Movies", icon: "fa-solid fa-vault", url: "https://cdn-2.pishow.tv/live/1461/master.m3u8" },
            { id: 113, name: "Goldmine Movies 2", category: "Movies", icon: "fa-solid fa-treasure-chest", url: "https://cdn-2.pishow.tv/live/1460/master.m3u8" },
            { id: 114, name: "Cinex", category: "Movies", icon: "fa-solid fa-theater-masks", url: "https://gcinemahls.wns.live/hls/stream.m3u8" },
            { id: 115, name: "Uniques HD", category: "Movies", icon: "fa-solid fa-burst", url: "https://nomawnoijl.gpcdn.net/akash/uniques/chunks.m3u8" },
            { id: 116, name: "B4U MOVIES", category: "Movies", icon: "fa-solid fa-popcorn", url: "https://cdn-2.pishow.tv/live/419/419_1.m3u8" },
            { id: 117, name: "B4U KADAK", category: "Movies", icon: "fa-solid fa-fire-flame-curved", url: "https://amg00877-b4unew-amg00877c4-xiaomi-in-5473.playouts.now.amagi.tv/1080p/index.m3u8" },
            { id: 118, name: "MOVIE BOX", category: "Movies", icon: "fa-solid fa-box-open", url: "https://live20.bozztv.com/giatvplayout7/giatv-210731/tracks-v1a1/mono.ts.m3u8" },
            { id: 119, name: "A1", category: "Movies", icon: "fa-solid fa-font", url: "https://cdn21lhr.tamashaweb.com:8087/jazzauth/A1TV-abr/live/vsat-124L/chunks.m3u8" },
            { id: 120, name: "IN PAKISTAN", category: "Movies", icon: "fa-solid fa-map", url: "https://cdn21lhr.tamashaweb.com:8087/jazzauth/Inplus-abr/live/vsat-151M/chunks.m3u8" },
            { id: 121, name: "FILMX", category: "Movies", icon: "fa-solid fa-circle-play", url: "https://s3.ideationtec.live/Filmax/Filmax.m3u8" },
            { id: 122, name: "ZEE Bangla SONAR", category: "Movies", icon: "fa-solid fa-sun", url: "https://stream.ottplus.live/live/zee_bangla_cinema_abr/live/zee_bangla_cinema_480/chunks.m3u8" },
            { id: 123, name: "ANANDA TV", category: "Movies", icon: "fa-solid fa-face-smile-beam", url: "https://playztv-apps.pages.dev/ananda-tv/index.m3u8" },

            // MUSIC
            { id: 130, name: "MTV", category: "Music", icon: "fa-solid fa-music", url: "https://nur.torongoplus.workers.dev/?url=http://maxotts.maxdigitaltv.com/x-media/C655/master.m3u8" },
            { id: 131, name: "Zoom HD", category: "Music", icon: "fa-solid fa-magnifying-glass", url: "https://mumbai-edge.smartplaytv.in/Zoom/tracks-v1a1/mono.m3u8" },
            { id: 132, name: "ZING", category: "Music", icon: "fa-solid fa-headphones", url: "https://stream.ottplus.bd/live/zing_sd_abr/live/zing_sd_720/chunks.m3u8" },
            { id: 133, name: "Music India", category: "Music", icon: "fa-solid fa-guitar", url: "https://cdn-2.pishow.tv/live/226/226_1.m3u8" },
            { id: 134, name: "B4U Music", category: "Music", icon: "fa-solid fa-drum", url: "https://mumt04.tangotv.in/m18aqlK4B4UMUSIC/tracks-v2a1/mono.m3u8" },
            { id: 135, name: "8XM", category: "Music", icon: "fa-solid fa-radio", url: "https://ml-pull-dvc-myco.io:2096/8XM_MUSIC/tracks-v1a1/mono.ts.m3ts.m3u8" },
            { id: 136, name: "9XM", category: "Music", icon: "fa-solid fa-music", url: "https://wiselp.wiseplayout.com/9XM/HD1080/HD1080.m3u8" },
            { id: 137, name: "9X TASHAN", category: "Music", icon: "fa-solid fa-bolt", url: "https://wiselp.wiseplayout.com/9X_Tashan/HD1080/HD1080.m3u8" },
            { id: 138, name: "9X JHAKKAS", category: "Music", icon: "fa-solid fa-fire", url: "https://wiselp.wiseplayout.com/9X_Jhakaas/HD1080/HD1080.m3u8" },
            { id: 139, name: "9X JALWA", category: "Music", icon: "fa-solid fa-glowing-star", url: "https://wiselp.wiseplayout.com/9X_Jalwa/HD1080/HD1080.m3u8" },
            { id: 140, name: "SHEMAROO FILMI GAANE", category: "Music", icon: "fa-solid fa-film", url: "https://prod-runn.cdn.runn.tv/shemaroo/stream/smrfgn/manifest/2.m3u8" },
            { id: 141, name: "DESI CHANNEL", category: "Music", icon: "fa-solid fa-record-vinyl", url: "https://livestream.unlimitedcdn.com/agm-dc/desi-channel/tracks-v1a1/mono.m3u8" },
            { id: 142, name: "DEEWANA HD", category: "Music", icon: "fa-solid fa-face-grin-stars", url: "https://live20.bozztv.com/giatvplayout7/giatv-209592/tracks-v1a1/mono.ts.m3u8" },
            { id: 143, name: "EPIC MUSIC", category: "Music", icon: "fa-solid fa-monument", url: "https://mumt04.tangotv.in/m18aqlK4EPICMUSIC/tracks-v2a1/mono.m3u8" },
            { id: 144, name: "E24", category: "Music", icon: "fa-solid fa-calendar-days", url: "https://mumt04.tangotv.in/m18aqlK4E24/tracks-v2a1/mono.m3u8" },
            { id: 145, name: "SANGEET BANGLA", category: "Music", icon: "fa-solid fa-sliders", url: "https://cdn-4.pishow.tv/live/1143/master.m3u8" },
            { id: 146, name: "BENGALI BEATS", category: "Music", icon: "fa-solid fa-music", url: "https://live20.bozztv.com/giatvplayout7/giatv-209587/tracks-v1a1/mono.ts.m3u8" },

            // INFOTAINMENT
            { id: 160, name: "DISCOVERY HD", category: "Infotainment", icon: "fa-solid fa-compass", url: "https://stream.ottplus.bd/live/discovery_hd_abr/live/discovery_hd_480/chunks.m3u8" },
            { id: 161, name: "DISCOVERY", category: "Infotainment", icon: "fa-solid fa-earth-asia", url: "https://cdn23lhr.tamashaweb.com:8087/jazzauth/DiscoveryHD-abr/live/178H/chunks.m3u8" },
            { id: 162, name: "DISCOVERY ASIA", category: "Infotainment", icon: "fa-solid fa-globe", url: "https://cdn4.skygo.mn/live/disk1/Discovery_Asia/HLSv3-FTA/Discovery_Asia-avc1_3000000=67-mp4a_256000_eng=12.m3u8" },
            { id: 163, name: "DISCOVERY SCIENCE", category: "Infotainment", icon: "fa-solid fa-flask", url: "https://stream.ottplus.bd/live/discovery_science_abr/live/discovery_science_480/chunks.m3u8" },
            { id: 164, name: "DISCOVERY INVESTIGATION", category: "Infotainment", icon: "fa-solid fa-magnifying-glass-chart", url: "https://edge2.roarzone.net:8447/roarzone/edge3/discovary_investigation_hd/tracks-v1a1/mono.m3u8" },
            { id: 165, name: "ANIMAL PLANET", category: "Infotainment", icon: "fa-solid fa-paw", url: "https://stream.ottplus.bd/live/animal_planet_hd_abr/live/animal_planet_hd/chunks.m3u8" },
            { id: 166, name: "HISTORY 18 TV HD", category: "Infotainment", icon: "fa-solid fa-timeline", url: "https://live.thebosstv.com:30443/dwlive/HISTORY/chunks.m3u8" },
            { id: 167, name: "TRAVEL XP HD", category: "Infotainment", icon: "fa-solid fa-plane-departure", url: "https://travelxp-travelxp-1-eu.rakuten.wurl.tv/3000.m3u8" },
            { id: 168, name: "INTELLIGENCE", category: "Infotainment", icon: "fa-solid fa-brain", url: "https://nomawnoijl.gpcdn.net/akash/intelligence/chunks.m3u8" },
            { id: 169, name: "DELICIOUS", category: "Infotainment", icon: "fa-solid fa-utensils", url: "https://nomawnoijl.gpcdn.net/akash/delicious/chunks.m3u8" },
            { id: 170, name: "FOOD NETWORK", category: "Infotainment", icon: "fa-solid fa-bowl-food", url: "https://live.thebosstv.com:30443/dwlive/FOOD-NETWORK/chunks.m3u8" },
            { id: 171, name: "CGTN DOCUMENTARY HD", category: "Infotainment", icon: "fa-solid fa-file-invoice", url: "https://cdn22lhr.tamashaweb.com:8087/jazzauth/CgtnDocumentary-abr/live/171H/chunks.m3u8" },

            // RELIGIOUS
            { id: 180, name: "Islamic TV HD", category: "Religious", icon: "fa-solid fa-kaaba", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1724/output/index.m3u8" },
            { id: 181, name: "Sunnah TV HD", category: "Religious", icon: "fa-solid fa-mosque", url: "https://owrcovcrpy.gpcdn.net/bpk-tv/1713/output/index.m3u8" }
        ];

        /* EPG ডাটা */
        const epgData = {
            "Star Sports Select 1 HD": { title: "Live Cricket Championship", time: "08:00 PM - 11:00 PM" },
            "Somoy TV HD": { title: "ব্রেকিং নিউজ বুলেটিন", time: "সরাসরি সম্প্রচার" },
            "Banglavision HD": { title: "জনপ্রিয় বাংলা মেগা সিরিজ", time: "07:00 PM - 08:00 PM" },
            "Willow SPORTS HD": { title: "International League Live", time: "09:00 PM - 01:00 AM" }
        };

        /* সিলেক্টরস */
        const viewWrapper = document.getElementById("viewWrapper");
        const video = document.getElementById("video");
        const videoScaleWrapper = document.getElementById("videoScaleWrapper");
        const channelGrid = document.getElementById("channelGrid");
        const categorySlider = document.getElementById("categorySlider");
        const playBtn = document.getElementById("playBtn");
        const muteBtn = document.getElementById("muteBtn");
        const fullscreenBtn = document.getElementById("fullscreenBtn");
        const epgTitle = document.getElementById("epgTitle");
        const epgTime = document.getElementById("epgTime");
        const currentChannel = document.getElementById("currentChannel");
        const channelSearch = document.getElementById("channelSearch");
        const totalCount = document.getElementById("totalCount");
        const activeChannelLogo = document.getElementById("activeChannelLogo");
        const videoStatus = document.getElementById("videoStatus");
        const playerChannelName = document.getElementById("playerChannelName");
        const playerChannelLogo = document.getElementById("playerChannelLogo");
        const zoomIndicatorText = document.getElementById("zoomIndicatorText");
        const fitIndicatorText = document.getElementById("fitIndicatorText");
        const topOverlayControls = document.getElementById("topOverlayControls");
        const bottomOverlayControls = document.getElementById("bottomOverlayControls");

        let hls;
        let activeChannelUrl = "";
        let currentSelectedCategory = "All";
        let controlsTimeout;
        
        // জুম এবং ফিট স্টেট কন্ট্রোল
        let currentScaleIndex = 0;
        const scales = [1.0, 1.1, 1.2, 1.3];
        
        let currentFitIndex = 0;
        const fits = ["contain", "cover", "fill"];

        /* ক্যাটাগরি গ্রেডিয়েন্ট লোগো ব্যাকগ্রাউন্ড */
        function getCategoryColor(category) {
            const cat = category.toLowerCase();
            if (cat.includes("sport")) return "logo-sports";
            if (cat.includes("news")) return "logo-news";
            if (cat.includes("movie")) return "logo-movies";
            if (cat.includes("entertainment")) return "logo-entertainment";
            if (cat.includes("music")) return "logo-music";
            if (cat.includes("info")) return "logo-infotainment";
            if (cat.includes("religious")) return "logo-religious";
            return "logo-default";
        }

        /* রিয়েল-টাইম অটো-হাইড ও শো ইভেন্ট কন্ট্রোল */
        function showPlayerControlsTemporarily() {
            // কন্ট্রোল প্যানেল দৃশ্যমান করুন
            topOverlayControls.classList.remove("opacity-0", "invisible");
            topOverlayControls.classList.add("opacity-100", "visible");
            bottomOverlayControls.classList.remove("opacity-0", "invisible");
            bottomOverlayControls.classList.add("opacity-100", "visible");

            // আগের টাইমার ক্যানসেল করা
            if (controlsTimeout) {
                clearTimeout(controlsTimeout);
            }

            // ৩ সেকেন্ডের মধ্যে স্পর্শ না করলে অটোমেটিক অদৃশ্য হবে
            controlsTimeout = setTimeout(() => {
                topOverlayControls.classList.add("opacity-0", "invisible");
                topOverlayControls.classList.remove("opacity-100", "visible");
                bottomOverlayControls.classList.add("opacity-0", "invisible");
                bottomOverlayControls.classList.remove("opacity-100", "visible");
            }, 3000);
        }

        function togglePlayerControls() {
            const isVisible = topOverlayControls.classList.contains("opacity-100");
            if (isVisible) {
                topOverlayControls.classList.add("opacity-0", "invisible");
                topOverlayControls.classList.remove("opacity-100", "visible");
                bottomOverlayControls.classList.add("opacity-0", "invisible");
                bottomOverlayControls.classList.remove("opacity-100", "visible");
                if (controlsTimeout) clearTimeout(controlsTimeout);
            } else {
                showPlayerControlsTemporarily();
            }
        }

        /* ভিউ ট্রানজিশন: প্লেয়ার হাবে নিয়ে যাওয়া */
        function playChannelInTheater(channel) {
            viewWrapper.style.transform = "translateX(-100vw)";

            playerChannelName.innerText = channel.name;
            currentChannel.innerText = channel.name;

            const logoColor = getCategoryColor(channel.category);
            playerChannelLogo.className = `w-9 h-9 rounded-xl flex items-center justify-center text-white shadow-lg ${logoColor}`;
            playerChannelLogo.innerHTML = `<i class="${channel.icon}"></i>`;

            activeChannelLogo.className = `w-8 h-8 rounded-lg flex items-center justify-center text-white text-sm shadow-lg ${logoColor}`;
            activeChannelLogo.innerHTML = `<i class="${channel.icon}"></i>`;

            // HLS ভিডিও লোড ও কানেক্ট
            loadStream(channel.url, channel.name);
            updateEPG(channel.name);

            // প্লেয়ার চালু করার সঙ্গে সঙ্গে বাটনগুলো ১ বার দেখাবে
            showPlayerControlsTemporarily();
        }

        /* ভিউ ট্রানজিশন: হোমে ফেরত আসা */
        function backToCatalog() {
            viewWrapper.style.transform = "translateX(0)";
            video.pause();
            if (hls) {
                hls.destroy();
                hls = null;
            }
        }

        /* কুইক জুম সাইক্লার (ভিডিওর ওপরের বাটন) */
        function cycleVideoScale() {
            currentScaleIndex = (currentScaleIndex + 1) % scales.length;
            const activeScale = scales[currentScaleIndex];
            
            videoScaleWrapper.style.transform = `scale(${activeScale})`;
            zoomIndicatorText.innerText = activeScale.toFixed(1) + "x";
            showPlayerControlsTemporarily();
        }

        /* কুইক এসপেক্ট রেশিও সাইক্লার */
        function cycleVideoFit() {
            currentFitIndex = (currentFitIndex + 1) % fits.length;
            const activeFit = fits[currentFitIndex];
            
            video.style.objectFit = activeFit;
            
            // ইন্ডিকেটর টেক্সট আপডেট
            if(activeFit === "contain") fitIndicatorText.innerText = "Fit";
            if(activeFit === "cover") fitIndicatorText.innerText = "Crop";
            if(activeFit === "fill") fitIndicatorText.innerText = "Stretch";
            showPlayerControlsTemporarily();
        }

        /* HLS প্লেয়ার আর্কিটেকচার এবং এরর রিকভারি */
        function loadStream(url, name) {
            videoStatus.innerText = "সংযোগ স্থাপন...";
            
            if (hls) {
                hls.destroy();
                hls = null;
            }

            video.pause();
            video.removeAttribute("src");
            video.load();

            if (url.includes(".m3u8")) {
                if (Hls.isSupported()) {
                    hls = new Hls({
                        debug: false,
                        enableWorker: true,
                        lowLatencyMode: true,
                        backBufferLength: 45,
                        maxBufferLength: 60
                    });

                    hls.loadSource(url);
                    hls.attachMedia(video);

                    hls.on(Hls.Events.MANIFEST_PARSED, function() {
                        videoStatus.innerText = "লাইভ";
                        video.play().then(() => {
                            playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                        }).catch(e => console.log(e));
                    });

                    hls.on(Hls.Events.ERROR, function(event, data) {
                        if (data.fatal) {
                            switch (data.type) {
                                case Hls.ErrorTypes.NETWORK_ERROR:
                                    videoStatus.innerText = "রিকানেক্ট...";
                                    hls.startLoad();
                                    break;
                                case Hls.ErrorTypes.MEDIA_ERROR:
                                    videoStatus.innerText = "বাফারিং...";
                                    hls.recoverMediaError();
                                    break;
                                default:
                                    videoStatus.innerText = "অফলাইন";
                                    hls.destroy();
                                    break;
                            }
                        }
                    });
                } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
                    video.src = url;
                    video.addEventListener('loadedmetadata', () => {
                        video.play();
                        videoStatus.innerText = "লাইভ (iOS)";
                    });
                }
            } else {
                video.src = url;
                video.load();
                video.play().then(() => {
                    videoStatus.innerText = "ব্রডকাস্ট";
                    playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                }).catch(e => console.log(e));
            }
        }

        /* EPG আপডেট */
        function updateEPG(channelName) {
            const epg = epgData[channelName];
            if (epg) {
                epgTitle.innerText = epg.title;
                epgTime.innerText = epg.time;
            } else {
                epgTitle.innerText = "লাইভ ব্রডকাস্ট স্ট্রিম";
                epgTime.innerText = "সরাসরি সম্প্রচার হচ্ছে";
            }
        }

        /* ক্যাটাগরি তৈরি করার ফাংশন */
        function renderCategories() {
            const uniqueCategories = ["All", ...new Set(channels.map(c => c.category))];
            categorySlider.innerHTML = "";

            uniqueCategories.forEach((cat, index) => {
                const btn = document.createElement("button");
                btn.className = `px-4.5 py-2 rounded-xl text-[9px] font-extrabold tracking-wider uppercase transition-all flex-shrink-0 ${
                    index === 0 
                    ? "bg-gradient-to-r from-purple-600 to-indigo-600 text-white shadow-lg shadow-purple-500/20 border border-purple-400/30" 
                    : "bg-slate-900/50 text-slate-400 border border-slate-800/80 hover:text-white"
                }`;
                btn.innerText = cat;

                btn.onclick = () => {
                    document.querySelectorAll("#categorySlider button").forEach(b => {
                        b.className = "px-4.5 py-2 rounded-xl text-[9px] font-extrabold tracking-wider uppercase transition-all flex-shrink-0 bg-slate-900/50 text-slate-400 border border-slate-800/80 hover:text-white";
                    });
                    btn.className = "px-4.5 py-2 rounded-xl text-[9px] font-extrabold tracking-wider uppercase transition-all flex-shrink-0 bg-gradient-to-r from-purple-600 to-indigo-600 text-white shadow-lg shadow-purple-500/20 border border-purple-400/30";
                    currentSelectedCategory = cat;
                    renderChannels();
                };
                categorySlider.appendChild(btn);
            });
        }

        /* ক্যাটালগ গ্রিডে কার্ড রেন্ডার করা */
        function renderChannels() {
            channelGrid.innerHTML = "";
            const searchVal = channelSearch.value.toLowerCase().trim();

            const filtered = channels.filter(channel => {
                const matchesCat = (currentSelectedCategory === "All" || channel.category === currentSelectedCategory);
                const matchesSearch = channel.name.toLowerCase().includes(searchVal);
                return matchesCat && matchesSearch;
            });

            totalCount.innerText = `${filtered.length} Channels`;

            filtered.forEach(channel => {
                const card = document.createElement("div");
                const colorClass = getCategoryColor(channel.category);
                
                card.className = "premium-card rounded-2xl p-3 flex flex-col items-center text-center cursor-pointer relative overflow-hidden group";
                
                card.innerHTML = `
                    <!-- লোগো কন্টেইনার -->
                    <div class="w-12 h-12 rounded-xl flex items-center justify-center text-white text-base shadow-lg mb-2.5 ${colorClass}">
                        <i class="${channel.icon || 'fa-solid fa-satellite-dish'}"></i>
                    </div>
                    <!-- চ্যানেল ডিটেইলস -->
                    <span class="text-[7px] uppercase tracking-wider text-slate-500 font-extrabold mb-1 block">${channel.category}</span>
                    <h3 class="text-[11px] font-bold text-slate-200 line-clamp-1 group-hover:text-cyan-400 transition-colors">${channel.name}</h3>
                    <!-- গলোয়িং লাইভ সেশন ইন্ডিকেটর -->
                    <div class="absolute top-1.5 right-1.5 flex items-center gap-1 bg-slate-950/80 px-1.5 py-0.5 rounded-md border border-slate-900">
                        <span class="w-1.5 h-1.5 rounded-full bg-cyan-400 live-dot"></span>
                        <span class="text-[6px] text-cyan-400 font-extrabold">LIVE</span>
                    </div>
                `;

                // কার্ডে ক্লিক করলেই প্লেয়ার মোড চালু হয়ে যাবে
                card.onclick = () => {
                    playChannelInTheater(channel);
                };

                channelGrid.appendChild(card);
            });
        }

        /* প্লে / পজ বাটন ইভেন্ট */
        playBtn.onclick = () => {
            if (video.paused) {
                video.play();
                playBtn.innerHTML = '<i class="fas fa-pause"></i>';
            } else {
                video.pause();
                playBtn.innerHTML = '<i class="fas fa-play"></i>';
            }
            showPlayerControlsTemporarily();
        };

        /* মিউট কন্ট্রোল */
        muteBtn.onclick = () => {
            video.muted = !video.muted;
            muteBtn.innerHTML = video.muted 
                ? '<i class="fas fa-volume-mute text-red-500"></i>' 
                : '<i class="fas fa-volume-up"></i>';
            showPlayerControlsTemporarily();
        };

        /* ফুলস্ক্রিন অ্যাকশন */
        fullscreenBtn.onclick = () => {
            if (video.requestFullscreen) {
                video.requestFullscreen();
            } else if (video.webkitEnterFullscreen) {
                video.webkitEnterFullscreen();
            } else if (video.mozRequestFullScreen) {
                video.mozRequestFullScreen();
            }
            showPlayerControlsTemporarily();
        };

        /* লাইভ সার্চ ইনপুট লিসেনার */
        channelSearch.addEventListener("input", renderChannels);

        /* ক্যাটাগরি স্লাইড মাউস হুইল কন্ট্রোল */
        categorySlider.addEventListener("wheel", (evt) => {
            evt.preventDefault();
            categorySlider.scrollLeft += evt.deltaY;
        });

        /* অ্যাপ প্রথম চালুর লজিক */
        renderCategories();
        renderChannels();

    </script>
</body>
</html>
