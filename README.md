<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Its Artist</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top left, #5429fc, #842e2e);
      display: flex;
      justify-content: center;
      align-items: center;
      color: #fff;
      padding: 20px;
    }

    .container {
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(15px);
      border-radius: 20px;
      padding: 40px 30px;
      text-align: center;
      max-width: 800px;
      width: 100%;
      box-shadow: 0 0 25px rgba(255, 255, 255, 0.2);
      animation: fadeIn 1.2s ease forwards;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(40px); }
      to { opacity: 1; transform: translateY(0); }
    }

    img {
      width: 160px;
      height: 160px;
      border-radius: 50%;
      border: 4px solid #fff;
      box-shadow: 0 0 25px #fff;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    img:hover {
      transform: scale(1.1);
      box-shadow: 0 0 40px #fff;
    }

    h1 {
      margin-top: 20px;
      font-size: 2.5em;
      text-transform: uppercase;
      letter-spacing: 3px;
      text-shadow: 0 0 15px rgba(255, 255, 255, 0.3);
    }

    hr {
      width: 60%;
      margin: 25px auto;
      border: none;
      height: 2px;
      background: linear-gradient(90deg, transparent, #fff, transparent);
    }

    a {
      display: inline-block;
      background: linear-gradient(90deg, #ff005d, #ff7b00);
      color: #fff;
      text-decoration: none;
      padding: 12px 30px;
      border-radius: 40px;
      font-weight: 600;
      margin: 20px 0;
      transition: all 0.3s ease;
      box-shadow: 0 0 15px rgba(255, 255, 255, 0.3);
    }

    a:hover {
      transform: scale(1.08);
      box-shadow: 0 0 25px #ff005d;
    }

    pre {
      text-align: left;
      background: rgba(255, 255, 255, 0.08);
      padding: 20px;
      border-radius: 12px;
      font-size: 1.1em;
      line-height: 1.7;
      margin-top: 20px;
      white-space: pre-wrap;
      border-left: 4px solid #ff005d;
      box-shadow: inset 0 0 15px rgba(255, 255, 255, 0.05);
    }

    .contact-box {
      background: rgba(255, 255, 255, 0.1);
      padding: 20px;
      border-radius: 15px;
      margin-top: 30px;
      color: #fff;
      font-size: 1.1em;
      border-left: 5px solid #ff005d;
      transition: all 0.3s ease;
      box-shadow: 0 0 20px rgba(255, 255, 255, 0.15);
    }

    .contact-box:hover {
      transform: scale(1.05);
      box-shadow: 0 0 30px rgba(255, 255, 255, 0.3);
    }

    .about {
      margin-top: 40px;
    }

    .about h3 {
      font-size: 1.5em;
      text-transform: uppercase;
      letter-spacing: 2px;
      margin-bottom: 10px;
      color: #ffdfdf;
    }

    @media (max-width: 600px) {
      .container {
        padding: 30px 15px;
      }
      h1 {
        font-size: 2em;
      }
      pre {
        font-size: 1em;
      }
    }
  </style>
</head>

<body>
  <div class="container">
    <img src="https://yt3.googleusercontent.com/LFPADCkU5Kwa8febDHmMDhv_NYYALhedaNEEX_CPSjYupn3SktddrnQ7LWQKR9HJaeP0OS7jMQ=s160-c-k-c0x00ffffff-no-rj" alt="Its Artist Logo" />
    <h1>Welcome to Its Artist</h1>
    <hr />

    <a href="https://www.youtube.com/@Its_artists-1775" target="_blank">Visit My Channel</a>
    <hr />

    <pre>
If you want :-
• Basic tips & tricks
• Outline tutorials
• Sketching tutorials
    </pre>

    <div class="contact-box">
      <h4>📩 Contact Me</h4>
      <strong>shree.rajkumar.6770@gmail.com</strong>
    </div>

    <div class="about">
      <h3>About My Channel</h3>
      <pre>
A creative space where art meets imagination. Learn sketching, outlining,
and key drawing tips through clear, engaging tutorials. Whether you’re a
beginner or experienced artist, you’ll find inspiration and practical
techniques to level up your craft. Join the community—let’s turn creativity
into art together!
      </pre>
    </div>
  </div>
</body>
</html>
