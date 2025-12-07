# Carrinho de Compras 🛒

Bem-vindo ao projeto **Carrinho de Compras**! Esta aplicação web simula a interface de um e-commerce, permitindo ao usuário selecionar produtos, definir quantidades e acompanhar o valor total da compra em tempo real.

## 💻 Sobre o Projeto

Este projeto foi desenvolvido com foco na **manipulação do DOM** e lógica de programação com JavaScript. O principal desafio foi capturar dados de um campo de seleção (`<select>`), tratar as strings para separar o nome do produto do seu valor monetário e realizar os cálculos matemáticos de forma dinâmica.

## ✨ Funcionalidades

O sistema conta com as seguintes funcionalidades implementadas no `app.js`:

* **Adição de Produtos:** O usuário escolhe entre Fone de Ouvido, Celular ou Oculus VR.
* **Cálculo Automático:**
    * O sistema identifica o valor unitário do produto selecionado.
    * Multiplica pela quantidade inserida.
    * Atualiza o valor **Total** da compra instantaneamente.
* **Tratamento de Strings (Parsing):**
    * O código utiliza o método `.split()` para separar o texto "Produto - R$100" em duas partes úteis: o nome para exibição e o valor numérico para o cálculo.
* **Validação de Segurança:**
    * Impede a adição de produtos se a quantidade for menor ou igual a zero.
    * Impede a adição se nenhum produto válido for selecionado.
* **Limpar Carrinho:** Um botão funcional que reseta a lista de compras e zera o valor total.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estrutura da página com formulários e seções semânticas.
* **CSS3:**
    * Design responsivo e moderno.
    * Uso de **Grid Layout** para a estrutura principal.
    * Fontes personalizadas via Google Fonts (*Chakra Petch* para títulos e *Inter* para textos).
    * Estilização de formulários e botões com efeitos de sombra (`box-shadow`).
* **JavaScript:** Lógica de controle de estado (variável `totalGeral`), validação de formulário e injeção de HTML dinâmico (`innerHTML`).

## 🎨 Design

O projeto possui uma identidade visual *Tech/Futurista*:
* Paleta de cores em Azul (#1875E8), Preto (#01080E) e Branco.
* Background com grafismos e imagens temáticas (Oculus VR).

## 🚀 Como Executar

1.  **Baixe os arquivos:** Certifique-se de ter a pasta `assets` com as imagens (`oculos.png`, `grafismo-azul.svg`, etc) junto com o `index.html`.
2.  **Abra o index.html:** Basta dar um duplo clique no arquivo para abrir no seu navegador.
3.  **Teste a aplicação:**
    * Selecione um "Celular".
    * Digite a quantidade "2".
    * Clique em "Adicionar".
    * Veja o total atualizar para R$2800.
    * Clique em "Limpar" para reiniciar.

---
Desenvolvido para fins de estudo em Lógica de Programação. 🚀