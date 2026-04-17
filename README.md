<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Famis Digital | Next-Gen Digital Agency</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #030712; color: #f3f4f6; }
        .glass { background: rgba(255, 255, 255, 0.03); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.1); }
        .gradient-text { background: linear-gradient(90deg, #6366f1, #a855f7); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    </style>
</head>
<body class="selection:bg-indigo-500 selection:text-white">

    <nav class="fixed w-full z-50 glass py-4">
        <div class="max-w-7xl mx-auto px-6 flex justify-between items-center">
            <h1 class="text-2xl font-bold tracking-tighter uppercase">Famis<span class="text-indigo-500">Digital</span></h1>
            <div class="hidden md:flex space-x-8 text-sm font-medium">
                <a href="#services" class="hover:text-indigo-400 transition">Services</a>
                <a href="#about" class="hover:text-indigo-400 transition">About</a>
                <a href="https://www.facebook.com/people/Famis-Digital/61570691788337/" class="bg-indigo-600 px-5 py-2 rounded-full hover:bg-indigo-700 transition">Contact Us</a>
            </div>
        </div>
    </nav>

    <section class="pt-32 pb-20 px-6">
        <div class="max-w-5xl mx-auto text-center">
            <h2 class="text-5xl md:text-7xl font-extrabold mb-6 leading-tight">
                Scale Your Brand with <span class="gradient-text">AI & Strategy</span>
            </h2>
            <p class="text-gray-400 text-lg md:text-xl mb-10 max-w-2xl mx-auto">
                Famis Digital specializes in premium content creation and automated business solutions for local and international markets.
            </p>
            <div class="flex flex-col md:flex-row justify-center gap-4">
                <a href="#services" class="bg-white text-black px-8 py-4 rounded-xl font-semibold hover:bg-gray-200 transition">View Our Services</a>
                <a href="#" class="glass px-8 py-4 rounded-xl font-semibold hover:bg-white/10 transition">Book a Consultation</a>
            </div>
        </div>
    </section>

    <section id="services" class="py-20 px-6 bg-[#050a18]">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h3 class="text-3xl font-bold mb-4">Our Expertise</h3>
                <div class="h-1 w-20 bg-indigo-500 mx-auto"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="glass p-8 rounded-2xl hover:scale-105 transition duration-300">
                    <div class="text-indigo-500 mb-4">🎥</div>
                    <h4 class="text-xl font-bold mb-2">Video Editing</h4>
                    <p class="text-gray-400 text-sm">Professional cinematic editing for YouTube, Reels, and Commercial Ads.</p>
                </div>

                <div class="glass p-8 rounded-2xl hover:scale-105 transition duration-300">
                    <div class="text-indigo-500 mb-4">📱</div>
                    <h4 class="text-xl font-bold mb-2">Social Media</h4>
                    <p class="text-gray-400 text-sm">Grow your presence on Facebook, TikTok, and Instagram with high-engagement strategies.</p>
                </div>

                <div class="glass p-8 rounded-2xl hover:scale-105 transition duration-300">
                    <div class="text-indigo-500 mb-4">📍</div>
                    <h4 class="text-xl font-bold mb-2">Google Business</h4>
                    <p class="text-gray-400 text-sm">Register your physical or digital business on Google Maps to attract local leads.</p>
                </div>

                <div class="glass p-8 rounded-2xl hover:scale-105 transition duration-300">
                    <div class="text-indigo-500 mb-4">🤖</div>
                    <h4 class="text-xl font-bold mb-2">AI Solutions</h4>
                    <p class="text-gray-400 text-sm">Automate your workflow with custom AI Voice Agents and CRM integrations.</p>
                </div>
            </div>
        </div>
    </section>

    <footer class="py-10 border-t border-white/10 text-center">
        <p class="text-gray-500 text-sm">&copy; 2026 Famis Digital. All Rights Reserved.</p>
        <div class="mt-4 flex justify-center space-x-6 text-gray-400">
            <a href="https://www.facebook.com/people/Famis-Digital/61570691788337/" class="hover:text-white">Facebook</a>
            <a href="#" class="hover:text-white">LinkedIn</a>
            <a href="#" class="hover:text-white">WhatsApp</a>
        </div>
    </footer>

</body>
</html>
