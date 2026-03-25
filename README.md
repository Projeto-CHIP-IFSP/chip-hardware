# 🤖 Projeto CHIP | Hardware & Embedded

> Repositório oficial do Robô Físico e infraestrutura embarcada do ecossistema CHIP. Desenvolvido para o 3º semestre de Ciência da Computação (IFSP).

## 📖 Sobre o Projeto CHIP
O CHIP é um ecossistema de assistência ao estudo focado em produtividade e bem-estar digital. O diferencial do projeto é a hibridez e **Sustentabilidade (Green IT)**: o núcleo de processamento do robô utiliza TV Boxes Android reutilizadas, convertidas em mini-computadores Linux.

## 🎯 O que este repositório faz?
Este repositório armazena os códigos de infraestrutura física e embarcada.
**Responsabilidades da Squad:**
* Configuração do Linux (Armbian) na TV Box.
* Código em C++ para o Arduino (controle dos servomotores da cabeça).
* Scripts de Comunicação Serial (Python <-> Arduino).
* Arquivos CAD/Modelagem 3D do busto do robô.

## 👥 A Equipe (Squad 2 - Hardware)
* Gabriel Jose 
* Rafaella Ribeiro 
* Seren Iketani 
* Yasmin Sampieri 

## 🛠️ Stack Tecnológica
* **Linguagem:** C/C++ (Arduino), Shell/Bash (Linux), Python (Serial) 
* **Hardware:** Arduino Uno/Nano, TV Box (Armbian), Servomotores, Display LCD

## 🚦 Padrões de Desenvolvimento (Git & Jira)
Para manter nosso código limpo e integrado com o Jira, siga estas regras:

1. **Nunca faça commits direto na `main`.** Todo código deve vir de um Pull Request.
2. **Nomenclatura de Branches:** Use o código da tarefa do Jira + um breve descritivo.
   * *Exemplo:* `feat/SCRUM-22-controle-servos` ou `fix/SCRUM-9-falha-comunicacao-serial`
3. **Nomenclatura de Commits:** Use *Conventional Commits*.
   * `feat: adiciona mapeamento de pinos`
   * `fix: corrige delay do motor`
   * `docs: adiciona esquema elétrico no README`
