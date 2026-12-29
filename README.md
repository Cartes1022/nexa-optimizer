# NEXA Optimizer
<img width="1344" height="756" alt="logo" src="https://github.com/user-attachments/assets/467d78a1-8970-46a7-bf54-0248fa9d0c59" />

Optimizador de rendimiento para gaming en Windows con diagnóstico del equipo, plan recomendado, copias de seguridad automáticas y reversión real de cada cambio.

NEXA analiza tu hardware, detecta el cuello de botella y el plan que mejor encaja con tu PC (gama baja, media, alta o entusiasta; escritorio o portátil) y te deja revisar ajuste por ajuste qué se va a aplicar antes de tocar nada. Ningún ajuste sensible (Game Bar, Game Pass/Xbox, impresora, Bluetooth, búsqueda de Windows, apps en segundo plano, efectos visuales…) se desactiva sin tu confirmación explícita.


## Lo que hace
- **Diagnóstico automático**: GPU principal (ignora gráficas integradas y virtuales como Parsec), CPU, RAM (capacidad, módulos y velocidad), disco del sistema (SSD/HDD/NVMe, espacio libre), Windows y si el equipo es portátil.
- **Puntuación y cuello de botella**: notas orientativas de 0 a 100 por componente, detección del límite principal y avisos honestos (por ejemplo, un solo módulo de RAM o Windows instalado en HDD).
- **Tres planes**:
  - **Equilibrado** — el más seguro; solo pregunta por capturas y efectos visuales.
  - **FPS Competitivo** — más agresivo; propone desactivar Game Bar, apps en segundo plano, efectos visuales y servicios Xbox, y añade prioridad de CPU y red.
  - **Calidad Total** — para quien graba, transmite o trabaja en el mismo PC; conserva Game Bar, efectos visuales, impresora, Bluetooth y servicios Xbox.
- **Compatibilidad por ajuste**: cada ajuste indica si es compatible con tu equipo, si lo recomendamos y por qué (HAGS solo en GPU dedicada moderna, búsqueda de Windows solo se propone en HDD, SysMain no se recomienda en HDD, Fax solo si el servicio existe…).
- **331 ajustes reales** repartidos en 10 categorías: juegos y GPU, energía y latencia, interfaz y fondo, servicios opcionales, red, privacidad, almacenamiento y memoria, entrada y accesibilidad, tareas programadas y sistema y arranque.
- **Interfaz adaptada a tu PC**: detecta si es escritorio o portátil (con selector manual), oculta los ajustes que no aplican, marca en verde los que ya están activos («Ya está activo en tu PC»), separa `latencia Wi-Fi/red` de `input lag` y muestra un recordatorio con los ajustes que cambian Store, Xbox, impresora o Bluetooth antes de aplicar.
- **Estimación orientativa de FPS** a 1080p para 8 juegos, con ganancias realistas y limitadas (nunca más de ~14 %). No es un benchmark.
- **Copias de seguridad**: una copia JSON antes de cada aplicación de cambios, copias manuales cuando quieras y una red de seguridad automática antes de restaurar.
- **Reversión real**: al revertir se restauran los valores exactos que tenía tu PC (valores de registro, tipo de inicio de servicios, plan de energía activo, ajustes TCP). Si un ajuste ya estaba activo antes de NEXA y no hay copia previa, se revierte con valores seguros predeterminados de Windows. Si NEXA aplicó un ajuste que antes estaba a medias (estado parcial), deshacerlo devuelve exactamente ese estado parcial, no los valores por defecto.

<img width="1442" height="921" alt="Home" src="https://github.com/user-attachments/assets/b50432df-7f34-4645-b054-0d32126eaabe" />


## Seguridad y reversibilidad

