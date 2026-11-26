# 🧵 Guía de Confección E-Textil y Costura

Esta guía documenta el procedimiento físico de intervención del arnés canino comercial, la elaboración de bolsillos de protección para la electrónica y el ruteo seguro de las pistas con hilo conductor de acero.

---

##  Materiales e Insumos de Confección

| Insumo | Cantidad | Función en la Prenda |
| :--- | :---: | :--- |
| **Hilo conductor de acero (3 cabos)** | 2–3 metros | Creación de las pistas eléctricas cosidas |
| **Esmalte transparente / Siliona Caliente** | 1 frasco | Aislamiento dieléctrico de cruces de hilo |
| **Aguja de costura manual** | 1 unidad | Cosido del hilo de acero y fijación de módulos |
| **Masking Tape** | 1 unidad | Aislamiento de hilo

---

##  Paso a Paso del Montaje Físico

### 1. Ruteo de Pistas de Hilo Conductor
1. Utilizar puntadas continuas y ajustadas para reducir la resistencia eléctrica del hilo de acero.
2. Mantener una **distancia mínima de $1\text{ cm}$** entre pistas paralelas para prevenir cortocircuitos durante el movimiento del animal.
3. Pasar las líneas del bus $I^2C$ ($SDA$ y $SCL$) por el lateral opuesto a las líneas de alimentación ($VCC$ y $GND$).

![Ruta Hilo Conductor](/imagenes/Ruta_Costura.jpeg)

### 2. Aislamiento y Protección Dieléctrica
1. Cubrir todos los nudos y terminales de los componentes cosidos con una gota de esmalte de uñas transparente o silicona caliente.
2. Aplicar barniz textil en los puntos donde las líneas deban cruzarse inevitablemente.

![Proteccion Dieléctrica](/imagenes/Proteccion_Dielectrica.jpeg)

### 3. Aislamiento Hilo
1. Identificar donde se tocan los hilos en Lilypad.
2. Colocar el Masking Tape entre medio de esos hilos para que no hayan cortocircuitos.

![Aislamiento Hilo](/imagenes/Aislamiento_Hilo.jpeg)

---

## Mantenimiento y Lavado

* **Antes de lavar:** Desconectar y retirar la batería LIR2032.
* **Método de lavado:** Lavar a mano con agua fría y detergente suave. No usar secadora.
* **Secado:** Asegurarse de que el hilo conductor esté 100% seco antes de reinsertar la batería para evitar la corrosión por electrólisis.

---

🔗 **Navegación:**  
* ⬅️ [Volver a la Guía de Conexiones Eléctricas](Conexiones.md)  
* 🏠 [Volver al Inicio](../README.md)
