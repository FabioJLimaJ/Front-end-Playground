# Front-end Playground

![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

## Sobre o projeto

O **Front-end Playground** é um editor de código interativo desenvolvido com Angular que permite escrever, executar e visualizar código HTML, CSS e JavaScript diretamente no navegador.

O projeto foi desenvolvido com o objetivo de aprimorar conhecimentos em Angular, manipulação do DOM, gerenciamento de estado com Signals, componentização e integração de ferramentas de edição de código, proporcionando uma experiência semelhante à de plataformas como CodePen e JSFiddle.

## Demonstração

![Interface do Front-end Playground](screenshot/angular1.jpg)

## Funcionalidades

- Edição de código HTML, CSS e JavaScript em abas separadas.
- Integração com Monaco Editor, editor de código utilizado no Visual Studio Code.
- Destaque de sintaxe e tema escuro no editor.
- Visualização do resultado em um iframe.
- Atualização da prévia ao digitar no editor HTML e execução manual pelo botão **Rodar**.
- Suporte ao Tailwind CSS na prévia por meio de CDN.
- Interface desenvolvida com Angular Material e Tailwind CSS.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Angular 21 | Framework da aplicação |
| TypeScript | Linguagem de desenvolvimento |
| Tailwind CSS 4 | Estilização da interface |
| Angular Material | Componentes de interface |
| Monaco Editor | Edição de código |
| Angular Signals | Gerenciamento de estado reativo |
| Docker | Empacotamento e distribuição da aplicação |
| Nginx | Serviço dos arquivos estáticos em produção |

## Como executar o projeto

### Opção 1 — Docker

**Pré-requisitos:** Git, Docker e os arquivos `Dockerfile`, `nginx.conf` e `.dockerignore` na raiz do projeto.

Clone o repositório:

```bash
git clone https://github.com/FabioJLimaJ/Front-end-Playground.git
cd Front-end-Playground
```

Crie a imagem Docker:

```bash
docker build -t front-end-playground .
```

Execute o container:

```bash
docker run -d -p 8080:80 --name playground front-end-playground
```

Acesse: [http://localhost:8080](http://localhost:8080).

Para parar o container:

```bash
docker stop playground
```

### Opção 2 — Ambiente de desenvolvimento

**Pré-requisitos:** Git, Node.js 22.12 ou superior da série 22 e NPM.

```bash
git clone https://github.com/FabioJLimaJ/Front-end-Playground.git
cd Front-end-Playground
npm ci
npm start
```

Acesse: [http://localhost:4200](http://localhost:4200).

### Build de produção

```bash
npm run build
```

Os arquivos compilados serão gerados em `dist/bot-pen/browser`.

### Testes

```bash
npm test
```

## Estrutura do projeto

```text
Front-end-Playground/
├── public/
├── screenshot/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── navbar/
│   │   │   └── table-code/
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── main.ts
│   ├── material-theme.scss
│   └── styles.css
├── angular.json
├── package.json
└── README.md
```

## Observações

- A aplicação funciona no navegador e não requer um back-end ou banco de dados.
- Alguns recursos externos, como o Tailwind CSS na prévia e os ícones das abas, dependem de conexão com a internet.
- Execute apenas código confiável no editor: a prévia atual utiliza um iframe sem sandbox.

## Autor

Desenvolvido por **Fábio José de Lima Júnior**.

[GitHub — FabioJLimaJ](https://github.com/FabioJLimaJ)
