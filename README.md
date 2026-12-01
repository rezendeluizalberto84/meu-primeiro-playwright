## Cenários
### Loja
- Login: usuário correto, usuário bloqueado, usuário com problema, usuário vazio, usuario lento
- Compra: adiciona produto no carrinho, abre o carrinho, preenche os dados de entrega, finaliza a compra
### The-internet.heroku.app
- Cenários de treino: checkbox e dropdown, upload de arquivo, alerta do navegador, nova aba, iframe, hover, arrastar e soltar, tabela pelo conteúdo, 

## Tecnologias
Playwright, JavaScript, Page Object, fixtures, dados em JSON, GitHub Actions

## Rodando
npm install
npx playwright install
npx playwright test
npx playwright test --grep @smoke