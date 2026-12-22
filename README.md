# FrameIA

Estúdio de fotos de moda com IA, direto no navegador. O código é privado. Este repositório mostra as telas e as decisões do projeto.

## O que é

A pessoa envia o cenário e as peças de roupa, descreve o modelo (gênero, pose, enquadramento) e recebe uma foto gerada por IA, em até 4K. Tem também uma ferramenta que lê uma foto de referência e devolve a pose e o enquadramento para reaplicar em outra foto. As imagens ficam numa biblioteca por usuário, e o acesso é por assinatura, com créditos por plano.

## Telas

**Criação.** De um lado ficam o cenário e as peças, no meio a configuração, e a foto aparece no preview.

![Tela de criação, com os campos de cenário, vestuário, proporção, resolução, modelo e prompt](telas/criacao.jpg)

**Biblioteca.** As fotos que gerei testando o app.

![Biblioteca com quatro fotos de modelos geradas no app](telas/biblioteca.jpg)

**Foto aberta.** Daqui dá para fixar, apagar ou baixar.

![Foto gerada de um homem de camisa polo azul numa calçada, aberta em tamanho maior](telas/foto-gerada.jpg)

**Referência de pose.** Lê uma foto e devolve a pose e a câmera.

![Tela de referência de pose, com o envio da foto e os campos de pose e câmera](telas/extrair-pose.jpg)

## Por que fiz

Andando com a minha mãe pelo centro de Uberlândia e de outras cidades, eu ouvia as pessoas dizerem nas lojas de roupa que uma coisa é a roupa no cabide e outra é a roupa no corpo. Na internet era igual: as lojas com mais seguidores postavam fotos com modelo ou com a roupa no manequim, e não a roupa dobrada em cima de uma mesa. Pesquisei e confirmei que isso acontecia mesmo.

O problema é que, para uma loja pequena ou média, ter modelo, alguém para fotografar e um cenário é difícil e complicado. O FrameIA nasceu para resolver isso.

## Como funciona

```
Navegador (React)
   ├─ Supabase: login e leitura dos dados do usuário (com RLS)
   ├─ Edge Functions do Supabase: geração de imagem e análise de pose (a chave da IA fica aqui)
   ├─ Cloudinary: guarda as imagens geradas
   └─ Netlify Functions: pagamento (Stripe), assinatura, perfil e créditos, suporte
```

Na geração, o navegador comprime as imagens e chama a Edge Function com o token do usuário. O servidor confere os créditos, monta o prompt, chama o modelo do Google e devolve a imagem. Só depois o navegador sobe a imagem para o Cloudinary e salva na biblioteca.

No pagamento, o navegador pede uma sessão de checkout, vai para a página hospedada da Stripe, e a Stripe avisa o servidor por webhook para ativar a assinatura e liberar os créditos.

## Stack

React 18, TypeScript e Vite no navegador. Supabase para banco (Postgres), login e Edge Functions. Netlify Functions para o que passa por dinheiro. Stripe para assinatura, Cloudinary para imagens e a API do Google (Gemini) para gerar as fotos. Tailwind entra por CDN.

## Como o projeto está construído

**Chave da IA só no servidor.** O navegador nunca fala direto com o modelo. Ele chama uma Edge Function com o token do usuário, e a chave fica nos segredos do Supabase.

**Navegador e servidor separados por teste.** Tudo que roda no navegador fica em `src/`, e o código de servidor fica só em `netlify/functions/`. Há testes que falham se algo de `src/` importar código de servidor ou se a chave `service_role` aparecer no bundle.

**Webhook da Stripe com assinatura e sem repetição.** O servidor valida a assinatura de cada evento e guarda o id numa tabela, para o mesmo evento não ser processado duas vezes.

**Quem é o usuário vem do token.** As funções protegidas pegam o usuário do token do Supabase e nunca do corpo da requisição.

**Regras de acesso no banco.** As tabelas de usuário têm Row Level Security, versionada em migrations.

