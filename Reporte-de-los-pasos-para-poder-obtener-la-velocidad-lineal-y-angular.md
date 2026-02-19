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

```
syms th1(t) th2(t) th3(t)
syms l1 l2 l3 real
```

- Ángulos articulares θ1, θ2, θ3  
- Longitudes de los eslabones  
- Tiempo  
Esto permite obtener expresiones generales sin valores numéricos.

---

### 2. Configuración del tipo de juntas

Se define el tipo de cada articulación del robot:

`RP = [0 0 0];`

- `0` → Rotacional  
- `1` → Prismática  

Aquí ambas juntas son rotacionales.

---

### 3. Coordenadas generalizadas

Se crean las variables articulares del robot:

```
Q= [th1, th2];
```

Esto representa las coordenadas generalizadas del sistema.
---

### 4. Velocidades generalizadas

Se calculan las velocidades articulares derivando respecto al tiempo:

```
Qp = diff(Q, t);
```

Esto permite obtener las velocidades generalizadas del robot.

---

### 5. Grados de libertad

Se determina el número de grados de libertad del robot:

```
GDL = size(RP, 2);
```

---

### 6. Modelado cinemático mediante matrices homogéneas

Para cada articulación se construyen:

- Vector de posición  
- Matriz de rotación  
- Matriz homogénea local  

Ejemplo de la junta 1:

```
P(:,:,1) = [l1*cos(th1); l1*sin(th1); 0];

R(:,:,1) = [cos(th1) -sin(th1)  0;
            sin(th1)  cos(th1)  0;
            0         0         1];
```

Posteriormente se multiplican para obtener la transformación global del robot.

---
### 7. Inicialización de matrices homogéneas

Se inicializan:

- Transformaciones homogéneas locales y globales  
- Posiciones y rotaciones respecto al marco inercial  

```matlab
A(:,:,GDL) = simplify([R(:,:,GDL) P(:,:,GDL); Vector_Zeros 1]);
T(:,:,GDL) = simplify([R(:,:,GDL) P(:,:,GDL); Vector_Zeros 1]);
```

---

### 8. Transformaciones globales

Se calculan las matrices de transformación homogénea globales y la posición/orientación de cada eslabón:

```
T(:,:,i)  = T(:,:,i-1) * A(:,:,i);
PO(:,:,i) = T(1:3,4,i);
RO(:,:,i) = T(1:3,1:3,i);
```

---
### 9. Cálculo del Jacobiano diferencial

Se calcula derivando la posición del efector final respecto a cada variable articular:

```matlab
Jv11 = functionalDerivative(PO(1,1,GDL), th1);
Jv12 = functionalDerivative(PO(1,1,GDL), th2);
```

Esto permite obtener el Jacobiano lineal mediante derivadas parciales.

### 10. Cálculo del Jacobiano analítico

Se calcula utilizando:

- Productos cruz  
- Ejes de rotación de cada articulación  

Se obtienen:

```
Jv_a(:,k) = cross(RO(:,3,k-1), PO(:,:,GDL) - PO(:,:,k-1));
Jw_a(:,k) = RO(:,3,k-1);

V = Jv_a * Qp';
W = Jw_a * Qp';
```

Se obtienen:

- Jacobiano lineal  
- Jacobiano angular  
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