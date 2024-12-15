<p align="center">
  <img src="https://i.imgur.com/9kAYSX2.png" alt="TicTacToe Logo">
</p>

A estrutura do projeto **TicTacToe** é organizada da seguinte maneira:

## Estrutura de Diretórios

```plaintext
TicTacToe/
├── lib/                      # Bibliotecas externas
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── hackathon/
│   │   │           ├── Main.java                # Classe principal
│   │   │           ├── game/                   # Pacote para lógica do jogo
│   │   │           │   ├── TicTacToeGame.java  # Classe central do jogo
│   │   │           │   ├── Board.java          # Classe para o tabuleiro
│   │   │           │   └── MoveValidator.java  # Classe para validar jogadas
│   │   │           ├── ui/                     # Pacote para interface do usuário
│   │   │           │   ├── ConsoleUI.java      # Classe para interações no console
│   │   │           │   └── Display.java        # Classe para exibir mensagens e tabuleiro
│   │   │           └── config/                 # Pacote para configuração
│   │   │               └── GameConfig.java     # Classe para configuração de jogo
├── target/                  # Gerado após build
├── .gitignore               # Arquivos e diretórios ignorados pelo Git
├── pom.xml                  # Arquivo de configuração Maven
├── README.md                # Documentação inicial do projeto
└── LICENSE                  # Licença do projeto
```

## Descrição dos Diretórios e Arquivos

- **lib/**: Diretório onde ficam armazenadas as bibliotecas externas necessárias para o projeto. 

- **src/main/java/com/hackathon/**: Diretório principal onde o código-fonte do jogo está localizado.

  - **[Main.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-main)**: Classe principal do projeto, responsável por iniciar a aplicação e configurar o ambiente do jogo.

  - **game/**: Pacote responsável pela lógica central do jogo.

    - **[TicTacToeGame.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-tictactoegame)**: Classe que gerencia o fluxo do jogo, incluindo a interação entre os jogadores, a verificação de vitórias e a continuidade do jogo.
    
    - **[Board.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-board)**: Representa o tabuleiro do jogo, com métodos para inicializar e atualizar o estado das células do tabuleiro.

    - **[MoveValidator.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-movevalidator)**: Responsável por validar as jogadas dos jogadores, garantindo que elas estejam dentro das regras do jogo, como a verificação de vitória e empate.

  - **ui/**: Pacote que contém as classes responsáveis pela interface do usuário.

    - **[ConsoleUI.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-consoleui)**: Classe que gerencia a interação do usuário com o jogo através do console, permitindo que o jogador escolha as posições para suas jogadas.

    - **[Display.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-display)**: Classe responsável pela exibição de mensagens no console, incluindo a visualização do tabuleiro e informações sobre o andamento do jogo.

  - **config/**: Pacote de configuração do jogo.

    - **[GameConfig.java](https://github.com/Jorgeluisreis/TicTacToe/wiki/Classes-e-m%C3%A9todos#classe-gameconfig)**: Contém configurações do jogo, como a geração de valores aleatórios, como determinar quem começa jogando.

- **target/**: Diretório gerado após a compilação do projeto, contendo os arquivos de build e artefatos resultantes da construção do projeto.

- **.gitignore**: Arquivo que lista arquivos e diretórios que devem ser ignorados pelo Git durante o controle de versão.

- **pom.xml**: Arquivo de configuração do Maven, responsável por definir as dependências, plugins e configurações do build do projeto.

- **README.md**: Arquivo de documentação inicial do projeto, que descreve a finalidade do jogo, como rodá-lo e outros detalhes importantes.

- **LICENSE**: Arquivo contendo a licença do projeto, que descreve os direitos de uso e distribuição do código.




