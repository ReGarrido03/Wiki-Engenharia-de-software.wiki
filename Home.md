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

![image](https://github.com/user-attachments/assets/9e0ca47d-f953-4a63-8654-645d042a9b7b)


## 3. Casos de Uso e Requisitos

### 3.1 Diagrama de Casos de Uso

![Screenshot 2025-05-23 164332](https://github.com/user-attachments/assets/1d3541e1-a7a3-49c0-bf86-99a797566328)


### 3.2 Especificação do Cenário de Caso de Uso 
![Screenshot 2025-05-05 212442](https://github.com/user-attachments/assets/2e7b7fc5-fcef-4d56-a1e4-917116fa3020)
![Screenshot 2025-05-05 212547](https://github.com/user-attachments/assets/8122d3fe-7347-470e-a533-1d262d7345e7)
![Screenshot 2025-05-05 212612](https://github.com/user-attachments/assets/f81022fa-7c95-4c4d-992e-0db828123fbe)
![Screenshot 2025-05-05 212644](https://github.com/user-attachments/assets/f07b7d77-57d9-4278-9f8e-0e3dd082b15f)
![image](https://github.com/user-attachments/assets/e7b6887e-658f-4073-a2c3-b0c60fe0b668)
![image](https://github.com/user-attachments/assets/278ca12d-500c-4d01-98ef-43e89139d728)
![image](https://github.com/user-attachments/assets/031b1d73-c242-4f96-8de1-a7d61a22642d)
![image](https://github.com/user-attachments/assets/28803090-6fd1-4d02-af93-fbeddcb2c4fb)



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


(Mentor) Criar treino:

![image](https://github.com/user-attachments/assets/a1ad75ca-be68-474a-bb15-5bb830bf928f)


(Mentorado) Inicia exercício:

![image](https://github.com/user-attachments/assets/5eadc9a1-742d-40e4-a811-a3424880f659)

(Mentorado) Executa treino:

![image](https://github.com/user-attachments/assets/507519bb-e02f-4013-823e-13c69ba943d6)
![image](https://github.com/user-attachments/assets/782692dc-e485-4402-9127-d7db683352f8)
![image](https://github.com/user-attachments/assets/7744346a-5cc0-446d-8baf-042174ded67b)

(Mentorado) Relata dor:

![image](https://github.com/user-attachments/assets/e69f34c1-b215-4e69-8193-cee5a45b49cd)
![WhatsApp Image 2025-04-06 at 21 47 41_5af4e0dc](https://github.com/user-attachments/assets/b4dbfad8-1f4d-4c96-8fb6-86fddba63de1)
![WhatsApp Image 2025-04-06 at 21 48 11_dc20a243](https://github.com/user-attachments/assets/d8488e89-7665-4c62-87f7-4b576e8d0751)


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
Diagramas de sequência:

Acompanhar Resultados:
![Screenshot 2025-05-23 164534](https://github.com/user-attachments/assets/57a04507-0f56-4a8d-9c4f-c9886de6ff7d)

Acompanha resultados dos mentorados:
![Screenshot 2025-05-23 164632](https://github.com/user-attachments/assets/d5452e9a-1744-4a62-b618-8a5be315378f)

Avalia Objetivos do mentorado:
![Screenshot 2025-05-23 164704](https://github.com/user-attachments/assets/37b2475c-41e0-4130-95f9-2aca636f07f4)

Criar Treino:
![Screenshot 2025-05-23 164747](https://github.com/user-attachments/assets/01d33a71-c625-4fd7-a26d-8ac169be95eb)

Relatar Dor:
![Screenshot 2025-05-23 164821](https://github.com/user-attachments/assets/8937724a-b696-49cf-9c25-f781f3d31579)

Afilia-se ao mentor:
![Screenshot 2025-05-23 164902](https://github.com/user-attachments/assets/1eed979b-fa1b-4f69-9cfe-af9dbb686c72)

Afilia-se a plataforma (mentorado):
![Screenshot 2025-05-23 164931](https://github.com/user-attachments/assets/ef92690a-3fec-462c-a295-1d09da09485e)

Executa Treino:
![Screenshot 2025-05-23 164959](https://github.com/user-attachments/assets/60465d8f-79f8-41c4-ac73-c8423a4f0354)

Afilia-se a plataforma (mentor):
![Screenshot 2025-05-23 165316](https://github.com/user-attachments/assets/33c418b1-b7c7-408b-a862-22d5d7599917)

Diagrama de Classes de Projeto:

![image](https://github.com/user-attachments/assets/e7f7e5a7-20e0-4bad-92cf-c39ce4ec4037)

---

## 5. Modelos de Componentes
Diagrama de componentes:

![image](https://github.com/user-attachments/assets/11b4ba12-d50d-4501-b5dc-90b2d9d66ab2)


Especificação de Táticas e Padrões de Projeto e Arquitetura

1. Padrões Arquiteturais

Arquitetura em Camadas (Layered Architecture)
A aplicação será estruturada com a arquitetura em camadas, promovendo separação de responsabilidades e maior coesão interna. As principais camadas são:
- Camada de Apresentação: Interface gráfica para alunos e mentores.
- Camada de Aplicação: Contém as regras de negócio relacionadas a treinos, ranking e notificações.
- Camada de Persistência: Intermedia o acesso ao banco de dados.
- Camada de Banco de Dados: Responsável pelo armazenamento persistente de informações como treinos, usuários, pontuação e registros de dor.

2. Padrões de Projeto

MVC (Model-View-Controller)
Utilizado na construção do frontend, separando os dados (Model), a visualização (View) e a lógica de controle (Controller), facilitando a manutenção e evolução da interface do usuário.

Observer
Adotado para o mecanismo de notificações de dor. Quando o aluno reporta dor, os mentores inscritos são automaticamente notificados, permitindo comunicação assíncrona e desacoplada.

Strategy
Aplicado na lógica de pontuação do ranking, permitindo a escolha e modificação dinâmica de estratégias de cálculo de pontuação (ex.: pontuação por frequência diária, bônus por sequência de treinos etc.).

Singleton
Utilizado para componentes que devem ter apenas uma instância ao longo do sistema, como o serviço de envio de notificações ou o serviço de autenticação.

Repository
Abstrai a camada de persistência de dados, fornecendo uma interface coesa para o acesso aos dados do sistema e facilitando a substituição ou simulação do banco de dados em testes.

3. Táticas de Qualidade

Usabilidade
- Interfaces diretas, com navegação intuitiva e feedback visual consistente.
- Exibição clara do progresso do usuário e seu posicionamento no ranking.

Escalabilidade
- Backend modularizado e preparado para escalabilidade horizontal.
- Comunicação entre cliente e servidor via APIs RESTful ou GraphQL.

Desempenho
- Uso de cache em dados de ranking e histórico de treinos.
- Consultas otimizadas e indexação em banco de dados.

Segurança
- Autenticação com tokens JWT e controle de acesso por perfil.
- Criptografia de dados sensíveis e validação de entrada para evitar ataques (ex.: injection).

Manutenibilidade
- Código modular, bem documentado e com versionamento.
- Adoção de testes automatizados e princípios SOLID para facilitar refatorações.


---

## 6. Arquitetura em Camadas
Diagrama de pacotes:

![image](https://github.com/user-attachments/assets/58c1bfb2-b70e-40bc-adff-dc40aaf43731)

---

## 7. Modelo de Implantação
[Inserir diagrama de Deployment com tecnologias utilizadas]

