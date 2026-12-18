# Guia de Uso

## Tela 1 — Meus jogos (início)

- **Barra superior:** título "Meus jogos"
- **Seção "Últimos jogos jogados":** até 5 cartões dos jogos sorteados recentemente
- **Seção "Todos os jogos":** acervo completo com capa, nome, gênero e estrelas
- **Botão "Novo jogo":** abre a tela de cadastro
- **Botão "Sortear jogo":** dispara o sorteio
- **Acervo vazio:** ilustração com a mensagem "Sua lista está vazia"

## Tela 2 — Novo jogo (cadastro)

1. Digite o **nome** do jogo
2. Selecione o **gênero** na lista suspensa
3. Toque nas **estrelas** para definir a nota (padrão 3)
4. Toque em **"Escolher capa"** para abrir o seletor de imagens do sistema
5. Confira a pré-visualização e toque em **Salvar**
6. Em caso de erro, a mensagem aparece abaixo do campo correspondente
7. **Cancelar** ou a seta de voltar retornam à lista sem gravar

## Fluxo de navegação

`Meus jogos` → (botão "Novo jogo") → `Novo jogo` → (Salvar/Cancelar) → `Meus jogos`

O sorteio não troca de tela: o resultado aparece em um `AlertDialog` sobre a lista.

## Roteiro de teste rápido

1. Abra o app → lista vazia com mensagem inicial
2. Cadastre um jogo com capa, gênero e nota
3. Tente salvar outro jogo com o nome vazio → erro exibido, nada é gravado
4. Volte e toque em "Sortear jogo" → diálogo com o jogo sorteado
5. Feche o app pelos recentes e abra de novo → jogos e histórico continuam lá