@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Bengali:wght@400;500;700&display=swap');

* { font-family: 'Noto Sans Bengali', system-ui, sans-serif; }

.green-btn {
  background-color: #15803d;
  color: white;
}
.green-btn:hover {
  background-color: #166534;
}<!-- লগইন ও রেজিস্টার বাটনে এই লিংক দাও -->
<a href="login.html" class="...">লগইন</a>
<a href="register.html" class="...">নিবন্ধন</a><!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>লগইন - প্রত্যয়ন</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="style.css">
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center">
  <div class="bg-white p-10 rounded-3xl shadow-xl w-full max-w-md">
    <div class="text-center mb-8">
      <h1 class="text-3xl font-bold text-green-700">প্রত্যয়ন</h1>
      <p class="text-gray-600">একাউন্টে লগইন করুন</p>
    </div>

    <div class="space-y-6">
      <div>
        <label class="block text-sm mb-2">মোবাইল / ইমেইল / NID</label>
        <input type="text" id="loginId" class="w-full px-4 py-3 border rounded-xl focus:outline-none focus:border-green-500" placeholder="017XXXXXXXX / example@email.com">
      </div>
      <div>
        <label class="block text-sm mb-2">পাসওয়ার্ড</label>
        <input type="password" id="password" class="w-full px-4 py-3 border rounded-xl focus:outline-none focus:border-green-500" placeholder="••••••••">
      </div>

      <button onclick="loginUser()" class="green-btn w-full py-4 rounded-2xl font-semibold text-lg">
        লগইন করুন
      </button>

      <div class="text-center">
        <a href="register.html" class="text-green-600 hover:underline">নতুন একাউন্ট খুলুন</a>
      </div>
    </div>
  </div>

  <script>
    function loginUser() {
      alert("✅ লগইন সফল! ড্যাশবোর্ডে নিয়ে যাওয়া হচ্ছে...");
      window.location.href = "dashboard.html";
    }
  </script>
</body>
</html><!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>নিবন্ধন - প্রত্যয়ন</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="style.css">
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center py-10">
  <div class="bg-white p-10 rounded-3xl shadow-xl w-full max-w-lg">
    <h1 class="text-3xl font-bold text-center text-green-700 mb-8">নাগরিক একাউন্ট খুলুন</h1>

    <div class="grid grid-cols-2 gap-4">
      <div class="col-span-2">
        <label>পুরো নাম</label>
        <input type="text" class="w-full px-4 py-3 border rounded-xl" placeholder="মোঃ আব্দুল্লাহ">
      </div>
      <div>
        <label>মোবাইল নম্বর</label>
        <input type="tel" class="w-full px-4 py-3 border rounded-xl" placeholder="01XXXXXXXXX">
      </div>
      <div>
        <label>জন্ম তারিখ</label>
        <input type="date" class="w-full px-4 py-3 border rounded-xl">
      </div>
      <div class="col-span-2">
        <label>NID / জন্ম নিবন্ধন নং</label>
        <input type="text" class="w-full px-4 py-3 border rounded-xl">
      </div>
    </div>

    <button onclick="registerUser()" class="green-btn w-full mt-8 py-4 rounded-2xl text-lg font-semibold">
      নিবন্ধন সম্পন্ন করুন
    </button>

    <p class="text-center text-sm text-gray-500 mt-6">
      ইতিমধ্যে একাউন্ট আছে? <a href="login.html" class="text-green-600">লগইন করুন</a>
    </p>
  </div>

  <script>
    function registerUser() {
      alert("🎉 নিবন্ধন সফল হয়েছে! এখন লগইন করুন।");
      window.location.href = "login.html";
    }
  </script>
</body>
</html><!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ড্যাশবোর্ড - প্রত্যয়ন</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="style.css">
</head>
<body class="bg-gray-100">
  <div class="max-w-7xl mx-auto">
    <!-- Top Bar -->
    <div class="bg-green-700 text-white p-4 flex justify-between items-center">
      <h1 class="text-2xl font-bold">প্রত্যয়ন ড্যাশবোর্ড</h1>
      <div class="flex items-center gap-4">
        <span>মোঃ আব্দুল্লাহ</span>
        <button onclick="logout()" class="bg-red-500 px-5 py-2 rounded-xl text-sm">লগআউট</button>
      </div>
    </div>

    <div class="p-8">
      <h2 class="text-3xl font-bold mb-8">স্বাগতম, আব্দুল্লাহ!</h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded-3xl shadow">
          <h3 class="font-semibold">মোট আবেদন</h3>
          <p class="text-5xl font-bold text-green-600 mt-4">08</p>
        </div>
        <div class="bg-white p-6 rounded-3xl shadow">
          <h3 class="font-semibold">অনুমোদিত সনদ</h3>
          <p class="text-5xl font-bold text-green-600 mt-4">05</p>
        </div>
        <div class="bg-white p-6 rounded-3xl shadow">
          <h3 class="font-semibold">বাকি আবেদন</h3>
          <p class="text-5xl font-bold text-amber-500 mt-4">03</p>
        </div>
      </div>

      <h3 class="text-2xl font-semibold mt-12 mb-6">নতুন সনদ আবেদন করুন</h3>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <button onclick="applyCert('চারিত্রিক')" class="bg-white p-6 rounded-3xl shadow hover:shadow-xl text-left">চারিত্রিক সনদ</button>
        <button onclick="applyCert('বাসস্থান')" class="bg-white p-6 rounded-3xl shadow hover:shadow-xl text-left">বাসস্থান সনদ</button>
        <button onclick="applyCert('আয়')" class="bg-white p-6 rounded-3xl shadow hover:shadow-xl text-left">আয়ের সনদ</button>
        <button onclick="applyCert('অন্যান্য')" class="bg-white p-6 rounded-3xl shadow hover:shadow-xl text-left">অন্যান্য</button>
      </div>
    </div>
  </div>

  <script>
    function applyCert(type) {
      alert(`${type} সনদের আবেদন শুরু হচ্ছে... (ফর্ম খুলবে)`);
    }
    function logout() {
      if(confirm("লগআউট করবেন?")) window.location.href = "login.html";
    }
  </script>
</body>
</html>
