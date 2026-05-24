# Projeto Web com Bootstrap 5

## 1. Tema escolhido
O tema escolhido para este projeto foi uma loja virtual fictícia (Copa Store 2026) especializada na venda de camisas de seleções oficiais voltadas para a Copa do Mundo de 2026. O catálogo foi planejado para exibir as principais seleções campeãs do mundo e potências atuais, separadas geograficamente por continentes para melhor organização visual da vitrine.

## 2. Link do projeto publicado
* **GitHub Pages:** https://carloseduardocm.github.io/ap2-projeto-bootstrap/

## 3. Estrutura do projeto
* `index.html`: Página principal contendo o topo de navegação, carrossel de destaques e chamadas para os catálogos.
* `sulamericanas.html`: Catálogo focado nas seleções da América do Sul (Brasil, Argentina e Uruguai).
* `europeias.html`: Catálogo focado nas seleções da Europa (França, Alemanha, Inglaterra, Espanha, Portugal e Holanda).
* `style.css`: Folha de estilo externa responsável por centralizar as regras personalizadas de layout e responsividade, evitando o uso de CSS inline.

## 4. Componentes Bootstrap 5 utilizados
* **Navbar:** Menu superior adaptável com recolhimento automático para dispositivos móveis.
* **Dropdown:** Menu suspenso inserido na Navbar para permitir que o usuário acesse diretamente os catálogos por continentes de forma rápida.
* **Carousel:** Banner interativo na página inicial configurado para alternar entre três imagens promocionais.
* **Cards:** Estrutura utilizada em todas as vitrines de produtos para exibir de forma padronizada a foto da camisa, título, valor, opções de parcelamento e o botão de ação.
* **Offcanvas:** Elemento avançado acionado tanto pelo ícone de carrinho no menu superior quanto pelo botão de compra de cada card, abrindo uma barra lateral contextualmente configurada para simular o checkout da loja.

## 5. Decisões de layout e design
* **Navegação Clicável:** Para melhorar a usabilidade da página inicial, as imagens do carrossel foram envelopadas com tags de links, direcionando o cliente de forma direta para a categoria do produto anunciado no banner.
* **Alinhamento de Imagens:** Para evitar que fotos de proporções diferentes quebrassem o alinhamento horizontal dos cards, foi utilizada a classe `object-fit-cover` combinada com uma altura fixa controlada via CSS externo, mantendo a simetria visual do catálogo.

## 6. Utilização do Display Flex
* **Sticky Footer:** Aplicado no `body` (`d-flex flex-column min-vh-100`) em conjunto com a classe `flex-grow-1` no container `<main>`, forçando o rodapé a ficar preso permanentemente na base do navegador.
* **Distribuição do Rodapé:** Uso da classe `justify-content-between` no rodapé para separar de forma limpa as informações de direitos autorais no canto esquerdo e os links institucionais no canto direito.
* **Sustentação dos Cards:** Uso de propriedades flex na área interna do corpo dos cards para alinhar os botões de compra perfeitamente na mesma linha horizontal de base, independentemente do tamanho do título do produto.

## 7. Observações relevantes sobre o desenvolvimento
* **Consistência Visual da Interface:** A barra de navegação superior foi projetada para manter exatamente a mesma estrutura e posição em todas as páginas do site. Isso impede que os menus sofram deslocamentos visuais quando o usuário transita entre a página inicial e as páginas de produtos, garantindo uma navegação limpa e estável.