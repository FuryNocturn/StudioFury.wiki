# 🚌 Concepto SF_LINK (Charged Bus)

El **SF_LINK** es el sistema nervioso de Studio Fury. En flujos de trabajo estándar de ComfyUI, los cables se multiplican exponencialmente (un cable para el Modelo, otro para CLIP, otro para VAE, otro para el Prompt...). 

**SF_LINK** soluciona esto empaquetando todo en un solo flujo "cargado".

### 🛠️ ¿Cómo funciona?
Cuando inicias un proyecto con el `Project Manager`, creas un **Bus**. Este bus viaja a través de los nodos recolectando y entregando información:

1. **Carga Inicial:** El `Project Manager` inyecta el CLIP y el VAE base.
2. **Acumulación:** Cada nodo `Add Entity` añade un "pasajero" al bus (un personaje con su prompt y su formato).
3. **Ejecución:** El `Director Engine` lee todo el bus y genera los activos en secuencia.

### 💎 Ventajas
* **Orden Total:** Reduce el cruce de cables en un 80%.
* **Consistencia:** Todos los nodos usan exactamente el mismo CLIP y VAE definido al inicio.
* **Escalabilidad:** Puedes añadir 20 personajes al bus simplemente encadenando nodos `Add Entity`.

> **Tip del Pro:** El bus es mutable. Puedes modificar el CLIP en mitad del camino y solo afectará a los nodos que estén "aguas abajo".