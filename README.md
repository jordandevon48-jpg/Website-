<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>RESILIENCE - Streetwear & Culture</title>
   <!-- Load Tailwind CSS -->
   <script src="https://cdn.tailwindcss.com"></script>
   <style>
       /* Custom styles for neon glow effect */
       .neon-text {
           text-shadow: 0 0 5px #f472b6, 0 0 10px #f472b6;
       }
       .neon-button {
           transition: all 0.3s ease;
           box-shadow: 0 0 10px rgba(251, 113, 133, 0.5); /* Initial pink glow */
       }
       .neon-button:hover {
           box-shadow: 0 0 15px #f472b6, 0 0 25px #f472b6; /* Stronger glow on hover */
           transform: translateY(-2px);
       }
       .product-card:hover {
           transform: translateY(-4px);
           box-shadow: 0 10px 20px rgba(251, 113, 133, 0.2);
       }
       /* Custom scrollbar for aesthetics */
       body::-webkit-scrollbar {
           width: 8px;
       }
       body::-webkit-scrollbar-thumb {
           background-color: #f472b6;
           border-radius: 20px;
       }
   </style>
   <script>
       tailwind.config = {
           theme: {
               extend: {
                   colors: {
                       'neon-pink': '#F472B6',
                       'neon-yellow': '#FACC15',
                       'dark-bg': '#111827',
                   }
               }
           }
       }

       // Simple smooth scroll navigation
       function scrollToSection(id) {
           document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
       }
   </script>
