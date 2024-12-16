## Arquitetura dos métodos
```mermaid
graph TD
    %% Definição dos estilos
    classDef mainStyle fill:#f9f,stroke:#333,stroke-width:2px,color:#fff;
    classDef gameStyle fill:#ccf,stroke:#333,stroke-width:2px,color:#fff;
    classDef uiStyle fill:#cfc,stroke:#333,stroke-width:2px,color:#fff;
    classDef configStyle fill:#ffc,stroke:#333,stroke-width:2px,color:#fff;

    subgraph Main
        A[Main] --> B[TicTacToeGame]
    end

    subgraph Game
        B --> C[Board]
        B --> D[MoveValidator]
    end

    subgraph UI
        E[ConsoleUI] --> F[Display]
    end

    subgraph Config
        G[GameConfig]
    end

    %% Relações entre classes
    A --> E[ConsoleUI]
    B --> E
    C --> E
    D --> E
    E --> G

    %% Aplicação dos estilos
    class A mainStyle;
    class B gameStyle;
    class C gameStyle;
    class D gameStyle;
    class E uiStyle;
    class F uiStyle;
    class G configStyle;
```
---

## Classe `Main`

A classe `Main` é o ponto de entrada principal da aplicação **TicTacToe**. Sua função é configurar e iniciar a aplicação, gerenciando a exibição da tela de introdução e o menu de opções para o usuário.

### Descrição dos Componentes

### Objetos e Inicialização

1. **ConsoleUI**
   - **Descrição**: Classe responsável por gerenciar a interface do usuário no console, exibindo menus e interagindo com o jogador durante o jogo.
   - **Função no `main`**: Cria uma instância de `ConsoleUI` para exibir o menu de opções ao jogador, permitindo que ele inicie o jogo.

2. **Display**
   - **Descrição**: Classe que contém métodos estáticos para exibir informações na interface do console, como mensagens de boas-vindas e o tabuleiro de jogo.
   - **Função no `main`**: Chama o método `splashScreen()` para exibir a tela de introdução da aplicação.

### Fluxo de Execução

1. **Exibição da Tela de Introdução**: O método `main` começa chamando o método `Display.splashScreen()`, que exibe uma mensagem inicial de boas-vindas.
2. **Atraso de Exibição**: Após a exibição da tela de introdução, o programa aguarda 3 segundos com `Thread.sleep(3000)`.
3. **Exibição do Menu**: Depois da tela de introdução, o método `ConsoleUI.exibirMenu()` é chamado para exibir o menu de opções para o jogador.

Essa estrutura garante que o usuário veja uma introdução antes de interagir com o menu, proporcionando uma experiência fluida de início do jogo.

---

## Classe `Display`

A classe `Display` é responsável por exibir a interface gráfica no console, gerenciar a apresentação do tabuleiro e exibir mensagens de vitória, derrota ou empate. Além disso, ela também gerencia a exibição de animações e cores no console utilizando a biblioteca **Jansi**.

### Métodos da Classe

#### `inicializarJansi()`
- **Descrição**: Inicializa o **Jansi** se ele ainda não estiver instalado no sistema.
- **Função**: Garante que a funcionalidade de cores no console esteja habilitada.

#### `exibirTabuleiro(char[][] tabuleiro, int tamanhoTabuleiro, char caractereUsuario, char caractereComputador)`
- **Descrição**: Exibe o tabuleiro de jogo no console.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `tamanhoTabuleiro`: Tamanho do tabuleiro (normalmente 3x3).
  - `caractereUsuario`: Caractere que representa o jogador (ex: 'X').
  - `caractereComputador`: Caractere que representa o computador (ex: 'O').
- **Função**: Limpa a tela e exibe o tabuleiro com as cores apropriadas para os caracteres do jogador e do computador.

#### `exibirArteASCIIJogador()`
- **Descrição**: Exibe uma arte ASCII comemorando a vitória do jogador.
- **Função**: Mostra uma animação simples do jogador comemorando a vitória.

