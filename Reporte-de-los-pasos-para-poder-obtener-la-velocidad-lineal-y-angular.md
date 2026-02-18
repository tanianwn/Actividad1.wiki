# Reporte de la obtención de la Velocidad Lineal y Angular de un Robot Planar de 3 GDL
<img width="445" height="546" alt="image" src="https://github.com/user-attachments/assets/c205c19f-1fca-46fc-963d-f08a790a302f" />
https://www.researchgate.net/figure/Figura-1-Robot-subactuado-de-tres-grados-de-libertad_fig1_267239031

---

## PARTE 1. PROCEDIMIENTO CONVENCIONAL

### 1. Identificar pasos y esquema del robot

El primer paso consiste en identificar las variables del robot planar de **3 grados de libertad (3GDL)**, identificando:

- Las tres articulaciones rotacionales
- La longitud de cada eslabón (l1, l2, l3)
- Los ángulos articulares (θ1, θ2, θ3)

Esto permite visualizar cómo se relacionan las posiciones y orientaciones de cada eslabón

---

### 2. Obtención del vector de traslación

El vector de traslación representa la **posición del extremo del eslabón respecto a un sistema de referencia**.

Se expresa como:

P = [ x ; y ; z ]

Donde:

- **x:** desplazamiento en el eje horizontal  
- **y:** desplazamiento en el eje vertical  
- **z:** desplazamiento perpendicular al plano  

En un robot planar:

- El movimiento ocurre en el plano XY  
- Por lo tanto: **z = 0**

Este vector describe únicamente la **posición del efector final**, sin considerar su orientación.

---

### 3. Construcción de la matriz de transformación homogénea

Para representar simultáneamente posición y orientación, se utiliza la matriz homogénea:

T = [ R  P ; 0 1 ]

Donde:

- **R:** matriz de rotación (3×3)  
- **P:** vector de traslación (3×1)  
- La fila inferior `[0 0 0 1]` permite combinar transformaciones mediante multiplicación matricial.

Esta matriz permite describir completamente la postura del robot en el espacio.

---

### 4. Obtención de la matriz de rotación

La matriz de rotación describe el **giro del eslabón respecto a un eje**.

Para un robot planar:

- Solo existe rotación en el eje Z.

Se utiliza la matriz:

Rz(θ) =  
[ cosθ  -sinθ  0  
  sinθ   cosθ  0  
  0      0     1 ]

Esta matriz representa el cambio de orientación del eslabón sin modificar su posición.

---

### 5. Obtención de velocidades mediante el Jacobiano

Una vez obtenida la posición del efector final, se calcula el **Jacobiano**, que relaciona:

Velocidades articulares con Velocidad del efector final.

Existen dos tipos:

#### Jacobiano lineal
Relaciona velocidades articulares con la velocidad de traslación.

#### Jacobiano angular
Relaciona velocidades articulares con la velocidad de rotación.

Finalmente:

V = Jv * q̇  
W = Jw * q̇  

---

## PARTE 2. PROCEDIMIENTO EN MATLAB

### 1. Definición simbólica de variables

Se definen simbólicamente:

- Ángulos articulares θ1, θ2, θ3  
- Longitudes de los eslabones  
- Tiempo  

``` matlab
syms th1(t) th2(t) th3(t)
syms l1 l2 l3 real 
``` 


Esto permite obtener expresiones generales sin valores numéricos.

---

### 2. Modelado cinemático mediante matrices homogéneas

Para cada articulación se construyen:

- Vector de posición  
- Matriz de rotación  
- Matriz homogénea local  

Posteriormente se multiplican para obtener la transformación global del robot.

---

### 3. Obtención de la posición del efector final

La posición final se obtiene de la última matriz homogénea global:

```PO(:,:,GDL)```

Este vector representa la posición del efector final respecto al marco de referencia inercial.

---

### 4. Cálculo del Jacobiano diferencial

Se calcula derivando la posición respecto a cada variable articular.

Esto permite obtener el Jacobiano lineal mediante derivadas parciales.

---

### 5. Cálculo del Jacobiano analítico

Se calcula utilizando:

- Productos cruz  
- Ejes de rotación de cada articulación  

Se obtienen:

- Jacobiano lineal  
- Jacobiano angular  

---

### 6. Obtención de velocidades del efector final

Finalmente se multiplican los Jacobianos por el vector de velocidades articulares:

- Velocidad lineal del efector final  
- Velocidad angular del efector final  

---

## Notas sobre los 3 GRADOS DE LIBERTAD

El robot posee **3 grados de libertad**, lo cual implica:

- Existen tres variables articulares independientes  
- El Jacobiano es una matriz de tamaño 3×3  

En el código esto se refleja en:

- El vector RP = [0 0 0]  
- La dimensión de matrices P, R y T  
- El cálculo del Jacobiano con tres columnas  

Si el robot tuviera más grados de libertad, únicamente aumentaría el tamaño de estas matrices, manteniendo el mismo procedimiento.

---

## Conclusión
El análisis desarrollado estableció el vínculo entre las velocidades de las articulaciones y el efector final. A través del modelado cinemático, el uso de matrices de transformación y el cálculo de la matriz Jacobiana, se logró transicionar de un análisis posicional a uno de velocidad (lineal y angular). Este procedimiento representa un pilar esencial en el estudio cinemático diferencial de robots manipuladores.