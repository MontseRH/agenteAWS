Esto es un cambio despùes del primer commit

# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6

Ahora puedo escribir texto y seria texto normal
Mi texto puede incluir **negritas**, *cursiva* y ***negrita-cursiva***.

Otros estilos interesantes: ~~tachado~~, `codigo en linea`


## Listas:
### Listas no ordenadas:

- Elemento 1
  + Elemento 2
  + Elemento 4
    * Elemento
    * Elemento
  
### Listas Ordenadas:
1. Primer Elemento
   1. Hola
   2. Adios
   3. 
2. Segundo Elemento
3. Tercer Elemento

### Lista de tareas

- [ ] Tarea 1
- [x] TArea 2
- [ ] Tarea 3


### Tablas

| Columna 1      | Columna 2     | Columna 3 |  
| ---------------|---------------|-----------|
| Fila1-Ceda1    | celda 2       | 33        |
| Fila1-Ceda1    | celda 2       | 33        |
| Fila1-Ceda1    | celda 2       | 33        |



| Columna 1      | Columna 2     | Columna 3    |  
| ---------------|---------------|-------------:|
| Fila1-Ceda1    | celda 2       | 33**negrita**        |
| Fila1-Ceda1    | celda 2       | 33        |
| Fila1-Ceda1    | celda 2       | 33        |



### Enlaces

Para [ir a google](https://www.google.es) pula aqui:

### Imágenes

![texto-alternativo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTXDn8TUS0tGETiJzaq73sd55dvBWeIkyVO_4QQ-_9kyA&s=10)

### Citas

> Esta es una cita en Markdown.
>
> Puede abarcar varias líneas y se indica con el símbolo `>`.

### Código

```python
def hola_mundo():
    print("Hola, mundo")
```

```java
public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("Hola, mundo");
    }
}
```

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. HOLA-MUNDO.
       PROCEDURE DIVISION.
           DISPLAY "Hola, mundo".
           STOP RUN.
```

### GRAFICOS

Usando un lenguaje llamado MERMAID! (sirena) podemos ESCRIBIR gráficos.

```mermaid
pie
    title Distribución de tareas
    "Tarea 1" : 40
    "Tarea 2" : 30
    "Tarea 3" : 30
```

```mermaid
graph TD
    A[Tarea 1] --> B[Tarea 2]
    B --> C[Tarea 3]
```

    
   ---


```mermaid 
graph TD
  A[Tarea 1] --> B[TArea 2]
  B --> C[Tarea 3]
```