#### `exibirArteASCIIComputador()`
- **Descrição**: Exibe uma arte ASCII comemorando a vitória do computador.
- **Função**: Exibe uma animação simples do computador comemorando a vitória.

#### `exibirEmpate()`
- **Descrição**: Exibe uma mensagem e arte ASCII indicando que ocorreu um empate.
- **Função**: Mostra uma arte representando o empate entre os jogadores.

#### Métodos para Desenho de Letras (ex: `T()`, `T2()`, `T3()`, etc.)
- **Descrição**: Cada um desses métodos retorna uma string com a representação ASCII de uma letra específica (ex: `T()`, `i()`, `c()`, etc.).
- **Função**: Essas letras são usadas para formar o logotipo colorido do jogo.

#### `palavraColorida()`
- **Descrição**: Gera uma string com o logotipo do jogo em cores aleatórias.
- **Função**: Utiliza as letras desenhadas nos métodos como `T()`, `i()`, `c()`, etc., e as colore aleatoriamente.

#### `splashScreen()`
- **Descrição**: Exibe a tela de introdução do jogo com o logotipo colorido.
- **Função**: Chama o método `palavraColorida()` para gerar o logotipo e adiciona o texto "Grupo 6 apresenta...".

#### `logo()`
- **Descrição**: Retorna o logotipo colorido do jogo.
- **Função**: Utiliza `palavraColorida()` para exibir o logo do jogo no console.

#### `gerarCorAleatoriaParaLetra()`
- **Descrição**: Gera uma cor aleatória para uma letra do logotipo.
- **Função**: Escolhe uma cor aleatória entre as disponíveis no **Jansi** (vermelho, verde, amarelo, azul, magenta, ciano).

#### `gerarCorAleatoria()`
- **Descrição**: Gera uma cor aleatória.
- **Função**: Escolhe uma das cores disponíveis e a retorna como uma string que pode ser usada no **Jansi**.

### Detalhes Técnicos
- **Biblioteca Jansi**: Utilizada para adicionar cores ao texto exibido no console.
- **ConsoleClear**: Usado para limpar o console antes de exibir o tabuleiro.

---

## Classe `ConsoleUI`

A classe `ConsoleUI` é responsável pela interação com o usuário através do terminal, exibindo o menu principal do jogo, iniciando o jogo e mostrando informações sobre o jogo. Ela utiliza a biblioteca `Jansi` para cores e efeitos no terminal e a classe `ConsoleClear` para limpar a tela.

## Métodos

### `exibirMenu()`
Exibe o menu principal do jogo, permitindo ao usuário escolher entre jogar, ver informações sobre o jogo ou sair. 

- **Fluxo**:
  - Exibe o logo do jogo.
  - Exibe as opções: Jogar Jogo da Velha, Sobre o Jogo, Sair.
  - Se o usuário escolher uma opção válida, o fluxo será executado de acordo com a escolha.
  - Caso o usuário escolha uma opção inválida, o menu será mostrado novamente.

### `iniciarJogo()`
Inicia uma nova partida do Jogo da Velha.

- **Fluxo**:
  - Cria uma instância de `TicTacToeGame` e chama o método `executarJogo()` para rodar o jogo.

### `sobreOJogo()`
Exibe informações sobre o jogo, incluindo detalhes do projeto, membros do grupo e a versão atual.

- **Fluxo**:
  - Exibe uma breve descrição do jogo, informações sobre o professor responsável e os parceiros do projeto.
  - Exibe detalhes sobre a versão e build do jogo.
  - Exibe a lista de membros do grupo.
  - A interface é colorida utilizando o `Ansi` para destacar as informações.

## Dependências

- **Jansi**: Usado para colorir a saída no terminal.
- **ConsoleClear**: Usado para limpar a tela antes de mostrar o conteúdo.

---

## Classe `TicTacToeGame`

