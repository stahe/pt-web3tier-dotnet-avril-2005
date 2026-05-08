# Criação de uma aplicação web de três camadas com Spring.NET e VB.NET

➡️ Curso relacionado:  
[Criação de uma aplicação web de três camadas com Spring.NET e VB.NET](https://stahe.github.io/pt-web3tier-dotnet-avril-2005/)

---

## Introdução

Este documento explica como desenvolver uma **aplicação web de três camadas** utilizando **VB.NET**, **ASP.NET** e **Spring.NET**.

O objetivo é mostrar como estruturar uma aplicação, separando claramente:
- a interface do utilizador
- a lógica de negócio
- o acesso aos dados
O framework **Spring.NET** é utilizado para configurar e montar os componentes da aplicação utilizando o princípio **IoC (Inversão de Controlo)**.

Esta abordagem permite, em particular, modificar a implementação de uma camada sem afetar outras partes da aplicação. 

---

## Objetivos do tutorial

Os principais objetivos deste documento são:

- escrever uma **aplicação web de três camadas**:
  - interface do utilizador
  - camada de negócios
  - camada de acesso aos dados
- configurar a aplicação com **Spring IoC**
- gerar **várias versões da aplicação** alterando a implementação de uma ou mais camadas para ilustrar a flexibilidade da arquitetura. 

---

## Ferramentas utilizadas

O tutorial baseia-se nas seguintes ferramentas:

- **Visual Studio .NET** — ambiente de desenvolvimento
- **Cassini** — servidor web para executar a aplicação
- **NUnit** — framework de testes unitários
- **Spring.NET** — configuração e integração das diferentes camadas da aplicação web

---

## Nível do documento

Este documento destina-se a um público de **nível intermédio a avançado**. Para o compreender, é necessário dominar previamente vários conceitos relacionados com o .NET e o desenvolvimento web. 

---

## Pré-requisitos recomendados

Para acompanhar este tutorial de forma eficaz, recomenda-se estar familiarizado com:

- a **linguagem VB.NET**
- **o desenvolvimento web com ASP.NET**
- o princípio de **IoC (inversão de controlo)**
- os fundamentos do framework **Spring.NET** 

---

## Recursos recomendados

Os seguintes recursos podem ser úteis para adquirir os pré-requisitos:

- *Introdução ao VB.NET através de exemplos*
- *Desenvolvimento web com ASP.NET 1.1*
- *Spring IoC para .NET*
- Documentação oficial do **Spring.NET**

---

## Contexto e abordagem didática

Este tutorial inspira-se num documento semelhante criado no ecossistema Java:

**Arquiteturas de três camadas e arquiteturas MVC com Struts, Spring e Java**

O objetivo é demonstrar que:

- **as arquiteturas Java (J2EE)** e **.NET** baseiam-se em princípios muito semelhantes;
- as competências adquiridas num ambiente podem **ser reutilizadas no outro**.  

---

## Arquitetura apresentada

A aplicação desenvolvida segue uma arquitetura **MVC de três camadas**:

Serge Tahé, abril de 2005