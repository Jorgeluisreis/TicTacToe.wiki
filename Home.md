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

  - **[Main.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-main)**: Classe principal do projeto, responsável por iniciar a aplicação e configurar o ambiente do jogo.

  - **game/**: Pacote responsável pela lógica central do jogo.

    - **[TicTacToeGame.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-tictactoegame)**: Classe que gerencia o fluxo do jogo, incluindo a interação entre os jogadores, a verificação de vitórias e a continuidade do jogo.
    
    - **[Board.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-board)**: Representa o tabuleiro do jogo, com métodos para inicializar e atualizar o estado das células do tabuleiro.

    - **[MoveValidator.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-movevalidator)**: Responsável por validar as jogadas dos jogadores, garantindo que elas estejam dentro das regras do jogo, como a verificação de vitória e empate.

  - **ui/**: Pacote que contém as classes responsáveis pela interface do usuário.

    - **[ConsoleUI.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-consoleui)**: Classe que gerencia a interação do usuário com o jogo através do console, permitindo que o jogador escolha as posições para suas jogadas.

    - **[Display.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-display)**: Classe responsável pela exibição de mensagens no console, incluindo a visualização do tabuleiro e informações sobre o andamento do jogo.

  - **config/**: Pacote de configuração do jogo.

    - **[GameConfig.java](https://github.com/seu-usuario/TicTacToe/wiki/Classes-e-métodos#classe-gameconfig)**: Contém configurações do jogo, como a geração de valores aleatórios, como determinar quem começa jogando.

- **target/**: Diretório gerado após a compilação do projeto, contendo os arquivos de build e artefatos resultantes da construção do projeto.

- **.gitignore**: Arquivo que lista arquivos e diretórios que devem ser ignorados pelo Git durante o controle de versão.

- **pom.xml**: Arquivo de configuração do Maven, responsável por definir as dependências, plugins e configurações do build do projeto.

- **README.md**: Arquivo de documentação inicial do projeto, que descreve a finalidade do jogo, como rodá-lo e outros detalhes importantes.

- **LICENSE**: Arquivo contendo a licença do projeto, que descreve os direitos de uso e distribuição do código.

```

## Descrição dos Diretórios e Arquivos

- **conversations/**: Contém arquivos de conversas salvas e gerenciadas pela aplicação. Esses arquivos são usados para armazenar e recuperar conversas anteriores.

- **lib/**: Diretório destinado a bibliotecas externas (.jar) utilizadas pelo projeto. Essas bibliotecas são necessárias para o funcionamento da aplicação.

- **src/main/java/com/jorgeluisreis/askconsole/**: Diretório principal onde o código-fonte da aplicação está localizado.

  - **[ChatHandler.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-chathandler)**: Responsável por gerenciar a lógica das conversas, incluindo a interação com o usuário e o processamento das respostas da API.

  - **[Main.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-main)**: Ponto de entrada da aplicação. Inicializa e configura o ambiente, além de iniciar o menu principal.

  - **[MenuManager.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-menumanager)**: Gerencia o menu da aplicação, incluindo a exibição de opções e a navegação entre diferentes funcionalidades.

  - **client/**: Contém classes relacionadas à interação com a API Gemini.

    - **[ApiKeyManager.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-apikeymanager)**: Gerencia a chave API necessária para autenticação e acesso aos serviços da API.

    - **[GeminiApiClient.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-geminiapiclient)**: Implementa a comunicação com a API Gemini, enviando solicitações e processando respostas.

  - **service/**: Contém a classe de interação do chat com o Gemini
    - **[ConsoleService.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-consoleservice)**: Responsável pela arquitetura de conversas e histórico de conversa.

  - **util/**: Contém utilitários e classes auxiliares para a aplicação.

    - **[ConversationManager.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-conversationmanager)**: Gerencia o armazenamento e recuperação de conversas, facilitando o armazenamento persistente.

    - **[JsonUtil.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-jsonutil)**: Fornece métodos utilitários para manipulação de dados JSON, como análise e serialização.

    - **[TextFormatter.java](https://github.com/Jorgeluisreis/AskConsole/wiki/Classes-e-métodos#classe-textformatter)**: Auxilia na formatação e exibição de textos no console, incluindo a aplicação de estilos e cores.

- **pom.xml**: Arquivo de configuração do Maven que define as dependências do projeto, plugins e outras configurações necessárias para a construção da aplicação.


