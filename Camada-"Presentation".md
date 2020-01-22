## Presentation

![](https://github.com/PEBMED/android-base-architecture/blob/master/images/presentation_layer.png)
​
Onde os dados são apresentados para o usuário. Nessa camada é utilizado o padrão **MVVM**.

#### Pacotes
- **DI**: Pacote centralizador das dependências dessa camada.
- **Extensions**: Pacote onde ficam as [extensões](https://kotlinlang.org/docs/reference/extensions.html) para facilitar a manipulação das *Views*.
- **Common**: Pacote onde ficam as classes comuns que serão utilizadas por toda a camada de apresentação.
- **UI**: Pacote onde ficam as *Views* e seu respectivo *ViewModel*.
  - **Base**: Pacote onde ficam as classes base que podem ser herdadas por outras classes
  - **Feature**:
    - **View**: Activities/Fragments onde os dados são apresentados para o usuário.
    - **[ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)**: Responsável por armazenar e gerenciar dados relacionados à view de uma maneira consciente do ciclo de vida, além de permitir que os dados sobrevivam a alterações de configuração, como rotações de tela.

### Preparando Activity que precisa de parâmetros para ser iniciada

Caso a Activity que está sendo criada **precise receber algum parâmetro** via *Intent*, é necessário seguir o seguinte padrão:

1. Crie um **companion object** no topo do arquivo da sua Activity.
2. Crie *constantes* para as chaves que serão passadas na *Intent*.
3. Crie uma função pública para abrir a Activity e receber os dados necessários por parâmetro
4. Utilize o objeto [Navigator](#Navegando-entre-telas) para realizar a navegação.

```kotlin
class MyActivity : AppCompatActivity() {
    companion object {
        const val CONTENT_ID_EXTRA_KEY = "CONTENT_ID_EXTRA_KEY"

        fun openActivity(currentActivity: Activity, contentId: Int) {
            val params = Bundle()
            params.putInt(CONTENT_ID_EXTRA_KEY, contentId)

            Navigator.goToActivity(
                    context = currentActivity,
                    newActivityClass = MyActivity::class.java,
                    params = params
            )
        }
    }
}
```

### Criando novo Fragment

Para instanciar um *Fragment* deve ser utilizado o padrão [NewInstance](https://developer.android.com/reference/androidx/fragment/app/Fragment.html#onInflate(android.content.Context,%20android.util.AttributeSet,%20android.os.Bundle)), como por exemplo:
```kotlin
class MyFragment : Fragment() {
    ...

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val contentId = arguments?.getInt(CONTENT_ID_ARGUMENT_KEY, -1)

        ...
    }

    ...

    companion object {
        const val CONTENT_ID_ARGUMENT_KEY = "CONTENT_ID_ARGUMENT_KEY"

        fun newInstance(contentId: Int): MyFragment {
            val myFragment = MyFragment()
            val arguments = Bundle()

            arguments.putInt(CONTENT_ID_ARGUMENT_KEY, contentId)
            myFragment.arguments = arguments

            return myFragment
        }
    }
}
```

### Interação entre Activity x Fragment

A interação entre Activity e Fragment pode ser feita de duas formas:
1. Interface
2. SharedViewModel

...TODO

### Navegando entre telas

A navegação entre telas deve ser feita utilizando o objeto `Navigator`, localizada dentro do pacote *Common*. Caso o tipo de navegação desejada não tenha sido implementada, implemente e abra um *Merge Request*.

- Navegar para uma nova Activity passando parâmetros ou não
    ```kotlin
    val bundleParams = Bundle()
    bundleParams...

    Navigator.goToActivity(
            context = currentActivity,
            newActivityClass = NewActivity::class.java,
            params = bundleParams
    )
    ```
- Navegar para uma nova Activity passando parâmetros ou não [gerando resultados](https://developer.android.com/training/basics/intents/result)
    ```kotlin
    val bundleParams = Bundle()
    bundleParams...

    Navigator.goToActivityWithResult(
            context = currentActivity,
            newActivityClass = NewActivity::class.java,
            params = bundleParams,
            requestCode = requestCode
    )
    ```
- Navegar para uma nova Activity passando parâmetros ou não e limpando o [BackStack](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
    ```kotlin
    val bundleParams = Bundle()
    bundleParams...

    Navigator.goToActivityCleaningBackStack(
            context = currentActivity,
            newActivityClass = NewActivity::class.java,
            params = bundleParams
    )
    ```

### Classes modelo

​As classes modelos (POJOs) devem respeitar uma regra para os sufixos, visando manter um padrão de código. As classes que representam qualquer modelo de UI devem ter o sufixo `UIModel`, como por exemplo `FreeTastingItemUIModel`. Quando possível, o *mapeamento* da classe de *dominio* para *apresentação*, deve ser feito a partir de uma função `fromDomain(domainModel: DomainModel)` dentro de um *companion object*, como por exemplo:

```kotlin
data class ExampleUIModel(
    val name: String,
    val number: Int
) {
    companion object {
        fun fromDomain(exampleModel: ExampleModel) = ExampleUIModel(
            name = "${exampleModel.firstName} - ${exampleModel.lastname}",
            number = exampleModel.number
        )
    }
}
```

Podendo ser testada unitariamente da seguinte forma:
```kotlin
class ExampleUIModelTest {
    @Test
    fun `SHOULD map from ExampleModel`() {
        val exampleUIModel = DataUsefulObjects.loadExampleUIModel()

        val exampleModel = DataUsefulObjects.loadExampleModel()
        val exampleUIModelMapped = ExampleUIModel.fromDomain(exampleModel)

        assertEquals(exampleUIModel, exampleUIModelMapped)
    }
}
```

### Mapeamento
//TODO

### Tratando Estados de uma tela
​
Para representar o estado de uma tela, utilizamos a classe **ViewState**, que é uma classe genérica que representa o estado de uma *View* ou de parte dela.

```kotlin
/**
 * Representa os possíveis estados de uma tela
 */
sealed class ViewState<SUCCESS, ERROR> {
    class Success<SUCCESS, ERROR>(
        val data: SUCCESS
    ) : ViewState<SUCCESS, ERROR>()

    class Error<SUCCESS, ERROR>(
        val error: ERROR? = null
    ) : ViewState<SUCCESS, ERROR>()

    class Empty<SUCCESS, ERROR>: ViewState<SUCCESS, ERROR>()

    class Loading<SUCCESS, ERROR>: ViewState<SUCCESS, ERROR>()
}
```

É o *tipo* de comunicação entre a *View* e o *ViewModel*, que estará atrelada a um *LiveData*. Como por exemplo para buscar uma *lista de modelos XPTO*:
- O *ViewModel* possui uma referência privada e pública de um *ViewStateResource*, que será observado pela *View* [(Referência)](https://gist.github.com/humblehacker/0eb6458b1df6cf3049e031f36f0615f5):
```kotlin
    //ViewModel
    private val _exampleState = MutableLiveData<ViewState<List<ExampleModel>>>()
    val exampleState: LiveData<ViewState<List<ExampleModel>>>
        get() = _exampleState
​
    //View
    viewModel.exampleState.observe(this, Observer {
        when (it) {
            is ViewState.Loading -> {
                //Loading...
            }
​
            is ViewState.Success -> {
                //it.data -> SUCCESS
            }
​
            is ViewState.Empty -> {
                //Empty
            }
​
            is ViewState.Error -> {
                //it.error -> ERROR
            }
        }
    })
```

Para telas mais complexas, pode ser que seja necessário a criação de um `ViewState` com mais estados e/ou mais complexo.

#### ResultWrapper -> ViewState
Um cenário bastante comum, é a **conversão** de um ResultWrapper para um ViewState. Para os casos em que os tipos de **SUCCESS** e **ERROR** são os mesmos para o ResultWrapper e para o ViewState, utilize a *ViewModel extension* `loadViewState`, como por exemplo:

```kotlin
//ViewModel
val resultWrapper = useCase.run()

_exampleState.postValue(loadViewState(resultWrapper))
```

### Tratando Eventos de uma tela
​
Evento é algo que **acontece apenas uma vez** e deve ser **consumido apenas uma vez**, como por exemplo:
- Navegação
- Dialogs
- Toasts
- Snackbar
- Etc...

Para esses casos, utilizamos o `SingleLiveEvent`, utilizando como referência o [post do Jose Alcérreca](https://medium.com/androiddevelopers/livedata-with-snackbar-navigation-and-other-events-the-singleliveevent-case-ac2622673150).

Exemplo de navegação que possui dependência de uma propriedade do usuário:
```kotlin
//ViewModel
val goToDetailsActivityEvent = SingleLiveEvent<Int>()
val goToSubscriptionActivityEvent = SingleLiveEvent<Unit>()

fun goToDetailsActivity(contentId: Int) {
    if (user.isPremium()) {
        goToDetailsActivityEvent.postValue(contentId)
    } else {
        goToSubscriptionActivityEvent.call()
    }
}

//View
viewModel.goToDetailsActivityEvent.observe(this, Observer { contentId ->
    goToDetailsActivity(contentId)
})

viewModel.goToSubscriptionActivityEvent.observe(this, Observer {
    goToSubscriptionActivity()
})

fun onContentItemClick(contentId: Int) {
    viewModel.goToDetailsActivity(contentId)
}
```