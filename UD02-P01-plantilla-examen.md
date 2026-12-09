# UD02 - Criptografía
## Prueba práctica evaluable

- **Nombre y apellidos: Aitor Nieto Haro**
- **Grupo:** 2SMR
- **Fecha: 09/12/2026**
- **Sistema usado:** Kali / Windows

## Tarea 1 · César
- **Clave: Se desplaza 17 veces hacia la derecha
**
- **Mensaje en claro:LA CRIPTOGRAFÍA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACIÓN
**
- **Cómo la he encontrado: Con la web que se nos ofreció (CyberCheff) hay una captura demostrandolo, en este caso a simple fuerza bruta que es probar hasta que salga, basicamente son desplazamientos de letras, en este caso hay que desplazar las letras 9 veces para descifrar el mensaje**


## Tarea 2 · Vigenère
- **Mensaje en claro: EL CIFRADO SIMETRICO USA SOLO UNA CLAVE**
- **Operación usada: Como sabemos la clave (Segura) simplemente contamos cuantos deplazamientos hay desde las letras SEGURIDAD y ponemos debajo la frase encriptada, contamos cuantos desplazamientos hay desde la A hasta la letra S, despues le sumamos a la cuantas posiciones cambia y sustituimos la letra. Hacemos el mismo preocedimiento con la E, luego G etc... hasta completar la palabra "Seguridad"**
- **¿Por qué es más difícil de romper que César?: A diferencia de Césa, esta es más compleja debido a que no sigue un orden definido como Cesar, es una palabra **


## Tarea 3 · Cifrado simétrico
```
Todos los comandos estan en capturas
```
- **¿Qué algoritmo indica el archivo cifrado?:**
- ** Algoritmo: SHA256         
 Hash:
 E15B5989B12EF51914A2E1667CFC9FFFF64F27FBC5B2660DAFBF5EE1853B1230**

![tarea3](tarea3.png)

## Tarea 4 · Integridad
| Archivo | SHA-256 | ¿Coincide? |
|---|---|---|
| presupuesto_1.txt | | |
| presupuesto_2.txt | | |
| presupuesto_3.txt | | |

- **Presupuesto auténtico:**
- **Qué se ha modificado en los otros:**
- **Propiedad del hash y por qué otro canal:**

![tarea4](tarea4.png)

## Tarea 5 · Mensaje cifrado y firmado
```
(comandos usados)
```
- **Huella de la clave del profesor/a:**  ¿Coincide con la de la pizarra? Sí / No
- **Clave usada para cifrar:**
- **Clave usada para firmar:**
- **Clave con la que el profesor/a descifra:**
- **Clave con la que el profesor/a verifica la firma:**

![tarea5](tarea5.png)
