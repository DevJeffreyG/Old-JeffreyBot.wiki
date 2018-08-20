## 🛠 Introducción
JB tienes las herramientas básicas de moderación de tu servidor. Lo primero que debes saber es cuál es el prefijo que se está usando en tu servidor. Siempre puedes saber esto con el comando `?pre` al escribirlo en el chat, te dirá que prefijo se está usando, por defecto está `j!`. También puedes revisar [todos los comandos para moderadores en los comandos](Comandos#📜-comandos-de-moderación).

## 🛠 Comandos de moderación
### Ban, Kick, Tempmute, Warn
Todos estos comandos son sencillos. La sintaxis para todos es: `j!comando <@user> (tiempo) (razón)` A excepción del comando `j!tempmute` que el tiempo es obligatorio. Todos estos también se pueden usar con la ID del usuario, en lugar de una mención.

Ejemplos:
```
j!ban @Jeffrey#8557 Spamear
j!kick @Jeffrey#8557 Trolear STAFF
j!tempmute 437668432604037142 Mayúsculas
j!warn 437668432604037142 Emojis Excesivos
```

### Eliminando mensajes
El comando `j!clear` de JB elimina un máximo de 100 mensajes por comando, trabajando en que al borrar los mensajes se cuenta el mensaje del comando.

### Los warns
El comando `j!warn` le da a un usuario una advertencia de que está haciendo algo malo, estos warns tienen por defecto los siguientes castigos:

| Número de warns | Castigo |
| - | - |
| 2 | Muteado temporalmente durante 10 minutos |
| 3 | Muteado temporalmente durante 30 minutos | 
| 4 | Kick del servidor |
| 5 | Ban |

Algo que se debe saber, es que para saber cuantos warns o infracciones tiene un usuario basta con escribir: `j!infracciones <@usuario || userID>`.

## 🛠 Log de moderación
Todos los *logs* del bot se harán en el canal de nombre `▸log`, esto aún no puede ser personalizado. Para que funcione correctamente se debe crear un canal de nombre `▸log`; este puede ser público o privado.