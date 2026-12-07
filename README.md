# smart-
i wish to create a new project
my second attempt
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Frontend Page</title>
  <style>
    /* CSS: Styling and Layout */
    body {
      font-family: system-ui, sans-serif;
      max-width: 600px;
      margin: 40px auto;
      padding: 0 20px;
      line-height: 1.6;
      color: #333;
    }
    header {
      border-bottom: 2px solid #eee;
      padding-bottom: 10px;
      margin-bottom: 20px;
    }
    .card {
      background: #f9f9f9;
      padding: 20px;
      border-radius: 8px;
      border: 1px solid #ddd;
    }
    button {
      background: #0066cc;
      color: white;
      border: none;
      padding: 10px 16px;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
    }
    button:hover {
      background: #0052a3;
    }
  </style>
</head>
<body>

  <!-- HTML: Page Structure -->
  <header>
    <h1>Welcome to My Site</h1>
    <p>A clean starter template for frontend development.</p>
  </header>

  <main>
    <div class="card">
      <h2>Interactive Section</h2>
      <p id="message">Click the button below to test JavaScript.</p>
      <button id="actionBtn">Click Me</button>
    </div>
  </main>

  <script>
    // JavaScript: Interactivity
    const button = document.getElementById('actionBtn');
    const message = document.getElementById('message');

    button.addEventListener('click', () => {
      message.textContent = 'Success! Your frontend code is working.';
      message.style.color = '#0066cc';
      message.style.fontWeight = 'bold';
    });
  </script>

</body>
</html>

