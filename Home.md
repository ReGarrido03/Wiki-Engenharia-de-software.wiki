# Especificação do Projeto

## GYMPOINTS

### <ENGENHARIA DE SOFTWARE>
### <5P>
### <RENAN GARRIDO // RODRIGO ROVERATTI GUERRERO>

**São Paulo**  
<05/2025>

---

## Sumário

1. [Contexto de Negócio e Processos](#contexto-de-negócio-e-processos)  
   1.1 [Modelo de Negócio](#modelo-de-negócio)  
   1.2 [Diagrama de Classes de Domínio](#diagrama-de-classes-de-domínio)  
2. [Casos de Uso e Requisitos](#casos-de-uso-e-requisitos)  
   2.1 [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)  
   2.2 [Especificação do Cenário de Caso de Uso](#especificação-do-cenário-de-caso-de-uso-opcional)  
   2.3 [Diagrama de Estados](#diagrama-de-estados)  
   2.4 [Protótipo](#protótipo)  
   2.5 [Requisitos Funcionais](#requisitos-funcionais)  
   2.6 [Requisitos Não Funcionais](#requisitos-não-funcionais)  
3. [Modelos de Projeto](#modelos-de-projeto)  
4. [Modelos de Componentes](#modelos-de-componentes)  
5. [Modelo de Implantação](#modelo-de-implantação)  

---

## 1. Objetivo

Aumentar a paixão das pessoas por atividade física e facilitar o controle dos personal trainers sobre o treino e evolução de seus alunos.

### 1.1 Necessidade de Negócio

Entidades: Aluno e Personal trainer

Problema do Aluno: Desmotivam rapidamente 

Problema do Personal trainer: têm pouco controle sobre a execução dos treinos.

Causa: Falta de acompanhamento em tempo real, ausência de um sistema de engajamento e dificuldade em verificar a duração real dos treinos.

Solução: Software para auxiliar no acompanhamento e organização dos treinos, com sistema de pontos e ranking para motivação, além de detecção da duração real dos treinos para evitar fraudes.

### 1.2 Visão Atual do Negócio

![Screenshot 2025-04-06 210903](https://github.com/user-attachments/assets/0dca7043-d14a-454e-92b5-6f714041d3ee)

---


## 2. Contexto de Negócio e Processos

Talvez para uma pessoa que nunca esteve em contato com atividade física, o primeiro contato com essa vida seja difícil. Tendo isso em vista, o software visa facilitar tanto a vida do personal trainer, quanto ajudar o aluno a se motivar a levar a hábitos mais saudáveis e seguir fazendo atividades físicas, através da implementação da gamificação.

### 2.1 Modelo de Negócio Proposto

![Screenshot 2025-04-06 233814](https://github.com/user-attachments/assets/691aa99f-ab5e-40e5-a474-a5e4bfcbfa65)

### 2.2 Diagrama de classe de domínio

![Classe UML](https://github.com/user-attachments/assets/10fa17de-d8ff-4cec-8136-dfc56cfdb87f)


![Captura de tela 2025-04-08 210921](https://github.com/user-attachments/assets/e46ce962-4c1c-40c5-beb2-919dc12c0803)

## 3. Casos de Uso e Requisitos

### 3.1 Diagrama de Casos de Uso

![Diagrama de caso de uso](https://github.com/user-attachments/assets/d4207783-bc34-4a7f-adb1-918e797e22d0)



### 3.2 Especificação do Cenário de Caso de Uso (opcional)
![Screenshot 2025-04-06 215049](https://github.com/user-attachments/assets/e0579ce1-6beb-4093-9546-d25ce5a772f3)

![Screenshot 2025-04-06 215155](https://github.com/user-attachments/assets/4d921315-1ffe-45f1-8a82-37369eec11fd)

### 3.3 Diagrama de Estados
![Screenshot 2025-04-06 235938](https://github.com/user-attachments/assets/7802d7d1-2b8b-4542-8d6f-5154254571e5)

![Screenshot 2025-04-06 235946](https://github.com/user-attachments/assets/00cb14d8-0eed-4c04-98f3-bb74a41da71f)

### 3.4 Protótipo
O protótipo considera que o usuário já esta logado no sistema.

Inicio:

![WhatsApp Image 2025-04-06 at 21 04 56](https://github.com/user-attachments/assets/b3318a8f-0516-432e-8602-1e6c7ea5d7a2)

Tela onde o aluno escolhe o personal:

![WhatsApp Image 2025-04-07 at 11 53 34](https://github.com/user-attachments/assets/09f82f07-196a-4735-97f0-0bfdc6bdc5ea)

Tela onde o aluno vê as especificações do personal:

![WhatsApp Image 2025-04-07 at 11 58 07](https://github.com/user-attachments/assets/d0c7fbab-6939-44fe-9bee-19073c15e915)

Tela de escolhas do aluno:

![WhatsApp Image 2025-04-06 at 21 05 35](https://github.com/user-attachments/assets/59cd57eb-8612-42c7-8ec5-766534846c62)

Tela de escolhas do personal:

![WhatsApp Image 2025-04-07 at 12 08 44](https://github.com/user-attachments/assets/bce133b9-353a-4ebe-b4a3-ba8e1a682299)

Tela do personal para criar treinos:

![WhatsApp Image 2025-04-07 at 12 10 16](https://github.com/user-attachments/assets/f4ef9160-f5f8-407f-8426-04ae3adf697f)

Tela do personal para gerenciamento dos alunos:

![WhatsApp Image 2025-04-07 at 12 27 28](https://github.com/user-attachments/assets/e239b308-685b-4745-a9a6-2389f8a8d5dc)

Tela do personal para editar treinos:

![WhatsApp Image 2025-04-07 at 12 29 05](https://github.com/user-attachments/assets/68eeaf7c-1b02-459b-bec0-b909cec97fb6)

Tela do personal quando o aluno relata dor:

![WhatsApp Image 2025-04-07 at 12 18 22](https://github.com/user-attachments/assets/e7a67f6e-cf45-4015-b8f0-f21c6ca8de1c)

Ranking do personal (Visão do personal):

![WhatsApp Image 2025-04-07 at 12 12 44 (1)](https://github.com/user-attachments/assets/af8fab4e-f385-49bd-9c63-de743f5d1ada)

Treino do aluno:

![WhatsApp Image 2025-04-06 at 21 07 06](https://github.com/user-attachments/assets/a0dcc0b3-f3ec-41ff-8cee-28652e345883)

Exercício atual:

![WhatsApp Image 2025-04-06 at 21 08 07](https://github.com/user-attachments/assets/31f8a674-e499-43b7-ae2a-bb02c1f89542)

Fim do treino:

![WhatsApp Image 2025-04-06 at 21 08 45](https://github.com/user-attachments/assets/bca5bb4b-76ac-4cfb-91cd-2f24944029e9)

Fim do exercício:

![WhatsApp Image 2025-04-06 at 21 09 16](https://github.com/user-attachments/assets/869941cb-5868-41ae-9167-1b191199de77)

Ranking do personal (Visão do aluno):

![WhatsApp Image 2025-04-06 at 21 10 09](https://github.com/user-attachments/assets/36450ebf-0c92-466f-8fd8-b6b47d7f8e6b)

### 3.5 Requisitos Funcionais
![Screenshot 2025-04-06 220240](https://github.com/user-attachments/assets/2e25e36f-b66c-42f1-80f0-8aeb825a9731)

### 3.6 Requisitos Não Funcionais
![Screenshot 2025-04-06 220942](https://github.com/user-attachments/assets/9102942a-b38d-4861-b804-57005a8b217b)

---

## 4. Modelos de Projeto
[Inserir diagramas de sequência aplicando padrões GRASP]

---

## 5. Modelos de Componentes
[Inserir diagrama de componentes e especificação da interface]

---

## 6. Arquitetura em Camadas
[Divisão em camadas lógicas e distribuição de componentes]

---

## 7. Modelo de Implantação
[Inserir diagrama de Deployment com tecnologias utilizadas]

