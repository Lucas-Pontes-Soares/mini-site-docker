# Projeto: Jornal Docker

**Autor:** Lucas Pontes Soares 2° ADS AMS

## Sobre o Projeto

Este projeto é um site de três páginas com o tema de um jornal, que foi criado para explicar os conceitos fundamentais do **Docker** e da contêinerização. As seções abordam desde a introdução à tecnologia, passando pela criação de imagens com **Dockerfile**, até os principais comandos para o dia a dia. A estética de jornal é construída puramente com HTML e CSS, sem a necessidade de frameworks.

## Estrutura do Projeto

A estrutura de pastas e arquivos foi pensada para um fluxo de desenvolvimento moderno, incluindo contêinerização e automação.

```text
.
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── images/
│   └── docker-logo.png
├── pages/
│   ├── section-about-docker.html
│   ├── section-commands.html
│   └── section-dockerfile.html
├── reports/
│   └── actions-report.html
├── styles/
│   └── style.css
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── Dockerfile
└── README.md
```


* **`.github/`**: Contém os arquivos de configuração para a **Integração Contínua** (CI) via GitHub Actions.

* **`images/`**: Diretório para armazenar as imagens estáticas utilizadas no site.

* **`pages/`**: Diretório que contém as páginas para as seções do conteúdo.

* **`reports/`**: Diretório que contém o relatorio-actions.html.

* **`styles/`**: Diretório para o arquivo CSS.

* **`nginx/`**: Contém a configuração do servidor web Nginx para servir a aplicação dentro de um contêiner.

* **`docker-compose.yml`**: Define os serviços da aplicação (como o servidor web) para serem orquestrados facilmente.

* **`Dockerfile`**: As instruções para construir a imagem Docker do projeto.

* **`README.md`**: O arquivo de documentação do projeto.

## Como Executar o Projeto

Este projeto foi configurado para ser executado com Docker.

### Com Docker Compose (Recomendado para desenvolvimento)

Use este comando para construir a imagem e iniciar o contêiner em segundo plano.

docker compose up -d

A aplicação estará acessível em `http://localhost:9000`.

### Construir Dockers (Recomandado para build)

Se preferir, você pode construir e rodar a imagem manualmente.

1.  **Construir a Imagem:**

docker build -t mini-site-docker .

2.  **Rodar o Contêiner:**

docker run -d -p 9000:80 --name mini-site-docker mini-site-docker

Acesse a aplicação em `http://localhost:9000`.

## Integração Contínua

Este projeto utiliza **GitHub Actions** para automação. O arquivo `docker-build.yml` no diretório `.github/workflows/` define um fluxo de trabalho que pode ser executado automaticamente a cada push ou pull request, garantindo que o projeto seja construído e testado de forma consistente.