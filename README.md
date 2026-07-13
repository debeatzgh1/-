
<!-- Start of OpenWidget (www.openwidget.com) code -->
<script>
  window.__ow = window.__ow || {};
  window.__ow.organizationId = "1530440f-86f5-4585-9e2c-943ef1d0d437";
  window.__ow.integration_name = "manual_settings";
  window.__ow.product_name = "openwidget";   
  ;(function(n,t,c){function i(n){return e._h?e._h.apply(null,n):e._q.push(n)}var e={_q:[],_h:null,_v:"2.0",on:function(){i(["on",c.call(arguments)])},once:function(){i(["once",c.call(arguments)])},off:function(){i(["off",c.call(arguments)])},get:function(){if(!e._h)throw new Error("[OpenWidget] You can't use getters before load.");return i(["get",c.call(arguments)])},call:function(){i(["call",c.call(arguments)])},init:function(){var n=t.createElement("script");n.async=!0,n.type="text/javascript",n.src="https://cdn.openwidget.com/openwidget.js",t.head.appendChild(n)}};!n.__ow.asyncInit&&e.init(),n.OpenWidget=n.OpenWidget||e}(window,document,[].slice))
</script>
<noscript>You need to <a href="https://www.openwidget.com/enable-javascript" rel="noopener nofollow">enable JavaScript</a> to use the communication tool powered by <a href="https://www.openwidget.com/" rel="noopener nofollow" target="_blank">OpenWidget</a></noscript>
<!-- End of OpenWidget code -->

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DeBeatzGH Premium Hub</title>
    <!-- Tailwind CSS for modern utility styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Pulse Animation for CTA elements */
        @keyframes custom-pulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(99, 102, 241, 0.7); }
            50% { transform: scale(1.03); box-shadow: 0 0 0 10px rgba(99, 102, 241, 0); }
        }
        .animate-pulse-premium {
            animation: custom-pulse 2s infinite;
        }

        /* Lazy loading fading effect for sections */
        .lazy-section {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }
        .lazy-section.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Hide scrollbar behavior when overlay is active */
        .no-scroll {
            overflow: hidden;
        }
    </style>
