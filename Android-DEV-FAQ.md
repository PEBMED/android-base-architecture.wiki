O objetivo do DEV FAQ é facilitar o acesso ao histórico de decisões que foram tomadas no que diz respeito às boas práticas do projeto e a justificativa das decisões.

#### Qual será o padrão de objeto para trafegar erros no ViewState e no ResultWrapper
- Depende de cada caso, mas respeitando os modelos de cada camada
- Todo erro trafegado do domínio (use case) para a apresentação (view model) deve ser BaseErrorData ou BaseErrorStatus
- Exemplos: 
  - ViewState pode trafegar modelos de domínio e de UI. 
  - O ResultWrapper da camada de domínio só pode trafegar modelos de domínio)
  - O ResultWrapper da camada de dados pode trafegar modelos de domínio

***

#### Onde será feito o Mapper de cada camada?
- A camada de domínio não possui mapper.
  - Modelo de dados -> Modelo de dominio é feito na classe de implementação do repositório (ExampleRepositoryImpl)
  - Modelo de dominio -> Modelo de UI é feito no viewModel
  - Obs.: O método responsável pelo mapper fica na classe de modelo de UI ou de dados, mas em casos que não é possivel executar testes (como por exemplo em modelos do ActiveAndroid), é necessário criar uma classe ExampleToDomainMapper que poderá extender de Mapper.

***

#### Vamos trafegar FeatureFlag até onde nos casos de _features_ com isso?
Até o ViewModel, quando necessário. 
Por exemplo, para enviar para analytics.

***

#### Um UseCase pode conhecer outro UseCase?
Não. Cada UseCase possui sua própria regra de negócio e recebe por parâmetro ou via repositório os dados que precisa.

***

#### Sempre deveria existir um mapeamento DomainModel > UIModel?
Não. Apenas quando necessário.

***

#### Como será o padrão de casos em que na View, após o click, podemos seguir dois caminhos em função de um _state_ do ViewModel (Ex.: UserIsFree?)
- Utilizar SingleLiveEvent. TODO -> botar URL de exemplo
- A tomada de decisão sobre qual tela abrir fica no ViewModel. Cada tela a ser aberta é representada por um event

***

#### E em casos de envio de analytics...?
Utilizar padrão de interface. TODO -> rever exemplos e repensar SnowPlow

***

#### Realmente deveríamos nomear os Enums de domain com Model no final do nome?
Não. Pois enums acabam sendo utilizados em todas as camadas, sem nenhum impacto negativo, e se eles não estiverem mapeados corretamente igual aos valores da API, podem ser serializados com nomes diferentes.

***

#### Objetos recebidos como params nos UseCases devem ser sempre quebrados em atributos (User, por exemplo)? 
- Sempre verificar se já existe um caso de uso que traga as informações que precise, se sim, receber via parâmetro
- Não é uma regra receber todos os atributos de uma classe por parâmetro, nos casos em que precise do objeto inteiro, não há problema receber o objeto como parâmetro

***

#### Como será o padrão de organização dos módulos do Koin?
Quando o objeto que vai ser fornecido for diferente do que for instanciado, será utilizado o <>. Ex.: 
```
factory<ExampleRepository> {
	ExampleRepositoryImpl(...)
}
```
VS
```
factory {
	ExampleLocalDataSource(...)
}
```
Usar "get() as Example" ao invés de "named_param = get()" devido a erro de compilação vs erro de execução

***

#### Como vamos tratar casos de status HTTP específicos na mesma _feature_?
CompleteResultWrapper vai se tornar HTTPResultWrapper e vai sair da camada de dominio para a camada de dados

***

#### Como vai ficar a questão de uso dos Experimentos?
TODO - pendente de reuniao com produto

***

#### Como funciona a passagem de parâmetros para os casos de uso?
- Se for apenas *um* parâmetro, deve ser passado direto no construtor e na função "run"
- Se for *2 ou mais* parâmetros, deve ser criada uma classe "Params" para representar o modelo de parametros que será passada no construtor e na função "run"

***

#### Em testes de UI, como tratar casos de validação de Intent() que mudou? Pois nesses casos o teste não está quebrando, mas sim a aplicação quando o teste roda, dificultando a rastreabilidade do erro.

***

#### Check de Conectividade no ViewModel? 
Não, é feita através do UseCase. O módulo "platform" se comunica com os UseCases a partir de interfaces (igual aos repositórios da camada de dados)

***

#### Qual será o padrão de nomenclatura para as CODE REGIONS?
- Letras maiúsculas separadas por "espaço"
- Deve agrupar duas ou mais funções relacionadas ao mesmo escopo
	Ex.: //region PERSONALIZED CATEGORIES

***

#### Regions no topo da Fragment ou Activity?
Seguir padrão do Kotlin: https://kotlinlang.org/docs/reference/coding-conventions.html#class-layout

***

#### Vamos usar a coding conventions do Kotlin? 
Sim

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
#### Como devem ser os modelos do remote config (firebase)?
Se houver possibilidade de desabilitar a funcionalidade remotamente, o modelo deve possuir o seguinte padrão:
```
{ 
    "enabled":  true,
    "data": { 
        //caso haja algum outro conteúdo. Pode ser um objeto 
    }
}
```
Se a feature estiver desabilitada, o modelo deve seguir o mesmo, com o valor "data" vazio

***

#### Qual será o padrão de nomenclatura dos models de todas as camadas/data sources?

***

#### Como será a passagem de parâmetros entre Activities?
Se a activity tiver necessidade de receber parâmetros, será necessário criar um `companion object` com um método `openActivity(<params>)` para a passagem de parâmetros.   
A troca de activity (a Intent em si) é encapsulada na classe `Navigator`. Caso a activity não precise de parâmetros, o `Navigator` deverá ser usado

***

#### PENDENTE Adicionar item que justifica usar somente um POJO na classe de DOMAIN, sem replicar nas outras?
Até para reaproveitar os fake objects dos testes fica muito mais simples.

***