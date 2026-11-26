projeto-ia/
  index.html
  style.css
  README.md
  js/
    main.js
    perguntas.js
    aleatorio.js
    <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Você decide o futuro da IA</title>
</head>
<body>
    <div class="caixa-principal">
        <h1>Você decide o futuro da IA</h1>

        <div class="caixa-inicial">
            <p>Você já parou para pensar como a Inteligência Artificial está mudando a escola?</p>
            <p>Responda as perguntas e descubra qual será a sua missão no futuro!</p>
            <button class="botao-iniciar">Começar o jogo</button>
        </div>

        <div class="caixa-perguntas"></div>
        <div class="caixa-alternativas"></div>

        <div class="caixa-resultado">
            <p class="texto-resultado"></p>
            <button class="botao-jogar-novamente">Jogar novamente</button>
        </div>
    </div>
    <script type="module" src="js/main.js"></script>
</body>
</html>
