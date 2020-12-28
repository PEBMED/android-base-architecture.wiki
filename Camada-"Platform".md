## Platform
​
Onde implementamos coisas relacionadas ao *Android*

#### Pacotes
- **Base**: Pacote onde ficam as classes base que podem ser herdadas por outras classes
- **Billing**: Pacote de integração com o Google Play
- **DI**: Pacote centralizador das dependências dessa camada.
- **Network**: Pacote gerenciamento de conexão com a internet.

### GooglePlayBillingClientWrapper
A GooglePlayBillingClientWrapper é uma classe utilitária para a utilização da biblioteca GooglePlayBilling. Criamos ela para tratar os eventos assíncronos da biblioteca utilizando `coroutine`
#### Como usar
##### Inicialização
A cada `onCreate()` de uma `Activity`, o método `startConnection()` deve ser chamado. Ele é um método assíncrono que, ao finalizar a inicialização, altera o valor da variável `connectionStatusEvent`, que é um `LiveData` que indica o status de conexão.

``` kotlin
//ViewModel com o GooglePlayBillingClientWrapper
class ExampleViewModel (private val googlePlayBillingClient: GooglePlayBillingClientWrapper) {
    fun startBilling(lifecycleOwner: LifecycleOwner) {
        viewModelScope.launch {
            googlePlayBillingClient.startConnection()
        }

        googlePlayBillingClient.connectionStatusEvent.observe(lifecycleOwner, Observer {
            logTimber().d("GooglePlayBilling status: $it")

            when {
                it.isSuccess() -> {
                    //A partir desse momento temos conexão com a billing 
                }
            }

            //Removemos o observer para não ficar escutando as modificações na conexão. 
            //Passo opcional, dependendendo necessidade na implementação
            googlePlayBillingClient.connectionStatusEvent.removeObservers(lifecycleOwner)
        })
    }
}

//Activity 
class ExampleActivity: Activity() {
    private val viewModel by viewModel<ExampleViewModel>()
    private val googlePlayBillingClient by inject<GooglePlayBillingClientWrapper>()

    override fun onCreate(savedInstanceState: Bundle?) {
        viewModel.startBilling(this)
    }
}
```

##### Buscar detalhes de produtos a serem vendidos
Após ter a conexão completa com a billing, podemos buscar os planos na loja.
``` kotlin
class ExampleViewModel (private val googlePlayBillingClient: GooglePlayBillingClientWrapper) {
    fun startBilling(lifecycleOwner: LifecycleOwner) {
        viewModelScope.launch {
            googlePlayBillingClient.startConnection()
        }

        googlePlayBillingClient.connectionStatusEvent.observe(lifecycleOwner, Observer {
            when {
                it.isSuccess() -> {
                    loadPlans()
                }
            }
            (...)
        })
    }

    private fun loadPlans() {
        val googlePlayPlansResponse = googlePlayBillingClient.querySkuDetails(
                listOf(
                        GOOGLE_PLAY.PLAN.SKU.EXAMPLE_1,
                        GOOGLE_PLAY.PLAN.SKU.EXAMPLE_2,
                        GOOGLE_PLAY.PLAN.SKU.EXAMPLE_3
                )
        )

        googlePlayPlansResponse.success?.let {
            //A chave do map é o SKU do plano
            val googlePlayPlansMap: Map<String, SkuDetails> = it
            (...)
        } ?: run {
            //Error while loading google play plans
        }
    }
}
```
##### Buscar assinaturas do usuário
##### Executar o processo de compra
##### Reconhecer uma compra
##### Mudança de preço

### NetworkConnectivityManager
- O que é?
- Como usar