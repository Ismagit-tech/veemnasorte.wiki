Welcome to the veemnasorte wiki!
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vem na Sorte - Compra de Cartelas</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; padding: 20px; background: #f5f5f5; }
    h1 { color: #333; }
    .caixa { background: #fff; padding: 20px; border-radius: 10px; max-width: 400px; margin: auto; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
    input, button, select { margin: 10px 0; padding: 10px; font-size: 16px; width: 90%; }
    button { background: #28a745; color: #fff; border: none; border-radius: 5px; cursor: pointer; }
    button:hover { background: #218838; }
    .total { font-size: 18px; margin: 15px 0; font-weight: bold; }
  </style>
</head>
<body>

  <div class="caixa">
    <h1>Vem na Sorte</h1>
    <p>Escolha quantas cartelas deseja comprar</p>

    <label for="quantidade">Quantidade de cartelas:</label>
    <input type="number" id="quantidade" value="1" min="1" onchange="calcularTotal()">

    <div class="total" id="total">Total: R$ 10,00</div>

    <label for="pagamento">Forma de pagamento:</label>
    <select id="pagamento">
      <option value="pix">Pix</option>
      <option value="cartao">Cartão de Crédito/Débito</option>
    </select>

    <button onclick="pagar()">Comprar Agora</button>
  </div>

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

      if (pagamento === "pix") {
        // LINK DO SEU PIX COPIA E COLA AQUI
        window.location.href = "https://seulinkpix.com/?valor=" + total;
      } else {
        // LINK DO STRIPE OU MERCADO PAGO PARA CARTÃO
        window.location.href = "https://seulinkcartao.com/?valor=" + total;
      }
    }
  </script>

</body>
</html>
