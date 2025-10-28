# 🧩 Projeto Sudoku Console - Java

Este projeto é uma aplicação de console em Java que simula um jogo de **Sudoku**. O usuário pode iniciar uma partida, inserir ou remover números, visualizar o tabuleiro, verificar o status do jogo e finalizar quando completo.

## 🎮 Funcionalidades

- Iniciar novo jogo com posições fixas (baseadas em um puzzle clássico)
- Inserir número em uma célula (se não for fixa)
- Remover número de uma célula (se não for fixa)
- Visualizar o tabuleiro atual
- Verificar status do jogo (completo, com erros ou incompleto)
- Limpar o jogo (resetar valores não fixos)
- Finalizar o jogo (verifica se está completo e correto)

## 📦 Estrutura do Projeto

- `Main.java`: classe principal que contém o loop do jogo e lógica de interação com o usuário
- `Board.java`: representa o tabuleiro do Sudoku
- `Space.java`: representa cada célula do tabuleiro (valor e se é fixa)

## 📋 Menu de Opções

Ao executar o programa, o usuário verá o seguinte menu:

```
1 - Iniciar novo jogo
2 - Colocar um número
3 - Remover um número
4 - Visualizar jogo atual
5 - Verificar status do jogo
6 - Limpar jogo
7 - Finalizar jogo
8 - Sair
```

## 🧠 Lógica de Inicialização

- O tabuleiro é 9x9.
- Algumas posições são fixas (não podem ser alteradas).
- A solução completa está embutida no método `buildDefaultPositions()`, com uma máscara de dicas (`fixed[][]`) que define quais posições são fixas.

## 🛠️ Requisitos

- Java 17+
- Nenhuma dependência externa

## ▶️ Como Executar

1. Compile o projeto:
   ```bash
   javac br/com/dio/Main.java
   ```
2. Execute o jogo:
   ```bash
   java br.com.dio.Main
   ```

## 🧪 Exemplo de Argumento de Inicialização (opcional)

Você pode passar posições personalizadas via argumentos no formato:
```
"coluna,linha;valor,fixed"
```
Exemplo:
```
java br.com.dio.Main "0,0;5,true" "1,0;3,false"
```

## 📌 Observações

- O jogo só pode ser iniciado uma vez por execução.
- O sistema valida entradas numéricas e impede alterações em células fixas.
- O status do jogo é exibido com base na lógica de preenchimento e erros.
