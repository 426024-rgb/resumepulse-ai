# resumepulse-ai
An AI-powered resume analyzer that optimizes ATS formatting, scores keyword match against job descriptions, and gives real-time feedback to land more interviews.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ResumePulse AI | Land More Interviews</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-900 font-sans flex flex-col min-h-screen">

    <!-- Navigation -->
    <header class="bg-white shadow-sm py-4">
        <div class="max-w-6xl mx-auto px-4 flex justify-between items-center">
            <h1 class="text-2xl font-bold text-blue-600">ResumePulse AI</h1>
            <nav>
                <a href="#" class="text-gray-600 hover:text-blue-600 px-3">Features</a>
                <a href="#" class="text-gray-600 hover:text-blue-600 px-3">Demo</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <main class="flex-grow max-w-6xl mx-auto px-4 py-16 flex flex-col items-center text-center">
        <h2 class="text-5xl font-extrabold mb-6 tracking-tight">Beat the ATS. Land the Interview.</h2>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl">
            Our AI-powered resume analyzer optimizes your formatting, scores your keyword match against job descriptions, and gives real-time feedback to boost your hiring chances.
        </p>
        
        <!-- Mock App Interface -->
        <div class="bg-white p-8 rounded-xl shadow-lg border border-gray-200 w-full max-w-md">
            <h3 class="text-xl font-semibold mb-4">Try the Demo</h3>
            <div class="border-2 border-dashed border-gray-300 rounded-lg p-8 mb-4 bg-gray-50">
                <p class="text-gray-500 text-sm mb-2">Drag and drop your PDF resume here</p>
                <button onclick="alert('Demo Mode Active: In a production environment, this would parse your PDF via our backend API.')" class="bg-blue-600 text-white font-medium py-2 px-4 rounded hover:bg-blue-700 transition">
                    Upload Resume
                </button>
            </div>
            <p class="text-xs text-gray-400">Supports .pdf, .docx</p>
        </div>
    </main>

    <!-- Features Section -->
    <section class="bg-white py-16">
        <div class="max-w-6xl mx-auto px-4 grid md:grid-cols-3 gap-8 text-center">
            <div>
                <div class="bg-blue-100 text-blue-600 w-12 h-12 rounded-full flex items-center justify-center mx-auto mb-4 font-bold text-xl">1</div>
                <h4 class="font-bold text-lg mb-2">Smart Parsing</h4>
                <p class="text-gray-600 text-sm">Extracts clean text from complex multi-column layouts without losing semantic structure.</p>
            </div>
            <div>
                <div class="bg-blue-100 text-blue-600 w-12 h-12 rounded-full flex items-center justify-center mx-auto mb-4 font-bold text-xl">2</div>
                <h4 class="font-bold text-lg mb-2">ATS Scoring</h4>
                <p class="text-gray-600 text-sm">Compares your resume against target job descriptions to highlight missing critical keywords.</p>
            </div>
            <div>
                <div class="bg-blue-100 text-blue-600 w-12 h-12 rounded-full flex items-center justify-center mx-auto mb-4 font-bold text-xl">3</div>
                <h4 class="font-bold text-lg mb-2">Instant Feedback</h4>
                <p class="text-gray-600 text-sm">Generates structured, actionable advice to improve readability and impact in under 3 seconds.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8 mt-auto text-center">
        <p class="text-gray-400 text-sm">&copy; 2026 ResumePulse AI. Built for HustleHub.</p>
    </footer>

</body>
</html>
