LISTA_PRODUTOS.PHP - LISTA TODOS OS PRODUTOS
<?php
$response = file_get_contents('http://localhost:5000/produtos');
$produtos = json_decode($response, true);
?>

<h2>Lista de Produtos</h2>
<table border="1">
    <tr>
        <th>ID</th><th>Nome</th><th>Descrição</th><th>Preço</th>
    </tr>
    <?php foreach ($produtos as $p): ?>
    <tr>
        <td><?= $p[0] ?></td>
        <td><?= $p[1] ?></td>
        <td><?= $p[2] ?></td>
        <td>R$ <?= number_format($p[3], 2, ',', '.') ?></td>
    </tr>
    <?php endforeach; ?>
</table>
------------------------------------------------------------------------------------------------------------------------------------------------------------------

NOVO_PRODUTO.PHP - FORMULÁRIO PARA CADASTRAR PRODUTO
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $dados = [
        'nome' => $_POST['nome'],
        'descricao' => $_POST['descricao'],
        'preco' => floatval($_POST['preco'])
    ];
    $options = [
        'http' => [
            'header'  => "Content-type: application/json",
            'method'  => 'POST',
            'content' => json_encode($dados)
        ]
    ];
    $context = stream_context_create($options);
    $result = file_get_contents('http://localhost:5000/produtos', false, $context);
    echo "<p>Produto cadastrado com sucesso!</p>";
}
?>

<h2>Cadastrar Novo Produto</h2>
<form method="post">
    Nome: <input type="text" name="nome"><br>
    Descrição: <input type="text" name="descricao"><br>
    Preço: <input type="text" name="preco"><br>
    <input type="submit" value="Cadastrar">
</form>
------------------------------------------------------------------------------------------------------------------------------------------------------------------

NOVO_PEDIDO.PHP - ENVIA UM PEDIDO COM PRODUTOS
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $pedido = [
        'cliente_id' => intval($_POST['cliente_id']),
        'itens' => [
            ['produto_id' => intval($_POST['produto_id']), 'quantidade' => intval($_POST['quantidade'])]
        ]
    ];
    $options = [
        'http' => [
            'header'  => "Content-type: application/json",
            'method'  => 'POST',
            'content' => json_encode($pedido)
        ]
    ];
    $context = stream_context_create($options);
    $result = file_get_contents('http://localhost:5000/pedidos', false, $context);
    echo "<p>Pedido enviado com sucesso!</p>";
}
?>

<h2>Criar Pedido</h2>
<form method="post">
    ID do Cliente: <input type="text" name="cliente_id"><br>
    ID do Produto: <input type="text" name="produto_id"><br>
    Quantidade: <input type="text" name="quantidade"><br>
    <input type="submit" value="Enviar Pedido">
</form>
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

REMOVER_PRODUTO.PHP - REMOVE UM PRODUTO
?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $id = $_POST['id'];

    $options = [
        'http' => [
            'method' => 'DELETE'
        ]
    ];
    $context = stream_context_create($options);
    $url = "http://localhost:5000/produtos/$id";
    $result = file_get_contents($url, false, $context);

    echo "<p>Produto removido com sucesso!</p>";
}
?>

<h2>Remover Produto</h2>
<form method="post">
    ID do Produto: <input type="text" name="id"><br>
    <input type="submit" value="Remover">
</form>

