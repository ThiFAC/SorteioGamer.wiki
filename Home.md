# SorteioGamer

Aplicativo Android que guarda uma coleção pessoal de jogos e **sorteia qual jogar**.
Cada jogo tem nome, gênero, capa e nota de 1 a 5 estrelas. A tela inicial mostra os
últimos jogos jogados e o acervo completo.

> Projeto desenvolvido para a disciplina **Fundamentos do Desenvolvimento Mobile**
> (UNINTER), com Kotlin, Jetpack Compose e Room.

## Índice

| Página | Conteúdo |
|---|---|
| [Funcionalidades](Funcionalidades) | O que o aplicativo faz, com critérios de aceite |
| [Como Executar](Como-Executar) | Requisitos, clonagem e execução no Android Studio |
| [Guia de Uso](Guia-de-Uso) | Passo a passo das telas e do sorteio |
| [Arquitetura](Arquitetura) | Camadas, fluxo de dados e organização do código |
| [Modelo de Dados](Modelo-de-Dados) | Entidade Room, tabela e consultas |
| [Testes](Testes) | Cenários testados e resultados |
| [Solução de Problemas](Solucao-de-Problemas) | Erros comuns e correções |
| [Roadmap](Roadmap) | Limitações e melhorias futuras |

## Tecnologias

- **Linguagem:** Kotlin
- **Interface:** Jetpack Compose (Material 3)
- **Navegação:** Navigation Compose
- **Persistência:** Room (SQLite) com KSP
- **Estado:** ViewModel + StateFlow
- **Imagens:** Coil
- **Build:** Gradle Kotlin DSL, minSdk 24, compileSdk 35

## Estrutura em uma linha

`MainActivity` monta o `NavHost` → as telas Compose consomem estado do `GameViewModel` → o ViewModel acessa o `GameDao` → o Room grava em `sorteiogamer.db`.