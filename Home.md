Welcome to the billmaker- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bill Maker | Home</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #f8f9fa, #e9ecef);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background-color: #0d6efd;
      color: white;
      padding: 1rem 0;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    .hero-section {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 60px 20px;
      position: relative;
    }

    .hero-section h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    .slogan {
      font-size: 1.2rem;
      color: #6c757d;
      margin-bottom: 20px;
    }

    .btn-custom {
      padding: 10px 25px;
      font-size: 1.1rem;
      border-radius: 8px;
    }

    .language-select {
      position: absolute;
      top: 20px;
      right: 20px;
    }

    .date-display {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
    }

    footer {
      background-color: #343a40;
      color: #fff;
      text-align: center;
      padding: 15px 0;
      font-size: 0.9rem;
    }

    a.text-white:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header class="text-center">
    <div class="container">
      <h1><a href="https://mousham12.github.io/billmaker-/" class="text-white text-decoration-none" id="title">Bill Maker</a></h1>
    </div>
  </header>

  <section class="hero-section">
    <div class="language-select">
      <select id="language" class="form-select form-select-sm">
        <option value="en">English</option>
        <option value="np">नेपाली</option>
      </select>
    </div>

    <h2 id="welcome-text">Welcome to Bill Maker</h2>
    <div class="slogan" id="slogan-text">Make bills. Save time. Stay organized.</div>
    <p id="description-text">
      Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.
    </p>
    <a href="https://mousham12.github.io/billmaker-/" class="btn btn-primary btn-custom" id="button-text">Make Bill</a>

    <div class="date-display" id="dateDisplay"></div>
  </section>

  <footer>
    <div class="container">
      &copy; 2025 <a href="https://mousham12.github.io/billmaker-/" class="text-white">Bill Maker</a>. All rights reserved.
    </div>
  </footer>

  <script>
    function getADDate() {
      const today = new Date();
      return today.toDateString(); // e.g., "Wed Apr 24 2025"
    }

    function updateContent() {
      const lang = document.getElementById("language").value;
      const title = document.getElementById("title");
      const welcome = document.getElementById("welcome-text");
      const slogan = document.getElementById("slogan-text");
      const desc = document.getElementById("description-text");
      const button = document.getElementById("button-text");
      const dateDisplay = document.getElementById("dateDisplay");

      if (lang === "en") {
        title.textContent = "Bill Maker";
        welcome.textContent = "Welcome to Bill Maker";
        slogan.textContent = "Make bills. Save time. Stay organized.";
        desc.textContent = "Bill Maker is your simple and powerful tool for creating professional bills online. Clean design, export to PDF, and instant printing — all in one place.";
        button.textContent = "Make Bill";
        dateDisplay.textContent = getADDate();
      } else {
        title.textContent = "बिल मेकर";
        welcome.textContent = "बिल मेकरमा स्वागत छ";
        slogan.textContent = "बिल बनाउनुहोस्। समय बचत गर्नुहोस्। सजिलो राख्नुहोस्।";
        desc.textContent = "बिल मेकर एक सजिलो र शक्तिशाली उपकरण हो जसले तपाईंलाई व्यावसायिक बिलहरू अनलाइन बनाउन मद्दत गर्छ। सफा डिजाइन, PDF निर्यात, र तुरुन्तै प्रिन्ट।";
        button.textContent = "बिल बनाउनुहोस्";
        dateDisplay.textContent = "";
      }
    }

    document.getElementById("language").addEventListener("change", updateContent);
    window.onload = updateContent;
  </script>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
# 
