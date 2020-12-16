O objetivo do DEV FAQ é facilitar o acesso ao histórico de decisões que foram tomadas no que diz respeito às boas práticas do projeto e a justificativa das decisões.

#### Qual será o padrão de objeto para trafegar erros no ViewState e no ResultWrapper
- Depende de cada caso, mas respeitando os modelos de cada camada
- Todo erro trafegado do domínio (`UseCase`) para a apresentação (`ViewModel`) deve ser `BaseErrorData` ou `BaseErrorStatus`
- Exemplos: 
  - `ViewState` pode trafegar modelos de domínio e de UI. 
  - O `ResultWrapper` da camada de domínio **só pode** trafegar modelos de domínio)
  - O `ResultWrapper` da camada de dados pode trafegar modelos de domínio e de dados

***

#### Onde será feito o Mapper de cada camada?
- A camada de domínio não possui mapper.
- Mapper na camada de dados:
  - O mapeamento para o modelo de dominio chamado na classe de implementação do repositório (`ExampleRepositoryImpl`)
- Mapper na camada de apresentação:
  - O mapeamento para o modelo de de UI é feito no `ViewModel`
- O método responsável pelo mapper fica na classe de modelo de UI ou de dados, mas em casos que não é possivel executar testes (como por exemplo em modelos do ActiveAndroid), é necessário criar uma classe `ExampleToDomainMapper` que poderá extender de `Mapper`.

***

#### Vamos trafegar FeatureFlag até onde nos casos de _features_ com isso?
Devemos trafegar até a camada de domínio onde o UseCase interpreta a _feature_ e responde para o `ViewModel` com um erro de `FEATURE_FLAG_DISABLED` caso a feature esteja desabilitada.
- Em caso de feature habilitada, o caso de uso utiliza essa informação para executar as regras de negócio (não é necessário criar um caso de uso só para verificar se a feature está habilitada)
- Exemplo:
  ``` kotlin
  fun run(params: Params): ResultWrapper<String, BaseErrorStatus> {
      val remoteConfig = exampleRepository.getRemoteConfigFeature()

      return if (remoteConfig.enabled) {
          //Do something important here
      } else {
          ResultWrapper(error = BaseErrorStatus.FEATURE_FLAG_DISABLED)
      }
  }
  ```

***

#### Um UseCase pode conhecer outro UseCase?
Não. Cada `UseCase` possui sua própria regra de negócio e recebe por parâmetro ou via repositório os dados que precisa.

***

#### Sempre dever existir um mapeamento DomainModel > UIModel?
Não. Apenas quando necessário.

***

#### Como será o padrão de casos em que na View, após o click, podemos seguir dois caminhos em função de um _state_ do ViewModel (Ex.: UserIsFree?)
- Utilizar `SingleLiveEvent`:
  ```kotlin
  //val declaration at ViewModel
  val goToSubscriptionEvent = SingleLiveEvent<String>()

  //val usage at Activity
  viewModel.goToSubscriptionEvent.observe(this, Observer {
    //Do something
  })
  ```
- A tomada de decisão sobre qual tela abrir fica no `ViewModel`. Cada tela a ser aberta é representada por um event

***

