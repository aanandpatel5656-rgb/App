<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Shop the latest Nike shoes, apparel, and accessories. Just Do It.">
    <title>Nike Store | Just Do It</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts (Inter) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&display=swap" rel="stylesheet">
    
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        body { font-family: 'Inter', sans-serif; }
        
        /* Custom Scrollbar Hiding */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Focus outline for accessibility */
        *:focus-visible {
            outline: 2px solid #000;
            outline-offset: 2px;
        }
        
        /* Skip to content link (Hidden until focused) */
        .skip-link {
            position: absolute; top: -40px; left: 0; background: #000; color: white; 
            padding: 8px; z-index: 100; transition: top 0.3s;
        }
        .skip-link:focus { top: 0; }
    </style>
</head>
<body class="bg-white text-gray-900 antialiased">

    <!-- ACCESSIBILITY: Skip Link -->
    <a href="#main-content" class="skip-link">Skip to main content</a>

    <!-- TOP BAR -->
    <div class="bg-gray-100 py-2 text-xs font-medium text-center hidden md:block" role="banner">
        <div class="container mx-auto">
            <a href="#" class="mx-4 hover:underline">Find a Store</a>
            <a href="#" class="mx-4 hover:underline">Help</a>
            <a href="#" class="mx-4 hover:underline">Join Us</a>
            <a href="#" class="mx-4 hover:underline">Sign In</a>
        </div>
    </div>

    <!-- NAVIGATION -->
    <header class="sticky top-0 bg-white z-50 shadow-sm">
        <nav class="flex items-center justify-between px-6 py-4 max-w-[1920px] mx-auto" aria-label="Main Navigation">
            
            <!-- Logo -->
            <a href="#" class="w-16" aria-label="Nike Home">
                <svg class="w-16 h-auto" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                    <path d="M21 8.25C21 8.25 10 16.25 4.5 16.25C2.5 16.25 1.5 15.25 1.5 15.25C1.5 15.25 5.5 12.75 12 8.75C17.5 5.25 21 8.25 21 8.25Z" stroke="black" stroke-width="2" fill="black"/>
                </svg>
            </a>

            <!-- Desktop Menu -->
            <div class="hidden md:flex space-x-8 font-semibold text-sm lg:text-base">
                <a href="#" class="hover:border-b-2 border-black pb-1">New & Featured</a>
                <a href="#" class="hover:border-b-2 border-black pb-1">Men</a>
                <a href="#" class="hover:border-b-2 border-black pb-1">Women</a>
                <a href="#" class="hover:border-b-2 border-black pb-1">Kids</a>
                <a href="#" class="hover:border-b-2 border-black pb-1">Sale</a>
            </div>

            <!-- Icons & Mobile Toggle -->
            <div class="flex items-center space-x-2 md:space-x-4">
                <!-- Search Form -->
                <form action="#" class="relative hidden lg:block" role="search">
                    <label for="search" class="sr-only">Search</label>
                    <i class="fa-solid fa-magnifying-glass absolute left-3 top-2.5 text-gray-500" aria-hidden="true"></i>
                    <input type="search" id="search" placeholder="Search" class="bg-gray-100 rounded-full py-2 pl-10 pr-4 w-40 focus:w-60 transition-all outline-none hover:bg-gray-200">
                </form>

                <button class="hover:bg-gray-200 p-2 rounded-full" aria-label="Favorites">
                    <i class="fa-regular fa-heart text-xl"></i>
                </button>
                
                <button class="hover:bg-gray-200 p-2 rounded-full" aria-label="Shopping Bag">
                    <i class="fa-solid fa-bag-shopping text-xl"></i>
                </button>
                
                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden hover:bg-gray-200 p-2 rounded-full" aria-label="Open Menu" aria-expanded="false">
                    <i class="fa-solid fa-bars text-xl"></i>
                </button>
            </div>
        </nav>

        <!-- Mobile Menu (Hidden by default) -->
        <div id="mobile-menu" class="hidden md:hidden bg-white absolute w-full border-t border-gray-200 shadow-lg">
            <div class="flex flex-col p-6 space-y-4 font-bold text-xl">
                <a href="#" class="py-2">New & Featured</a>
                <a href="#" class="py-2">Men</a>
                <a href="#" class="py-2">Women</a>
                <a href="#" class="py-2">Kids</a>
                <a href="#" class="py-2 text-red-600">Sale</a>
            </div>
        </div>
    </header>

    <!-- PROMO BAR -->
    <div class="bg-gray-100 text-center py-3 border-b border-gray-200">
        <p class="font-bold text-sm">Hello Nike App</p>
        <p class="text-xs mt-1">Download the app to access everything Nike. <a href="#" class="underline font-medium hover:text-gray-600">Get Your Great</a></p>
    </div>

    <main id="main-content">
        <!-- HERO SECTION -->
        <section class="w-full mb-12 relative" aria-label="Featured Promotion">
            <div class="relative w-full h-[60vh] md:h-[85vh] overflow-hidden">
                <!-- Using a darker overlay for text contrast -->
                <div class="absolute inset-0 bg-black/10 z-10"></div>
                <img src="https://images.unsplash.com/photo-1556906781-9a412961c28c?q=80&w=2070&auto=format&fit=crop" 
                     alt="Runner tying shoelaces on a track" 
                     class="w-full h-full object-cover object-center">
                
                <div class="absolute bottom-12 left-6 md:left-12 z-20 text-white max-w-2xl">
                    <p class="font-medium text-lg mb-2 drop-shadow-md">Nike Air Max</p>
                    <h1 class="text-5xl md:text-8xl font-black uppercase tracking-tighter mb-6 drop-shadow-lg leading-none">JUST DO IT</h1>
                    <p class="mb-8 text-lg font-medium drop-shadow-md hidden md:block">Experience the comfort that keeps you moving forward.</p>
                    
                    <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#" class="bg-white text-black px-8 py-3 rounded-full font-bold hover:bg-gray-300 transition text-center">Shop Men</a>
                        <a href="#" class="bg-white text-black px-8 py-3 rounded-full font-bold hover:bg-gray-300 transition text-center">Shop Women</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- PRODUCT CAROUSEL -->
        <section class="px-6 md:px-12 mb-20 max-w-[1920px] mx-auto" aria-labelledby="trending-heading">
            <div class="flex justify-between items-end mb-6">
                <h2 id="trending-heading" class="text-2xl md:text-3xl font-bold">Trending Now</h2>
                <div class="space-x-2 hidden md:block">
                    <button id="scroll-left" class="bg-gray-100 p-3 rounded-full hover:bg-gray-200 disabled:opacity-50" aria-label="Scroll Left">
                        <i class="fa-solid fa-chevron-left"></i>
                    </button>
                    <button id="scroll-right" class="bg-gray-100 p-3 rounded-full hover:bg-gray-200" aria-label="Scroll Right">
                        <i class="fa-solid fa-chevron-right"></i>
                    </button>
                </div>
            </div>

            <div id="product-container" class="flex space-x-4 overflow-x-auto no-scrollbar pb-8 scroll-smooth">
                <!-- Product 1 -->
                <article class="min-w-[300px] md:min-w-[400px] cursor-pointer group">
                    <div class="bg-[#F5F5F5] mb-4 relative overflow-hidden aspect-square">
                        <img src="https://images.unsplash.com/photo-1600185365926-3a2ce3cdb9eb?w=800&q=80" 
                             alt="Nike Air Force 1 '07 side view" 
                             loading="lazy"
                             class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-semibold text-lg">Nike Air Force 1 '07</h3>
                            <p class="text-gray-500">Men's Shoes</p>
                        </div>
                        <p class="font-medium">$110</p>
                    </div>
                </article>

                <!-- Product 2 -->
                <article class="min-w-[300px] md:min-w-[400px] cursor-pointer group">
                    <div class="bg-[#F5F5F5] mb-4 relative overflow-hidden aspect-square">
                        <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=800&q=80" 
                             alt="Red Nike Air Max 90" 
                             loading="lazy"
                             class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-semibold text-lg">Nike Air Max 90</h3>
                            <p class="text-gray-500">Women's Shoes</p>
                        </div>
                        <p class="font-medium">$130</p>
                    </div>
                </article>

                <!-- Product 3 -->
                <article class="min-w-[300px] md:min-w-[400px] cursor-pointer group">
                    <div class="bg-[#F5F5F5] mb-4 relative overflow-hidden aspect-square">
                        <img src="https://images.unsplash.com/photo-1515955656352-a1fa3ffcd111?w=800&q=80" 
                             alt="Blue Nike Running Shoes" 
                             loading="lazy"
                             class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-semibold text-lg">Nike Pegasus 40</h3>
                            <p class="text-gray-500">Running Shoes</p>
                        </div>
                        <p class="font-medium">$140</p>
                    </div>
                </article>

                <!-- Product 4 -->
                <article class="min-w-[300px] md:min-w-[400px] cursor-pointer group">
                    <div class="bg-[#F5F5F5] mb-4 relative overflow-hidden aspect-square">
                        <img src="https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?w=800&q=80" 
                             alt="Green Nike Dunk High" 
                             loading="lazy"
                             class="w-full h-full object-cover mix-blend-multiply group-hover:scale-105 transition duration-500">
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <h3 class="font-semibold text-lg">Nike Dunk High Retro</h3>
                            <p class="text-gray-500">Men's Shoes</p>
                        </div>
                        <p class="font-medium">$125</p>
                    </div>
                </article>
            </div>
        </section>

        <!-- FEATURED BANNER -->
        <section class="px-6 md:px-12 mb-20 max-w-[1920px] mx-auto" aria-label="Secondary Promotion">
            <h2 class="text-2xl font-bold mb-6">Featured</h2>
            <div class="relative h-[500px] md:h-[700px] w-full overflow-hidden group">
                <img src="https://images.unsplash.com/photo-1517466787929-bc90951d0974?q=80&w=1920" 
                     alt="Runner on a track at night" 
                     loading="lazy"
                     class="w-full h-full object-cover object-center brightness-75 group-hover:scale-105 transition duration-700">
                
                <div class="absolute bottom-12 left-6 md:left-12 text-white">
                    <p class="font-medium mb-2 text-lg">New Arrivals</p>
                    <h2 class="text-4xl md:text-6xl font-black uppercase mb-6 max-w-lg">Run Past The Future</h2>
                    <a href="#" class="inline-block bg-white text-black px-8 py-3 rounded-full font-bold hover:bg-gray-300 transition">Shop Running</a>
                </div>
            </div>
        </section>

        <!-- MEMBERSHIP CTA -->
        <section class="px-6 md:px-12 mb-20 max-w-[1920px] mx-auto">
            <div class="text-center max-w-3xl mx-auto">
                <h2 class="text-4xl md:text-5xl font-black uppercase mb-6">Nike Membership</h2>
                <p class="mb-8 text-lg">Join for free. Get access to the best of Nike, including exclusive products, inspiration and community.</p>
                <div class="flex justify-center space-x-4">
                    <button class="bg-black text-white px-6 py-2 rounded-full font-bold hover:bg-gray-800">Join Us</button>
                    <button class="bg-white border border-gray-300 text-black px-6 py-2 rounded-full font-bold hover:bg-gray-100">Sign In</button>
                </div>
            </div>
        </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-black text-white pt-16 pb-8 px-6 md:px-12" role="contentinfo">
        <div class="max-w-[1920px] mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
                <!-- Primary Links -->
                <nav aria-label="Footer Primary">
                    <ul class="flex flex-col space-y-4 uppercase font-bold text-sm font-oswald tracking-wide">
                        <li><a href="#" class="hover:text-gray-400">Find a Store</a></li>
                        <li><a href="#" class="hover:text-gray-400">Become a Member</a></li>
                        <li><a href="#" class="hover:text-gray-400">Send Us Feedback</a></li>
                        <li><a href="#" class="hover:text-gray-400">Student Discounts</a></li>
                    </ul>
                </nav>
                
                <!-- Help Column -->
                <nav aria-label="Get Help">
                    <h4 class="font-bold uppercase text-sm mb-4 text-white">Get Help</h4>
                    <ul class="flex flex-col space-y-3 text-xs text-gray-400">
                        <li><a href="#" class="hover:text-white">Order Status</a></li>
                        <li><a href="#" class="hover:text-white">Delivery</a></li>
                        <li><a href="#" class="hover:text-white">Returns</a></li>
                        <li><a href="#" class="hover:text-white">Payment Options</a></li>
                        <li><a href="#" class="hover:text-white">Contact Us</a></li>
                    </ul>
                </nav>

                <!-- About Column -->
                <nav aria-label="About Nike">
                    <h4 class="font-bold uppercase text-sm mb-4 text-white">About Nike</h4>
                    <ul class="flex flex-col space-y-3 text-xs text-gray-400">
                        <li><a href="#" class="hover:text-white">News</a></li>
                        <li><a href="#" class="hover:text-white">Careers</a></li>
                        <li><a href="#" class="hover:text-white">Investors</a></li>
                        <li><a href="#" class="hover:text-white">Sustainability</a></li>
                    </ul>
                </nav>

                <!-- Social Icons -->
                <nav aria-label="Social Media" class="flex justify-start md:justify-end h-fit">
                    <div class="flex space-x-4">
                        <a href="#" aria-label="Twitter" class="bg-gray-700 rounded-full w-8 h-8 flex items-center justify-center hover:bg-white hover:text-black transition">
                            <i class="fa-brands fa-twitter"></i>
                        </a>
                        <a href="#" aria-label="Facebook" class="bg-gray-700 rounded-full w-8 h-8 flex items-center justify-center hover:bg-white hover:text-black transition">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="#" aria-label="YouTube" class="bg-gray-700 rounded-full w-8 h-8 flex items-center justify-center hover:bg-white hover:text-black transition">
                            <i class="fa-brands fa-youtube"></i>
                        </a>
                        <a href="#" aria-label="Instagram" class="bg-gray-700 rounded-full w-8 h-8 flex items-center justify-center hover:bg-white hover:text-black transition">
                            <i class="fa-brands fa-instagram"></i>
                        </a>
                    </div>
                </nav>
            </div>

            <!-- Bottom Footer -->
            <div class="border-t border-gray-800 pt-8 flex flex-col lg:flex-row justify-between items-start lg:items-center text-xs text-gray-500">
                <div class="flex items-center mb-4 lg:mb-0">
                    <i class="fa-solid fa-location-dot text-white mr-2" aria-hidden="true"></i>
                    <span class="text-white mr-4">United States</span>
                    <span>&copy; 2024 Nike, Inc. All Rights Reserved</span>
                </div>
                <nav aria-label="Legal" class="flex flex-wrap gap-4">
                    <a href="#" class="hover:text-white">Guides</a>
                    <a href="#" class="hover:text-white">Terms of Sale</a>
                    <a href="#" class="hover:text-white">Terms of Use</a>
                    <a href="#" class="hover:text-white">Nike Privacy Policy</a>
                </nav>
            </div>
        </div>
    </footer>

    <!-- INTERACTIVITY SCRIPTS -->
    <script>
        // Mobile Menu Toggle
        const menuBtn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');
        const icon = menuBtn.querySelector('i');

        menuBtn.addEventListener('click', () => {
            const isExpanded = menuBtn.getAttribute('aria-expanded') === 'true';
            menuBtn.setAttribute('aria-expanded', !isExpanded);
            menu.classList.toggle('hidden');
            
            // Switch icon
            if (menu.classList.contains('hidden')) {
                icon.classList.remove('fa-xmark');
                icon.classList.add('fa-bars');
            } else {
                icon.classList.remove('fa-bars');
                icon.classList.add('fa-xmark');
            }
        });

        // Horizontal Scroll Logic
        const scrollContainer = document.getElementById('product-container');
        const scrollLeftBtn = document.getElementById('scroll-left');
        const scrollRightBtn = document.getElementById('scroll-right');

        scrollLeftBtn.addEventListener('click', () => {
            scrollContainer.scrollBy({ left: -400, behavior: 'smooth' });
        });

        scrollRightBtn.addEventListener('click', () => {
            scrollContainer.scrollBy({ left: 400, behavior: 'smooth' });
        });

        // Simple Header Scroll Effect (Optional)
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 50) {
                header.classList.add('shadow-md');
            } else {
                header.classList.remove('shadow-md');
            }
        });
    </script>
</body>
</html>
