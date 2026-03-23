# USYG
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>United States Youth Government (USYG)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800">

  <!-- NAVBAR -->
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <div class="max-w-7xl mx-auto flex justify-between items-center px-6 py-4">
      <h1 class="text-xl font-bold tracking-wide">USYG</h1>
      <nav class="space-x-6 text-sm font-medium">
        <a href="#about" class="hover:text-blue-600">About</a>
        <a href="#programs" class="hover:text-blue-600">Programs</a>
        <a href="#impact" class="hover:text-blue-600">Impact</a>
        <a href="#join" class="hover:text-blue-600">Apply</a>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <section class="bg-gradient-to-r from-blue-900 to-blue-700 text-white py-28">
    <div class="max-w-5xl mx-auto text-center px-6">
      <h2 class="text-5xl font-bold leading-tight mb-6">America's Next Generation of Leaders Starts Here</h2>
      <p class="text-lg text-blue-100 mb-8">A national student-led government program focused on leadership, policy, and real-world debate.</p>
      <div class="flex justify-center gap-4">
        <a href="#join" class="bg-white text-blue-800 px-8 py-3 rounded-full font-semibold shadow">Apply Now</a>
        <a href="#programs" class="border border-white px-8 py-3 rounded-full font-semibold">Explore Programs</a>
      </div>
    </div>
  </section>

  <!-- STATS -->
  <section class="py-16 bg-white">
    <div class="max-w-6xl mx-auto grid grid-cols-2 md:grid-cols-4 text-center gap-8 px-6">
      <div>
        <h3 class="text-3xl font-bold text-blue-700">250+</h3>
        <p class="text-sm">Members Nationwide</p>
      </div>
      <div>
        <h3 class="text-3xl font-bold text-blue-700">15+</h3>
        <p class="text-sm">States Represented</p>
      </div>
      <div>
        <h3 class="text-3xl font-bold text-blue-700">100+</h3>
        <p class="text-sm">Bills Written</p>
      </div>
      <div>
        <h3 class="text-3xl font-bold text-blue-700">50+</h3>
        <p class="text-sm">Events Hosted</p>
      </div>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="max-w-6xl mx-auto py-20 px-6">
    <div class="grid md:grid-cols-2 gap-12 items-center">
      <div>
        <h3 class="text-4xl font-bold mb-6">About USYG</h3>
        <p class="text-lg text-slate-600 leading-relaxed">
          The United States Youth Government (USYG) is a premier national organization designed to simulate the United States government. Students engage in legislative debate, draft policy, and take on leadership roles in a collaborative, high-level environment.
        </p>
      </div>
      <div class="bg-blue-100 rounded-3xl p-10 text-center">
        <p class="text-xl font-semibold">"Developing Leaders. Shaping the Future."</p>
      </div>
    </div>
  </section>

  <!-- PROGRAMS -->
  <section id="programs" class="bg-slate-100 py-20 px-6">
    <div class="max-w-6xl mx-auto">
      <h3 class="text-4xl font-bold text-center mb-12">Programs</h3>
      <div class="grid md:grid-cols-3 gap-8">

        <div class="bg-white p-8 rounded-3xl shadow hover:shadow-lg transition">
          <h4 class="text-xl font-semibold mb-3">Congress Simulation</h4>
          <p class="text-slate-600">Participate in structured House and Senate sessions with real legislative procedure.</p>
        </div>

        <div class="bg-white p-8 rounded-3xl shadow hover:shadow-lg transition">
          <h4 class="text-xl font-semibold mb-3">Policy & Debate</h4>
          <p class="text-slate-600">Engage in high-level debate and write impactful policy proposals.</p>
        </div>

        <div class="bg-white p-8 rounded-3xl shadow hover:shadow-lg transition">
          <h4 class="text-xl font-semibold mb-3">Leadership Track</h4>
          <p class="text-slate-600">Hold leadership roles and help run a national organization.</p>
        </div>

      </div>
    </div>
  </section>

  <!-- IMPACT / TESTIMONIAL -->
  <section id="impact" class="py-20 px-6 bg-white">
    <div class="max-w-4xl mx-auto text-center">
      <h3 class="text-4xl font-bold mb-8">Why Join USYG?</h3>
      <p class="text-lg text-slate-600 mb-10">Students build confidence, leadership skills, and real-world experience in government and public speaking.</p>
      <div class="bg-slate-100 p-8 rounded-3xl">
        <p class="italic">"USYG gave me the confidence to lead and speak on national issues."</p>
        <p class="mt-4 font-semibold">– Student Member</p>
      </div>
    </div>
  </section>

  <!-- JOIN CTA -->
  <section id="join" class="bg-blue-800 text-white py-20 text-center px-6">
    <h3 class="text-4xl font-bold mb-4">Join the Next Generation of Leaders</h3>
    <p class="mb-8 text-blue-100">Applications are open for our upcoming session.</p>

    <form class="max-w-xl mx-auto space-y-4">
      <input type="text" placeholder="Full Name" class="w-full p-3 rounded text-black" required>
      <input type="email" placeholder="Email Address" class="w-full p-3 rounded text-black" required>
      <input type="text" placeholder="School / State" class="w-full p-3 rounded text-black">
      <button class="bg-white text-blue-800 px-6 py-3 rounded-full font-semibold w-full">Submit Application</button>
    </form>
  </section>

  <!-- FOOTER -->
  <footer class="bg-slate-900 text-white py-10 text-center">
    <p class="mb-2">United States Youth Government</p>
    <p class="text-sm text-slate-400">© 2026 All Rights Reserved</p>
  </footer>

</body>
</html>

