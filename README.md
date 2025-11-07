<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YA Vocabulary Explorer</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #0d0d0d;
      color: #f2f2f2;
      margin: 0;
      padding: 0;
    }
    header {
      text-align: center;
      padding: 60px 20px;
      background: linear-gradient(135deg, #1a1a1a, #2a0f46);
      border-bottom: 2px solid #3b2369;
    }
    h1 {
      font-size: 48px;
      margin-bottom: 10px;
      color: #d9c8ff;
    }
    h3 {
      font-size: 20px;
      color: #b99dff;
    }
    section {
      max-width: 950px;
      margin: auto;
      padding: 40px 20px;
    }
    h2 {
      font-size: 30px;
      color: #c9afff;
      border-left: 5px solid #673ab7;
      padding-left: 10px;
    }
    .card {
      background: #181818;
      padding: 25px;
      margin: 25px 0;
      border-radius: 18px;
      border: 1px solid #3b2369;
      box-shadow: 0 0 12px rgba(103, 58, 183, 0.3);
    }
    .img-row {
      display: flex;
      justify-content: center;
      gap: 25px;
      margin: 30px 0;
      flex-wrap: wrap;
    }
    .img-row img {
      width: 260px;
      height: 360px;
      object-fit: cover;
      border-radius: 15px;
      border: 2px solid #553099;
      box-shadow: 0 0 15px rgba(128, 0, 255, 0.4);
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }
    table td, table th {
      border: 1px solid #3b2369;
      padding: 12px;
    }
    table th {
      background: #2b1850;
      color: #e7d9ff;
    }
  </style>
</head>
<body>
  <header>
    <h1>YA Vocabulary Explorer</h1>
    <h3>Related Vocabulary from Harry Potter and The Hunger Games</h3>
  </header>

  <section>
    <h2>Main Characters</h2>
    <div class="card">
      <div class="img-row">
        <img src="https://i.imgur.com/7yM7KQp.jpeg" alt="Harry Potter">
        <img src="https://i.imgur.com/mZq3p32.jpeg" alt="Hermione Granger">
        <img src="https://i.imgur.com/4Kid5K6.jpeg" alt="Katniss Everdeen">
      </div>
    </div>

    <h2>Project Goals</h2>
    <div class="card">
      <p>1. To compare vocabulary used in two iconic YA novels.</p>
      <p>2. To analyze how language creates magical and dystopian worlds.</p>
    </div>

    <h2>Vocabulary List</h2>
    <div class="card">
      <table>
        <tr><th>Word</th><th>Definition</th></tr>
        <tr><td>Incantation</td><td>A spoken spell used to produce magical effects.</td></tr>
        <tr><td>Rebellion</td><td>Organized resistance against authority.</td></tr>
        <tr><td>Muggle</td><td>A non-magical person in the Harry Potter universe.</td></tr>
        <tr><td>District</td><td>A controlled region in Panem with its own duties.</td></tr>
        <tr><td>Wand</td><td>A magical tool used to channel and perform spells.</td></tr>
        <tr><td>Capitol</td><td>The ruling city that controls the districts.</td></tr>
      </table>
    </div>
  </section>
</body>
</html>
