# Pokémon WIAR — Plano do projeto

## Identidade
- Nome: Pokémon WIAR
- Região: Region of Redemption
- Jogo-base: Pokémon Emerald
- Formato: ROM hack
- Apresentação: gráficos e estrutura visual da Geração III.

## Princípios de desenvolvimento
1. Preservar as decisões já aprovadas pelo usuário.
2. Não inventar nomes de cidades, ilhas ou locais quando o mapa de referência ainda não os forneceu.
3. Não inventar encontros de Pokémon para locais sem dados aprovados.
4. Implementar por etapas pequenas, evitando alterações enormes difíceis de testar.
5. Manter documentação das decisões e mudanças.

## Ordem técnica proposta
1. Incorporar e compilar a base pret/pokeemerald sem alterações.
2. Criar uma cópia de trabalho WIAR e confirmar compilação reproduzível.
3. Implementar dados da região e progressão.
4. Implementar o tipo Som e suas interações no sistema de batalha.
5. Implementar mapas, cidades, rotas, encontros, treinadores e missões.
6. Testar cada etapa no emulador antes de avançar.

## Situação
A documentação inicial está criada. A base-fonte do jogo ainda não foi incorporada neste repositório; portanto, ainda não existe uma ROM WIAR compilável aqui.
