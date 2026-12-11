# cidade-perdida
# Projeto: Cidade Perdida – Uma Aventura Interativa

**Objetivo:** Criar uma página web interativa na qual o visitante participa de uma aventura escolhendo caminhos e descobrindo uma cidade perdida.

## Sobre o projeto

O projeto conta a história de um explorador que encontra pistas sobre uma cidade misteriosa escondida na floresta amazônica. Durante a aventura, o usuário deverá escolher caminhos, resolver desafios e descobrir o destino da expedição.

## Tecnologias utilizadas
- HTML: estrutura da página.
- CSS: aparência e organização visual.
- JavaScript: escolhas e interações da aventura.

## Funcionamento

1. O visitante inicia a aventura.
2. Escolhe o primeiro caminho.
3. Encontra pistas e desafios.
4. Decide para onde continuar.
5. Descobre um dos finais possíveis.

## Conclusão

Com esse projeto, foi possível praticar HTML, CSS e JavaScript, desenvolver uma página interativa e aprender a compartilhar e publicar um projeto utilizando GitHub e GitHub Pages.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cidade Perdida</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="container">
    <h1>🌿 A Cidade Perdida</h1>
    <p id="historia">
      Você é um explorador e encontrou um mapa misterioso
      que indica a localização de uma cidade perdida na Amazônia.
      Sua aventura começa agora!
    </p>
    <div id="opcoes">
      <button onclick="escolher(1)">Entrar na floresta</button>
      <button onclick="escolher(2)">Seguir pelo rio</button>
    </div>
    <p id="resultado"></p>
  </main>
  <script src="script.js"></script>
</body>
</html>

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #123524, #39734d);
  color: white;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.container {
  background: #ffffff;
  color: #183b2b;
  max-width: 600px;
  width: 100%;
  padding: 35px;
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 8px 25px #0005;
}

h1 {
  margin-bottom: 25px;
}

#historia {
  font-size: 18px;
  line-height: 1.6;
  margin-bottom: 25px;
}

button {
  background: #26734d;
  color: white;
  border: none;
  padding: 14px 20px;
  margin: 8px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #174d32;
}

#resultado {
  margin-top: 20px;
  font-weight: bold;
}

function escolher(opcao) {
  const historia = document.getElementById("historia");
  const opcoes = document.getElementById("opcoes");
  const resultado = document.getElementById("resultado");

  resultado.textContent = "";

  if (opcao === 1) {
    historia.textContent =
      "Você entrou na floresta e encontrou uma ponte antiga. O que deseja fazer?";
    opcoes.innerHTML = `
      <button onclick="escolher(3)">Atravessar a ponte</button>
      <button onclick="escolher(4)">Voltar para o acampamento</button>
    `;
  }

  else if (opcao === 2) {
    historia.textContent =
      "Seguindo pelo rio, você encontrou uma cachoeira com uma passagem escondida.";
    opcoes.innerHTML = `
      <button onclick="escolher(5)">Explorar a passagem</button>
      <button onclick="escolher(4)">Voltar para o acampamento</button>
    `;
  }

  else if (opcao === 3 || opcao === 5) {
    historia.textContent =
      "Parabéns! Você encontrou a Cidade Perdida e descobriu seus tesouros históricos!";
    resultado.textContent = "🏆 FINAL: AVENTURA CONCLUÍDA!";
    opcoes.innerHTML =
      '<button onclick="location.reload()">Jogar novamente</button>';
  }

  else if (opcao === 4) {
    historia.textContent =
      "Você voltou ao acampamento sem descobrir a cidade perdida.";
    resultado.textContent = "FIM DA AVENTURA!";
    opcoes.innerHTML =
      '<button onclick="location.reload()">Tentar novamente</button>';
  }
}
