# Lx Docs

Bem vindo a documentação da linguagem Lx

Lx é um `super conjunto` da [linguagem Elixir](https://elixir-lang.org) que compila tanto para BeamVM(Erlang) quanto para hardware nativo (através do C)

Lx utiliza toda a sintaxe Elixir com adição de tipos, isto é, é uma linguagem tipada com inferência de tipos além de outras implementações para compilar para nativo.
Lx compila para nativo, portanto utiliza-se de algumas estruturas essenciais para se trabalhar com baixo nível.
Lx é um `super cojunto` de Elixir porque pode compilar um código Elixir sem maiores complicações ou alteraçoes no código.

### Por que Lx, Por que agora?
Lx surge como uma necessidade de compilar mais rápido, ter uma melhorada exibição de erros em tempo de compilação, compilar para código nativo ao invés de para BeamVM, implementar tipos em aplicação com custo zero e muitas outras vantagens que compilar fora da Erlang pode oferecer.

Lx surge com o avanço das tecnologias, sendo assim, é muito mais facil, através de estratégias de imutabilidade e outras técnicas, trabalhar com multiprocessamento. Conseguimos observar o V, Crystal, Go, Poney que tem a capacidade de trabalhar multicore com certa facilidade.

### Por que tipos?
Elixir por padrão utiliza a Tipagem dinâmica do Erlang, e existem muitos motivos para não se trabalhar com tipos dentro do Erlang, mas o principal deles: o custo.

Utilizando um compilador fora da BeamVM torna-se muito mais simples implementar tipos sem o custo da abstração uma vez que o programa compilado em Erlang, segue o mais simples possível porque já garantiu toda a aplicação.