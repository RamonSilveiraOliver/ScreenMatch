 # ScreenMatch

 ScreenMatch é um projeto Java para gerenciamento de séries, filmes e episódios, com funcionalidades de cálculo de tempo, classificação e recomendações.

 ## Estrutura do Projeto

 - `src/` - Código-fonte Java
	- `Principal.java` - Classe principal para execução do programa
	- `br/com/alura/screenmatch/modelo/` - Modelos de domínio: `Filme`, `Serie`, `Episodio`, `Titulo`
	- `br/com/alura/screenmatch/modelo/calculos/` - Utilitários de cálculo e recomendação: `CalculadoraDeTempo`, `Classificavel`, `FiltroRecomendacao`
 - `bin/` - Arquivos compilados (.class)

 ## Funcionalidades
 - Cadastro de filmes, séries e episódios
 - Cálculo do tempo total de exibição
 - Sistema de classificação e recomendação

 ## Como compilar e executar

 1. Compile os arquivos Java:
	 ```powershell
	 javac -d bin src/Principal.java src/br/com/alura/screenmatch/modelo/**/*.java src/br/com/alura/screenmatch/modelo/calculos/*.java
	 ```
 2. Execute o programa principal:
	 ```powershell
	 java -cp bin Principal
	 ```

 ## Requisitos
 - Java 8 ou superior

 ## Autor
 Projeto desenvolvido para fins educacionais, baseado em estudo de caso por Ramon Oliveira.
