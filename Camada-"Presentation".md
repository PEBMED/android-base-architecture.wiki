## Presentation

Onde os dados são apresentados para o usuário. Nessa camada é utilizado o padrão **MVVM**.

- **DI**: Pacote centralizador das dependências dessa camada.
- **Extensions**: Pacote onde ficam as [extensões](https://kotlinlang.org/docs/reference/extensions.html) para facilitar a manipulação das *Views*.
- **UI**: Pacote onde ficam as *Views* e seu respectivo *ViewModel*.
  - **View**: Activities/Fragments onde os dados são apresentados para o usuário.
  - **[ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)**: Responsável por armazenar e gerenciar dados relacionados à view de uma maneira consciente do ciclo de vida, além de permitir que os dados sobrevivam a alterações de configuração, como rotações de tela.

### Tratando Estados

#### ViewStateResource

```kotlin
sealed class ViewStateResource<SUCCESS> {
    class Success<SUCCESS>(
        val data: SUCCESS
    ) : ViewStateResource<SUCCESS>()

    class Error<SUCCESS>(
        val message: String?
    ) : ViewStateResource<SUCCESS>()

    class Empty<SUCCESS> : ViewStateResource<SUCCESS>()

    class Loading<SUCCESS> : ViewStateResource<SUCCESS>()
}
```
Uma classe genérica que representa o estado de uma *View* ou de parte dela. É o *tipo* de comunicação entre a *View* e o *ViewModel*, que estará atrelada a um *LiveData*. Como por exemplo para buscar uma *lista de repositórios do github*:

- O *ViewModel* possui uma referência privada e pública de um *ViewStateResource*, que será observado pela *View*:
    ```kotlin
        //ViewModel
        private val _reposState = MutableLiveData<ViewStateResource<List<Repo>>>()
        val reposState: LiveData<ViewStateResource<List<Repo>>>
            get() = _reposState

        //View
        viewModel.reposState.observe(this, Observer {
            when (it) {
                is ViewStateResource.Loading -> {
                    //Loading...
                }

                is ViewStateResource.Success -> {
                    //it.data -> SUCCESS
                }

                is ViewStateResource.Empty -> {
                    //Empty
                }

                is ViewStateResource.Error -> {
                    //it.message -> String
                }
            }
        })
    ```
### Tratando Eventos

//TODO