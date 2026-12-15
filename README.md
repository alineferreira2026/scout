# Scout by Estúdio Distinto

Scout de handebol para registrar os lances das duas equipes ao vivo. As estatísticas seguem o formato do relatório oficial da EHF. Funciona no navegador do celular, do tablet ou do computador.

- **Um celular só:** abra o link e use. Os lances ficam guardados no aparelho.
- **Vários celulares no mesmo jogo:** um celular cria o "jogo ao vivo" e os outros entram nele. Cada celular escolhe qual equipe lança, e tudo se junta no mesmo placar e nas mesmas estatísticas. Ninguém precisa de conta: basta abrir o link.
- **Sem internet no ginásio:** o app abre mesmo assim, e os lances do jogo ao vivo são enviados quando a internet voltar.
- **Na tela inicial:** no celular, use "Adicionar à tela inicial" para ter o ícone do app.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Página de apresentação: é o link para mandar às pessoas |
| `app/index.html` | O app inteiro |
| `app/firebase-config.js` | Configuração do Firebase, que liga o modo ao vivo |
| `firestore.rules` | Regras de segurança do banco de dados |
| `app/sw.js`, `app/manifest.webmanifest`, ícones | Fazem o app abrir sem internet e poder ser instalado na tela inicial |

## Onde o Scout está no ar

- **Endereço principal:** https://scout.estudiodistinto.com.br (Netlify, ligado a este repositório: cada envio para a branch `main` entra no ar sozinho)
- **Endereço reserva:** https://alineferreira2026.github.io/scout/ (GitHub Pages)
- **Modo ao vivo:** projeto Firebase `scout-estudio-distinto`. Os dois endereços estão autorizados no login.

## Passo 1: publicar no GitHub Pages (grátis)

1. No repositório, vá em **Settings → General → Danger Zone → Change visibility** e deixe **Public**. O GitHub Pages grátis só funciona em repositório público.
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**. Depois escolha a branch **main** e a pasta **/ (root)**, e salve.
4. Em um ou dois minutos o link aparece no topo da página. Ele tem este formato: `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`. Esse endereço abre a página de apresentação, e o botão "Abrir o app" leva ao app, que fica em `.../app/`.

Só com isso o app já funciona em um celular só.

## Passo 2: ligar o modo ao vivo com o Firebase (grátis, uma vez só)

1. Entre em <https://console.firebase.google.com> com uma conta do Google e clique em **Criar projeto**. O nome pode ser `scout-canoas`. O Google Analytics pode ficar desligado.
2. **Banco de dados:**
   1. No menu, abra **Build → Firestore Database → Criar banco de dados**.
   2. Escolha a região `southamerica-east1 (São Paulo)` e o **modo de produção**.
   3. Na aba **Regras**, apague o que estiver lá, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
3. **Login anônimo:**
   1. No menu, abra **Build → Authentication → Vamos começar → Anônimo**.
   2. Ative e salve.
   3. Em **Settings → Authorized domains**, adicione `SEU-USUARIO.github.io`.
4. **Configuração do app:**
   1. Na tela inicial do projeto, clique no ícone **</>** (Web) para adicionar um app.
   2. Dê um nome e registre. Não precisa marcar o Firebase Hosting.
   3. O Firebase mostra um bloco chamado `firebaseConfig`. Copie os valores para o arquivo `app/firebase-config.js`, no lugar do `null`.

Esses dados de configuração não são senha: quem protege o banco são as regras do Firestore. O plano gratuito (Spark) aguenta com folga vários jogos por dia. São 50 mil leituras e 20 mil gravações por dia, e cada lance é uma gravação.

## Como usar num jogo com dois celulares

1. Cadastre as equipes no fim da página. A lista de atletas pode ser importada de um arquivo `.txt` ou `.csv`, com uma atleta por linha: `número;nome;posição`.
2. No topo da página, toque em **Criar jogo ao vivo**. O app mostra um **código de 6 caracteres**.
3. Passe esse código só para quem vai lançar com você. No outro celular, abra o mesmo link, digite o código e toque em **Entrar com código**.
4. Em cada celular, escolha em **Este celular lança** qual equipe ele vai lançar: uma delas ou as duas.

Sem o código, ninguém consegue ver nem lançar no jogo: as regras do Firestore não deixam listar os jogos. Os jogos que você abriu ficam em "Jogos recentes" no próprio celular.

## Observações

- O cronômetro é compartilhado, mas cada celular usa o próprio relógio. Por isso pode haver diferença de um ou dois segundos entre eles.
- Para levar os lances a uma planilha, use **Copiar CSV**, que usa ponto e vírgula como separador.
