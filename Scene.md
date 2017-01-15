Classe responsável por representar uma _cena_ do jogo. Uma cena pode representar diversas outras coisas, como uma fase do jogo ou um menu.

A classe `Scene` encarrega-se de:

 * Possuir um nome que será utilizado para carregar os recursos (_assets_) respectivos.
 * Instanciar todos os `GameObject`'s da cena e colocá-los numa lista de atualização.
 * Instanciar um objeto de `LayerRender` que permite renderizar todos os `GameObject`s por camadas (_layers_).
 * Testar colisões entre os `GameObject`
 * Chamar os métodos `update` e `render` da [`System`](System) e de todos os seus `GameObject` (direta ou indiretamente)
 * Prover consultas aos `GameObject`s usando filtros como [intervalo](#sceneget_gos_in_range), [proximidade](#scenegetget_nearest_go) ou [tag](#sceneget_gos_with_tag)

## Menu
 * [Sugestões](#sugest%C3%B5es)
 * [Variáveis Estáticas](#vari%C3%A1veis-est%C3%A1ticas)
 * [Atributos de `Scene`](#atributos-de-scene)
 * [Métodos de `Scene`](#métodos-de-scene)

***

# Sugestões

Uma dica para usar corretamente o método `update` em classes derivadas é chamá-lo primeiro. Ao contrário do método `start`, que o aconselhável é chamá-lo por último na classe derivada para garantir que todos os objetos de jogos foram exportados para o gerenciador de camadas corretamente.

Se desejar compartilhar alguns `GameObject` e demais valores entre cenas, você pode usar o campo `'shared'` do `game_data`. Uma dica é que esse campo seja um dicionário e que a próxima cena tenha ciência de como extrair os dados corretamente. Uma dica é atribuir isso no método `finish`. Para tal, a classe derivada deve ter algum atributo que armazene o dicionário `game_data` para posterior edição.

# Variáveis Estáticas

| Variável               | Tipo  | Descrição |
| ---------------------- | ----- | --------- |
| `Scene.STATE_NEW`      | `int` | Estado representado que a cena é nova. |
| `Scene.STATE_RUNNING`  | `int` | Estado representado que a cena está em execução. |
| `Scene.STATE_PAUSED`   | `int` | Estado representado que a cena foi pausada. |
| `Scene.STATE_FINISHED` | `int` | Estado representado que a cena foi finalizada. |

# Atributos de `Scene`

| Atributo             | Tipo          | Descrição |
| -------------------- | ------------- | --------- |
| `Scene.name`         | `str`         | Nome da cena. Utilizado para nomear as pastas de recursos a serem carregadas para essa cena. |
| `Scene.state`        | `int`         | Estado da cena. Ver [Variáveis Estáticas](#vari%C3%A1veis-est%C3%A1ticas) |
| `Scene.system`       | `System`      | Cópia da instância de `System` |
| `Scene.game_objects` | `list`        | Lista de todos os objetos de jogo atualizáveis e renderizáveis pela cena. |
| `Scene.layers`       | `LayerRender` | Instância do sistema de renderização por camadas. |
| `Scene.screen_size`  | `Point`       | Tamanho da tela. |

# Métodos de `Scene`
### Lista de métodos:
 * [`Scene`](#scene)
 * [`Scene.start`](#scenestart)
 * [`Scene.resume`](#sceneresume)
 * [`Scene.pause`](#scenepause)
 * [`Scene.finish`](#scenefinish)
 * [`Scene.run`](#scenerun)
 * [`Scene.update`](#sceneupdate)
 * [`Scene.render`](#scenerender)
 * [`Scene.get_gos_with_tag`](#sceneget_gos_with_tag)
 * [`Scene.get_nearest_go`](#sceneget_nearest_go)
 * [`Scene.get_gos_in_range`](#sceneget_gos_in_range)
 * [`Scene.is_new`](#sceneis_new)
 * [`Scene.is_finished`](#sceneis_finished)
 * [`Scene.is_running`](#sceneis_running)
 * [`Scene.is_paused`](#sceneis_paused)

***

### `Scene`
`Scene(name)` -> `Scene`

Cria uma cena com o nome `name`. Classes derivadas **devem** chamar esse construtor.

***

### `Scene.start`
`Scene.start(game_data)` -> `None`

Inicia uma cena. Esse método é somente invocado pela `System`. Dados do sistema são passados por aqui por `game_data`. Classes derivadas **DEVEM** chamar esse método _após_ criar e alocar seus objetos de jogo em `Scene.game_objects`, pois este método distribui os objetos na instância de `LayerRender`

***

### `Scene.resume`
`Scene.resume()` -> `None`

Resume uma cena previamente pausada. Esse método por padrão não faz nada. A classe derivada pode sobrescrever esse método como bem entender sem prejudicar o funcionamento da cena.

***

### `Scene.pause`
`Scene.pause()` -> `None`

Executa instruções necessárias para uma cena que foi pausada. Esse método por padrão não faz nada. A classe derivada pode sobrescrever esse método como bem entender sem prejudicar o funcionamento da cena.

***

### `Scene.finish`
`Scene.finish()` -> `None`

Executa instruções necessárias para encerrar a execução de uma cena. Esse método por padrão não faz nada. A classe derivada pode sobrescrever esse método como bem entender sem prejudicar o funcionamento da cena.

***

### `Scene.run`
`Scene.run()` -> `None`

Loop principal da cena. Atualiza e renderiza tudo. Classes derivadas **NÃO** podem sobreescrever esse método, uma vez que seu uso é destinado à `System`.

***

### `Scene.update`
`Scene.update()` -> `None`

Classes derivadas **devem** chamar esse método, caso sobreescrito.

Checa as colisões entre todos os objetos do jogo e chama os métodos `on_collision` quando for necessário.

Chama os métodos `update` de todos os objetos de jogo da cena.

***

### `Scene.render`
`Scene.render()` -> `None`

Classes derivadas **devem** chamar esse método, caso sobreescrito.

Chama o método de renderização da `LayerRender`

***

### `Scene.get_gos_with_tag`
`Scene.get_gos_with_tag(tag)` -> `list`

Retorna todos os objetos de jogo com a tag `tag`.

***

### `Scene.get_nearest_go`
`Scene.get_nearest_go(origin, tag=None)` -> `GameObject`

Retorna o `GameObject` mais próximo do `Point` ou `GameObject` determinado por `origin`. Uma tag `tag` pode ser provida para filtrar o resultado. Retorna `None` não encontre nenhum.

***

### `Scene.get_gos_in_range`
`Scene.get_gos_in_range(origin, range_, tag=None)` -> `list`

Retorna todos os objetos de jogo em um intervalo círcular `range_` a partir de `origin`, que pode ser um `GameObject` ou um `Point`. Uma tag `tag` pode ser provida para filtrar a busca.

***

### `Scene.is_new`
`Scene.is_new()` -> `bool`

Retorna um `bool` indicando se a cena é nova

***

### `Scene.is_finished`
`Scene.is_finished()` -> `bool`

Retorna um `bool` indicando se a cena está terminada.

***

### `Scene.is_running`
`Scene.is_running()` -> `bool`

Retorna um `bool` indicando se a cena está em execução.

***

### `Scene.is_paused`
`Scene.is_paused()` -> `bool`

Retorna um `bool` indicando se a cena está pausada.

***