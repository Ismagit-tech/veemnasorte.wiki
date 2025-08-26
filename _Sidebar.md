<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vem na Sorte - Compra de Cartelas</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    display: flex;
    min-height: 100vh;
    background: #f5f5f5;
  }

  /* Barra lateral personalizada */
  .sidebar {
    width: 280px;
    background: #2c3e50;
    color: #fff;
    display: flex;
    flex-direction: column;
    padding: 20px;
    box-shadow: 3px 0 10px rgba(0,0,0,0.2);
  }

  .sidebar h2 {
    text-align: center;
    margin-bottom: 20px;
    font-size: 22px;
    border-bottom: 1px solid #fff;
    padding-bottom: 10px;
  }

  .sidebar a {
    color: #fff;
    text-decoration: none;
    margin: 10px 0;
    display: block;
    padding: 10px;
    border-radius: 5px;
    transition: 0.3s;
  }

  .sidebar a:hover {
    background: #34495e;
  }

  .sidebar .destaque {
    margin-top: 20px;
    background: #34495e;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
  }

  .sidebar .destaque img {
    width: 150px;
    margin-bottom: 10px;
  }

  /* Conteúdo principal */
  .main {
    flex: 1;
    padding: 30px;
    display: flex;
    justify-content: center;
    align-items: flex-start;
  }

  .caixa {
    background: #fff;
    padding: 25px;
    border-radius: 10px;
    max-width: 500px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
    width: 100%;
  }

  input, button, select {
    margin: 10px 0;
    padding: 10px;
    font-size: 16px;
    width: 100%;
    border-radius: 5px;
    border: 1px solid #ccc;
  }

  button {
    background: #28a745;
    color: #fff;
    border: none;
    cursor: pointer;
  }

  button:hover {
    background: #218838;
  }

  .total {
    font-size: 18px;
    margin: 15px 0;
    font-weight: bold;
  }

  footer {
    margin-top: 30px;
    padding: 15px;
    background: #2c3e50;
    color: #fff;
    font-size: 12px;
    text-align: center;
  }

  footer a { color: #fff; text-decoration: none; }

</style>
</head>
<body>

  <!-- Barra lateral personalizada -->
  <div class="sidebar">
    <h2>Vem na Sorte</h2>
    <a href="#como-comprar">Como Comprar</a>
    <a href="#ganhadores">Ganhadores</a>
    <a href="#contato">Contato</a>
    <div class="destaque">
      <p>Destaque da Semana</p>
      <img src="https://via.placeholder.com/150" alt="Imagem do sorteio">
      <p>Valor da Cartela: R$ 10,00</p>
    </div>
  </div>

  <!-- Conteúdo principal -->
  <div class="main">
    <div class="caixa">
      <h2 id="como-comprar">Comprar Cartelas</h2>
      <label for="quantidade">Quantidade de cartelas:</label>
      <input type="number" id="quantidade" value="1" min="1" onchange="calcularTotal()">
      <div class="total" id="total">Total: R$ 10,00</div>

      <label for="pagamento">Forma de pagamento:</label>
      <select id="pagamento">
        <option value="pix">Pix</option>
        <option value="cartao">Cartão de Crédito/Débito</option>
      </select>

      <button onclick="pagar()">Comprar Agora</button>

      <div style="margin-top:20px;">
        <p><strong>QR Code do PIX</strong></p>
        <img id="qrCode" src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=SUA_CHAVE_PIX_AQUI" alt="QR Code Pix">
      </div>
    </div>
  </div>

  <!-- Rodapé -->
  <footer>
    <p>© 2025 Vem na Sorte. Todos os direitos reservados.</p>
    <p>Normas do sorteio: A compra da cartela dá direito a concorrer ao prêmio da semana. Prazo de entrega do prêmio: até 90 dias após divulgação do ganhador.</p>
    <p>Site desenvolvido seguindo as normas vigentes de concursos e promoções.</p>
  </footer>

<script>
  const preco = 10; // valor da cartela
  function calcularTotal() {
    let qtd = document.getElementById("quantidade").value;
    let total = qtd * preco;
    document.getElementById("total").innerText = "Total: R$ " + total.toFixed(2).replace(".", ",");
  }

  function pagar() {
    let qtd = document.getElementById("quantidade").value;
    let total = qtd * preco;
    let pagamento = document.getElementById("pagamento").value;

    if(pagamento === "pix") {
      window.location.href = "https://seulinkpix.com/?valor=" + total;
    } else {
      window.location.href = "https://seulinkcartao.com/?valor=" + total;
    }
  }
</script>

</body>
</html>