**Limites conhecidos.** O limite de requisições guarda a contagem na memória de cada instância. Em serverless isso freia abuso simples, mas não é um limite global, e o próprio código avisa isso num comentário. Os testes automáticos cobrem as Netlify Functions e a estrutura do projeto. A geração de imagem roda numa Edge Function que fica fora deste repositório e não está coberta por eles.

## Status

O site do FrameIA está no ar, com domínio e hospedagem próprios, mas a geração de fotos está pausada por enquanto. Ele ainda não tem clientes pagantes.

Antes de vender, eu e meu sócio fomos testar com lojistas num shopping de Uberlândia. A gente estava nervoso. Entrávamos em lojas de moda feminina, masculina e mista, perguntávamos se podíamos testar um aplicativo que estávamos desenvolvendo, explicávamos a ideia e gerávamos a foto ali, na frente deles. Fomos bem recebidos em todas. Numa loja de uma marca esportiva grande o pessoal ficou impressionado com o resultado, numa loja feminina as vendedoras gostaram muito, e numa loja local o dono estava presente e testou o app no próprio celular.

Na mesma época, há cerca de um ano, abrimos um beta de duas semanas com uma lista de lojas testando o FrameIA: algumas do shopping e outras lojas locais que contatamos pelo Instagram. Recebemos depoimentos positivos desses testadores.

Depois do beta eu travei na landing page. Eu queria fazer algo muito artístico, e isso me segurou. O plano de venda continua o mesmo: ir pessoalmente às lojas do centro e dos shoppings, mostrar o produto funcionando com as roupas e o cenário da própria loja, e divulgar de forma orgânica pelo Instagram do FrameIA.

## O que aprendi e o que faria diferente

O FrameIA foi o projeto em que mais aprendi fora do curso.

**Login e contas.** Cadastro com e-mail e senha e com Google, confirmação de e-mail, recuperação de senha e os e-mails que o sistema manda. Entendi como o token do usuário passa do navegador para o servidor e por que o servidor nunca deve confiar no que vem no corpo da requisição.

**Integração com a API de geração de imagens.** Como mandar as imagens e o prompt para o modelo pelo servidor, sem expor a chave, e como descontar o crédito do usuário a cada geração. A geração me deu muito problema: a resposta da API demorava mais do que as Netlify Functions aguentam, e a chamada caía no meio. A solução foi mover a geração para uma Edge Function do Supabase.

**Pagamento.** Foi a parte que mais pegou, e tive que estudar de verdade, lendo documentação. Comecei integrando o Mercado Pago. Por problemas da plataforma, e não da integração, precisei trocar para o Stripe e ler tudo de novo: checkout, assinatura recorrente, troca e cancelamento de plano, portal do cliente e webhooks avisando o meu servidor quando um pagamento entra ou falha.

**Banco de dados.** Tabelas de planos, assinaturas, pagamentos e créditos, regras de acesso por usuário e migrations para mudar o banco sem perder dados.

**IA e MCP.** Aprendi a trabalhar com ferramentas de IA no desenvolvimento e a usar MCP para a IA consultar o banco e os serviços do projeto.

O FrameIA teve várias versões e várias telas. Comecei no Google AI Studio, depois passei para o Cursor, e refiz muita coisa no caminho. Se começasse de novo, eu desenharia todas as telas primeiro, pensando no celular desde o início, e só depois montaria o sistema.

## Como desenvolvi

Desenvolvi o FrameIA com ferramentas de IA desde o começo. A primeira versão saiu no Google AI Studio, depois levei o projeto para o Cursor e, mais recentemente, passei a trabalhar numa IDE com outras ferramentas de IA, de um jeito mais organizado: código versionado no Git, testes automáticos e auditorias de segurança antes de lançar.

A ideia, o design das telas no Figma e as decisões do produto são meus: trocar o Mercado Pago pelo Stripe, mover a geração de imagem para uma Edge Function quando a Netlify não aguentava o tempo de resposta, e levar o app para testar com lojistas antes de pensar em vender.

## Contato

- [LinkedIn](https://www.linkedin.com/in/renan-cassiano-teixeira-64950b424/)
- E-mail: renancteixeira19@gmail.com
- [Meu perfil no GitHub](https://github.com/renanctdev)
