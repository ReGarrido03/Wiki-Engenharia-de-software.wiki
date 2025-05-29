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


![image](https://github.com/user-attachments/assets/00565eaa-1ad3-472b-8957-7285a473baf0)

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

![image](https://github.com/user-attachments/assets/84af2b8b-3d26-4d2f-a96f-4e0d9e1d0839)


Acompanha resultados dos mentorados:

![image](https://github.com/user-attachments/assets/b0772d5b-6b95-4d42-8290-2db15e924723)

Avalia Objetivos do mentorado:

![image](https://github.com/user-attachments/assets/fb863715-4fbe-4565-a36c-44d0b8d9ff97)


Criar Treino:

![image](https://github.com/user-attachments/assets/e30ed4f3-d86a-4690-96d3-a91ffe8ce26f)

Relatar Dor:

![image](https://github.com/user-attachments/assets/4892b7ed-bddb-4604-98f7-ffeb8e02bef2)

Afilia-se ao mentor:

![image](https://github.com/user-attachments/assets/c661301d-eb0d-4b20-85b2-6fa62f2e0676)

Afilia-se a plataforma (mentorado):

![image](https://github.com/user-attachments/assets/d7cb4d4c-6625-4508-b1a7-d27890deb981)


Executa Treino:

![image](https://github.com/user-attachments/assets/e07384c8-26cb-40c1-8b2b-1e85587908b3)

Afilia-se a plataforma (mentor):
![image](https://github.com/user-attachments/assets/7e4e4afa-a6dc-4fea-9ed6-a32a8dcd9531)

Diagrama de Classes de Projeto:

![image](https://github.com/user-attachments/assets/26094c81-44f5-40eb-a8ff-0302f3f399e9)

---

## 5. Modelos de Componentes
Diagrama de componentes:

![image](https://github.com/user-attachments/assets/11b4ba12-d50d-4501-b5dc-90b2d9d66ab2)


#Especificação de Táticas e Padrões de Projeto e Arquitetura

1. Arquitetura escolhida

Estilo Arquitetural: Modelo MVC (Model-View-Controller)

Justificativa:

Separação de responsabilidades entre:
- Model: classes responsáveis pela lógica de negócio, como Treino e Sessao.
- View: interfaces que interagem com os usuários, como TelaCriarTreino.
- Controller: intermediários que orquestram o fluxo, como TreinoController.

Benefícios:
Facilidade de manutenção, escalabilidade, testabilidade e clareza estrutural.

2. Padrões de Projeto Utilizados

Padrão: Singleton
Aplicação: Sessao gerencia autenticação de forma centralizada.
Benefício: Garante consistência e evita múltiplas instâncias.

Padrão: Factory Method
Aplicação: criarNovoTreino() para criar objetos Treino.
Benefício: Encapsula a lógica de criação e facilita a expansão.

Padrão: Command
Aplicação: Operações como AdicionarExercicio e ConcluirCriacao.
Benefício: Desacopla a solicitação da execução e permite extensões (como Undo).

Padrão: Observer
Aplicação: Notificação automática entre Mentorado e Mentor.
Benefício: Mantém o mentor informado sobre atividades do mentorado.

Padrão: Template Method
Aplicação: Processo padronizado de criação de treinos.
Benefício: Garante um fluxo consistente e permite variações controladas.

Padrão: Dependency Injection
Aplicação: Controllers recebem dependências via injeção.
Benefício: Facilita manutenção e testes unitários.

3. Táticas Arquiteturais Adotadas

Tática: Disponibilidade
Objetivo: Garantir funcionamento consistente.
Aplicação: Sessao como Singleton; validação de sessões.

Tática: Escalabilidade
Objetivo: Permitir crescimento do sistema.
Aplicação: Separação clara entre módulos; uso de Observer.

Tática: Segurança
Objetivo: Garantir proteção de dados e acesso.
Aplicação: Validação de sessão (validarSessao()), autenticação, autorização e logs.

Tática: Manutenibilidade
Objetivo: Facilitar evoluções futuras.
Aplicação: Uso de padrões (Factory, DI), e separação MVC.

Tática: Desempenho
Objetivo: Minimizar tempos de resposta.
Aplicação: Consultas otimizadas e possível uso de cache.




---

## 6. Arquitetura em Camadas
Diagrama de pacotes:

![image](https://github.com/user-attachments/assets/58c1bfb2-b70e-40bc-adff-dc40aaf43731)

---

## 7.Plano de Teste
![image](https://github.com/user-attachments/assets/87eb8834-392f-4798-84b1-409c3f0a189b)


![image](https://github.com/user-attachments/assets/20d71641-9e05-41cc-9a56-e46a67e1c969)
![image](https://github.com/user-attachments/assets/54353795-1b1a-4edc-9dd0-c48d0609e84b)
![image](https://github.com/user-attachments/assets/22a3c34f-d55f-4eb3-bd98-5a830929a350)


![image](https://github.com/user-attachments/assets/bfa9485c-9aab-4b73-aeed-c41009f472b4)


