## Data

![](https://github.com/PEBMED/android-base-architecture/blob/master/images/data_layer.png)

A camada *domain* solicita dados para um ou mais *repositórios*, que estão implementados no *...RepositoryImpl*, que então decide de onde vai buscar os dados solicitados. Esses dados podem ser buscados de maneira *local* ou *remota* e as respectivas respostas serão _mapeadas_ para objetos de dominio, quando necessário.

#### Pacotes
- **DI**: Pacote centralizador das dependências dessa camada.
- **Base**: Pacote onde ficam as classes base que podem ser herdadas por outras classes
- **Feature**:
  - **Model**: Classes de modelo que podem vir de dados remotos ou locais 
  - **RepositoryImpl**: Implementação das interfaces de um *repostório* da camada *domain*. Onde é decidido se os dados serão buscados remotamente ou localmente.
  - **LocalDataSource**: Executa operações com dados locais, como por exemplo: Banco de dados, SharedPreferences e RemoteConfig
  - **RemoteDataSource**: Executa operações com dados remotos, como por exemplo: Consumo de APIs

### DI
#### DataModule
Variável que representa a lista de modulos da camada _data_.
```kotlin
val dataModule = listOf(
        repositoryModule,
        localDataSourceModule,
        remoteDataSourceModule,
        networkModule
)
```
#### RepositoryModule
_Factories_ das implementações das interfaces de repositórios da camada _domain_.
```kotlin
val repositoryModule = module {
    ...
    factory<ExampleRepository> {
        ExampleRepositoryImpl(
                remoteDataSource = get() as ExampleRemoteDataSource,
                localDataSource = get() as ExampleLocalDataSource
        )
    }
    ...
}
```

#### LocalDataSourceModule
_Factories_ das classes que realizam operações com dados locais e _singles_ das que possibilitam essas operações, como por exemplo _SharedPreferences_ e _banco de dados_.
```kotlin
val localDataSourceModule = module {
    ...
    single<SharedPreferences> {
        androidContext().getSharedPreferences(Constants.SharedPreferences.CONTEXT_PREFERENCE_FILE_NAME, Context.MODE_PRIVATE)
    }

    factory {
        ExampleLocalDataSource(
                sharedPrefs = get() as SharedPreferences
        )
    }
    ...
}
```
#### RemoteDataSourceModule
_Factories_ das classes que realizam operações com dados remotos.
```kotlin
val remoteDataSourceModule = module {
    ...
    factory {
        ExampleRemoteDataSource(
                api = get() as ExampleApi
        )
    }
    ...
}
```
#### NetworkModule
_Factories_ das classes que representam os endpoints das *APIs*, além dos respectivos *singletons* da instância do *retrofit* que representa cada *API* e suas devidas configurações.
```kotlin
//TODO Single vs Factory
//https://medium.com/@harmittaa/retrofit-2-6-0-with-koin-and-coroutines-4ff45a4792fc
//https://stackoverflow.com/questions/36628399/should-i-use-retrofit-with-a-singleton

const val nodeApiScopeName = "NODE_API"
const val phpApiScopeName = "PHP_API"

val networkModule = module {
    factory {
        providesOkHttpClient(
            get() as HttpLoggingInterceptor
        )
    }

    factory {
        val interceptor = HttpLoggingInterceptor()

        interceptor.level = HttpLoggingInterceptor.Level.BODY

        interceptor
    }
    
    single(named(nodeApiScopeName)) {
        provideRetrofit(
            okHttpClient = get(),
            url = androidContext().getString(R.string.base_url)
        )
    }

    single(named(phpApiScopeName)) {
        provideRetrofit(
            okHttpClient = get(),
            url = "aaa"
        )
    }

    factory<ExampleApi> {
        provideApi(retrofit = get(named(nodeApiScopeName)))
    }
}

fun providesOkHttpClient(loggingInterceptor: HttpLoggingInterceptor): OkHttpClient {
    return OkHttpClient.Builder()
        .addInterceptor(loggingInterceptor)
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build()
}

fun provideRetrofit(okHttpClient: OkHttpClient, url: String): Retrofit {
    return Retrofit.Builder()
        .addConverterFactory(GsonConverterFactory.create())
        .baseUrl(url)
        .client(okHttpClient)
        .build()
}

inline fun <reified T> provideApi(retrofit: Retrofit): T = retrofit.create(T::class.java)
```

### Classes Base
//TODO

### Classes modelo
As classes modelos devem respeitar regras para os sufixos, visando manter um padrão de código.

### Remoto
- Modelo de solicitação: `...PayloadModel`
- Modelo de resposta: `...ResponseModel`

### Local
- Banco de dados: `...EntityModel`
- SharedPreferences: //TODO
- RemoteConfig: //TODO

### Mapeamento
O mapeamento para o modelo de domínio é feito na _classe de implementação do repositório (ExampleRepositoryImpl)_. A criação da função responsável pelo mapeamento deve ficar dentro do próprio modelo, como por exemplo:
```kotlin
data class ExampleResponseModel(
    val firstName: String,
    val lastName: String
) {
    fun toDomain() = ExampleModel(
        name = "${this.firstName} - ${this.lastName}"
    )
}
```

Podendo ser testada unitariamente da seguinte forma:
```kotlin
class ExampleResponseModelTest {
    @Test
    fun `SHOULD map to ExampleModel`() {
        val exampleModel = DataUsefulObjects.loadExampleModel()

        val exampleResponseModel = DataUsefulObjects.loadExampleResponseModel()
        val exampleModelMapped = exampleResponseModel.toDomain()

        assertEquals(exampleModel, exampleModelMapped)
    }
}
```

Existem casos em que _testar_ essa função **não vai ser possível** por limitações da classe modelo, como por exemplo em modelos do **ORM Active Android**. Sendo assim, é necessário criar um objeto **Mapper** que extenda de `IMapper<FROM, TO>`, como por exemplo:
```kotlin
object ExampleResponseModelToDomainMapper : IMapper<ExampleResponseModel, ExampleModel> {
    override fun map(from: ExampleResponseModel): ExampleModel {
        return ExampleModel(name = "${from.firstName} - ${from.lastName}")
    }
}
```
Podendo ser testada unitariamente da seguinte forma:
```kotlin
class ExampleResponseModelToDomainMapperTest {
    @Test
    fun `SHOULD map ExampleResponseModel to ExampleModel`() {
        val exampleModel = DataUsefulObjects.loadExampleModel()

        mockkObject(ExampleResponseModelToDomainMapper)

        val exampleResponseModel = DataUsefulObjects.loadExampleResponseModel()
        val exampleModelMapped = ExampleResponseModelToDomainMapper.map(exampleResponseModel)

        assertEquals(exampleModel, exampleModelMapped)
    }
}
```

### Implementação de repositório
//TODO

### Operações com dados locais
//TODO

### Operações com dados remotos
//TODO