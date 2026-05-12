# Projeto-de-Vida-Mat2
index.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meu Primeiro Projeto</title>

  <style>
    body{
      background: #dff0d8;
      font-family: Arial;
      text-align: center;
      margin-top: 100px;
    }

    h1{
      color: #2c3e50;
      font-size: 45px;
    }

    p{
      font-size: 22px;
    }

    button{
      padding: 15px 30px;
      font-size: 20px;
      border: none;
      border-radius: 10px;
      background: #3498db;
      color: white;
      cursor: pointer;
    }

    button:hover{
      background: #2980b9;
    }
  </style>
</head>

<body>

  <h1>🚀 Meu Primeiro Projeto no GitHub</h1>

  <p>Clique no botão para ver uma mensagem!</p>

  <button onclick="mostrarMensagem()">
    Clique Aqui
  </button>

  <script>
    function mostrarMensagem(){
      alert("Parabéns! Seu projeto está funcionando 🎉");
    }
  </script>

</body>
</html>
