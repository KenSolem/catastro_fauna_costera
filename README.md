# 🌊 Catastro Ciudadano de Fauna Marina Varada

Aplicación web gratuita, de código abierto y enfocada en terreno para el levantamiento georreferenciado de aves y mamíferos marinos varados en las costas de Chile.

Este proyecto nace como una **iniciativa individual y ciudadana** frente a la emergencia y los eventos de mortalidad inusual de fauna marina que afectan actualmente a nuestro litoral. Ante la falta de datos estandarizados y oportunos, el objetivo de esta herramienta es facilitar un catastro efectivo, rápido y técnicamente útil que permita dimensionar el problema y entregar evidencia concreta a las autoridades competentes (SAG, Sernapesca, municipios y organizaciones de conservación).

---

## ⚠️ Advertencia Sanitaria (Leer antes de usar)

* **NO toques, muevas ni retires los ejemplares** (riesgo de influenza aviar y otras enfermedades transmisibles).
* Mantén alejadas a personas y mascotas del sector del hallazgo.
* Esta herramienta es de **registro visual y levantamiento de datos**; ante mortalidad masiva o ejemplares vivos desorientados, da aviso directo al **SAG** o **Sernapesca**.

---

## ✨ Características principales

* **100% funcional sin señal (Offline-first):** Una vez abierta en el navegador, opera sin datos móviles en playas, caletas o sectores rocosos. Guarda los registros en caché local y permite subirlos al recuperar conexión.
* **Georreferenciación automática en UTM (WGS84):** Convierte las coordenadas del GPS del teléfono directamente a formato UTM (Zona, Este, Norte y precisión en metros) sin depender de servidores externos.
* **Estampado técnico en la fotografía:**
  * **Barra superior:** Coordenadas UTM, precisión GPS, fecha y hora exacta.
  * **Barra inferior:** Código correlativo, especie identificada, tamaño estimado y estado del ejemplar.
* **Medición por escala en 4 toques:** Permite calibrar el tamaño del ejemplar directamente sobre la foto usando una referencia física.
* **Sugerencia de especies offline:** Al finalizar la medición, la app sugiere automáticamente las especies marinas más probables según el rango de tamaño medido y sus rasgos clave, además de incluir un listado desplegable rápido.
* **Base de datos colaborativa:** Sincroniza los registros con una planilla centralizada (Google Sheets) y respalda las fotos en Google Drive, permitiendo además descargar un archivo **CSV local** compatible con Excel, QGIS y ArcGIS Pro.
* **Registro único de observador:** Solicita nombre y teléfono de contacto una sola vez (guardado en caché del equipo) para validar hallazgos si es necesario.

---

## 📏 ¿Qué necesitas para hacer el levantamiento?

1. **Tu teléfono celular** con el **GPS encendido** y permisos de cámara y ubicación habilitados.
2. **Una referencia de medida:** Lo ideal es llevar una **regla bicromática o cualquier regla/objeto recto de 30 cm, 10 cm o 5 cm** (que son las medidas preconfiguradas en la app para calibrar el tamaño).
   * *¿No tienes una regla a mano en ese momento?* No dejes de registrar el hallazgo: puedes colocar junto al ave (sin tocarla) cualquier objeto cotidiano de tamaño conocido para tener una referencia visual (una tarjeta, una botella, unas llaves, un lápiz, etc.), o simplemente guardar la foto con las coordenadas UTM sin realizar la medición. Lo más importante es no perder el registro del punto.

---

## 📸 Cómo usar la aplicación en terreno

1. **Abre la app antes de salir** (con conexión a internet) para que quede cargada en el navegador e ingresa tu nombre y teléfono de contacto.
2. **Activa el GPS** y espera unos segundos hasta que la precisión en pantalla sea idealmente menor a `±10 m`.
3. **Coloca tu regla u objeto de referencia** cerca del ejemplar, **sin tocarlo**.
4. **Toma la foto desde arriba (ángulo cenital)** abarcando el cuerpo completo y la referencia.
5. **Mide en 4 toques:**
   * Toques 1 y 2: los extremos de tu regla (30, 10 o 5 cm).
   * Toques 3 y 4: cabeza/pico y cola del ejemplar.
6. **Confirma la especie y el estado** (*Fresco*, *Descompuesto* o *Restos*) y presiona **💾 Guardar Foto y Registro**. La imagen estampada se descargará a tu teléfono y el dato quedará en cola.
7. **Sincroniza al volver a tener señal:** Presiona **☁️ Subir** para enviar tus registros al catastro general.

---

## 🔒 Privacidad y permisos

* La aplicación solicita acceso a **Cámara** y **Ubicación (GPS)** únicamente para capturar la evidencia y calcular las coordenadas UTM en tiempo real.
* Los datos del observador (nombre y teléfono) se almacenan localmente en el navegador (`localStorage`) y solo se adjuntan al registro al momento de sincronizar, con el fin exclusivo de trazabilidad técnica del catastro.

---

## 🤝 Colaboración y uso abierto

Este proyecto es de **uso libre y gratuito**. Si eres voluntario, investigador, pescador, vecino o parte de una organización ambiental y quieres sumarte al catastro o adaptar esta herramienta para tu localidad, siéntete libre de usarla, compartirla o proponer mejoras mediante un *Issue* o *Pull Request*.

---

**Autor:** Gonzalo Lemus (`KenSolem`)  
**Licencia:** MIT — Uso libre con fines de conservación, ciencia ciudadana y monitoreo ambiental.
