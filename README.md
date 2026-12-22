![Ahorcado, juego en Python](imagenes/portada.svg)

# Juego del Ahorcado

Versión de escritorio del ahorcado, hecha en Python con Tkinter. El programa elige una palabra al azar y el jugador tiene diez fallos para adivinarla. Fue nuestro proyecto de Programación de Computadores en la Universidad Nacional de Colombia, en 2020.

<img src="imagenes/juego.png" alt="Partida en curso: faltan cinco letras y van cuatro fallos" width="480">

## Qué hace

- **Cuentas:** cada jugador se registra y entra con su usuario.
- **Palabras nuevas:** el botón "Añadir palabras" trae 20 palabras de una página de sopas de letras y las guarda para las siguientes partidas.
- **Letras:** acepta tildes y mayúsculas, muestra las letras usadas y permite escribir varias a la vez.
- **Otra oportunidad:** al perder, se puede repetir la misma palabra o empezar con otra.
- **Estadísticas:** guarda las partidas jugadas, ganadas y perdidas de cada jugador.

| Menú | Estadísticas |
| :-: | :-: |
| <img src="imagenes/menu.jpg" alt="Menú con las opciones de acceder, registrarse y añadir palabras" width="260"> | <img src="imagenes/estadisticas.jpg" alt="Tabla con las estadísticas del jugador y las globales" width="260"> |

## Cómo jugarlo

Se necesita Python 3. No hay que instalar nada más; en Linux puede hacer falta el paquete `python3-tk`.

```bash
git clone https://github.com/DavidPirateque/Juego-del-Ahorcado.git
cd Juego-del-Ahorcado
python AhorcadoGAME.py
```

`palabras.txt` trae 20 palabras para empezar sin conexión. Los usuarios y sus contraseñas se guardan sin cifrar en `datos_usuarios.txt`, dentro del computador, así que conviene no usar una contraseña real.

## Autores

- [Marco Antonio Quimbay Dueñas](https://github.com/MarcoQuimbay)
- [Oscar Alejandro Naranjo Quintero](https://github.com/OscarNaranjo3)
- [David Santiago Pirateque Suárez](https://github.com/DavidPirateque)

Profesora: Stephanie Torres Jiménez. El código es el del [repositorio original del equipo](https://github.com/MarcoQuimbay/Ahorcado), donde también están el informe y la presentación.
