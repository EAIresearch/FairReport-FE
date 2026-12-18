# FairReport – Front-end

Aplicação web desenvolvida como parte do projeto **FairReport**, cujo objetivo é auxiliar na avaliação do desempenho preditivo e da justiça algorítmica de modelos de Inteligência Artificial.

O sistema permite inserir informações sobre um modelo, importar arquivos CSV com dados de teste e atributos protegidos, selecionar métricas de avaliação e visualizar um relatório com os resultados obtidos.

## 1. Objetivo do projeto

O FairReport busca facilitar a análise de modelos de aprendizado de máquina, permitindo avaliar tanto seu desempenho preditivo quanto possíveis disparidades nos resultados entre diferentes grupos de pessoas.

A aplicação apresenta métricas organizadas em duas categorias:

**Métricas de desempenho preditivo:**

- Acurácia (Accuracy);
- Micro F1;
- Macro F1.

**Métricas de justiça algorítmica:**

- Demographic Parity Difference (DPD);
- Equalized Odds Difference (EOD);
- Equal Opportunity Difference (EOPD).

## 2. Tecnologias utilizadas

O front-end foi desenvolvido utilizando as seguintes tecnologias:

| Tecnologia       | Finalidade                                             |
| ---------------- | ------------------------------------------------------ |
| Vue.js 3         | Desenvolvimento da interface e dos componentes.        |
| JavaScript       | Implementação das funcionalidades da aplicação.        |
| Vite             | Ferramenta de desenvolvimento e construção do projeto. |
| HTML5            | Estruturação das páginas.                              |
| CSS3             | Estilização e organização visual.                      |
| Firebase Hosting | Hospedagem da aplicação web.                           |

## 3. Estrutura do projeto

A estrutura pode ser organizada da seguinte maneira:

```text
FairReport-FE/
│
├── public/
│
├── src/
│   │
│   ├── components/
│   |   ├── RelatorioModal.vue
│   │
│   ├── componeservice/
│   |   ├── firebase.js
│   │
│   ├── views/
│   │   ├── Header.vue
│   │   ├── RelatorioView.vue
│   │
│   ├── App.vue
│   └── main.js
│
├── .env
├── .gitignore
├── firebase.json
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

## 4. Requisitos para execução

Antes de executar o projeto, é necessário ter instalado:

- Node.js;
- npm (gerenciador de pacotes do Node.js);
- Git;
- Um editor de código, como Visual Studio Code.

## 5. Instalação

Primeiramente, clone o repositório:

```bash
git clone https://github.com/EAIresearch/FairReport-FE.git
```

Entre na pasta do projeto:

```bash
cd FairReport-FE
```

Instale as dependências:

```bash
npm install
```

## 6. Configuração da API

O front-end utiliza uma API desenvolvida em Python com FastAPI para realizar os cálculos das métricas e retornar os resultados da avaliação.

Para configurar a comunicação, crie um arquivo `.env` na raiz do projeto:

```env
VITE_API_URL=https://fairreport-api.onrender.com
```

A variável `VITE_API_URL` define o endereço-base da API utilizada pela aplicação.

O front-end realiza a comunicação com o endpoint:

```text
POST /avaliar
```

A URL completa da requisição será:

```text
https://fairreport-api.onrender.com/avaliar
```

**Importante:** não utilize o endereço `/docs` como URL-base da API. Esse caminho corresponde à documentação interativa do FastAPI.

Para executar o projeto com uma API local, configure a variável de acordo com o endereço em que o backend estiver sendo executado.

## 7. Executando o projeto

Após instalar as dependências e configurar o arquivo `.env`, execute:

```bash
npm run dev
```

O Vite disponibilizará o endereço local da aplicação no terminal. Geralmente:

```text
http://localhost:5173
```

Acesse o endereço informado pelo terminal em seu navegador.

## 8. Funcionalidades da aplicação

O front-end disponibiliza as seguintes funcionalidades:

- Inserção do nome ou identificação do modelo avaliado;
- Inclusão de observações sobre a avaliação;
- Importação do arquivo CSV com os dados de teste;
- Importação do arquivo CSV com o atributo protegido;
- Seleção das métricas de desempenho preditivo;
- Seleção das métricas de justiça algorítmica;
- Envio dos dados para processamento pela API;
- Visualização do relatório de avaliação;
- Apresentação dos resultados das métricas selecionadas.

## 9. Geração da versão de produção

Para gerar os arquivos da versão de produção, execute:

```bash
npm run build
```

O Vite criará a pasta `dist/`, contendo os arquivos necessários para publicação da aplicação.

Para visualizar localmente a versão construída, utilize:

```bash
npm run preview
```

## 10. Publicação no Firebase Hosting

O projeto utiliza o Firebase Hosting para disponibilizar o front-end na internet.

Caso ainda não tenha instalado o Firebase CLI, execute:

```bash
npm install -g firebase-tools
```

Realize a autenticação:

```bash
firebase login
```

Entre na pasta do projeto e selecione o projeto Firebase:

```bash
firebase use
```

Após configurar o Firebase Hosting para utilizar a pasta `dist`, gere a versão de produção:

```bash
npm run build
```

Por fim, publique a aplicação:

```bash
firebase deploy
```

## 11. Integração com o back-end

O front-end trabalha em conjunto com o repositório do back-end do FairReport, desenvolvido com Python e FastAPI.

A API é responsável por receber os arquivos enviados, processar os dados e calcular as métricas de desempenho e justiça algorítmica.

Repositório do front-end:

https://github.com/EAIresearch/FairReport-FE

API:

https://fairreport-api.onrender.com

Documentação da API:

https://fairreport-api.onrender.com/docs

## 12. Considerações

O FairReport é um projeto acadêmico desenvolvido com a finalidade de auxiliar na análise de desempenho e justiça algorítmica em modelos de Inteligência Artificial.

Os resultados apresentados pelas métricas devem ser interpretados considerando as características dos dados, os grupos analisados e o contexto de aplicação do modelo. As métricas não representam, isoladamente, uma certificação de que determinado modelo seja justo ou livre de vieses.

---

**FairReport – Avaliação de desempenho e justiça algorítmica.**
