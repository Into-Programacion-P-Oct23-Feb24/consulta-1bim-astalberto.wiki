## Para el ingreso de datos por consola en Python se utiliza el método input()
### Sintaxis:
variable = input("Mensaje para el usuario: ")

### Ejemplo de Uso:

Ingresar un número como cadena y convertirlo a entero
entrada_str = input("Ingrese un número entero: ")
numero_entero = int(entrada_str)

En este ejemplo, el usuario ingresa un número como una cadena (entrada_str) utilizando input(). Luego, se utiliza la función int() para convertir esa cadena a un número entero (numero_entero).

### Conversión de Tipo:
Es común realizar la conversión de tipo después de utilizar input(), ya que esta función siempre devuelve una cadena. Puedes utilizar int(), float(), o cualquier otra función de conversión de tipo según la naturaleza de los datos que esperas.

Ingresar un número como cadena y convertirlo a flotante
entrada_str = input("Ingrese un número decimal: ")
numero_decimal = float(entrada_str)
print(f"El número ingresado es: {numero_decimal}")

### Consideraciones:
La función input() siempre devuelve una cadena, por lo que es necesario convertir a otros tipos según sea necesario.
### Bibliografia
Búsqueda — Documentación de Python - 3.12.0. (s. f.). https://docs.python.org/es/3/search.html?q=ingreso+de+datos

¿Cómo ingresar datos por teclado en Phyton? (s. f.). Stack Overflow en español. https://es.stackoverflow.com/questions/454240/c%C3%B3mo-ingresar-datos-por-teclado-en-phyton

Entrada por teclado: input(). Python. Bartolomé Sintes Marco. www.mclibre.org. (s. f.). https://www.mclibre.org/consultar/python/lecciones/python-entrada-teclado.html

