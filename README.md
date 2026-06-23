# 📋 Relatório de Logs com C e Python

## Sobre o projeto

Este projeto demonstra a integração entre as linguagens C e Python para simular a geração e o processamento de registros de acesso de usuários em uma plataforma fictícia.

A primeira etapa é realizada em C, responsável por gerar automaticamente um arquivo de log contendo informações de usuários previamente definidos. Sempre que o programa é executado, um novo arquivo é criado com a data e o horário atuais registrados para cada evento, simulando um ambiente de monitoramento em tempo real.

Na segunda etapa, um script em Python realiza a leitura desse arquivo, interpreta os registros gerados e apresenta as informações de forma organizada, permitindo uma visualização mais clara dos logs produzidos.

Essa abordagem demonstra como diferentes linguagens podem trabalhar em conjunto, utilizando C para a geração de dados e Python para seu processamento e exibição.

---

## Tecnologias utilizadas

- C
- Python 3

---

## Funcionamento

### 1. Geração dos logs (C)

O programa em C cria automaticamente um arquivo de log.

Cada registro contém:

- Nome do usuário;
- Data do acesso;
- Horário do acesso.

Os nomes dos usuários são pré-definidos no código, enquanto a data e o horário são obtidos automaticamente no momento da execução.

---

### 2. Leitura dos logs (Python)

Após a geração do arquivo, o script em Python realiza sua leitura, processa os registros encontrados e exibe as informações de forma organizada no terminal.

---

## Objetivo

O objetivo deste projeto é demonstrar a integração entre C e Python em um cenário simples de geração e processamento de logs, simulando o funcionamento de um sistema de monitoramento de acessos.