</head>
<body class="bg-gray-950 text-gray-100 font-sans no-scroll">

    <!-- 1. PRE-LOAD SOCIALCREATOR APP OVERLAY -->
    <div id="app-overlay" class="fixed inset-0 z-50 bg-gray-950 flex flex-col items-center justify-center transition-all duration-500">
        <div class="text-center p-6 max-w-sm w-full">
            <div class="w-20 h-20 bg-indigo-600 rounded-2xl mx-auto flex items-center justify-center mb-6 animate-pulse-premium">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
            </div>
            <h2 class="text-2xl font-bold text-white mb-2">Launching TechShop</h2>
            <p class="text-gray-400 text-sm mb-6">Connecting you to our official social ecosystem...</p>
            <button onclick="dismissOverlay()" class="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-medium py-3 px-6 rounded-xl transition duration-200">
                Enter Homepage
            </button>
        </div>
    </div>

    <!-- 2. TOP FLOATING INSTALL BAR -->
    <div id="install-bar" class="fixed top-0 left-0 right-0 z-40 bg-indigo-900/90 backdrop-blur-md border-b border-indigo-500/30 px-4 py-3 transform translate-y-0 transition-transform duration-300">
        <div class="max-w-6xl mx-auto flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <span class="flex h-3 w-3 relative">
                    <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                    <span class="relative inline-flex rounded-full h-3 w-3 bg-emerald-500"></span>
                </span>
                <p class="text-sm md:text-base font-medium text-white">
                    Experience DeBeatzGH natively. Install our Web App now!
                </p>
            </div>
            <div class="flex items-center space-x-4">
                <a href="https://www.socialcreator.com/techshop/?s=322742" target="_blank" class="bg-white text-indigo-900 hover:bg-indigo-50 text-xs md:text-sm font-semibold py-1.5 px-4 rounded-lg flex items-center transition duration-200">
                    Install
                    <!-- Arrow Icon linking directly to socialcreator application -->
                    <svg class="w-4 h-4 ml-1.5 transform stroke-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
                </a>
            </div>
        </div>
    </div>

    <!-- MAIN CONTENT CONTAINER (Padded for floating top bar) -->
    <main class="pt-20 min-h-screen flex flex-col justify-between">
        
        <!-- HERO SECTION -->
        <section class="max-w-4xl mx-auto px-6 py-16 text-center lazy-section">
            <span class="text-xs font-bold tracking-widest text-indigo-400 uppercase bg-indigo-950 border border-indigo-800 px-3 py-1.5 rounded-full">Premium Digital Services</span>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-white mt-6 mb-4">
                DeBeatzGH <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-purple-500">TechHub</span>
            </h1>
            <p class="text-lg text-gray-400 max-w-2xl mx-auto mb-8">
                Building custom AI chatbots, custom websites, high-performance web applications, and premium content systems tailored to scale your brand.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <a href="https://www.socialcreator.com/techshop/?s=314605" target="_blank" class="bg-indigo-600 hover:bg-indigo-500 text-white font-medium py-3 px-8 rounded-xl transition duration-200 shadow-lg shadow-indigo-600/20">
                    submit message 
                </a>
                <button onclick="toggleMessageInterface()" class="bg-gray-900 hover:bg-gray-800 border border-gray-800 text-gray-300 font-medium py-3 px-8 rounded-xl transition duration-200">
                    Get a Quote
                </button>
            </div>
        </section>

        <!-- PREMIUM FEATURES SECTION -->
        <section class="max-w-6xl mx-auto px-6 py-12 w-full lazy-section">
            <h2 class="text-2xl font-bold mb-8 text-center md:text-left">Premium Features</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="bg-gray-900 border border-gray-800 p-6 rounded-2xl transition duration-300 hover:border-indigo-500/50">
                    <div class="w-12 h-12 bg-indigo-950 border border-indigo-800 rounded-xl flex items-center justify-center mb-4 text-indigo-400">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 002-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    </div>
                    <h3 class="text-lg font-bold mb-2">Custom Development</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">Tailor-made websites, WhatsApp catalogs, and standalone cross-platform web structures optimized cleanly for rapid performance.</p>
                </div>
                <div class="bg-gray-900 border border-gray-800 p-6 rounded-2xl transition duration-300 hover:border-indigo-500/50">
                    <div class="w-12 h-12 bg-indigo-950 border border-indigo-800 rounded-xl flex items-center justify-center mb-4 text-indigo-400">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"></path></svg>
                    </div>
                    <h3 class="text-lg font-bold mb-2">AI Integrations</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">Deploy smart, production-ready context-aware chatbots trained explicitly on business-specific goals and customer workflows.</p>
                </div>
                <div class="bg-gray-900 border border-gray-800 p-6 rounded-2xl transition duration-300 hover:border-indigo-500/50">
                    <div class="w-12 h-12 bg-indigo-950 border border-indigo-800 rounded-xl flex items-center justify-center mb-4 text-indigo-400">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path></svg>
                    </div>
                    <h3 class="text-lg font-bold mb-2">Content Production</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">High-converting SEO blog architecture, clean landing page copy, and targeted multi-channel digital brand content.</p>
                </div>
            </div>
        </section>

        <!-- PREMIUM FAQ SECTION FOR DEBEATZGH -->
        <section class="max-w-4xl mx-auto px-6 py-12 w-full lazy-section">
            <h2 class="text-2xl font-bold mb-6 text-center">Frequently Asked Questions</h2>
            <div class="space-y-4">
                <!-- FAQ Item 1 -->
                <div class="bg-gray-900 border border-gray-800 rounded-xl overflow-hidden">
                    <button onclick="toggleFaq(this)" class="w-full flex justify-between items-center p-5 text-left font-medium text-gray-200 hover:bg-gray-800/50 transition">
                        <span>What premium services does DeBeatzGH offer?</span>
                        <svg class="w-5 h-5 text-gray-400 transform transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div class="hidden p-5 text-sm text-gray-400 border-t border-gray-800 bg-gray-950/40">
                        DeBeatzGH specializes in modern custom chatbot workflows, clean interface web creation (Blogger, WordPress, static setups), standalone application systems, and high-quality technological content generation.
                    </div>
                </div>
                <!-- FAQ Item 2 -->
                <div class="bg-gray-900 border border-gray-800 rounded-xl overflow-hidden">
                    <button onclick="toggleFaq(this)" class="w-full flex justify-between items-center p-5 text-left font-medium text-gray-200 hover:bg-gray-800/50 transition">
                        <span>How can I access the TechShop ecosystem natively?</span>
                        <svg class="w-5 h-5 text-gray-400 transform transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div class="hidden p-5 text-sm text-gray-400 border-t border-gray-800 bg-gray-950/40">
                        You can easily add our framework directly to your home screen by clicking the install indicator at the top of this page or interacting directly through the main application portal links.
                    </div>
                </div>
                <!-- FAQ Item 3 -->
                <div class="bg-gray-900 border border-gray-800 rounded-xl overflow-hidden">
                    <button onclick="toggleFaq(this)" class="w-full flex justify-between items-center p-5 text-left font-medium text-gray-200 hover:bg-gray-800/50 transition">
                        <span>Can I request custom modifications on this application?</span>
                        <svg class="w-5 h-5 text-gray-400 transform transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div class="hidden p-5 text-sm text-gray-400 border-t border-gray-800 bg-gray-950/40">
                        Yes. Use the floating chat/comment asset in the bottom corner of your screen to immediately surface the live secure intake forms inside the UI without leaving the site.
                    </div>
                </div>
            </div>
        </section>

        <!-- FOOTER -->
        <footer class="border-t border-gray-900 py-6 text-center text-xs text-gray-500 w-full">
            &copy; 2026 DeBeatzGH. Built for Premium Performance. All Rights Reserved.
        </footer>
    </main>

    <!-- 3. MEDIUM-STYLE INTERACTIVE COMMENT ICON & MODAL INTERFACE -->
    <div class="fixed bottom-6 right-6 z-40">
        <button onclick="toggleMessageInterface()" class="w-14 h-14 bg-indigo-600 hover:bg-indigo-500 text-white rounded-full flex items-center justify-center shadow-2xl transition duration-200 focus:outline-none relative group animate-bounce">
            <!-- Medium-Style Comment Icon Indicator -->
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.477 2 2 6.045 2 11c0 2.486 1.12 4.737 2.96 6.295-.17 1.1-.64 2.72-1.74 3.74-.15.14-.17.37-.05.53.11.14.3.2.48.14 2.84-.87 4.96-2.14 5.92-2.83C10.36 18.91 11.17 19 12 19c5.523 0 10-4.045 10-9S17.523 2 12 2zm0 15c-.65 0-1.29-.07-1.91-.21-.19-.04-.39 0-.54.12-.62.47-2.07 1.36-4.13 1.94.46-.72.84-1.63.99-2.52.03-.22-.06-.44-.24-.56C4.41 14.61 3.5 12.92 3.5 11c0-4.136 3.813-7.5 8.5-7.5s8.5 3.364 8.5 7.5-3.813 7.5-8.5 7.5z"/></svg>
            <span class="absolute -top-1 -right-1 flex h-4 w-4 bg-purple-500 rounded-full text-[10px] items-center justify-center font-bold">!</span>
        </button>
    </div>

    <!-- Inline Iframe Drawer Component -->
    <div id="message-drawer" class="fixed inset-y-0 right-0 z-50 w-full md:w-[450px] bg-gray-900 border-l border-gray-800 shadow-2xl transform translate-x-full transition-transform duration-300 ease-in-out hidden">
        <div class="flex flex-col h-full">
            <div class="p-4 bg-gray-950 border-b border-gray-800 flex items-center justify-between">
                <div class="flex items-center space-x-2">
                    <span class="w-2 h-2 bg-indigo-500 rounded-full animate-ping"></span>
                    <h3 class="font-bold text-white text-sm"></h3>
                </div>
                <button onclick="toggleMessageInterface()" class="text-gray-400 hover:text-white transition">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
            </div>
            <!-- Live Iframe Source Integration -->
            <div class="flex-1 bg-gray-950 relative">
                <iframe src="https://www.socialcreator.com/techshop/?s=322742" class="w-full h-full border-0" allow="autoplay"></iframe>
            </div>
        </div>
    </div>

    <!-- SCRIPTS FOR EVENT HANDLING & LAZY LOADING -->
    <script>
        // Dismiss pre-load blocker screen
        function dismissOverlay() {
            const overlay = document.getElementById('app-overlay');
            overlay.classList.add('opacity-0', 'pointer-events-none');
            document.body.classList.remove('no-scroll');
            
            // Trigger lazy loading verification instantly once page opens
            triggerLazyLoadCheck();
        }

        // Toggle Right-Hand Message Drawer Overlay
        function toggleMessageInterface() {
            const drawer = document.getElementById('message-drawer');
            if(drawer.classList.contains('hidden')) {
                drawer.classList.remove('hidden');
                setTimeout(() => drawer.classList.remove('translate-x-full'), 10);
            } else {
                drawer.classList.add('translate-x-full');
                setTimeout(() => drawer.classList.add('hidden'), 300);
            }
        }

        // Toggle FAQ Accordion blocks
        function toggleFaq(button) {
            const content = button.nextElementSibling;
            const icon = button.querySelector('svg');
            content.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        // Simple Intersection Observer Implementation for Content Lazy Load
        function triggerLazyLoadCheck() {
            const sections = document.querySelectorAll('.lazy-section');
            const observerOptions = {
                root: null,
                threshold: 0.1
            };

            const observer = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, observerOptions);

            sections.forEach(section => {
                observer.observe(section);
            });
        }
    </script>
</body>
</html>
