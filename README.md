# AWS-Study
A Study about Managing EC2/S3/EBS.

## Conceitos:

*   **EC2 (Elastic Compute Cloud):** É o **computador/servidor na nuvem**. Você escolhe o processador, memória (RAM) e o sistema operacional e ele processa as coisas.
*   **EBS (Elastic Block Store):** É o **HD/SSD externo** do EC2. Ele armazena o sistema operacional e os arquivos que o seu servidor precisa acessar muito rápido. É um armazenamento de bloco.
*   **S3 (Simple Storage Service):** É um **Google Drive/Dropbox infinito**. Armazena arquivos como imagens, PDFs, vídeos e backups através de uma URL. É um armazenamento de objetos.

## Analogia Prática:

*   O **EC2** é a CPU e a memória RAM.
*   O **EBS** é o SSD dentro desse computador.
*   O **S3** é um HD Externo gigante conectado via rede onde você joga fotos e backups.

## Pontos Fortes:

### EC2
*   **Escalabilidade:** Dá para aumentar a CPU e RAM da mesma instância rapidamente (Vertical) ou criar mais cópias dessa instância (Horizontal).
*   **Flexibilidade:** Controle total sobre o sistema operacional.

### EBS
*   **Baixa Latência:** Extremamente rápido porque fica acoplado ao EC2.
*   **Snapshots:** Facilidade para tirar "fotos" (backups públicos ou privados) do disco.

### S3
*   **Barato e Infinito:** Você só paga pelo que usar de espaço.
*   **Static Hosting:** Pode hospedar um site (Front-end em React, HTML/CSS estático) direto por ele sem precisar de um servidor EC2.

## Arquitetura:

1. Um usuário acessa seu site criado em React hospedado no **S3**.
2. O Front-end faz uma requisição para a sua API Node.js/Java que está rodando no **EC2**.
3. A API processa a informação e salva os dados estruturados em um Banco de Dados instalado no **EBS**.
4. Se o usuário fizer upload de uma foto de perfil, a API do **EC2** envia essa imagem direto para o **S3** e guarda apenas o link no banco.

