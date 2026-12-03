RAZÃO — V16 LOCAL REACT

Antes de atualizar: no Razão atual, abra Mais > Dados e backup e exporte uma cópia JSON.
Publicação: descompacte este ZIP e envie TODOS os arquivos e a pasta logos/ para a raiz da branch main que já hospeda o aplicativo.
Não dependa de CDN: React 18 e ReactDOM 18 estão embutidos em vendor-react18.js.
Depois do commit, aguarde o GitHub Pages concluir o deploy.
Mantenha o mesmo endereço do GitHub Pages e não apague o armazenamento local do aplicativo.
Abra o aplicativo e confira a carteira. Caso não apareça, restaure o backup.

Novidades:
- Cabeçalho simplificado e navegação de retorno; atenção, vencimentos e insights interativos.
- Lista completa de aplicações e classificação por saldo líquido, CDI equivalente, vencimento e nome.
- Cadastro responsivo, campos sem zoom automático no iOS e adaptação ao teclado.
- Gráficos de barras interativos, evolução patrimonial com aportes, patrimônio líquido estimado e ganho.
- Relatório executivo imprimível em PDF (Mais > Gerar relatório).
- Logotipos locais para BB, PicPay, BTG Pactual, Nubank, C6 Bank e Mercado Pago.

Logotipos obtidos do dataset logos-bancos-br (v0.8.6), https://github.com/rzmt/logos-bancos-br.
Marcas pertencem às respectivas instituições; são usadas apenas para identificação. Sem dependência externa em tempo de execução.

Não foram incluídas aplicações de teste no pacote. Os dados continuam sendo armazenados no dispositivo, nas mesmas chaves da versão anterior.
Notificações push em segundo plano não foram adicionadas: exigiriam serviço de envio, service worker e permissão no iPhone. Os alertas visuais e a tela de vencimentos permanecem locais.

Validação: sintaxe JavaScript e renderização de componentes com 27 registros fictícios, comparação de resultados do motor original e atualizado. A abertura do teclado do iPhone e a exportação do PDF no Safari devem ser confirmadas no aparelho após a publicação.
