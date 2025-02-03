<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Biografia - Marcus Ramos</title>
  <meta name="description" content="A biografia de Marcus Ramos, técnico em enfermagem e informática, com foco em tecnologia e saúde.">
  <meta name="keywords" content="Marcus Ramos, biografia, técnico em enfermagem, tecnologia, saúde, informática">
  <meta name="author" content="Marcus Ramos">
  <link rel="icon" href="favicon.ico" type="image/x-icon">
  
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Lora', serif;
      background-color: #f4f6f9;
      color: #333;
      line-height: 1.8;
      padding: 20px;
      max-width: 1200px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      padding: 50px 20px;
      background-color: #2c3e50;
      color: white;
      border-radius: 15px;
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
    }

    header nav ul {
      display: flex;
      justify-content: center;
      gap: 20px;
      list-style: none;
      margin-bottom: 20px;
    }

    header nav ul li a {
      color: white;
      font-size: 1.2em;
      text-decoration: none;
      text-transform: uppercase;
      transition: color 0.3s ease;
    }

    header nav ul li a:hover {
      color: #4a90e2;
    }

    header h1 {
      font-size: 2.8em;
      font-weight: bold;
      letter-spacing: 2px;
      margin-bottom: 20px;
    }

    main {
      margin-top: 40px;
      font-size: 1.2em;
      color: #555;
      text-align: justify;
    }

    main p {
      margin-bottom: 20px;
      text-indent: 1.5em;
    }

    #desenvolvimento {
      margin-top: 40px;
      font-size: 1.1em;
      color: #7f8c8d;
      text-align: center;
      font-style: italic;
    }

    footer {
      text-align: center;
      padding: 25px;
      background-color: #2c3e50;
      margin-top: 50px;
      border-radius: 15px;
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
    }

    footer p {
      color: #ffffff;
      font-size: 1.1em;
    }

    footer a {
      color: #4a90e2;
      text-decoration: none;
    }

    footer a:hover {
      color: #2c3e50;
    }

    @media (max-width: 768px) {
      header h1 {
        font-size: 2.2em;
      }
      main p {
        font-size: 1em;
      }
      footer p {
        font-size: 1em;
      }
    }
  </style>
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="#sobre">Sobre Mim</a></li>
        <li><a href="#educacao">Educação</a></li>
        <li><a href="#valores">Valores e Princípios</a></li>
        <li><a href="#visao">Minha Visão</a></li>
        <li><a href="#jornada">Minha Jornada</a></li>
      </ul>
    </nav>
    <h1>Biografia de Marcus Ramos</h1>
  </header>

  <main>
    <p id="sobre">Meu nome é Marcus Gabriel Ramos Oliveira Faria, nasci no dia 08 de março de 2007 no Hospital Municipal de Januária, Minas Gerais. Atualmente moro em Pedras de Maria da Cruz, uma cidade tranquila a 13 km de Januária, onde cresci com uma base familiar sólida e princípios que me acompanham até hoje. Meu pai, Fabricio Alves Faria, trabalhou na Copasa e sempre foi um exemplo de dedicação. Minha mãe, Jacqueline Ramos Oliveira, é técnica em enfermagem e uma inspiração pelo cuidado com o próximo. Concluí o ensino médio em 2024 na Escola Estadual Dona Cila e atualmente estou fazendo duas formações: técnico em enfermagem pelo Trilhas Betel e técnico em informática no Instituto Federal do Norte de Minas Gerais, Campus Januária. Tenho uma grande paixão por tecnologia e pretendo seguir nessa área, cursando Sistemas de Informação na mesma instituição.</p>

    <p id="valores">Sou membro da Igreja Adventista do Sétimo Dia, onde aprendi valores importantes como amor ao próximo, integridade e fé. Esses princípios me guiam em todas as áreas da minha vida e me inspiram a buscar sempre o melhor em tudo que faço. Acredito que a tecnologia e a saúde devem caminhar juntas. O mundo precisa de soluções inovadoras para melhorar o cuidado com as pessoas, e vejo o potencial da tecnologia para tornar diagnósticos mais rápidos, processos mais eficientes e, acima de tudo, um atendimento mais humano. Quero fazer parte dessa transformação e contribuir para um futuro onde a inovação faça diferença na vida das pessoas. Essa é a minha jornada até agora. Ainda tenho muitos sonhos e desafios pela frente, mas estou pronto para encarar cada um deles com determinação, fé e entusiasmo.</p>

    <p id="desenvolvimento">
      Este site e minha biografia ainda estão em fase de desenvolvimento. O conteúdo que você viu até agora é apenas um resumo e uma amostra do que está por vir. Estou trabalhando para deixar tudo mais detalhado e completo, com informações mais profundas sobre minha jornada, conquistas e planos futuros. Agradeço sua visita e espero que acompanhe as futuras atualizações.
    </p>
  </main>

  <footer>
    <p>&copy; 2025 Marcus Ramos. Todos os direitos reservados.</p>
    <p>Instagram: <a href="https://instagram.com/marcusramos28" target="_blank">@marcusramos28</a></p>
  </footer>

  <script>
    document.addEventListener('DOMContentLoaded', function () {
      const title = document.querySelector('header h1');
      let titleText = title.textContent;
      title.textContent = '';
      let index = 0;

      function typeEffect() {
        if (index < titleText.length) {
          title.textContent += titleText.charAt(index);
          index++;
          setTimeout(typeEffect, 100);
        }
      }

      typeEffect();
    });
  </script>
</body>
</html>

