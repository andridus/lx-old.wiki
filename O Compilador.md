### Usando o compilador
Esta página provê uma informação básica sobre os processos e designs de compilação da linguagem

##### Compile e execute um programa de uma única vez
Programa simples são desenvolvidos com poucos arquivos, assim no Lx é possível compilar e executar um programa com o seguinte comando:

```elixir
  # arquivo ola_mundo.ex
  IO.puts "Olá Mundo!"
```
```bash
 $ lx run ola_mundo.ex
 Olá Mundo
```

###### O que aconteceu ali?
O programa foi compilado em um binário e depois executado pelo próprio compilador, imprimindo na tela "Olá Mundo".

Por padrão todo program em Lx tem o retorno em sua última instrução.

O programa acima é também conhecido como um programa de script, ou seja, não existe uma organização em módulos.

##### Estratégia de Compilar dependências.
Vamos supor que temos três arquivos, a saber:

```elixir
  # arquivo a.ex
  defmodule A do
    def main() do
      B.soma_mais_c(1,2)
    end
  end
```
```elixir
  # arquivo b.ex
  defmodule B do
    def soma(a, b) do
      a + b + C.valor()
    end
  end
```
```elixir
  # arquivo c.ex
  defmodule C do
    def valor() do
      3
    end
  end
```

O compilador Lx analisa as dependências a partir do arquivo que contém a função principal `main`. E deste ponto obtém-se a ordem correta que deve ser compilado o programa.

Desta forma, ao executar o comando abaixo, o compilador busca os arquivos que estejam na mesma pasta e faz sua tarefa.
```bash
  $ lx run .
  :ok
```

##### Compiler Table
##### Errors Displayed
##### C Gen
##### Erlang Gen
##### BeamVM Gen