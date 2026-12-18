# Clase 18/12/2026

1. ¿Qué componente administra la variable energia? ¿Por qué el hijo no la modifica directamente?
   - El componente que administra la variable energia es el componente padre (Mascota.razor). El hijo (MascotaPanel.razor) no la modifica directamente porque en Blazor los datos fluyen de los componentes padres a los hijos a través de parámetros, y los hijos notifican a los padres de los eventos mediante EventCallback para mantener un flujo de datos unidireccional y evitar efectos secundarios inesperados.

2. ¿Por qué en el padre se escribe AlJugar="RestarEnergia" y no AlJugar="RestarEnergia()"?
   - En Blazor, cuando se pasa un método como parámetro a un componente hijo, se utiliza la sintaxis sin paréntesis (AlJugar="RestarEnergia") para pasar la referencia del método en lugar de invocarlo inmediatamente. Esto permite que el método se ejecute en respuesta a un evento en el componente hijo, en lugar de ejecutarse al renderizar el componente padre.

3. ¿Qué tipo de dato viaja del hijo al padre en este ejercicio? ¿Dónde se declara ese tipo?
   - En este ejercicio, el tipo de dato que viaja del hijo al padre es un EventCallback. Este tipo se declara en el componente hijo (MascotaPanel.razor) como un parámetro que permite al hijo notificar al padre cuando ocurre un evento, como hacer clic en el botón Jugar.

4. Si quisieras que el botón Jugar restara 2 de energía en lugar de 1, ¿qué cambiarías y en qué archivo?
   - Para que el botón Jugar reste 2 de energía en lugar de 1, cambiaría la implementación del método RestarEnergia en el archivo Mascota.razor. Específicamente, modificaría la línea donde se decrementa la variable energia para restar 2 en lugar de 1. Por ejemplo, si actualmente es `energia -= 1;`, lo cambiaría a `energia -= 2;`.