A classe `TicTacToeGame` é responsável por gerenciar o fluxo do jogo da velha entre o jogador e o computador. Ela configura o jogo, permite ao jogador escolher seu caractere, processa as jogadas do jogador e do computador, valida os movimentos e determina quando o jogo termina, seja por vitória, empate ou continuação.

### Métodos da Classe

#### `configurarJogo()`
- **Descrição**: Configura o jogo, solicitando ao usuário o tamanho do tabuleiro e os caracteres a serem usados por ele e pelo computador.
- **Função**: Inicializa o tabuleiro e os objetos necessários, como o `Board` e `MoveValidator`. Além disso, coleta a entrada do jogador para o caractere do usuário e do computador, garantindo que os valores sejam válidos.
  
#### `executarJogo()`
- **Descrição**: Controla o fluxo principal do jogo, alternando entre as jogadas do jogador e do computador até que o jogo termine.
- **Função**: Exibe o tabuleiro atualizado após cada jogada, verificando se há um vencedor ou empate a cada turno. Controla a alternância entre a vez do jogador e a vez do computador.

#### `teveEmpate(char[][] tabuleiro)`
- **Descrição**: Verifica se ocorreu um empate no jogo.
- **Parâmetros**:
  - `tabuleiro`: O estado atual do tabuleiro.
- **Função**: Retorna `true` se o jogo tiver terminado em empate, ou `false` caso contrário.

#### `teveGanhador(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se há um vencedor no jogo.
- **Parâmetros**:
  - `tabuleiro`: O estado atual do tabuleiro.
  - `caractereJogador`: O caractere do jogador (ex: 'X').
- **Função**: Retorna `true` se o jogador especificado for o vencedor, ou `false` caso contrário.

#### `obterCaractereUsuario(Scanner teclado)`
- **Descrição**: Solicita ao usuário que escolha seu caractere para o jogo.
- **Parâmetros**:
  - `teclado`: O objeto `Scanner` para ler a entrada do usuário.
- **Função**: Permite que o usuário escolha um caractere válido (X, O, 0, U, C) e retorna o caractere selecionado.

#### `obterCaractereComputador(Scanner teclado, char caractereUsuario)`
- **Descrição**: Determina automaticamente o caractere do computador, excluindo o caractere do jogador.
- **Parâmetros**:
  - `teclado`: O objeto `Scanner` para ler a entrada do usuário (não utilizado neste método, mas passado como argumento).
  - `caractereUsuario`: O caractere escolhido pelo jogador.
- **Função**: O método escolhe aleatoriamente um caractere válido para o computador, diferente do escolhido pelo jogador.

#### `processarVezUsuario(Scanner teclado, char[][] tabuleiro, char caractereUsuario)`
- **Descrição**: Processa a jogada do usuário.
- **Parâmetros**:
  - `teclado`: O objeto `Scanner` para ler a entrada do usuário.
  - `tabuleiro`: O estado atual do tabuleiro.
  - `caractereUsuario`: O caractere do jogador.
- **Função**: Solicita ao usuário que faça uma jogada válida e atualiza o tabuleiro de acordo com a jogada.

#### `processarVezComputador(char[][] tabuleiro, char caractereComputador)`
- **Descrição**: Processa a jogada do computador.
- **Parâmetros**:
  - `tabuleiro`: O estado atual do tabuleiro.
  - `caractereComputador`: O caractere do computador.
- **Função**: O computador faz sua jogada com base em um algoritmo e o tabuleiro é atualizado de acordo com a jogada do computador.

#### `esperarEnter(Scanner teclado)`
- **Descrição**: Faz o jogo aguardar a entrada do jogador pressionando Enter para continuar.
- **Parâmetros**:
  - `teclado`: O objeto `Scanner` usado para ler a entrada.
- **Função**: Pausa o jogo e aguarda o jogador pressionar a tecla Enter para continuar.

### Detalhes Técnicos

