Juego del Ahorcado

Este es un proyecto simple y divertido que implementa el clásico juego del ahorcado en Python. El objetivo es adivinar la palabra secreta letra por letra antes de que se agoten los intentos.

Objetivo del Programa

El propósito de este programa es ofrecer una versión funcional y educativa del juego del ahorcado, ideal para principiantes que desean explorar conceptos básicos de programación como:

* Manipulación de cadenas de texto.
* Uso de bucles (loops) y condicionales.
* Gestión de entradas del usuario.
* Manejo de colecciones de datos (listas).

---

Funcionalidades Principales

* **Selección aleatoria de palabras:** El juego elige una palabra secreta de una lista predefinida.
* **Gestión de intentos:** El jugador tiene un número limitado de intentos para adivinar la palabra.
* **Interacción por consola:** El juego se desarrolla completamente en la terminal, mostrando el progreso de la palabra y los intentos restantes.
* **Validación de letras:** El programa verifica si la letra ingresada por el usuario ya fue adivinada o si es válida.

---

Código del Juego

A continuación, se muestra el código completo del juego del ahorcado.

```python
import random

def jugar_ahorcado():
    palabras = ['python', 'programacion', 'desarrollo', 'computadora', 'algoritmo', 'tecnologia']
    palabra_secreta = random.choice(palabras)
    letras_adivinadas = []
    intentos = 6

    print("¡Bienvenido al Juego del Ahorcado!")
    print("_ " * len(palabra_secreta))

    while intentos > 0:
        palabra_mostrada = ""
        for letra in palabra_secreta:
            if letra in letras_adivinadas:
                palabra_mostrada += letra + " "
            else:
                palabra_mostrada += "_ "
        
        print("\nPalabra:", palabra_mostrada)
        print(f"Intentos restantes: {intentos}")

        if "_ " not in palabra_mostrada:
            print("\n¡Felicitaciones! Has adivinado la palabra:", palabra_secreta)
            break

        letra_usuario = input("Ingresa una letra: ").lower()

        if len(letra_usuario) != 1 or not letra_usuario.isalpha():
            print("Por favor, ingresa una sola letra válida.")
            continue
        
        if letra_usuario in letras_adivinadas:
            print("Ya adivinaste esa letra. Intenta con otra.")
            continue

        letras_adivinadas.append(letra_usuario)

        if letra_usuario in palabra_secreta:
            print(f"¡Correcto! La letra '{letra_usuario}' está en la palabra.")
        else:
            intentos -= 1
            print(f"Incorrecto. La letra '{letra_usuario}' no está en la palabra.")
    
    if intentos == 0:
        print("\n¡Oh no, te quedaste sin intentos!")
        print(f"La palabra secreta era: {palabra_secreta}")

if __name__ == "__main__":
    jugar_ahorcado()

---

Datos del grupo

Diego Joel Revelo Cabrera

---

Fecha

21/08/2025