- Al abrir la app **no se modifica nada**: el análisis es de solo lectura.
- **Aplicar, revertir, crear puntos de restauración y restaurar requieren administrador.** La app arranca en «Modo análisis» y, cuando pides aplicar, te ofrece reiniciarse con permisos de administrador (UAC de Windows). Si cancelas el aviso, no se toca nada.
- **Decisiones explícitas**: los ajustes sensibles aparecen como propuesta y bloquean el botón Aplicar hasta que respondes «Sí, lo necesito» (no se toca) o «No lo uso» (se aplica). Lo que ya tenías activo antes de decidir se acepta automáticamente para no preguntarte por algo que ya estaba desactivado.
- **Nada se aplica sin copia**: antes de modificar Windows se captura y guarda el estado anterior exacto de cada ajuste implicado. Cada copia se puede restaurar más tarde y, antes de restaurar, se guarda automáticamente una instantánea del estado actual como red de seguridad.
- **Confirmación antes de aplicar**: el diálogo final lista qué se aplicará y qué se revertirá, avisa de los ajustes que necesitan reinicio, recuerda que se creará una copia y pide confirmar los ajustes sensibles (Store, Xbox, impresora, Bluetooth, etc.).
- **Reinicio como administrador**: funciona también en el portable (relanza el `.exe` original, no la copia temporal) y solo cierra la ventana actual cuando la nueva instancia ya arrancó.
- **Toggles manuales sensibles**: activar a mano un ajuste que el plan no incluye muestra primero sus consecuencias y qué dejará de funcionar.
- **Punto de restauración opcional de Windows**: se puede activar en Ajustes. Si Windows no lo crea (por ejemplo, si la Protección del sistema está desactivada), la copia interna de NEXA se guarda igualmente y se avisa del resultado.
- **Sin telemetría ni red**: NEXA no envía datos a ningún servidor. Las copias son archivos JSON legibles guardados en tu equipo.
- No se tocan Windows Defender, Firewall, Windows Update ni componentes del sistema más allá de los 331 ajustes documentados en `shared/catalog.js`.

### Dónde se guardan los datos

En `%APPDATA%\NEXA Optimizer\`:

- `settings.json` — preferencias (`autoRestorePoint`), decisiones y ajustes manuales recordados por plan.
- `backups\bk-AAAAMMDD-HHMMSS-xxxx.json` — copias de seguridad completas.

Puedes abrir la carpeta desde **Ajustes → Tus datos → Abrir carpeta de copias**. Las copias están pensadas para restaurarse desde NEXA; no se sincronizan entre equipos.

## Requisitos

- Windows 10 (build 19041 o superior) o Windows 11, 64 bits.
- Permisos de administrador solo para aplicar, revertir, crear el punto de restauración o restaurar. El análisis y las copias manuales funcionan sin privilegios.
- Para desarrollar: Node.js 20 o superior (probado con Node 26) y npm.

## Uso

### Con el instalador o el portable

Los artefactos están en `release\`:

- `NEXA-Optimizer-2.x.x-x64.exe` — instalador NSIS (permite elegir carpeta, crea accesos directos y desinstalador; admite actualización automática).
- `NEXA-Optimizer-2.x.x-portable.exe` — versión portable; se extrae a una carpeta temporal y se ejecuta sin instalar.

Ambos están sin firmar (no hay certificado de código configurado), así que Windows SmartScreen puede mostrar un aviso la primera vez («Más información → Ejecutar de todas formas»).

Flujo recomendado:

1. Abre NEXA y espera al diagnóstico.
2. Revisa el plan recomendado en **Inicio** y pulsa **Preparar plan recomendado**.
3. En **Optimizar**, elige plan si quieres, responde las decisiones pendientes y revisa los toggles. La columna derecha resume qué se aplicará, qué se revertirá y el impacto estimado.
4. Pulsa **Aplicar** y acepta el aviso de administrador si aparece. Revisa el resultado.
5. Reinicia Windows si la app avisa de que algún ajuste lo necesita.
6. Si algo no te convence, ve a **Copias** y restaura la copia previa. La app avisará de que el reinicio puede ser necesario para que algunos ajustes se noten del todo.