- **Classe Board**: Responsável por manter o estado do tabuleiro e realizar as atualizações no mesmo.
- **Classe MoveValidator**: Usada para validar as jogadas dos jogadores, verificando se um movimento é válido, se há um vencedor ou se o jogo terminou em empate.
- **Biblioteca Jansi**: Utilizada para colorir o texto exibido no console, proporcionando uma experiência visual melhorada durante o jogo.
- **ConsoleClear**: Usado para limpar o console entre as etapas do jogo, garantindo que a interface seja atualizada de forma limpa.

### Fluxo de Execução

1. O jogo começa com a execução de `configurarJogo()`, onde o jogador escolhe o tamanho do tabuleiro e os caracteres.
2. Em seguida, o jogo entra no loop principal de execução (`executarJogo()`), alternando entre o jogador e o computador.
3. O estado do tabuleiro é exibido após cada jogada, e o jogo termina quando há um vencedor ou ocorre um empate.

Este padrão de documentação ajuda a manter o código bem documentado e facilita a compreensão dos métodos e da estrutura da classe.

---

## Classe `MoveValidator`

A classe `MoveValidator` é responsável por validar os movimentos feitos tanto pelo jogador quanto pelo computador, além de verificar condições de vitória ou empate. Ela interage diretamente com o tabuleiro, garantindo que as jogadas sejam válidas e que o jogo siga as regras.

### Atributos da Classe

- **board**: Referência ao objeto da classe `Board`, que representa o tabuleiro do jogo. Utilizado para obter o tamanho do tabuleiro e acessar seu estado.

### Métodos da Classe

#### `teveEmpate(char[][] tabuleiro)`
- **Descrição**: Verifica se ocorreu um empate, ou seja, se todas as posições do tabuleiro estão ocupadas.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado atual do tabuleiro.
- **Função**: Retorna `true` se não houver mais espaços vazios no tabuleiro, indicando empate.

#### `teveGanhador(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se um jogador ganhou o jogo.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `caractereJogador`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Retorna `true` se o jogador tiver ganho em qualquer linha, coluna ou diagonal do tabuleiro.

#### `teveGanhadorLinha(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se há uma linha no tabuleiro onde todas as posições são ocupadas pelo jogador.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `caractereJogador`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Retorna `true` se houver uma linha inteira ocupada pelo jogador.

#### `teveGanhadorColuna(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se há uma coluna no tabuleiro onde todas as posições são ocupadas pelo jogador.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `caractereJogador`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Retorna `true` se houver uma coluna inteira ocupada pelo jogador.

#### `teveGanhadorDiagonalPrincipal(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se a diagonal principal (da parte superior esquerda para a inferior direita) está ocupada inteiramente pelo jogador.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `caractereJogador`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Retorna `true` se a diagonal principal for completamente ocupada pelo jogador.

#### `teveGanhadorDiagonalSecundaria(char[][] tabuleiro, char caractereJogador)`
- **Descrição**: Verifica se a diagonal secundária (da parte superior direita para a inferior esquerda) está ocupada inteiramente pelo jogador.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado do tabuleiro.
  - `caractereJogador`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Retorna `true` se a diagonal secundária for completamente ocupada pelo jogador.

#### `obterJogadaUsuario(Scanner teclado, char[][] tabuleiro, char caractereUsuario)`
- **Descrição**: Obtém a jogada do jogador, validando se as coordenadas são válidas e se a posição está livre.
- **Parâmetros**:
  - `teclado`: Objeto `Scanner` para capturar a entrada do jogador.
  - `tabuleiro`: Matriz que representa o estado atual do tabuleiro.
  - `caractereUsuario`: Caractere que representa o jogador (X, O, 0, U ou C).
- **Função**: Solicita ao jogador a linha e a coluna da jogada e valida se são válidas. Retorna um array com as coordenadas da jogada.

#### `obterJogadaComputador(char[][] tabuleiro)`
- **Descrição**: Obtém a jogada do computador, selecionando aleatoriamente uma posição livre no tabuleiro.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado atual do tabuleiro.
- **Função**: Retorna um array com as coordenadas da jogada aleatória do computador.

