# Análisis cyspress & puppet
- Estas herramientas que apoyan la ejecución de pruebas aleatorias y de exploración sistemática tienen la ventaja de determinar escenarios aislados que no son tenidos en cuenta normalmente en las pruebas manuales, lo que permite identificar comportamientos susceptibles a errores y poder tenerlos presentes para diseñar pruebas de unidad y/o integración.

# Análisis detallado
## Monkeys
* La velocidad de ejecución de los monkeys con considerablemente menor comparada con la ejecución de los rippers.
* La ejecución de los monkeys genera una alta tasa de eventos inválidos que hacen que se detenga la ejecución de las pruebas.
* La ejecución de los monkey test genera demasiadas flaky test, errores que se evidencian en una ejecución, no son visibles en las siguientes ejecuciones, o errores que no se presentaban, se replican en ejecuciones posteriores.
## Rippers
* La ejecución de los rippers presenta una alta tasa de replicabilidad, los errores están presentes en todas las ejecuciones realizadas (10)
* Necesitan cierto grado de configuración para poder tener una alta cobertura de casos de uso, por ejemplo poder pasar de una pantalla que necesite autenticación. 
* El análisis de los resultados no es trivial y requiere un tiempo necesario para identificar los comportamientos de errores reportados.

# Video
- [Estrategia 1](https://vimeo.com/822573708?share=copy)
- [Estrategia 2](https://vimeo.com/822575436?share=copy)

