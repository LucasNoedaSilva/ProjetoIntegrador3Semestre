# 👋 Olá! Eu sou o Lucas

### 🎓 Curso: Sistemas para Internet
### 🏫 Centro Universitário Santo Amaro

**💻 Desenvolvimento Web | 🗄️ Banco de Dados | 🚀 Desenvolvimento de Software**

Sou estudante de **Sistemas para Internet**, apaixonado por tecnologia, programação e desenvolvimento de soluções que resolvem problemas reais.

Tenho interesse em desenvolvimento de aplicações web, arquitetura de software e gerenciamento de dados, buscando constantemente aprimorar minhas habilidades técnicas por meio de projetos práticos e experiências colaborativas.

Meu objetivo é transformar conhecimentos acadêmicos em soluções funcionais, desenvolvendo uma base sólida para atuar profissionalmente na área de tecnologia.

---

## 🚀 Projeto em destaque

### 🛍️ ALPHA — Loja Virtual

O **ALPHA** é um projeto desenvolvido como parte do **Projeto Integrador do 3º semestre**, durante minha formação em Sistemas para Internet no Centro Universitário Santo Amaro.

O projeto consiste no desenvolvimento de uma aplicação web de comércio eletrônico, com recursos para visualização de produtos, organização por categorias, gerenciamento de carrinho de compras e fluxo de finalização de pedidos.

A aplicação foi desenvolvida utilizando o framework Laravel, explorando conceitos de arquitetura MVC, integração com banco de dados, autenticação de usuários e desenvolvimento de interfaces dinâmicas.

### 🎯 Objetivo do projeto

Desenvolver uma plataforma de comércio eletrônico que permita aos usuários navegar pelo catálogo de produtos, selecionar itens, gerenciar suas compras e realizar o processo de finalização de pedidos.

---

## ⚙️ Funcionalidades

O projeto apresenta diferentes funcionalidades voltadas à experiência de compra e ao gerenciamento de informações.

### 🛒 Catálogo e produtos

- Exibição de produtos na página inicial;
- Listagem de produtos disponíveis;
- Visualização individual dos produtos;
- Exibição de informações e descrições;
- Organização de produtos por categorias;
- Filtragem de produtos por categoria;
- Exibição de imagens dos produtos.

### 👤 Usuários e autenticação

- Cadastro de usuários;
- Login e autenticação;
- Gerenciamento de sessão;
- Recuperação de senha;
- Atualização de informações do perfil;
- Gerenciamento de dados pessoais.

### 🛍️ Carrinho de compras

- Adição de produtos ao carrinho;
- Atualização da quantidade de produtos;
- Visualização dos itens selecionados;
- Cálculo do subtotal dos produtos;
- Cálculo do valor total da compra.

### 📦 Pedidos e endereços

- Cadastro de endereços de entrega;
- Seleção de endereço para finalização do pedido;
- Registro de pedidos;
- Histórico de compras no perfil do usuário;
- Exibição do status do pedido.

**Observação:** o projeto apresenta uma interface de seleção de métodos de pagamento, mas não foi identificada integração com um gateway de pagamento.

---

## 🛠️ Tecnologias e ferramentas

O desenvolvimento do ALPHA utiliza tecnologias voltadas à construção de aplicações web modernas.

| Tecnologia | Aplicação no projeto |
|---|---|
| 🐘 PHP 8.1+ | Linguagem utilizada no desenvolvimento back-end |
| 🚀 Laravel 10 | Framework principal da aplicação |
| 🎨 HTML5 | Estruturação das páginas web |
| 💅 CSS3 | Estilização e personalização das interfaces |
| 🅱️ Bootstrap 4.5.2 | Componentes e organização visual das páginas |
| 🌬️ Tailwind CSS | Framework de estilização configurado no projeto |
| ⚡ JavaScript | Funcionalidades e interações da interface |
| 🧩 Alpine.js | Biblioteca JavaScript presente nas dependências |
| 🗄️ MySQL | Banco de dados configurado como conexão padrão |
| 🔗 Eloquent ORM | Mapeamento e relacionamento entre modelos e banco de dados |
| 📦 Composer | Gerenciamento de dependências PHP |
| ⚙️ NPM | Gerenciamento de dependências JavaScript |
| ⚡ Vite | Compilação e gerenciamento dos recursos front-end |
| 🔧 Git e GitHub | Versionamento e compartilhamento do código |

---

## 🏗️ Arquitetura e organização

O ALPHA utiliza a arquitetura **MVC (Model-View-Controller)**, padrão adotado pelo Laravel para organizar as responsabilidades da aplicação.

A estrutura divide o sistema em três componentes principais:

| Componente | Responsabilidade |
|---|---|
| Model | Representação e manipulação dos dados |
| View | Apresentação das interfaces ao usuário |
| Controller | Gerenciamento das requisições e regras da aplicação |

Essa organização facilita a manutenção, a reutilização de código e a evolução das funcionalidades.

### 📂 Estrutura do projeto

