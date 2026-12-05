<div align="center">

# 🌱 Agronex

**Uma comunidade online para agricultores trocarem dicas, pedirem ajuda e se manterem informados.**

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.3-646CFF?logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![date-fns](https://img.shields.io/badge/date--fns-3.6-770C56)

</div>


## 📌 Sobre o projeto

O **Agronex** é um site em React que funciona como uma rede social voltada ao campo. Nele, o produtor rural pode:

- publicar **dicas de cultivo**, **pedidos de ajuda**, **alertas climáticos**, **curiosidades** e **perguntas frequentes**;
- votar e comentar nas publicações da comunidade;
- assistir a vídeos educativos em um carrossel na página inicial;
- abrir **chamados de suporte** e acompanhar o andamento de cada um.

> ⚠️ **Protótipo front-end.** Não há back-end nem banco de dados: login, posts, comentários e chamados ficam apenas na memória do navegador e voltam ao estado inicial quando a página é recarregada.

---

## ✨ Funcionalidades

### 🔑 Login e cadastro
- Tela de login com e-mail e senha; ao autenticar, o usuário vai para o feed.
- Tela de cadastro que exige nome, e-mail e senha preenchidos antes de entrar.
- Link de contato para quem esqueceu a senha.

Usuário de demonstração para testar o login:

| E-mail | Senha |
|---|---|
| `usuario@gmail.com` | `usuario` |

### 🏠 Home (feed da comunidade)
- **Carrossel** com vídeos do YouTube incorporados e botões de anterior/próximo.
- **Feed de publicações** com foto de perfil, título, categoria, descrição, imagem opcional e data.
- Datas amigáveis com `date-fns`: mostra **Hoje**, **Ontem** ou a data completa.
- **Votos** de positivo/negativo com contador colorido (verde, vermelho ou neutro) e possibilidade de desfazer o voto.
- **Modal da publicação** com texto completo e área de comentários.
- **Botão flutuante (✏️)** para criar uma nova publicação com título, categoria (até 30 caracteres), texto (até 480 caracteres) e imagem opcional. A publicação nova aparece no topo do feed.

### 🎧 Suporte
- **Botão flutuante (🎧)** para abrir um chamado com categoria, assunto, descrição e anexo de imagem.
- Categorias: *Erros técnicos*, *Alterações de conta* e *Compatibilidade e navegação*.
- IDs gerados em sequência (`001`, `002`, …).
- **Tabela de chamados** com contador de **Abertos**, **Pendentes** e **Fechados**.
- Ciclo de status: `Aberto` → `Pendente` (quando há uma resposta) → `Fechado` (botão *Fechar Chamado*).
- Modal do chamado com duas abas:
  - **Descrição**: texto, anexo e comentários.
  - **Relacionados**: outros chamados da mesma categoria e link para a pasta de arquivos de suporte daquela categoria.

### ℹ️ Sobre o projeto
- Cards em carrossel com a apresentação de cada integrante e as tecnologias usadas.

---

## 🧭 Navegação

```mermaid
flowchart LR
    L["/ <br/> Login"] -- "autenticou" --> H["/home <br/> Feed"]
    L <--> C["/cadastro <br/> Cadastro"]
    C -- "cadastrou" --> H
    H <--> S["/sobre <br/> Sobre o projeto"]
    H <--> P["/suporte <br/> Suporte"]
    H -- "Logout" --> L
```

| Rota | Página |
|---|---|
| `/` | Login |
| `/cadastro` | Cadastro |
| `/home` | Feed da comunidade |
| `/sobre` | Sobre o projeto |
| `/suporte` | Chamados de suporte |

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| React | ^18.3.1 | Interface em componentes |
| Vite | ^5.3.4 | Build e servidor de desenvolvimento |
| React Router DOM | ^6.26.1 | Rotas e navegação |
| Bootstrap | ^5.3.3 | Estilos base |
| React Bootstrap | ^2.10.4 | Modais e abas |
| date-fns | ^3.6.0 | Formatação e comparação de datas |
| ESLint | ^8.57.0 | Padronização do código |

Também fizeram parte do processo: HTML, CSS, JavaScript, GitHub e o modelo Canvas.

---

## 📁 Estrutura do projeto

```text
agronex/
├── public/
├── src/
│   ├── assets/              # imagens, ícones e logo
│   ├── components/
│   │   ├── AbrirChamado/    # modal para abrir chamado de suporte
│   │   ├── CadastroPage/    # formulário de cadastro
│   │   ├── CallingsTable/   # tabela e contadores dos chamados
│   │   ├── Carrossel/       # carrossel de vídeos do YouTube
│   │   ├── Comentario/      # item de comentário
│   │   ├── FAB/             # botão flutuante para criar publicação
│   │   ├── Feed/            # lista de publicações
│   │   ├── InfoCard/        # cards da página "Sobre"
│   │   ├── LoginPage/       # formulário de login
│   │   ├── NavBar/          # barra de navegação
│   │   ├── Post/            # publicação, votos e comentários
│   │   └── TableRow/        # linha da tabela e modal do chamado
│   ├── pages/               # Login, Cadastro, Home, Sobre e Suporte
│   ├── App.jsx              # rotas da aplicação
│   ├── main.jsx             # ponto de entrada
│   └── index.css
├── index.html
├── package.json
└── vite.config.js
```

---

## 🚀 Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior
- npm (já vem com o Node.js)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/SasaDeAraki/agronex.git
cd agronex

# 2. Instale as dependências
npm install

# 3. Inicie o servidor de desenvolvimento
npm run dev
```

Abra [http://localhost:5173](http://localhost:5173) no navegador e entre com o usuário de demonstração.

### Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção na pasta `dist` |
| `npm run preview` | Visualiza localmente a versão de produção |
| `npm run lint` | Executa o ESLint |

---

## ⚠️ Limitações conhecidas

- Não há back-end: os dados não são salvos e somem ao recarregar a página.
- O login confere apenas um usuário fixo no código; o cadastro valida só se os campos estão preenchidos e não cria conta de verdade.
- Os botões de **filtro**, **busca**, **Pra você**, **Região**, **repostar** e **comentários** do feed são apenas visuais.
- Nome do autor em comentários e foto de perfil de novas publicações são fixos.

---

## 🔮 Próximos passos

- Criar uma API com autenticação real e banco de dados.
- Persistir publicações, votos, comentários e chamados.
- Ativar os filtros por região e a busca no feed.
- Notificações para alertas climáticos.

<!-- AJUSTE: para incluir prints, salve as imagens em docs/img/ e adicione aqui, por exemplo:
## 🖼️ Telas
![Login](docs/img/login.png)
![Feed](docs/img/home.png)
![Suporte](docs/img/suporte.png)
-->

---

<div align="center">

**Agronex** • Samuel Batista Viana • Larissa Queiroz Mattos Bosso

</div>
