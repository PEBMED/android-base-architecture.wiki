## Como funciona

A camada **Presentation** possui *Views* que solicitam dados para seus respectivos *ViewModels*. 

O *ViewModel* é responsável por solicitar o dado para um ou mais *UseCases*, que pertecem a camada **Domain**, e tratar esses dados para serem visualizados da maneira necessária. 

O *UseCase* pede o dado para um *Repository*, que é uma interface que está na mesma camada, e o mesmo vai buscar onde está sendo implementado, na camada **Data**. 

A implementação desse repository, *RepositoryImpl*, decide de onde vai buscar os dados solicitados, seja *local* ou *remoto*. 

Quando o dado volta para o *UseCase*, é onde as regras de negócio são aplicada antes de devolver o dado para o *ViewModel*. 

Já a camada **Platform** é composta por implementações diretamente ligadas ao *Android*, como por exemplo Localização, Notificações, Sensores, Alarmes, Billing, etc...

![](https://github.com/PEBMED/android-base-architecture/blob/master/images/android-base-clean-arch.png)

Para cada camada, utilizamos algumas convenções que podem ser vistas a seguir:

- [Presentation](https://github.com/PEBMED/android-base-architecture/wiki/Camada-%22Presentation%22)
- [Domain](https://github.com/PEBMED/android-base-architecture/wiki/Camada-%22Domain%22)
- [Data](https://github.com/PEBMED/android-base-architecture/wiki/Camada-%22Data%22)
- [Platform](https://github.com/PEBMED/android-base-architecture/wiki/Camada-%22Platform%22)

## FAQ
Possui alguma dúvida? Visite nosso [FAQ](https://github.com/PEBMED/android-base-architecture/wiki/Android-DEV-FAQ)!

## Referências
- [Modularização Android](https://medium.com/android-dev-br/modulariza%C3%A7%C3%A3o-android-parte-1-b69b509571c9)
- [Architecting Android...Reloaded](https://fernandocejas.com/2018/05/07/architecting-android-reloaded/)
- [A Guided Tour inside a clean architecture code base](https://proandroiddev.com/a-guided-tour-inside-a-clean-architecture-code-base-48bb5cc9fc97)
- [Kotlin Clean Architecture](https://proandroiddev.com/kotlin-clean-architecture-1ad42fcd97fa)