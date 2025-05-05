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

![Diagrama de caso de uso](https://github.com/user-attachments/assets/1b535b26-19d1-4ac8-a4cc-00b65e747bdd)




### 3.2 Especificação do Cenário de Caso de Uso 

![image](https://github.com/user-attachments/assets/3b798b0a-ac12-4945-811d-136136e04a18)
![image](https://github.com/user-attachments/assets/d6642f9a-34c5-4c55-a8d8-bf6d017ed377)
![image](https://github.com/user-attachments/assets/2ca5b65e-acbe-4324-9142-3e2454616b79)
![image](https://github.com/user-attachments/assets/311ca709-780c-49f3-85b4-b59d0d71ba45)
![image](https://github.com/user-attachments/assets/775d2072-b84a-4b04-9ab0-a1de502be8b2)
![image](https://github.com/user-attachments/assets/abe0fd50-f7a8-4d1b-ad86-3e35f65b5b23)
![image](https://github.com/user-attachments/assets/41bb9d98-33a0-4f3d-90dc-5181e0cbe2a4)
![image](https://github.com/user-attachments/assets/fbfdc214-4e61-4346-a605-2ca4984fbbe6)
![image](https://github.com/user-attachments/assets/104ee44e-58e8-4371-b770-f6b202979548)
![image](https://github.com/user-attachments/assets/77fe612f-5111-4f62-af31-5447f251ee63)


### 3.3 Diagrama de Estados

![Screenshot 2025-04-10 002632](https://github.com/user-attachments/assets/2aabb4fc-e9b2-49c6-a0da-1759aa368ef1)

![Screenshot 2025-04-10 002711](https://github.com/user-attachments/assets/5c77cb52-ad26-4895-ad56-6443cfb85b1a)

### 3.4 Protótipo

(Mentor e Mentorado) Cadastro na plataforma:

![image](https://github.com/user-attachments/assets/c9b9ab0f-086a-4f3a-b56b-8b13182aec38)
![image](https://github.com/user-attachments/assets/d6480fed-cc30-4a2c-bb19-8c40f225ebd3)



(Mentor) Cria assinatura:

![image](https://github.com/user-attachments/assets/98334584-3567-41a6-8bdd-5e066543ba3c)
![image](https://github.com/user-attachments/assets/6e606f7e-4d7f-4642-b86b-d046a3705d7f)

(Mentorado) Faz assinatura: 

![image](https://github.com/user-attachments/assets/0a64fba6-fbd1-4a82-8ba6-787cf275932a)
![image](https://github.com/user-attachments/assets/85f543c8-8c2c-411b-af50-58b4cfeee0b7)
![image](https://github.com/user-attachments/assets/50f72696-c6b8-49f1-be00-6105c818229e)
![image](https://github.com/user-attachments/assets/32bc5005-1921-411c-9047-24106bc4f74b)


(Mentor) Criar treino & Atribuir treino:

![image](https://github.com/user-attachments/assets/a1ad75ca-be68-474a-bb15-5bb830bf928f)


(Mentorado) Inicia treino:

![image](https://github.com/user-attachments/assets/5eadc9a1-742d-40e4-a811-a3424880f659)

(Mentorado) Executa treino:

![image](https://github.com/user-attachments/assets/507519bb-e02f-4013-823e-13c69ba943d6)
![image](https://github.com/user-attachments/assets/782692dc-e485-4402-9127-d7db683352f8)

(Mentorado) Finaliza treino:

![image](https://github.com/user-attachments/assets/7744346a-5cc0-446d-8baf-042174ded67b)

(Mentorado) Relata dor:

![image](https://github.com/user-attachments/assets/e69f34c1-b215-4e69-8193-cee5a45b49cd)


(Mentorado) Acompanhar resultado:

![image](https://github.com/user-attachments/assets/00a931a3-0d20-45ca-8185-6bbb4e074680)

(Mentor) Acompanhar resultado:

![image](https://github.com/user-attachments/assets/c980a8bb-6b0a-4dde-8476-c96a66211988)




### 3.5 Requisitos Funcionais
![Screenshot 2025-04-23 143656](https://github.com/user-attachments/assets/407a082a-67bb-4e5e-8e12-50e39e095be8)

### 3.6 Requisitos Não Funcionais
![Screenshot 2025-04-23 145433](https://github.com/user-attachments/assets/6584e5a2-f194-4b21-8c35-ccf036d4cd25)

---

## 4. Modelos de Projeto
Diagrama de sequência: Criar treino

![Screenshot 2025-05-02 160137](https://github.com/user-attachments/assets/0a86267f-6c54-4b3f-8afd-a93b552c74fb)

Diagrama de sequência: Executar treino

![Screenshot 2025-05-02 165444](https://github.com/user-attachments/assets/59a7f591-347a-4a84-bcd4-ff33396eea24)

Diagrama de sequência: Acompanhar Resultados

![Screenshot 2025-05-02 165514](https://github.com/user-attachments/assets/231dd2a8-4b34-430f-beff-19904e3d75ad)

Diagrama de sequência: Relatar Dor

![Screenshot 2025-05-02 172629](https://github.com/user-attachments/assets/97bad1ec-7fd4-4584-8afa-7d34b7de29a1)
 



---

## 5. Modelos de Componentes
[Inserir diagrama de componentes e especificação da interface]

---

## 6. Arquitetura em Camadas
[Divisão em camadas lógicas e distribuição de componentes]

---

## 7. Modelo de Implantação
[Inserir diagrama de Deployment com tecnologias utilizadas]