### Detalhes Técnicos
- **Random**: Utilizado para gerar jogadas aleatórias para o computador.
- **InputMismatchException**: Usado para capturar entradas inválidas do jogador ao solicitar as coordenadas.

---

## Classe `Board`

A classe `Board` é responsável por representar o tabuleiro do jogo da velha, armazenando o tamanho e o estado atual do tabuleiro. Ela também fornece métodos para inicializar e atualizar o tabuleiro durante o jogo.

### Atributos da Classe

- **tamanhoTabuleiro**: Representa o tamanho do tabuleiro, ou seja, o número de linhas e colunas (um tabuleiro 3x3 teria `tamanhoTabuleiro` igual a 3).
- **tabuleiro**: Matriz que armazena o estado atual do tabuleiro, com cada célula representando uma posição. As posições podem conter os caracteres X, O, 0, U ou C ou ' ' (vazio).

### Métodos da Classe

#### `Board(int tamanhoTabuleiro)`
- **Descrição**: Construtor da classe, que inicializa o tabuleiro com o tamanho especificado.
- **Parâmetros**:
  - `tamanhoTabuleiro`: Tamanho do tabuleiro, que define o número de linhas e colunas.
- **Função**: Cria um tabuleiro vazio de tamanho `tamanhoTabuleiro x tamanhoTabuleiro`.

#### `inicializarTabuleiro()`
- **Descrição**: Inicializa o tabuleiro com todas as posições vazias.
- **Função**: Preenche todas as células do tabuleiro com o caractere `' '`, indicando que estão desocupadas.

#### `getTabuleiro()`
- **Descrição**: Retorna o estado atual do tabuleiro.
- **Função**: Retorna a matriz `tabuleiro` que contém os valores das células (pode ser X, O, 0, U, C ou ' ').

#### `setTabuleiro(char[][] tabuleiro)`
- **Descrição**: Define um novo estado para o tabuleiro.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o novo estado do tabuleiro.
- **Função**: Atualiza o tabuleiro com o estado passado como argumento.

#### `getTamanhoTabuleiro()`
- **Descrição**: Retorna o tamanho do tabuleiro.
- **Função**: Retorna o valor de `tamanhoTabuleiro`, que indica o número de linhas e colunas do tabuleiro.

#### `retornarTabuleiroAtualizado(char[][] tabuleiro, int[] jogada, char caractereJogador)`
- **Descrição**: Atualiza o tabuleiro com a jogada do jogador.
- **Parâmetros**:
  - `tabuleiro`: Matriz que representa o estado atual do tabuleiro.
  - `jogada`: Array com as coordenadas da jogada a ser feita (linha e coluna).
  - `caractereJogador`: O caractere do jogador (X, O, 0, U ou C) que fez a jogada.
- **Função**: Atualiza o tabuleiro com a jogada do jogador e retorna a matriz do tabuleiro atualizada.

### Detalhes Técnicos
- **Matriz `tabuleiro`**: A matriz bidimensional é usada para representar o estado do tabuleiro. Cada elemento pode conter um caractere que indica se a posição está ocupada pelo caractere ou se está vazia (' ').

---

## Classe `GameConfig`

A classe `GameConfig` contém métodos relacionados à configuração do jogo, oferecendo funcionalidades utilitárias para a execução do jogo, como a escolha aleatória de valores booleanos.

### Métodos da Classe

#### `sortearValorBooleano()`
- **Descrição**: Realiza um sorteio aleatório para retornar um valor booleano.
- **Função**: Utiliza a classe `Random` para gerar um valor booleano aleatório (true ou false).
- **Retorno**: Retorna um valor booleano (`true` ou `false`).

### Detalhes Técnicos
- **Classe `Random`**: Usada para gerar valores aleatórios, no caso, para retornar um valor booleano aleatório com a função `nextBoolean()`.

