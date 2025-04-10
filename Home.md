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

Aumentar a paixão das pessoas por atividade física e facilitar o controle dos mentores sobre o treino e evolução de seus mentorados.
### 1.1 Necessidade de Negócio

Entidades: mentorado e mentor

Problema do mentorado: Desmotivam rapidamente 

Problema do mentor: têm pouco controle sobre a execução dos treinos.

Causa: Falta de acompanhamento em tempo real, ausência de um sistema de engajamento e dificuldade em verificar a duração real dos treinos.

Solução: Software para auxiliar no acompanhamento e organização dos treinos, com sistema de pontos e ranking para motivação, além de detecção da duração real dos treinos para evitar fraudes.

### 1.2 Visão Atual do Negócio

![Screenshot 2025-04-10 002516](https://github.com/user-attachments/assets/1ad374d5-f12e-40e5-a827-139ec34a920a)

---


## 2. Contexto de Negócio e Processos

Talvez para uma pessoa que nunca esteve em contato com atividade física, o primeiro contato com essa vida seja difícil. Tendo isso em vista, o software visa facilitar tanto a vida do mentor, quanto ajudar o mentorado a se motivar a levar a hábitos mais saudáveis e seguir fazendo atividades físicas, através da implementação da gamificação.

### 2.1 Modelo de Negócio Proposto

![Screenshot 2025-04-10 002752](https://github.com/user-attachments/assets/6f132bf4-5295-468e-8224-0be2fd8a6c91)

### 2.2 Diagrama de classe de domínio

![Classe UML](https://github.com/user-attachments/assets/f29f3309-60d2-4d2c-a7de-41e39a7a01f5)

![Screenshot 2025-04-10 002416](https://github.com/user-attachments/assets/4fc978a6-15b6-4c2d-b134-34aa945727eb)

## 3. Casos de Uso e Requisitos

### 3.1 Diagrama de Casos de Uso

![Diagrama de caso de uso](https://github.com/user-attachments/assets/d4207783-bc34-4a7f-adb1-918e797e22d0)



### 3.2 Especificação do Cenário de Caso de Uso (opcional)
![Screenshot 2025-04-10 003031](https://github.com/user-attachments/assets/9aa788b5-c88e-4cfb-b35d-8f7b17b9a51c)

![Screenshot 2025-04-10 003126](https://github.com/user-attachments/assets/09327f1d-787a-4b86-8df2-5da33818e407)

### 3.3 Diagrama de Estados

![Screenshot 2025-04-10 002632](https://github.com/user-attachments/assets/2aabb4fc-e9b2-49c6-a0da-1759aa368ef1)

![Screenshot 2025-04-10 002711](https://github.com/user-attachments/assets/5c77cb52-ad26-4895-ad56-6443cfb85b1a)

### 3.4 Protótipo
O protótipo considera que o usuário já esta logado no sistema.

Inicio:

![WhatsApp Image 2025-04-06 at 21 04 56](https://github.com/user-attachments/assets/b3318a8f-0516-432e-8602-1e6c7ea5d7a2)

Tela onde o mentorado escolhe o mentor:

![WhatsApp Image 2025-04-07 at 11 53 34](https://github.com/user-attachments/assets/09f82f07-196a-4735-97f0-0bfdc6bdc5ea)

Tela onde o mentorado vê as especificações do mentor:

![WhatsApp Image 2025-04-07 at 11 58 07](https://github.com/user-attachments/assets/d0c7fbab-6939-44fe-9bee-19073c15e915)

Tela de escolhas do mentorado:

![WhatsApp Image 2025-04-06 at 21 05 35](https://github.com/user-attachments/assets/59cd57eb-8612-42c7-8ec5-766534846c62)

Tela de escolhas do mentor:

![WhatsApp Image 2025-04-07 at 12 08 44](https://github.com/user-attachments/assets/bce133b9-353a-4ebe-b4a3-ba8e1a682299)

Tela do mentor para criar treinos:

![WhatsApp Image 2025-04-07 at 12 10 16](https://github.com/user-attachments/assets/f4ef9160-f5f8-407f-8426-04ae3adf697f)

Tela do mentor para gerenciamento dos mentorados:

![WhatsApp Image 2025-04-07 at 12 27 28](https://github.com/user-attachments/assets/e239b308-685b-4745-a9a6-2389f8a8d5dc)

Tela do mentor para editar treinos:

![WhatsApp Image 2025-04-07 at 12 29 05](https://github.com/user-attachments/assets/68eeaf7c-1b02-459b-bec0-b909cec97fb6)

Tela do mentor quando o mentorado relata dor:

![WhatsApp Image 2025-04-07 at 12 18 22](https://github.com/user-attachments/assets/e7a67f6e-cf45-4015-b8f0-f21c6ca8de1c)

Ranking do mentor (Visão do mentor):

![WhatsApp Image 2025-04-07 at 12 12 44 (1)](https://github.com/user-attachments/assets/af8fab4e-f385-49bd-9c63-de743f5d1ada)

Treino do mentorado:

![WhatsApp Image 2025-04-06 at 21 07 06](https://github.com/user-attachments/assets/a0dcc0b3-f3ec-41ff-8cee-28652e345883)

Exercício atual:

![WhatsApp Image 2025-04-06 at 21 08 07](https://github.com/user-attachments/assets/31f8a674-e499-43b7-ae2a-bb02c1f89542)

Fim do treino:

![WhatsApp Image 2025-04-06 at 21 08 45](https://github.com/user-attachments/assets/bca5bb4b-76ac-4cfb-91cd-2f24944029e9)

Fim do exercício:

![WhatsApp Image 2025-04-06 at 21 09 16](https://github.com/user-attachments/assets/869941cb-5868-41ae-9167-1b191199de77)

Ranking do mentor (Visão do mentorado):

![WhatsApp Image 2025-04-06 at 21 10 09](https://github.com/user-attachments/assets/36450ebf-0c92-466f-8fd8-b6b47d7f8e6b)

### 3.5 Requisitos Funcionais
![Screenshot 2025-04-10 003342](https://github.com/user-attachments/assets/73633723-ee70-4669-a791-a6400ef4535a)

### 3.6 Requisitos Não Funcionais
![Screenshot 2025-04-10 003417](https://github.com/user-attachments/assets/ffaf7417-f477-4fcb-8698-b104cd3a650c)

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