</head>
<body class="bg-dark-bg text-white font-sans antialiased">

   <!-- Header / Navigation -->
   <header class="sticky top-0 z-50 bg-dark-bg/90 backdrop-blur-sm border-b border-gray-800">
       <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
           <h1 class="text-3xl font-extrabold tracking-wider neon-text">RESILIENCE</h1>
           <nav class="hidden md:flex space-x-8 text-lg font-medium">
               <a href="#hero" onclick="scrollToSection('hero')" class="hover:text-neon-pink transition duration-300">Home</a>
               <a href="#products" onclick="scrollToSection('products')" class="hover:text-neon-pink transition duration-300">Shop</a>
               <a href="#about" onclick="scrollToSection('about')" class="hover:text-neon-pink transition duration-300">About</a>
               <a href="#contact" onclick="scrollToSection('contact')" class="hover:text-neon-pink transition duration-300">Contact</a>
           </nav>
           <!-- Mobile Menu Placeholder -->
           <button class="md:hidden text-2xl hover:text-neon-pink transition duration-300">
               <!-- Lucide Menu Icon (using inline SVG for single-file compliance) -->
               <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></svg>
           </button>
       </div>
   </header>

   <main>
       <!-- 1. Hero Section -->
       <section id="hero" class="relative min-h-[60vh] md:min-h-[80vh] flex items-center justify-center p-6 bg-cover bg-center"
                style="background-image: url('https://placehold.co/1920x1080/000000/4B5563?text=Urban+Streetwear+Background');">
           <div class="absolute inset-0 bg-dark-bg/70"></div>
           <div class="z-10 text-center space-y-6">
               <h2 class="text-6xl sm:text-7xl lg:text-8xl font-black uppercase leading-tight">
                   <span class="text-white block">Risk Takers.</span>
                   <span class="text-neon-pink neon-text block">Resilient Minds.</span>
               </h2>
               <p class="text-xl sm:text-2xl text-gray-300 max-w-2xl mx-auto pt-4">
                   Streetwear designed for those who embrace the hustle. Exclusive drops & limited edition graphics.
               </p>
               <button onclick="scrollToSection('products')"
                   class="neon-button inline-block px-10 py-4 mt-8 text-xl font-bold uppercase rounded-lg bg-neon-pink text-gray-900 shadow-lg hover:bg-pink-400 transition">
                   Shop The Collection
               </button>
           </div>
       </section>

       <!-- 2. Products Section -->
       <section id="products" class="py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
           <h2 class="text-4xl sm:text-5xl font-extrabold text-center mb-12 uppercase">
               <span class="border-b-4 border-neon-pink pb-2">Latest Drops</span>
           </h2>

           <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
               <!-- Product Card 1: Risk Taker Tee -->
               <div class="product-card bg-gray-800 rounded-xl overflow-hidden shadow-2xl transition duration-500 ease-in-out">
                   <img src="https://placehold.co/600x600/1f2937/fbcfe8?text=Risk+Taker+Tee"
                        alt="Risk Taker Piggy Bank Graphic T-Shirt"
                        class="w-full h-auto object-cover aspect-square">
                   <div class="p-4 text-center">
                       <h3 class="text-xl font-semibold text-neon-yellow">Risk Taker Tee</h3>
                       <p class="text-gray-400 mb-3">Oversized | Grey Wash</p>
                       <p class="text-2xl font-bold text-neon-pink">$65.00</p>
                       <button class="w-full mt-4 py-2 bg-neon-pink text-gray-900 font-bold rounded-md hover:bg-pink-400 transition duration-300">
                           View Product
                       </button>
                   </div>
               </div>

               <!-- Product Card 2: No Money Tee -->
               <div class="product-card bg-gray-800 rounded-xl overflow-hidden shadow-2xl transition duration-500 ease-in-out">
                   <img src="https://placehold.co/600x600/1f2937/FACC15?text=No+Money+Tee"
                        alt="No Money Pop Art Graphic T-Shirt"
                        class="w-full h-auto object-cover aspect-square">
                   <div class="p-4 text-center">
                       <h3 class="text-xl font-semibold text-neon-yellow">Pop Art Tee</h3>
                       <p class="text-gray-400 mb-3">Black | Limited Edition</p>
                       <p class="text-2xl font-bold text-neon-pink">$69.00</p>
                       <button class="w-full mt-4 py-2 bg-neon-pink text-gray-900 font-bold rounded-md hover:bg-pink-400 transition duration-300">
                           View Product
                       </button>
                   </div>
               </div>

               <!-- Product Card 3: Resilience Spirit Tee (Pink/Blue) -->
               <div class="product-card bg-gray-800 rounded-xl overflow-hidden shadow-2xl transition duration-500 ease-in-out">
                   <img src="https://placehold.co/600x600/1f2937/81E6D9?text=Resilience+Spirit+Tee"
                        alt="Resilience Spirit Chest Print T-Shirt"
                        class="w-full h-auto object-cover aspect-square">
                   <div class="p-4 text-center">
                       <h3 class="text-xl font-semibold text-neon-yellow">Spirit Tee - Chroma</h3>
                       <p class="text-gray-400 mb-3">Premium Fit | Black</p>
                       <p class="text-2xl font-bold text-neon-pink">$59.00</p>
                       <button class="w-full mt-4 py-2 bg-neon-pink text-gray-900 font-bold rounded-md hover:bg-pink-400 transition duration-300">
                           View Product
                       </button>
                   </div>
               </div>

               <!-- Product Card 4: Resilience Spirit Tee (Yellow/Purple) -->
               <div class="product-card bg-gray-800 rounded-xl overflow-hidden shadow-2xl transition duration-500 ease-in-out">
                   <img src="https://placehold.co/600x600/1f2937/A78BFA?text=Resilience+Spirit+Tee+Yellow"
                        alt="Resilience Spirit Chest Print T-Shirt Yellow"
                        class="w-full h-auto object-cover aspect-square">
                   <div class="p-4 text-center">
                       <h3 class="text-xl font-semibold text-neon-yellow">Spirit Tee - Volt</h3>
                       <p class="text-gray-400 mb-3">Premium Fit | Black</p>
                       <p class="text-2xl font-bold text-neon-pink">$59.00</p>
                       <button class="w-full mt-4 py-2 bg-neon-pink text-gray-900 font-bold rounded-md hover:bg-pink-400 transition duration-300">
                           View Product
                       </button>
                   </div>
               </div>
           </div>
           
           <div class="text-center mt-12">
               <a href="#products" class="text-lg font-semibold text-neon-yellow hover:text-neon-pink transition duration-300 border-b-2 border-neon-yellow pb-1">
                   View All Products →
               </a>
           </div>
       </section>

       <!-- 3. About Section -->
       <section id="about" class="bg-gray-900 py-16 md:py-24">
           <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
               <h2 class="text-4xl sm:text-5xl font-extrabold mb-6 uppercase">
                   <span class="text-neon-pink border-b-4 border-neon-yellow pb-2">Our Manifesto</span>
               </h2>
               <p class="text-xl text-gray-300 leading-relaxed">
                   **RESILIENCE** is more than just clothing—it's a mindset. We stand for the **Risk Takers**, the individuals who push boundaries, bet on themselves, and never let a setback define their journey.
               </p>
               <p class="text-xl text-gray-300 leading-relaxed">
                   Our designs blend bold, uncompromising graphics with vintage washed tees, creating statement pieces that reflect a culture of hustling and personal power. Every thread is a testament to the **Spirit of Resilience**. Wear your ambition.
               </p>
           </div>
       </section>
       
       <!-- 4. Contact Section / Footer -->
       <footer id="contact" class="bg-dark-bg border-t border-gray-800 py-12 md:py-16">
           <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-3 gap-10 text-center md:text-left">
               
               <!-- Brand Info -->
               <div class="space-y-4">
                   <h3 class="text-2xl font-bold text-neon-pink neon-text">RESILIENCE</h3>
                   <p class="text-gray-400">Streetwear for the Unbreakable Spirit.</p>
                   <div class="flex space-x-4 justify-center md:justify-start">
                       <!-- Social Media Icons (Inline SVGs) -->
                       <a href="#" class="text-gray-500 hover:text-neon-yellow transition duration-300">
                           <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 4s-.7 2.1-2 3.4c1.6 10-9.4 17.3-18 11.6 2.2.1 4.4-.6 6-2-1-.2-2.3-.6-3.4-1.2l-.7-.4c-.2.5-.4 1-.4 1.5 0 1.2.6 2.3 1.5 3.3-1.6-.2-3.3-1-4.2-2.5-.2 0-.4-.1-.5-.1.3.1.5.1.8.1 1 0 1.9-.3 2.8-.8-1.4-.4-2.6-1.5-3.3-3-.3-.8-.4-1.6-.3-2.4l.4-1.8c.2-.2.4-.4.6-.6 2.4 2.8 5.7 4.2 9.4 4.2 1.4 0 2.8-.2 4-.6.2.2.4.4.6.6 1.4-.2 2.6-.8 3.6-1.6 0-.2.1-.4.1-.6 0-.2-.1-.4-.2-.5 1-.2 1.8-.6 2.6-1.2-.2 0-.4 0-.5.1.2.2.4.4.5.6z"/></svg>
                       </a>
                       <a href="#" class="text-gray-500 hover:text-neon-yellow transition duration-300">
                           <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
                       </a>
                       <a href="#" class="text-gray-500 hover:text-neon-yellow transition duration-300">
                           <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
                       </a>
                   </div>
               </div>

               <!-- Quick Links -->
               <div class="space-y-4">
                   <h3 class="text-xl font-bold text-white uppercase">Shop</h3>
                   <ul class="space-y-2 text-gray-400">
                       <li><a href="#" class="hover:text-neon-pink transition duration-300">New Arrivals</a></li>
                       <li><a href="#" class="hover:text-neon-pink transition duration-300">T-Shirts</a></li>
                       <li><a href="#" class="hover:text-neon-pink transition duration-300">Hoodies</a></li>
                       <li><a href="#" class="hover:text-neon-pink transition duration-300">Sale</a></li>
                   </ul>
               </div>

               <!-- Contact Form (Simple Placeholder) -->
               <div class="space-y-4">
                   <h3 class="text-xl font-bold text-white uppercase">Stay Up-to-Date</h3>
                   <p class="text-gray-400">Join our mailing list for exclusive drops and news.</p>
                   <form onsubmit="event.preventDefault(); alert('Thanks for subscribing! Check your email for a confirmation.');" class="flex flex-col space-y-3">
                       <input type="email" placeholder="Enter your email" required
                              class="p-3 rounded-lg bg-gray-800 border border-gray-700 focus:border-neon-pink focus:ring-1 focus:ring-neon-pink text-white placeholder-gray-500">
                       <button type="submit"
                               class="neon-button py-3 bg-neon-yellow text-gray-900 font-bold rounded-lg hover:bg-yellow-300 transition duration-300">
                           Subscribe
                       </button>
                   </form>
               </div>
           </div>

           <!-- Copyright -->
           <div class="mt-12 pt-8 border-t border-gray-800 text-center text-gray-500">
               © 2025 RESILIENCE. All Rights Reserved.
           </div>
       </footer>

   </main>

</body>
</html>
