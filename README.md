<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MAITO MAA REDIMET STORE | Manush Mari</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        #backToTop {
            display: none; /* Hidden by default */
            transition: opacity 0.3s ease;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans text-gray-900">

    <nav class="bg-green-600 text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <h1 class="text-xl font-bold uppercase tracking-tight">Maito Maa Store</h1>
            <div class="hidden md:flex space-x-6 text-sm font-medium">
                <a href="#home" class="hover:text-green-200 transition">Home</a>
                <a href="#about" class="hover:text-green-200 transition">About</a>
                <a href="#offers" class="hover:text-green-200 transition">Deals</a>
                <a href="#reviews" class="hover:text-green-200 transition">Reviews</a>
                <a href="#contact" class="hover:text-green-200 transition">Contact</a>
            </div>
            <a href="tel:+919609346487" class="bg-white text-green-600 px-4 py-2 rounded-lg font-bold text-xs shadow-md">
                <i class="fas fa-phone mr-1"></i> 9609346487
            </a>
        </div>
    </nav>

    <header id="home" class="bg-green-700 text-white py-24 px-4 text-center">
        <div class="max-w-4xl mx-auto">
            <h2 class="text-4xl md:text-6xl font-extrabold mb-6 leading-tight">Groceries & Fashion in Manush Mari</h2>
            <p class="text-lg mb-10 opacity-90 max-w-2xl mx-auto">Providing high-quality staples and readymade apparel for the whole family at Simla Road.</p>
            <div class="flex flex-wrap justify-center gap-4">
                <a href="https://wa.me/919609346487" target="_blank" class="bg-yellow-400 text-green-900 px-8 py-4 rounded-xl font-bold shadow-lg hover:bg-yellow-300 transition">
                    <i class="fab fa-whatsapp mr-2"></i>Order on WhatsApp
                </a>
            </div>
        </div>
    </header>

    <section id="about" class="py-20 bg-white">
        <div class="container mx-auto px-4 text-center max-w-3xl">
            <h3 class="text-3xl font-bold mb-6">Serving Our Community</h3>
            <p class="text-gray-600 text-lg">We are proud to serve the people of Sonamukhi and Manush Mari with fresh products and the latest trends.</p>
        </div>
    </section>

    <button id="backToTop" onclick="scrollToTop()" class="fixed bottom-8 right-8 z-50 bg-green-600 text-white w-12 h-12 rounded-full shadow-2xl hover:bg-green-500 flex items-center justify-center transition-all">
        <i class="fas fa-chevron-up"></i>
    </button>

    <footer id="contact" class="bg-gray-900 text-white py-16 text-center">
        <div class="container mx-auto px-4">
            <p class="mb-4">999Q+5JM, Simla Rd, Manush Mari, West Bengal 722207</p>
            <p class="text-2xl font-bold text-green-400 mb-8">+91 9609346487</p>
            <div class="flex justify-center gap-6">
                <a href="https://wa.me/919609346487" class="text-3xl hover:text-green-400"><i class="fab fa-whatsapp"></i></a>
                <a href="#" class="text-3xl hover:text-blue-400"><i class="fab fa-facebook"></i></a>
            </div>
            <p class="mt-12 text-xs text-gray-600 uppercase tracking-widest">© 2026 Maito Maa Redimet Store</p>
        </div>
    </footer>

    <script>
        const backToTopButton = document.getElementById("backToTop");

        // When the user scrolls down 400px from the top, show the button
        window.onscroll = function() {
            if (document.body.scrollTop > 400 || document.documentElement.scrollTop > 400) {
                backToTopButton.style.display = "flex";
            } else {
                backToTopButton.style.display = "none";
            }
        };

        // Scroll back to the top of the page smoothly
        function scrollToTop() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        }
    </script>

</body>
</html>
