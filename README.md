<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>やもぎ 〚公式〛</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

  <header>
    <h1>やもぎ 〚公式〛</h1>

    <nav>
      <a href="#profile">プロフィール</a>
      <a href="#works">作品紹介</a>
      <a href="#gallery">ギャラリー</a>
      <a href="#sns">SNS</a>
      <a href="#contact">お問い合わせ</a>
    </nav>
  </header>

  <section class="hero">
    <img src="images/main.jpg" alt="メイン画像">
    <h2>Welcome</h2>
    <p>ここに紹介文を書けます。</p>
  </section>

  <section id="profile">
    <h2>プロフィール</h2>
    <p>
      ここにプロフィールを書きます。<br>
      自由に編集できます。
    </p>
  </section>

  <section id="works">
    <h2>作品紹介</h2>

    <div class="card">
      <h3>作品タイトル</h3>
      <p>作品説明を書きます。</p>
    </div>

    <div class="card">
      <h3>作品タイトル</h3>
      <p>作品説明を書きます。</p>
    </div>
  </section>

  <section id="gallery">
    <h2>写真ギャラリー</h2>

    <div class="gallery">
      <img src="images/gallery1.jpg" alt="">
      <img src="images/gallery2.jpg" alt="">
    </div>
  </section>

  <section id="sns">
    <h2>SNSリンク</h2>

    <ul>
      <li><a href="#">Scratch</a></li>
      <li><a href="#">atten</a></li>
    </ul>
  </section>

  <section id="contact">
    <h2>お問い合わせ</h2>

    <form>
      <input type="text" placeholder="お名前">
      <input type="email" placeholder="メールアドレス">
      <textarea placeholder="お問い合わせ内容"></textarea>
      <button type="submit">送信</button>
    </form>
  </section>

  <footer>
    <p>© やもぎ 〚公式〛</p>
  </footer>

</body>
</html>
body {
  margin: 0;
  font-family: sans-serif;
  background: #fffafc;
  color: #444;
}

header {
  background: #ffd6e7;
  padding: 20px;
  text-align: center;
}

header h1 {
  margin: 0;
  color: #d14b7d;
}

nav {
  margin-top: 10px;
}

nav a {
  margin: 0 10px;
  text-decoration: none;
  color: #a63c64;
  font-weight: bold;
}

.hero {
  text-align: center;
  padding: 40px 20px;
}

.hero img {
  width: 90%;
  max-width: 800px;
  border-radius: 20px;
}

section {
  padding: 50px 20px;
  max-width: 1000px;
  margin: auto;
}

h2 {
  color: #d14b7d;
}

.card {
  background: white;
  padding: 20px;
  margin: 20px 0;
  border-radius: 15px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.gallery {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.gallery img {
  width: 300px;
  border-radius: 15px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input, textarea {
  padding: 12px;
  border: 1px solid #ffc0d6;
  border-radius: 10px;
}

button {
  background: #ff8db5;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 10px;
  cursor: pointer;
}

button:hover {
  background: #ff6fa3;
}

footer {
  background: #ffd6e7;
  text-align: center;
  padding: 20px;
}
