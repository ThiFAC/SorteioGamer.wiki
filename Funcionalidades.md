# Funcionalidades

## 1. Cadastrar jogo

O usuário informa nome, gênero, nota de 1 a 5 estrelas e escolhe uma capa na galeria.

- **Entrada:** nome (mínimo 2 caracteres), gênero (lista fixa), nota (toque nas estrelas), capa (opcional)
- **Validação:** nome curto exibe "Informe o nome do jogo (mínimo 2 caracteres)"; gênero vazio exibe "Selecione um gênero"
- **Resultado:** registro gravado no Room e mensagem de sucesso na tela inicial

## 2. Sortear um jogo

Escolhe aleatoriamente um jogo entre **todos** os cadastrados.

- **Entrada:** toque no botão "Sortear jogo"
- **Regra:** `list.random()` sobre o acervo completo
- **Efeito colateral:** atualiza `lastPlayedAt` e incrementa `timesPlayed`
- **Resultado:** diálogo com capa, nome, gênero e estrelas do jogo sorteado
- **Exceção:** acervo vazio exibe "Cadastre pelo menos um jogo para sortear"

## 3. Consultar últimos jogos jogados

A tela inicial exibe uma seção com os **5 jogos sorteados mais recentemente**, do mais recente para o mais antigo.

## 4. Listar o acervo

Lista completa em `LazyColumn`, com os jogos já sorteados no topo (por data decrescente) e os nunca jogados em ordem alfabética.

## 5. Excluir jogo

Toque no ícone de lixeira do cartão, com diálogo de confirmação antes de remover.

## Gêneros disponíveis

Ação, Aventura, RPG, Estratégia, Esporte, Corrida, Puzzle, Terror, Simulação, Família, Outro.

## Fora do escopo desta versão

Edição de jogos já cadastrados, filtros no sorteio, múltiplas listas, backup e compartilhamento do resultado.