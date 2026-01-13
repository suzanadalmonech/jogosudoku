# 🧩 Sudoku Game - Desafio DIO

Este projeto é uma versão aprimorada do jogo Sudoku desenvolvido como desafio para a plataforma DIO. O código original recebeu melhorias significativas em **Experiência do Usuário (UX)** e **Lógica de Jogo**.

## 🚀 Melhorias Implementadas

### 1. Interface Colorida (Console)
Para facilitar a visualização do tabuleiro, utilizei códigos **ANSI** para colorir os números:
* **Amarelo:** Representa os números fixos (originais do tabuleiro).
* **Verde:** Representa os números que o jogador inseriu.
* **Vermelho/Roxo:** Destaque para mensagens de erro e avisos.

### 2. Sistema de Dicas (Hint System)
Adicionei a funcionalidade de **Dica (Opção 8)**. Quando o jogador está travado, ele pode informar uma coordenada e o sistema consulta o gabarito original para revelar o número correto naquela posição.

### 3. Validação de Duplicados em Tempo Real
Diferente da versão original que só valida o erro no final, implementei o método `checkDuplicate` no `Board.java`. Agora, o jogo avisa instantaneamente se você tentar colocar um número que já existe na mesma linha ou coluna, seguindo as regras oficiais do Sudoku.

### 4. Robustez do Menu
O menu foi estilizado com bordas e cores para ser mais legível, e o tratamento de entradas foi refinado para evitar falhas durante o jogo.

## 🛠️ Tecnologias Utilizadas
* **Java 17+**
* **Streams API** (para manipulação e busca de dados)
* **Git/GitHub** para versionamento

---
*Desenvolvido por você durante o bootcamp da DIO.*