#### E em casos de envio de analytics...?
- Utilizamos o padrão de projeto iterator para analytics. Desta forma, quem dispara o evento não precisa saber para quem está disparando. 
  - [Aqui](https://refactoring.guru/design-patterns/iterator) há uma explicação de como funciona o padrão de projeto.
- Podemos chamar o analytics tanto no `ViewModel` quanto na `Activity`
  - Aqui, devemos analisa caso a caso para entender as necessidades do tracking.
  - Usar preferencialmente na `Activity`

***

#### Objetos recebidos como params nos UseCases devem ser sempre quebrados em atributos (User, por exemplo)? 
- Sempre verificar se já existe um caso de uso que traga as informações que precise, se sim, receber via parâmetro
- Não é uma regra receber todos os atributos de uma classe por parâmetro, nos casos em que precise do objeto inteiro, não há problema receber o objeto como parâmetro

***

#### Como funciona a passagem de parâmetros para os casos de uso?
- Deve ser criada uma classe `Params` para representar o modelo de parametros que será passada no construtor e na função `run`
- Esta `data class` deverá estar localizada dentro da classe do caso de uso

***

#### Como será o padrão de organização dos módulos do Koin?
- Se for fornecido uma classe da interface solicitada, usar 
  ``` kotlin
  factory<ExampleRepository> {
    ExampleRepositoryImpl(...)
  }
  ````
- Caso não haja uma interface a ser implementada, usar
  ```kotlin
  factory {
    ExampleLocalDataSource(...)
  }
  ```
- Usar `get() as Example` ao invés de `named_param = get()` devido a erro de compilação vs erro de execução
    ```kotlin
    factory {
        ExampleUseCase(get() as ExampleRepository)
    }
    ```

***

#### Check de Conectividade no ViewModel? 
Não, é feita através do UseCase. O módulo [platform]() se comunica com os UseCases a partir de interfaces (igual aos repositórios da camada de dados)

***

#### Qual será o padrão de nomenclatura para as CODE REGIONS?
- Letras maiúsculas separadas por "espaço"
- Deve agrupar duas ou mais funções relacionadas ao mesmo escopo
	```kotlin
    //region EXAMPLES
    fun exampleOne() {}

    fun exampleTwo() {}
    //endregion
  ```
***

#### Regions no topo da Fragment ou Activity?
Seguir padrão do Kotlin: https://kotlinlang.org/docs/reference/coding-conventions.html#class-layout
- Exceto o posicionamento do `companion object`, que ficará no começo da classe.

***

#### Vamos usar a coding conventions do Kotlin? 
Sim

***

#### Como devem ser os modelos do remote config (firebase)?
- Se houver possibilidade de desabilitar a funcionalidade remotamente, o modelo deve possuir o seguinte padrão:
  ``` json
  { 
      "enabled":  true,
      "data": { 
          //caso haja algum outro conteúdo. Pode ser um objeto ou uma lista
      }
  }
  ```
- Se a feature estiver desabilitada, o modelo deve seguir o mesmo, com o valor "data" vazio

***

#### Como será a passagem de parâmetros entre Activities?
- Para a troca de activities, será necessário criar um `companion object` com um método `openActivity(<params>?)` na classe destino desejada.   
- A troca de activity (a Intent em si) é encapsulada na classe `Navigator`.
```kotlin
//Exemplo com parâmetro
class CurrentActivity1 : AppCompatActivity() {
  companion object {
      const val ACTIVITY_PARAM_KEY = "activity_param_key"

      fun openActivity(fromActivity: Activity, activityParam: Any) {
          val params = Bundle()
          params.putAny(ACTIVITY_PARAM_KEY, activityParam)

          Navigator.goToActivity(fromActivity, CurrentActivity1::class.java, params)
      }
  }
}

//Exemplo sem parâmetro
class CurrentActivity2 : AppCompatActivity() {
  companion object {
      fun openActivity(fromActivity: Activity) {
          Navigator.goToActivity(fromActivity, CurrentActivity2::class.java)
      }
  }
}
```

***

### FAQ Não respondido
#### Como vamos tratar casos de status HTTP específicos na mesma _feature_?
CompleteResultWrapper vai se tornar HTTPResultWrapper e vai sair da camada de dominio para a camada de dados
***

#### Como vai ficar a questão de uso dos Experimentos?
TODO - pendente de reuniao com produto
***

#### Em testes de UI, como tratar casos de validação de Intent() que mudou? Pois nesses casos o teste não está quebrando, mas sim a aplicação quando o teste roda, dificultando a rastreabilidade do erro.
***

#### Como nomear e onde armazenar as constantes de extras?
***

#### Como vai ficar o mapeamento dos enums do Snowplow como o buttom_click_name?
***

#### Quais são as regras para adicionarmos log na aplicação?
***

#### Qual será o code formatter que vamos utilizar?
***

#### Temos um naming convention para nomes de resources?
***

#### Sempre que tivermos warnings numa classe alterada, precisamos remover todos
***

#### Qual será o padrão de nomenclatura dos models de todas as camadas/data sources?
***

#### PENDENTE Adicionar item que justifica usar somente um POJO na classe de DOMAIN, sem replicar nas outras?
Até para reaproveitar os fake objects dos testes fica muito mais simples.

***