```text
ProjetoIntegrador3Semestre/
│
├── README.md
│
└── alpha/
    │
    ├── app/
    │   ├── Http/
    │   │   ├── Controllers/
    │   │   │   ├── Auth/
    │   │   │   ├── CarrinhoController.php
    │   │   │   ├── CategoriaController.php
    │   │   │   ├── EnderecoController.php
    │   │   │   ├── HomeController.php
    │   │   │   ├── PedidoController.php
    │   │   │   └── ProdutoController.php
    │   │   │
    │   └── Models/
    │       ├── Carrinho.php
    │       ├── Categoria.php
    │       ├── Endereco.php
    │       ├── Pedido.php
    │       ├── Produto.php
    │       ├── ProdutoImagem.php
    │       └── User.php
    │
    ├── bootstrap/
    ├── config/
    ├── database/
    │   ├── migrations/
    │   ├── factories/
    │   └── seeders/
    │
    ├── public/
    │   └── images/
    │
    ├── resources/
    │   ├── css/
    │   ├── js/
    │   └── views/
    │
    ├── routes/
    │   ├── api.php
    │   ├── auth.php
    │   └── web.php
    │
    ├── storage/
    ├── tests/
    │
    ├── artisan
    ├── composer.json
    ├── package.json
    └── vite.config.js
```

---

## 🗄️ Banco de dados

A aplicação utiliza modelos do Eloquent ORM para representar as principais entidades do sistema.

Entre as entidades identificadas no código estão:

| Entidade | Finalidade |
|---|---|
| `USUARIO` | Armazenamento das informações dos usuários |
| `PRODUTO` | Cadastro e gerenciamento dos produtos |
| `PRODUTO_IMAGEM` | Armazenamento das imagens dos produtos |
| `CATEGORIA` | Organização dos produtos por categorias |
| `CARRINHO_ITEM` | Gerenciamento dos produtos adicionados ao carrinho |
| `ENDERECO` | Armazenamento dos endereços dos usuários |
| `PEDIDO` | Registro dos pedidos realizados |

O relacionamento entre essas entidades permite organizar as informações necessárias para o funcionamento da loja virtual.

---

## 🚀 Como executar o projeto

### 📋 Pré-requisitos

Antes de iniciar a aplicação, é necessário possuir:

- PHP 8.1 ou superior;
- Composer;
- MySQL;
- Node.js e NPM;
- Git.

### 1. Clone o repositório

```bash
git clone https://github.com/LucasNoedaSilva/ProjetoIntegrador3Semestre.git
```

### 2. Entre na pasta do projeto Laravel

```bash
cd ProjetoIntegrador3Semestre/alpha
```

### 3. Instale as dependências PHP

```bash
composer install
```

### 4. Configure o ambiente

Crie o arquivo `.env` a partir de um modelo de ambiente compatível com o projeto.

Configure as credenciais de acesso ao banco de dados:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=alpha
DB_USERNAME=root
DB_PASSWORD=sua_senha
```

### 5. Gere a chave da aplicação

```bash
php artisan key:generate
```

### 6. Instale as dependências front-end

```bash
npm install
```

### 7. Compile os recursos front-end

Para desenvolvimento:

```bash
npm run dev
```

Para gerar os arquivos de produção:

```bash
npm run build
```

### 8. Inicie o servidor Laravel

```bash
php artisan serve
```

### 9. Acesse a aplicação

```text
http://127.0.0.1:8000
```

**⚠️ Atenção ao banco de dados:** as migrations presentes no repositório ainda não definem todas as colunas e tabelas personalizadas utilizadas pelos Models. Portanto, é necessário preparar um esquema MySQL compatível com a aplicação ou ajustar as migrations antes de executar o sistema. A instalação das dependências, por si só, não garante que o banco esteja pronto para uso.

---

## 🎯 Objetivos acadêmicos

O desenvolvimento do ALPHA tem como principais objetivos:

- Aplicar conceitos de programação orientada a objetos;
- Desenvolver aplicações web utilizando frameworks;
- Compreender a arquitetura MVC;
- Trabalhar com integração entre aplicação e banco de dados;
- Utilizar ORM para manipulação de informações;
- Desenvolver funcionalidades de autenticação;
- Implementar operações de gerenciamento de dados;
- Trabalhar com organização e estruturação de projetos;
- Aprimorar habilidades de desenvolvimento colaborativo;
- Transformar conhecimentos acadêmicos em uma solução prática.

---

## 🧠 Conhecimentos aplicados

Durante o desenvolvimento do projeto, foram explorados conceitos importantes para a formação em Sistemas para Internet:

- Desenvolvimento back-end com PHP;
- Utilização do framework Laravel;
- Organização de aplicações utilizando MVC;
- Criação e utilização de Models e Controllers;
- Desenvolvimento de interfaces com Blade;
- Manipulação e relacionamento de dados com Eloquent ORM;
- Gerenciamento de rotas;
- Autenticação e gerenciamento de sessões;
- Integração entre front-end e back-end;
- Gerenciamento de dependências com Composer e NPM.

---

## 📈 Em constante evolução

O ALPHA representa mais uma etapa da minha evolução acadêmica e profissional na área de tecnologia.

Por meio deste projeto, tive a oportunidade de explorar conceitos mais avançados de desenvolvimento web, trabalhar com um framework profissional e compreender melhor a estrutura de uma aplicação de comércio eletrônico.

Meu objetivo é continuar aprimorando minhas habilidades, desenvolver soluções cada vez mais completas e transformar cada experiência acadêmica em conhecimento prático.

> **Aprender → Planejar → Desenvolver → Testar → Evoluir 🚀**

---

## 🤝 Vamos nos conectar?

<a href="https://www.linkedin.com/in/lucasnoedasilva/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;
<a href="https://github.com/LucasNoedaSilva" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

---

<div align="center">

<img src="https://komarev.com/ghpvc/?username=LucasNoeDaSilva&color=blueviolet&style=flat-square&label=Visualizações+do+perfil" alt="Visualizações do perfil"/>

### Obrigado pela visita! 🚀

**Sempre aprendendo, desenvolvendo e evoluindo.**

</div>