 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#f8eee9">
  <meta name="description" content="Um pequeno universo de pensamentos, memórias e palavras que merecem ficar.">
  <title>The Ugly Duckling Named Rose</title>
  <style>
    :root {
      --cream: #f8eee9;
      --paper: #fffaf6;
      --pink: #e8c4c5;
      --rose: #bd7f88;
      --wine: #713746;
      --ink: #392b2e;
      --muted: #8c7779;
      --line: #ead9d4;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; background: var(--cream); color: var(--ink);
      font-family: Georgia, "Times New Roman", serif;
    }
    a { color: inherit; text-decoration: none; }
    .topline { height: 7px; background: linear-gradient(90deg, var(--pink), var(--wine), var(--rose)); }
    header {
      max-width: 1120px; margin: auto; padding: 26px 6%;
      display: flex; align-items: center; justify-content: space-between; gap: 20px;
    }
    .brand { color: var(--wine); font-size: 17px; letter-spacing: .04em; }
    nav { display: flex; gap: 24px; color: var(--muted); font: 12px Arial, sans-serif; text-transform: uppercase; letter-spacing: .12em; }
    nav a:hover { color: var(--wine); }
    .hero {
      max-width: 1120px; margin: 20px auto 70px; padding: 54px 6%;
      display: grid; grid-template-columns: 1.1fr .9fr; gap: 42px; align-items: center;
    }
    .eyebrow { color: var(--rose); font: 11px Arial, sans-serif; text-transform: uppercase; letter-spacing: .22em; }
    h1 { color: var(--wine); font-size: clamp(42px, 7vw, 76px); line-height: .98; font-weight: 400; margin: 18px 0; }
    h1 em { font-weight: 400; }
    .intro { color: #806c6e; font-size: 17px; line-height: 1.8; max-width: 480px; }
    .button {
      display: inline-block; margin-top: 18px; background: var(--wine); color: white;
      padding: 14px 22px; border-radius: 2px; font: 11px Arial, sans-serif;
      text-transform: uppercase; letter-spacing: .14em;
    }
    .hero-art {
      min-height: 360px; border: 1px solid #e6d1cc; padding: 18px; background: var(--pink);
      position: relative; display: flex; align-items: center; justify-content: center;
    }
    .art-inner {
      width: 100%; min-height: 320px; background:
        radial-gradient(ellipse at 50% 45%, rgba(255,250,246,.8), transparent 48%),
        linear-gradient(145deg, #e9c9c5, #c88f98 55%, #854b5a);
      display: flex; align-items: center; justify-content: center; text-align: center;
      color: #fff8f3; padding: 25px;
    }
    .art-inner span { font-size: 30px; line-height: 1.35; font-style: italic; text-shadow: 0 2px 18px #71374655; }
    .art-note { position: absolute; bottom: 5px; right: 20px; color: var(--wine); font: 10px Arial, sans-serif; letter-spacing: .12em; }
    .section { max-width: 1000px; margin: 0 auto; padding: 0 6% 76px; }
    .section-head { display: flex; align-items: end; justify-content: space-between; border-bottom: 1px solid var(--line); padding-bottom: 15px; margin-bottom: 26px; }
    h2 { margin: 0; color: var(--wine); font-size: 34px; font-weight: 400; }
    .section-head small { color: var(--muted); font: 11px Arial, sans-serif; letter-spacing: .1em; text-transform: uppercase; }
    .posts { display: grid; grid-template-columns: repeat(2, 1fr); gap: 22px; }
    .post { background: var(--paper); border: 1px solid var(--line); padding: 27px; }
    .post .date { color: var(--rose); font: 10px Arial, sans-serif; letter-spacing: .15em; text-transform: uppercase; }
    .post h3 { color: var(--wine); font-size: 25px; font-weight: 400; margin: 13px 0 10px; }
    .post p { color: #806c6e; line-height: 1.7; font-size: 15px; margin-bottom: 0; }
    .tag { display: inline-block; margin-top: 18px; color: var(--rose); font: 10px Arial, sans-serif; text-transform: uppercase; letter-spacing: .12em; }
    .about {
      background: #efe0dc; padding: 58px 6%; text-align: center;
    }
    .about-inner { max-width: 650px; margin: auto; }
    .about p { color: #806c6e; font-size: 16px; line-height: 1.9; }
    .comments-note { max-width: 1000px; margin: 0 auto; padding: 0 6% 65px; }
    .comments-note p { color: var(--muted); font: 13px/1.7 Arial, sans-serif; }
    footer { background: var(--wine); color: #f8eee9; padding: 28px 6%; text-align: center; font: 11px Arial, sans-serif; letter-spacing: .12em; }
    @media (max-width: 700px) {
      header { align-items: flex-start; flex-direction: column; }
      nav { flex-wrap: wrap; gap: 14px; }
      .hero { grid-template-columns: 1fr; margin-top: 0; padding-top: 25px; gap: 28px; }
      .hero-art { min-height: 270px; }
      .art-inner { min-height: 230px; }
      .posts { grid-template-columns: 1fr; }
      .section-head { align-items: flex-start; flex-direction: column; gap: 8px; }
    }
  </style>
</head>
<body>
  <div class="topline"></div>
  <header>
    <a class="brand" href="#">The Ugly Duckling Named Rose</a>
    <nav aria-label="Navegação principal">
      <a href="#inicio">Início</a>
      <a href="#diario">Diário</a>
      <a href="#sobre">Sobre</a>
      <a href="#comentarios">Comentários</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div>
        <div class="eyebrow">Um diário virtual • feito de palavras</div>
        <h1>The Ugly Duckling<br><em>Named Rose.</em></h1>
        <p class="intro">Um pequeno universo de pensamentos, memórias, sentimentos e tudo aquilo que às vezes não cabe em uma conversa.</p>
        <a class="button" href="#diario">Entrar no meu diário</a>
      </div>
      <div class="hero-art" aria-label="Arte abstrata em tons de rosa e vinho">
        <div class="art-inner"><span>“Há beleza até<br>nas páginas<br>inacabadas.”</span></div>
        <div class="art-note">VOLUME Nº 01 — ROSE</div>
      </div>
    </section>

    <section class="section" id="diario">
      <div class="section-head">
        <h2>Entre minhas páginas</h2>
        <small>Pequenos fragmentos de mim</small>
      </div>
      <div class="posts">
        <article class="post">
          <div class="date">Uma página em branco</div>
          <h3>Por onde começar?</h3>
          <p>Talvez um diário seja isso: um lugar para guardar pensamentos sem precisar organizá-los perfeitamente. Este é só o começo.</p>
          <span class="tag">✦ Começos</span>
        </article>
        <article class="post">
          <div class="date">Anotações da autora</div>
          <h3>Coisas que merecem ficar</h3>
          <p>Uma coleção de lembranças, ideias aleatórias, músicas, histórias e detalhes pequenos que, por algum motivo, significam muito.</p>
          <span class="tag">✦ Memórias</span>
        </article>
      </div>
    </section>

    <section class="about" id="sobre">
      <div class="about-inner">
        <div class="eyebrow">Um prazer, sou a autora</div>
        <h2>Sobre este cantinho</h2>
        <p>Este espaço está sendo construído aos poucos. Aqui vão morar textos, pensamentos, descobertas e pedaços de uma história em constante escrita.</p>
      </div>
    </section>

    <section class="comments-note" id="comentarios">
      <div class="section-head">
        <h2>Deixe algumas palavras</h2>
        <small>Um espaço para conversas gentis</small>
      </div>
      <p>Os comentários públicos serão ativados na próxima etapa, junto com a conexão do banco de dados. Assim, visitantes poderão comentar usando uma conta Google ou um nome/apelido, e as mensagens ficarão visíveis para todos.</p>
    </section>
  </main>

  <footer>THE UGLY DUCKLING NAMED ROSE · FEITO COM CARINHO</footer>
</body>
</html>
