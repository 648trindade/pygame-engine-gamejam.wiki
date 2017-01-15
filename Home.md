# Pygame Engine for GameJam Wiki

Aqui você encontrará a documentação necessária e conselhos para se usar a engine.
Para seu funcionamento você precisará das seguintes dependências:

 * Python 3.x
 * pip3
 * Pygame 1.9.x

Em um sistema debian-like você consegue instalar com os seguintes comandos via `bash`:

    # apt-get install python3 python3-pip
    # pip3 install Pygame

## Construindo um jogo
Basicamente, para construir um jogo com a engine você precisa:

1. Criar uma instância de [`System`](System)
2. Criar uma instância de alguma classe derivada de [`Scene`](Scene)
3. Adicionar a instância da `Scene` à pilha de cenas da instância de `System`
4. Acionar o método `run` da instância de `System`

Isso é o extremo básico do básico: Isso por si só é a aparência de um típico arquivo _main.py_. A partir daí toda a codificação do jogo é delegada as classes derivadas de `Scene` e [`GameObject`](GameObject)

Acesse as páginas referentes de cada componente da engine pra ter dicas de utilização e sua respectiva documentação.