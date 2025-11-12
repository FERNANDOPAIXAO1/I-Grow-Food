# I-Grow-Food <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>I Grow Food – Sabor e praticidade em cada pedido</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
    body { background: #fff8f0; color: #222; }
    header { background: linear-gradient(90deg, #ff0000, #ffcc00); color: white; padding: 20px; text-align: center; }
    header h1 { font-size: 28px; }
    header p { font-size: 16px; }

    .produtos { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 30px; }
    .card { background: white; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); padding: 15px; text-align: center; }
    .card img { width: 100%; height: 180px; object-fit: cover; border-radius: 10px; }
    .card h3 { margin: 10px 0; color: #d10000; }
    .card p { color: #555; font-size: 14px; }
    .card button { background: #ffcc00; border: none; padding: 10px 15px; margin-top: 10px; border-radius: 8px; cursor: pointer; transition: 0.3s; }
    .card button:hover { background: #ff9900; }

    .carrinho { background: #fff; padding: 20px; position: fixed; top: 0; right: 0; width: 300px; height: 100%; box-shadow: -4px 0 10px rgba(0,0,0,0.2); transform: translateX(100%); transition: 0.3s; }
    .carrinho.ativo { transform: translateX(0); }
    .carrinho h2 { color: #d10000; margin-bottom: 10px; }
    .item-carrinho { display: flex; justify-content: space-between; margin-bottom: 10px; }
    .total { font-weight: bold; margin-top: 20px; }
    .btn-finalizar { background: #ff0000; color: white; border: none; padding: 10px; width: 100%; border-radius: 8px; cursor: pointer; transition: 0.3s; }
    .btn-finalizar:hover { background: #cc0000; }

    footer { background: #ff0000; color: white; text-align: center; padding: 20px; margin-top: 40px; }
    .btn-carrinho { position: fixed; bottom: 20px; right: 20px; background: #ffcc00; color: #000; border: none; padding: 15px 20px; border-radius: 50px; font-weight: bold; box-shadow: 0 4px 8px rgba(0,0,0,0.2); cursor: pointer; }

  </style>
</head>
<body>
  <header>
    <h1>I Grow Food</h1>
    <p>Sabor e praticidade em cada pedido</p>
  </header>

  <main>
    <section class="produtos">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1606756790138-7681e0b0e2a5?auto=format&fit=crop&w=600&q=60" alt="Marmita">
        <h3>Marmita Fitness</h3>
        <p>Arroz, frango grelhado e salada</p>
        <p><strong>R$ 18,90</strong></p>
        <button onclick="adicionarCarrinho('Marmita Fitness', 18.90)">Adicionar</button>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1606755962773-3e47c8a2b278?auto=format&fit=crop&w=600&q=60" alt="Hambúrguer">
        <h3>Hambúrguer Artesanal</h3>
        <p>Pão, carne, queijo e molho especial</p>
        <p><strong>R$ 22,90</strong></p>
        <button onclick="adicionarCarrinho('Hambúrguer Artesanal', 22.90)">Adicionar</button>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=600&q=60" alt="Bolo de Chocolate">
        <h3>Bolo de Chocolate</h3>
        <p>Fatia de bolo caseiro com calda</p>
        <p><strong>R$ 9,90</strong></p>
        <button onclick="adicionarCarrinho('Bolo de Chocolate', 9.90)">Adicionar</button>
      </div>
    </section>
  </main>

  <button class="btn-carrinho" onclick="abrirCarrinho()">🛒 Carrinho</button>

  <div class="carrinho" id="carrinho">
    <h2>Seu carrinho</h2>
    <div id="itens"></div>
    <p class="total">Total: R$ <span id="total">0.00</span></p>
    <button class="btn-finalizar" onclick="checkout()">Finalizar Pedido 💳</button>
  </div>

  <footer>
    <p>© 2025 I Grow Food – Comida boa, feita com amor.</p>
  </footer>

  <script>
    let carrinho = [];
    let total = 0;

    function adicionarCarrinho(nome, preco) {
      carrinho.push({ nome, preco });
      total += preco;
      atualizarCarrinho();
      alert(`${nome} foi adicionado ao carrinho!`);
    }

    function atualizarCarrinho() {
      const itensDiv = document.getElementById('itens');
      itensDiv.innerHTML = '';
      carrinho.forEach((item, i) => {
        itensDiv.innerHTML += `
          <div class="item-carrinho">
            <span>${item.nome}</span>
            <span>R$ ${item.preco.toFixed(2)}</span>
          </div>`;
      });
      document.getElementById('total').innerText = total.toFixed(2);
    }

    function abrirCarrinho() {
      document.getElementById('carrinho').classList.toggle('ativo');
    }

    function checkout() {
      alert('Redirecionando para o Mercado Pago (modo de teste)...');
      // URL de checkout Mercado Pago (teste)
      window.open('https://www.mercadopago.com.br', '_blank');
    }
  </script>
</body>
</html>
