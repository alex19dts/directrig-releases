# Historial de cambios · Changelog

Qué ha cambiado en cada versión de DirectRig y DirectRig Pro. Desde la 2.0.0, cada versión incluye el texto en inglés al final (*In English*).
Solo se ofrece para descargar la [última versión](https://github.com/alex19dts/directrig-releases/releases/latest), que es gratuita para todas las licencias.

What has changed in each version of DirectRig and DirectRig Pro. From 2.0.0 on, each version has its English text at the end (*In English*).
Only the [latest version](https://github.com/alex19dts/directrig-releases/releases/latest) is available to download. It is free for every license.

---

## [3.5.0] - 2026-12-28

DirectRig también guarda tus sonidos en presets, los mismos que abre DirectRig Pro. Y muchos arreglos para tocar tranquilo: tus cambios vuelven aunque se apague Windows, el audio de Windows se recupera solo y cada preset entra siempre igual. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Presets en DirectRig**: guarda tu plugin con su sonido y su volumen en un preset (**Ctrl+S**) y ábrelo cuando quieras, desde **Archivo**, con **Ctrl+1** a **Ctrl+9** o con el pie (**Preset anterior**, **Preset siguiente** y los cuatro primeros en Control MIDI). El preset tiene su propio botón en la barra, y DirectRig te avisa si vas a dejar uno con cambios sin guardar.
- **El mismo preset en los dos programas**: un preset de DirectRig se abre en DirectRig Pro tal cual, y DirectRig abre los de Pro que llevan un solo plugin. Con doble clic se abre en el programa que tengas abierto o en el de tu licencia.

### Cambiado
- **Cada archivo, una cosa**: un preset (`.drig`) es tu sonido y un perfil (`.drigp`) es tu interfaz de audio, igual en DirectRig y en DirectRig Pro. Los perfiles se abren y se guardan desde el menú **Audio**, igual que los presets desde **Archivo**, y ya no llevan ni el plugin ni el volumen: cambiar de interfaz no cambia tu sonido. Los que lo llevaban lo pasan solos, con su volumen, a un preset con el mismo nombre la primera vez que abres el programa, y los pedales que cargaban un perfil abren ahora el preset del mismo puesto.
- **Los mismos menús en los dos programas**: mismo orden, mismos nombres y mismos atajos. La interfaz se elige solo en su botón de la barra. DirectRig Pro gana en el menú **Audio** Safe Mode (**Ctrl+Shift+M**), reiniciar el motor (**Ctrl+R**), silenciar (**Ctrl+M**) y bypass (**Ctrl+Shift+B**), y en **Presets guardados** salen hasta 40.
- **Plugins en otra carpeta**: añádela en el gestor de plugins y se escanea sola. En DirectRig desaparece el botón de los tres puntos, que cargaba un plugin sin apuntarlo en la lista: sus presets no se podían volver a abrir.

### Corregido
- **Muchos presets (Pro)**: con más de 30 presets guardados, elegir un perfil de audio en el menú abría un preset. Con muchos más, les pasaba también a otras órdenes del menú.
- **Apagar o reiniciar Windows con el programa abierto** ya no pierde lo que no habías guardado: al volver está como lo dejaste, y Windows recupera su plan de energía.
- **Si el programa se cierra de golpe** (por ejemplo, por un plugin), al abrirlo vuelve con tus cambios: se guarda una copia cada dos minutos mientras haya algo sin guardar. No cambia el archivo de tu preset.
- **Portátiles y pantallas pequeñas**: las ventanas de Ajustes, Control MIDI y Gestor de plugins caben siempre enteras. En un portátil Full HD al 150 %, los botones del Modo Bunker quedaban fuera de la pantalla.
- **Audio de Windows (WASAPI)**: tras un tropiezo de la entrada, el retraso que quedaba (30 ms o más) ya no se queda hasta reiniciar el audio: se corrige solo en unos segundos, sin cortes. La latencia que ves lo cuenta.
- **Audio de Windows (WASAPI)**: si la entrada no se puede abrir, ahora te dice por qué y qué hacer. Antes solo había silencio.
- **Gestor de plugins**: los favoritos y las carpetas que cambias durante un escaneo se conservan, y al detenerlo lo dice.
- **Cada preset entra siempre igual (Pro)**: al volver a un preset suena el snapshot con el que lo guardaste. Antes, si seguía en memoria, volvía al último que habías usado, y si no, al guardado. Tus cambios sin guardar siguen en su snapshot.
- **Si falta un plugin (Pro)**, el sonido pasa por donde estaba, como si estuviera en bypass, en vez de quedarse el preset mudo. El aviso con su nombre sale también al cambiar con el pie.
- **Tecla mantenida (Pro)**: un atajo que dejas pulsado cuenta una sola vez. Antes, **Ctrl+M** mantenido podía acabar sin silenciar.
- **Banco siguiente (Pro)** ya no pierde una pisada después de pedir un banco vacío.
- **Volver tras soltar la interfaz**: **Ctrl+R** abre otra vez la que soltaste con **Ctrl+Shift+D**. Antes no hacía nada.
- **Siempre visible** funciona a la primera con cualquier plugin, y DirectRig lo recuerda aunque se cierre de golpe.
- **Optimizar Windows** ya no cambia el modo de interrupción (MSI) de tus tarjetas, solo el núcleo que las atiende. Si una versión anterior lo cambió, vuelve a su valor la próxima vez que pulses **Aplicar cambios** o **Revertir todo**.
- **Modo Bunker**: si se va la luz con el Bunker encendido, al volver a Windows DirectRig te pide permiso y devuelve la red y los servicios. También reanuda los programas que había puesto en pausa. Si lo apagas mientras aún se está encendiendo, se apaga del todo.
- **Igualar volumen (Pro)** mide todos los presets sin el Máster y cuenta bien las salidas mono, que antes medía 3 dB de más.
- **Looper (Pro)**: las capas grabadas a media velocidad ya no se quedan mudas al cambiar la memoria o la frecuencia.
- **Captura (Pro)**: un archivo `.nam` incompleto da siempre su aviso y nunca se intenta usar.
- **Audio de Windows (WASAPI)**: si Windows corta la salida, por ejemplo al cambiar el formato en su panel, el sonido vuelve solo en un par de segundos.
- **Cambiar de preset con el pie mientras hay un cuadro abierto (Pro)**: el preset nuevo suena al momento, y al aceptar el cuadro no se guarda ni se cambia nada en él. DirectRig te lo dice.
- **Cerrar el programa con un cuadro o un menú abierto** ya no puede acabar en un cierre con error: primero se cancela el cuadro y luego se guarda la sesión.
- **Máster (Pro)**: las ventanas de sus plugins siguen abiertas al cambiar de preset.
- **Varias pantallas (Pro)**: la ventana vuelve a la pantalla de la izquierda o de arriba donde la dejaste. Si esa pantalla ya no está, se abre en la principal.
- **Archivos dañados**: un preset cortado, una copia de seguridad manipulada o un WAV que miente sobre su tamaño dan un aviso claro. En un perfil de audio dañado, los números que no pueden ser se ignoran.
- **Si un plugin cierra el programa**, el registro dice cuál fue, también cuando el plugin se rinde solo, que antes no dejaba rastro. Ayuda a soporte a encontrar la causa a la primera.
- **El patcher (Pro)** se dibuja otra vez solo si la tarjeta gráfica se reinicia.

### In English

DirectRig saves your sounds in presets too, the same ones DirectRig Pro opens. And many fixes so you can play with peace of mind: your changes come back even if Windows shuts down, Windows audio recovers by itself and every preset always comes in the same way. Free update: your license works just the same.

**Added**
- **Presets in DirectRig**: save your plugin with its sound and its volume in a preset (**Ctrl+S**) and open it whenever you want, from **File**, with **Ctrl+1** to **Ctrl+9** or with your foot (**Previous preset**, **Next preset** and the first four in MIDI Control). The preset has its own button on the bar, and DirectRig warns you if you are about to leave one with unsaved changes.
- **The same preset in both programs**: a preset from DirectRig opens in DirectRig Pro as it is, and DirectRig opens the ones from Pro that have a single plugin. A double click opens it in the program you have open or in the one of your license.

**Changed**
- **Each file, one thing**: a preset (`.drig`) is your sound and a profile (`.drigp`) is your audio interface, the same in DirectRig and in DirectRig Pro. Profiles are opened and saved from the **Audio** menu, just like presets from **File**, and no longer carry the plugin or the volume: changing interface does not change your sound. The ones that did move it on their own, with its volume, to a preset with the same name the first time you open the program, and the pedals that loaded a profile now open the preset in the same place.
- **The same menus in both programs**: same order, same names and same shortcuts. The interface is chosen only in its button on the bar. DirectRig Pro gains, in the **Audio** menu, Safe Mode (**Ctrl+Shift+M**), restarting the engine (**Ctrl+R**), mute (**Ctrl+M**) and bypass (**Ctrl+Shift+B**), and **Saved Presets** lists up to 40.
- **Plugins in another folder**: add it in the plugin manager and it is scanned at once. In DirectRig, the three-dots button is gone: it loaded a plugin without adding it to the list, so its presets could not be opened again.

**Fixed**
- **Many presets (Pro)**: with more than 30 saved presets, choosing an audio profile in the menu opened a preset. With many more, it also happened to other menu commands.
- **Turning off or restarting Windows with the program open** no longer loses what you had not saved: when you come back it is as you left it, and Windows gets its power plan back.
- **If the program closes suddenly** (because of a plugin, for example), it opens again with your changes: a copy is kept every two minutes while something is unsaved. The file of your preset does not change.
- **Laptops and small screens**: the Settings, MIDI Control and plugin manager windows always fit. On a Full HD laptop at 150 %, the Bunker Mode buttons were off the screen.
- **Windows audio (WASAPI)**: after a hiccup of the input, the delay that was left (30 ms or more) no longer stays until the audio is restarted: it corrects itself in a few seconds, without gaps. The latency you see counts it.
- **Windows audio (WASAPI)**: if the input cannot be opened, it now tells you why and what to do. Before, there was only silence.
- **Plugin manager**: the favourites and folders you change during a scan are kept, and stopping it says so.
- **Every preset comes in the same way (Pro)**: going back to a preset plays the snapshot you saved it with. Before, if it was still in memory it came back to the last one you had used, and otherwise to the saved one. Your unsaved changes stay in their snapshot.
- **If a plugin is missing (Pro)**, the sound goes through where it was, as if it were bypassed, instead of leaving the preset silent. The notice with its name also shows when you change with your foot.
- **A key held down (Pro)**: a shortcut you keep pressed counts only once. Before, holding **Ctrl+M** could end up not muting.
- **Next bank (Pro)** no longer loses a press after asking for an empty bank.
- **Coming back after releasing the interface**: **Ctrl+R** opens again the one you released with **Ctrl+Shift+D**. Before, it did nothing.
- **Always on Top** works the first time with any plugin, and DirectRig remembers it even if it closes suddenly.
- **Optimize Windows** no longer changes the interrupt mode (MSI) of your cards, only the core that serves them. If an earlier version changed it, it goes back to its value the next time you press **Apply Changes** or **Revert Everything**.
- **Bunker Mode**: if the power goes out with the Bunker on, when you come back to Windows DirectRig asks for permission and gives back the network and the services. It also resumes the programs it had paused. If you turn it off while it is still turning on, it turns off completely.
- **Match volume (Pro)** measures every preset without the Master and counts mono outputs properly: before, they measured 3 dB too much.
- **Looper (Pro)**: layers recorded at half speed no longer go silent when you change the memory or the sample rate.
- **Capture (Pro)**: an incomplete `.nam` file always tells you, and is never used.
- **Windows audio (WASAPI)**: if Windows cuts the output, for example when its format is changed in the Windows panel, the sound comes back by itself in a couple of seconds.
- **Changing the preset with your foot while a dialog is open (Pro)**: the new preset sounds at once, and accepting the dialog does not save or change anything in it. DirectRig tells you.
- **Closing the program with a dialog or a menu open** can no longer end in a crash: the dialog is cancelled first and then the session is saved.
- **Master (Pro)**: the windows of its plugins stay open when you change preset.
- **Several screens (Pro)**: the window goes back to the screen on the left or above where you left it. If that screen is not there any more, it opens on the main one.
- **Damaged files**: a preset that was cut, a backup that was tampered with or a WAV that lies about its size give a clear message. In a damaged audio profile, the impossible numbers are ignored.
- **If a plugin closes the program**, the log says which one, also when the plugin gives up by itself, which left no trace before. It helps support find the cause at once.
- **The patcher (Pro)** is drawn again by itself if the graphics card restarts.

## [3.4.0] - 2026-12-27

Un Máster para todos tus presets, un ecualizador propio y un Looper nuevo, con sus capas una a una. Además, la cola de cada preset a tu gusto, dos IR en un módulo y un medidor mucho más completo. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Máster (Pro)**: un segundo patcher a la derecha, por el que pasan todos tus presets justo antes de salir. Pon ahí una vez el ecualizador de la sala, el compresor o el limitador, y vale para todo el concierto. Pulsa **F9** o **« Máster** para verlo o esconderlo: escondido sigue sonando. No cambia al cambiar de preset, de banco ni de setlist, y tiene sus propios presets, que también puedes cambiar con el pie.
- **Máster: cada salida, la suya**: si un preset sale por la 3 y otro por la 5-6, cada salida pasa por su propia copia, con los mismos ajustes. La cola del preset anterior termina por donde sonaba, sin mezclarse. Abajo se lee qué salidas lo usan y cuánta latencia añade.
- **Máster: Pre-fade o Post-fade**: con **Pre-fade** el volumen y el mute de Salidas van después del Máster; con **Post-fade**, antes. Se guarda con cada preset del Máster.
- **Ecualizador (Pro)**: módulo nuevo, para añadir en el patcher o con clic derecho en un cable. Ocho puntos que arrastras con el ratón, con lo que suena dibujado detrás: corte de graves y de agudos (12 o 24 dB por octava), graves, agudos y cuatro puntos libres. La rueda cambia el Q y el doble clic apaga o enciende un punto. No añade latencia. Se guarda con el preset y con cada snapshot, y tiene sus propios presets: siete para empezar y los que tú guardes.
- **Panel nuevo del Looper (Pro)**: haz doble clic en el módulo. Una rueda enseña la onda del bucle y por dónde va, y al lado están el botón grande, **Pausa**, **Deshacer capa** y **Borrar**. Debajo, el volumen y los filtros. La cuenta atrás se ve en grande. Todo lo demás está en **Ajustes**. En el patcher queda la rueda: un clic graba, toca o añade una capa.
- **Las capas del Looper, una a una (Pro)**: el panel tiene la lista de capas, cada una con su onda. Puedes cambiar el volumen de cualquiera, silenciarla o borrarla sin tocar las demás. Cada vez que pisas para añadir se graba una capa nueva desde ese momento. Caben 8. En **Ajustes › Al llegar a 8 capas** eliges qué pasa al grabar otra: **Unir las 2 más antiguas**, que siguen sonando como una sola, o **No grabar más**, y te avisa. Al cerrar el programa se guardan ya mezcladas.
- **Looper: empezar al tocar (Pro)**: en **Ajustes**, elige **Al tocar** y la grabación empieza con tu primera nota, con el ataque entero. El control **Umbral** separa el ruido de la nota, y enseña lo que entra ahora.
- **Looper: media velocidad, al revés, una vez y duplicar (Pro)**: el bucle puede sonar a mitad de velocidad en el mismo tono, hacia atrás, o una sola vez al pisar. **Duplicar** lo hace el doble de largo para que añadas capas distintas en cada mitad. Puedes grabar encima de todas las maneras. Con el bucle por compases, el cambio espera al compás. Cada función tiene su acción en la pestaña **Looper** de Control MIDI.
- **La cola, en cada preset (Pro)**: haz clic derecho en un preset y elige en **Cola al salir del preset** cuántos segundos sigue sonando al cambiar a otro, o ninguno. Los presets que no tienen la suya usan la general, en el menú **Directo**. Sin cola, el ordenador trabaja menos en el cambio. Se guarda con el preset y va con él al duplicarlo o exportarlo.
- **Fundido progresivo de la cola (Pro)**: marca **Fundido progresivo desde la mitad** en la cola de un preset o en la general. La cola del preset anterior empieza a bajar a la mitad de su tiempo, sin que se note el principio, y al final ya no se oye. Pensado para cadenas con un delay o una reverb que durarían muchos segundos o minutos. Viene desmarcado.
- **Knee en la puerta de ruido (Pro)**: el control **Knee** redondea la curva alrededor del threshold, y la puerta deja de actuar de golpe. Se ve en el dibujo. **Suave**, **Normal** y **Seca** están ahora con **Hard knee**, como hasta ahora, y con **Soft knee**. Tus presets suenan igual hasta que lo toques.
- **Medidor con ajustes propios**: el botón **Ajustes** del medidor grande tiene **Escala** (cuánto sitio ocupan en la barra los niveles bajos), **Picos arriba** (de 0,2 a 20 segundos, o siempre) y **RMS AES17**, que suma 3 dB. Cada entrada, cada salida y cada módulo Medidor guarda los suyos, y el medidor pequeño los sigue.
- **Congelar el medidor**: el botón **Congelar** deja quietos el medidor grande y el pequeño de ese punto para leerlos con calma. Lo que suena mientras tanto no cuenta en la medida. **Reiniciar** borra ahora también los picos del pequeño.
- **Comparar presets con el medidor**: suena el preset que te gusta de volumen, pulsa **Fijar referencia** y cambia a otro. Debajo de cada cifra ves cuántos dB está por encima o por debajo, y una línea en las barras marca el nivel de la referencia. La medida empieza de nuevo con cada preset.
- **Pico real y último minuto en el medidor**: en **Ajustes**, **Pico real (True Peak, dBTP)** cuenta también los picos que quedan entre dos muestras, que son los que saturan al convertir o al pasar a MP3. **Ver el último minuto** enseña cómo ha ido el nivel.
- **Dos IR en un mismo módulo (Pro)**: en el panel del IR, **Añadir un segundo IR** y el control **IR 1 / IR 2** los mezcla, como dos micrófonos delante de la caja. El programa los pone a tiempo para que no se resten graves entre ellos, y con **Mismo volumen** la mezcla suena igual de fuerte en cualquier punto. Usa el doble de CPU que uno solo.
- **Fase y longitud del IR (Pro)**: **Invertir fase**, también solo para el segundo, y **Longitud**, que recorta el final de la respuesta: con menos milisegundos se oye menos sala.
- **Graves, medios y agudos en la Captura (Pro)**: tres controles en su panel, de −12 a +12 dB, después del ampli. A cero no cambian nada. Se guardan con cada snapshot.

### Cambiado
- **El módulo Cabina se llama ahora IR (Pro)**, que es como lo llama todo el mundo. Funciona igual, y los que ya tienes en tus presets conservan su nombre.

### Corregido
- **Volver a un preset mientras su cola se apagaba (Pro)**: lo que quedaba de la cola volvía de golpe a todo volumen y podía sonar un clic.
- **Filtros del bucle en el Looper (Pro)**: al volver a encender un filtro se colaba un resto muy flojo del sonido de antes.
- **El bucle al cambiar de preset o de banco (Pro)**: seguía a tiempo, pero podía sonar un clic en el cambio. Ahora pasa de uno a otro sin corte.
- **Pantalla de carga al cambiar de banco y de preset (Pro)**: podía salir un momento aunque todo estuviera ya en memoria.
- **Presets con su propio volumen (Pro)**: al entrar sonaban un instante a su volumen de fábrica y luego bajaban o subían al suyo.
- **Volver a un preset con su cola sonando (Pro)**: a veces faltaba un trozo muy corto de la cola.
- **Notas MIDI al cambiar de banco (Pro)**: una nota tocada justo en el cambio podía no llegar al banco nuevo.
- **Looper (Pro)**: una grabación que llenaba toda la memoria podía cerrar el programa. Pisar un poco antes del primer tiempo ya no espera un compás de más, una capa grabada justo después de deshacer otra se oye, cancelar la cuenta la para también en el clic, la cuenta atrás ya no empieza en 5, y el primer tiempo se graba entero también con plugins de latencia detrás del Looper.
- **Botón del Looper en un preset sin su módulo (Pro)**: ya no empieza una grabación ni una capa en silencio. Avisa, y el bucle que tengas no cambia. El aviso se ve también al pisar un pedal: antes lo tapaba el mensaje del MIDI.
- **Clic (Pro)**: al cambiar el tempo, el compás o la frecuencia podía quedarse callado unos segundos. Ahora sigue en su sitio.
- **Punto de conexión (Pro)**: poner un delay, o cambiar de tipo mientras tocas, ya no hace clic.
- **Puerta de ruido (Pro)**: pasar de «Seca» a «Normal» o «Suave» ya no la abre un momento.
- **Captura e IR (Pro)**: si falta su archivo, el sonido pasa sin cambios, también con los mandos movidos. Un `.wav` dañado ya no puede cerrar el programa.
- **Igualar volumen de los presets (Pro)**: medía mal los presets con salida en mono.
- **Salida en un solo canal**: los medidores, el Audio Log y la curva de respuesta usan el canal que suena, no el 1. En mono, el pico es el que sale de verdad.
- **Afinador (Pro)**: con la entrada en mono ya no escucha también la segunda entrada.
- **Snapshots (Pro)**: al silenciar un cable añadido después de crearlos, cambiaba en todos. El botón Bypass usa ya los volúmenes del snapshot activo.
- **Curva de respuesta y latencia (Pro)**: la latencia de arriba cuenta los plugins también con el PDC apagado, el volumen del bucle ya no altera la curva, y algunos filtros ya no salen con la fase al revés.

### In English

A Master for all your presets, an equalizer of our own and a new Looper, with its layers one by one. Also, the tail of each preset your way, two IRs in one module and a far more complete meter. Free update: your license works just the same.

**Added**
- **Master (Pro)**: a second patcher at the right, that all your presets go through just before leaving. Put the equalizer for the room, the compressor or the limiter there once, and it serves for the whole show. Press **F9** or **« Master** to see it or hide it: hidden, it keeps sounding. It does not change with the preset, the bank or the setlist, and it has its own presets, which you can also change with your foot.
- **Master: one for each output**: if a preset leaves through output 3 and another one through 5-6, each output goes through its own copy, with the same settings. The tail of the previous preset ends where it was sounding, without mixing. At the bottom you read which outputs use it and how much latency it adds.
- **Master: Pre-fade or Post-fade**: with **Pre-fade** the volume and mute of Outputs come after the Master; with **Post-fade**, before it. It is saved with each Master preset.
- **Equalizer (Pro)**: a new module, to add in the patcher or by right-clicking a cable. Eight points that you drag with the mouse, with the sound drawn behind: low and high cut (12 or 24 dB per octave), low, high and four free points. The wheel changes the Q and a double click turns a point off or on. It adds no latency. It is saved with the preset and with each snapshot, and it has its own presets: seven to start with and the ones you save.
- **New Looper panel (Pro)**: double-click the module. A wheel shows the wave of the loop and where it is, with the big button, **Pause**, **Undo layer** and **Clear** beside it. Below are the volume and the filters. The count-in is shown in large. Everything else is under **Settings**. The patcher keeps the wheel: a click records, plays or adds a layer.
- **The layers of the Looper, one by one (Pro)**: the panel lists the layers, each with its wave. You can change the volume of any of them, silence it or delete it without touching the rest. Every time you press to add, a new layer is recorded from that moment. There is room for 8. In **Settings › When there are 8 layers** you choose what happens when you record another: **Join the 2 oldest**, which keep playing as a single one, or **Record no more**, and it tells you. When you close the program they are saved already mixed.
- **Looper: start when you play (Pro)**: under **Settings**, choose **When you play** and recording starts with your first note, with its whole attack. The **Threshold** control separates the noise from the note, and shows what is coming in now.
- **Looper: half speed, reverse, once and duplicate (Pro)**: the loop can play at half speed in the same pitch, backwards, or just once each time you press. **Duplicate** makes it twice as long, so you can add different layers in each half. You can record on top in all of them. With the loop in bars, the change waits for the bar. Each one has its own action in the **Looper** tab of MIDI Control.
- **A tail for each preset (Pro)**: right-click a preset and choose in **Tail when leaving the preset** how many seconds it goes on sounding when you switch to another one, or none. Presets with none of their own use the general tail, in the **Live** menu. With no tail, the computer works less during the switch. It is saved with the preset and goes with it when you duplicate or export it.
- **Gradual tail fade (Pro)**: tick **Gradual fade from halfway** in the tail of a preset or in the general one. The tail of the previous preset starts to go down halfway through its time, with no noticeable start, and by the end it is no longer heard. Made for chains with a delay or a reverb that would last for many seconds or minutes. Off by default.
- **Knee in the noise gate (Pro)**: the **Knee** control rounds the curve around the threshold, so the gate no longer acts all at once. You can see it in the drawing. **Soft**, **Normal** and **Tight** now come with **Hard knee**, as before, and with **Soft knee**. Your presets sound the same until you change it.
- **A meter with its own settings**: the **Settings** button of the big meter has **Scale** (how much of the bar the low levels take), **Peak hold** (from 0.2 to 20 seconds, or forever) and **AES17 RMS**, which adds 3 dB. Each input, each output and each Meter module keeps its own, and the small meter follows them.
- **Freeze the meter**: the **Freeze** button holds the big meter and the small one of that point still, so you can read them calmly. What plays meanwhile does not count in the measurement. **Reset** now also clears the peaks of the small one.
- **Compare presets with the meter**: play the preset whose volume you like, press **Set reference** and switch to another one. Under each figure you see how many dB it is above or below, and a line on the bars marks the level of the reference. The measurement starts again with each preset.
- **True peak and the last minute in the meter**: under **Settings**, **True Peak (dBTP)** also counts the peaks between two samples, the ones that clip when converting or when making an MP3. **Show the last minute** shows how the level has been.
- **Two IRs in one module (Pro)**: in the IR panel, **Add a second IR**, and the **IR 1 / IR 2** control mixes them, like two microphones in front of the cab. The program puts them on time so they do not cancel each other's lows, and with **Same volume** the mix is as loud at any point. It uses twice the CPU of a single one.
- **Phase and length of the IR (Pro)**: **Invert phase**, also for the second one alone, and **Length**, which cuts the end of the response: with fewer milliseconds you hear less room.
- **Bass, mids and treble in the Capture (Pro)**: three controls in its panel, from −12 to +12 dB, after the amp. At zero they change nothing. They are saved with each snapshot.

**Changed**
- **The Cab module is now called IR (Pro)**, the name everybody uses. It works the same, and the ones already in your presets keep their name.

**Fixed**
- **Going back to a preset while its tail was fading (Pro)**: what was left of the tail came back at full volume at once and could click.
- **Loop filters in the Looper (Pro)**: turning a filter on again let through a very faint leftover of the previous sound.
- **The loop when switching presets or banks (Pro)**: it kept time, but the switch could click. Now it goes from one to the other with no gap.
- **Loading screen when switching bank and preset (Pro)**: it could show for a moment although everything was already in memory.
- **Presets with their own volume (Pro)**: for an instant they came in at their original volume and then moved to their own.
- **Going back to a preset while its tail is sounding (Pro)**: a very short piece of the tail was sometimes missing.
- **MIDI notes when switching banks (Pro)**: a note played right at the switch might not reach the new bank.
- **Looper (Pro)**: a recording that filled all the memory could close the program. Pressing slightly before the first beat no longer waits an extra bar, a layer recorded right after undoing another one is heard, cancelling the count-in also stops it in the click, the countdown no longer starts at 5, and the first beat is recorded whole even with plugins that add latency after the Looper.
- **Looper button in a preset without its module (Pro)**: it no longer starts a silent recording or layer. It tells you, and the loop you have does not change. The message also shows when you press a pedal: the MIDI message used to cover it.
- **Click (Pro)**: when the tempo, the time signature or the sample rate changed, it could go silent for a few seconds. Now it stays in place.
- **Connection point (Pro)**: setting a delay, or changing its type while you play, no longer clicks.
- **Noise gate (Pro)**: going from Tight to Normal or Soft no longer opens it for a moment.
- **Capture and IR (Pro)**: if its file is missing, the sound goes through unchanged, even with the knobs moved. A damaged `.wav` can no longer close the program.
- **Match Preset Volumes (Pro)**: presets with a mono output were measured wrong.
- **Output on a single channel**: the meters, the Audio Log and the response curve use the channel that sounds, not channel 1. In mono, the peak is the one that really goes out.
- **Tuner (Pro)**: with a mono input it no longer listens to the second input as well.
- **Snapshots (Pro)**: muting a cable added after they were created changed it in all of them. The Bypass button now uses the volumes of the active snapshot.
- **Response curve and latency (Pro)**: the latency at the top counts the plugins with the PDC off too, the volume of the loop no longer changes the curve, and some filters are no longer shown with their phase inverted.

---

## [3.2.1] - 2026-12-25

La interfaz de audio se recupera sola, y cambiar la frecuencia o el buffer ya no obliga a cargar los presets otra vez. Actualización gratuita: tu licencia sirve igual. (English below)

### Cambiado
- **Cambiar la frecuencia o el buffer (Pro)**: los presets que están en memoria se quedan en ella y vuelven a estar listos en unos segundos. Antes se cargaban todos de nuevo.

### Corregido
- **Cable USB suelto (Pro)**: si la interfaz se desconecta, DirectRig Pro avisa, la espera y vuelve a sonar al enchufarla, con la misma frecuencia y el mismo buffer.
- **Frecuencia elegida en el panel de la interfaz (Pro)**: DirectRig Pro se queda con ella. Con algunas interfaces volvía a la anterior.
- **Interfaz encendida después de abrir DirectRig**: se conecta sola.

### In English

The audio interface recovers by itself, and changing the sample rate or the buffer no longer means loading the presets again. Free update: your license works as before.

**Changed**
- **Changing the sample rate or the buffer (Pro)**: the presets in memory stay there and are ready again in a few seconds. Before, all of them were loaded again.

**Fixed**
- **Loose USB cable (Pro)**: if the interface disconnects, DirectRig Pro tells you, waits for it and plays again when you plug it in, with the same sample rate and buffer.
- **Sample rate chosen in the interface's own panel (Pro)**: DirectRig Pro keeps it. With some interfaces it went back to the previous one.
- **Interface turned on after opening DirectRig**: it connects by itself.

---

## [3.2.0] - 2026-12-25

Cambios sin clics y con las colas enteras, un Looper mucho más completo, presets igualados de volumen y copia de seguridad. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Las colas ya no se cortan**: al apagar un delay o una reverb, también con un snapshot, sus repeticiones terminan solas. Si en algún plugin prefieres que se corten, desmárcalo con el botón derecho en su módulo.
- **Looper (Pro)**: cada capa cae a tiempo, porque DirectRig resta el retraso de tu equipo. Deshaz y recupera la última capa, también con el pie. El bucle tiene su propio volumen, con ratón o pedal, y puedes quitarle graves o agudos. Al cerrarlo puede seguir sobregrabando y sumar al principio lo que quede sonando. La pausa para al momento, al final de la vuelta o bajando en 3 segundos, y las capas antiguas pueden ir bajando en cada vuelta.
- **Igualar volumen de los presets (Pro)**: en Herramientas. Toca 8 segundos y DirectRig propone el volumen de cada preset que esté en memoria para que todos suenen igual de fuerte. Tú eliges cuáles aplicar, y se puede deshacer. Cada preset tiene además su volumen, de −12 a +12 dB, con el botón derecho.
- **Copia de seguridad**: en Archivo. Guarda en un solo archivo tus presets, setlists, perfiles, pedales asignados y ajustes, y los recupera en este ordenador o en otro.
- **Exportar un preset con todo dentro (Pro)**: sus capturas y cabinas viajan en el mismo archivo.
- **Los perfiles de DirectRig guardan también el plugin y su sonido**. Se puede desactivar en Archivo.
- **El valor de lo que mueves**: al mover un control de un plugin ves su nombre, su valor y el que tenía antes. En Pro puedes asignarlo a un pedal ahí mismo, o llevarlo a todos los snapshots con «A todos». Algunos plugins no comunican sus controles.
- **Pedales a tu medida (Pro)**: elige el mínimo y el máximo de cada pedal de expresión, o dale la vuelta. Hay pedal nuevo para el balance de Utility, la mezcla de Captura y Cabina y el volumen del bucle.
- **Mezcla en Captura y Cabina (Pro)**: suma tu sonido directo al de la captura o la cabina, los dos a la vez.
- **Deshacer y rehacer en el patcher (Pro)**: Ctrl+Z y Ctrl+Y, hasta 20 cambios. Un plugin borrado vuelve con su sonido.
- **Audio Log**: DirectRig recuerda los dos últimos minutos de lo que suena (la duración se elige en Herramientas). Ctrl+G los guarda en un WAV, sin el clic.
- **Recursos del PC**: tres luces dicen si van justos los plugins, Windows o la RAM. Al pulsarlas ves qué lo causa.
- **Protección de salida**: si algo pasa de 0 dB, como un acople, baja el volumen al instante. No añade latencia y se puede apagar en Audio.
- **Copiar los ajustes de un módulo a todos los snapshots (Pro)**, con el botón derecho.

### Cambiado
- **Cambios más suaves**: bypass, mute, presets, bancos, volúmenes y pedales pasan de un valor a otro sin saltos, igual con cualquier buffer.
- **Afinador**: menos de medio cent de error de E2 a E6.
- La latencia y el tiempo de cálculo de cada módulo se ven también con el PDC apagado (Pro).
- **Looper**: para poder deshacer, el bucle más largo dura la mitad que antes con la misma memoria. Se cambia en «Memoria del looper».
- **Atajos iguales en los dos programas**: en DirectRig, Ctrl+P elige el plugin, Ctrl+Mayús+I abre el panel de la interfaz y Alt+Mayús+0 a 9 elige la interfaz de audio.
- **Diagnóstico**: prompt de soporte v9.

### Corregido
- **Looper (Pro)**: las capas quedaban retrasadas tanto como la latencia del equipo.
- **Pedales de volumen (Pro)**: movían el sonido a escalones pequeños.
- **Utility (Pro)**: invertir la fase o sumar a mono podía hacer un clic.

### In English
Changes with no clicks and whole tails, a much more complete Looper, presets matched in volume and a backup. Free update: your license works just the same.
- **Tails are no longer cut**: when you switch off a delay or a reverb, with a snapshot too, its repeats end by themselves. If you would rather cut them on a plugin, untick it with a right click on its module.
- **Looper (Pro)**: every layer lands in time, because DirectRig subtracts the delay of your equipment. Undo the last layer and bring it back, with your foot too. The loop has its own volume, with the mouse or a pedal, and you can take lows or highs off it. When you close it, it can go on overdubbing and add what still rings to the start. The pause stops at once, at the end of the loop or fading out in 3 seconds, and the older layers can go down on each lap.
- **Match Preset Volumes (Pro)**: in Tools. Play for 8 seconds and DirectRig suggests the volume of each preset in memory so that they all sound equally loud. You choose which ones to apply, and it can be undone. Each preset also has its own volume, from −12 to +12 dB, with a right click.
- **Backup**: in File. It saves your presets, setlists, profiles, assigned pedals and settings in a single file, and brings them back on this computer or on another one.
- **Export a preset with everything inside (Pro)**: its captures and cabs travel in the same file.
- **DirectRig profiles also keep the plugin and its sound**. It can be turned off in File.
- **The value of what you move**: when you move a control of a plugin you see its name, its value and the one it had before. In Pro you can assign it to a pedal right there, or take it to every snapshot with "To All". Some plugins do not report their controls.
- **Pedals your way (Pro)**: choose the minimum and the maximum of each expression pedal, or reverse it. There are new pedals for the pan of Utility, the mix of Capture and Cab, and the volume of the loop.
- **Mix in Capture and Cab (Pro)**: adds your direct sound to that of the capture or the cab, both at the same time.
- **Undo and redo in the patcher (Pro)**: Ctrl+Z and Ctrl+Y, up to 20 changes. A deleted plugin comes back with its sound.
- **Audio Log**: DirectRig remembers the last two minutes of the output (choose how long in Tools). Ctrl+G saves them to a WAV, without the click.
- **PC Resources**: three lights tell you whether the plugins, Windows or the RAM are running short. Press them to see the cause.
- **Output Protection**: if something goes over 0 dB, such as feedback, it turns the volume down at once. It adds no latency and can be turned off in Audio.
- **Copy the settings of a module to every snapshot (Pro)**, with a right click.
- **Smoother changes**: bypass, mute, presets, banks, volumes and pedals go from one value to another with no jumps, the same with any buffer.
- **Tuner**: less than half a cent of error from E2 to E6.
- The latency and processing time of each module show with the PDC off too (Pro).
- **Looper**: to be able to undo, the longest loop lasts half as long as before with the same memory. Change it in "Looper memory".
- **The same shortcuts in both programs**: in DirectRig, Ctrl+P chooses the plugin, Ctrl+Shift+I opens the panel of the interface and Alt+Shift+0 to 9 chooses the audio interface.
- **Diagnostics**: support prompt v9.
- **Fixed (Pro)**: Looper layers were late by as much as the latency of the equipment.
- **Fixed (Pro)**: volume pedals moved the sound in small steps.
- **Fixed (Pro)**: inverting the phase or summing to mono in Utility could click.

---

## [3.1.0] - 2026-12-24

Capturas de amplis y cabinas dentro de DirectRig Pro, tempo por preset y muchas más funciones para la pedalera. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Módulo Captura (Pro)**: abre capturas de amplis y pedales en archivos `.nam`. Arrástralas al patcher o a un cable, pasa a la siguiente de la carpeta con las flechas del módulo y usa una distinta en cada snapshot, sin corte al cambiar. Con mando de entrada y de salida, mismo volumen entre capturas y versión ligera cuando el archivo la trae. No añade latencia a 48 kHz; a 96 y 192 kHz añade 0,36 ms, porque convierte la señal a la frecuencia de la captura.
- **Módulo Cabina (Pro)**: abre respuestas de altavoces en archivos `.wav`, con low cut y high cut, sin añadir latencia. Pon varias en paralelo para mezclarlas.
- Al exportar un preset, DirectRig avisa de las capturas y cabinas que usa: no van dentro del archivo.
- **Cada preset con su tempo y su compás (Pro)**: cambiarlos cuenta como un cambio del preset y se guardan con él. Los presets que no tienen propios usan los generales. Si prefieres los mismos para todos, elígelo con el botón derecho en el tempo.
- **Más funciones para la pedalera (Pro)**: preset anterior y siguiente, presets A a F de la página, snapshots 1 a 8, banco anterior y siguiente, setlist anterior y siguiente, y setlists 1 a 4. La ventana Control MIDI las reparte en cinco pestañas.
- **Volver al preset de antes (Pro)**: un solo pedal alterna entre los dos últimos presets.
- **Snapshot mientras pisas (Pro)**: con la opción «Mientras pisas», el snapshot suena mientras mantienes el pedal y al soltarlo vuelve el anterior.
- **Volver a lo guardado (Pro)**: en Archivo y con el botón derecho en el preset, deshace todo lo que hayas cambiado desde la última vez que lo guardaste.

### Cambiado
- **Snapshots (Pro)**: al cambiar de snapshot se conservan los cambios de cada uno. Ajusta todos los que quieras y guarda el preset al final. Añadir, renombrar o borrar un snapshot tampoco toca el archivo hasta que guardas. Con el botón derecho en un snapshot puedes volver a que se descarten los cambios al salir de él.
- **Bancos A/B/C (Pro)**: al cambiar de banco sigues en el mismo número de snapshot, y un aviso te lo dice si ese banco no lo tiene.
- **Al volver a abrir DirectRig (Pro)** sigues en el mismo preset, con tus cambios pendientes de guardar.
- **DirectRig**: el plugin se elige en la misma ventana que en Pro, con buscador y «Solo favoritos», y Ctrl+K está también en el menú Herramientas.
- La pantalla de carga aparece al abrir un preset desde un archivo, y ya no tapa la ventana en las cargas cortas que DirectRig hace por su cuenta.
- **Tap tempo (Pro)**: funciona por pares, con el pedal y con el ratón. La primera pulsación no cambia nada y la segunda fija el tempo.
- **Control MIDI**: lo que asignas funciona al momento, sin cerrar la ventana, y la franja de abajo dice qué hace cada mensaje. Cada pedal tiene una sola función: si lo asignas a otra, se mueve y te avisa. «Grupo» se llama ahora «Página» y «Canción», «Preset».
- Al conectar un sidechain a un plugin, un aviso recuerda activar su entrada externa.
- Al guardar en el setlist un preset abierto desde un archivo, DirectRig propone el nombre del archivo.
- Menús y botones más limpios, sin puntos suspensivos.
- **Diagnóstico**: prompt de soporte v8.

### Corregido
- **Sin guardar (Pro)**: al guardar un preset, la copia de sus cambios desaparece de la lista.
- **Entrada MIDI**: si la pedalera ya estaba elegida en Control MIDI, no se podía elegir también como entrada principal y se quedaba en «Sin MIDI».
- **Entrada MIDI (Pro)**: al desconectar y volver a conectar la pedalera, o al conectarla con el programa abierto, vuelve a funcionar sola.
- **Control MIDI**: con un dispositivo solo para el control, «También plugins» no llegaba a los plugins.
- **Aprender**: ya no toma por error el mensaje que envía el pedal anterior al soltarlo.

### In English
Amp and cab captures inside DirectRig Pro, a tempo for each preset and many more pedalboard actions. Free update: your license works just the same.
- **Capture module (Pro)**: opens amp and pedal captures in `.nam` files. Drag them onto the patcher or onto a cable, go to the next one in the folder with the arrows of the module, and use a different one in each snapshot, with no gap when you switch. With input and output controls, the same volume between captures, and a light version when the file carries one. It adds no latency at 48 kHz; at 96 and 192 kHz it adds 0.36 ms, because it converts the signal to the rate of the capture.
- **Cab module (Pro)**: opens speaker responses in `.wav` files, with low cut and high cut, and adds no latency. Run several in parallel to blend them.
- When you export a preset, DirectRig tells you which captures and cabs it uses: they do not travel inside the file.
- **Every preset with its own tempo and time signature (Pro)**: changing them counts as a change of the preset, and they are saved with it. Presets with none of their own use the general ones. If you prefer the same for all, choose it with a right click on the tempo.
- **More pedalboard actions (Pro)**: previous and next preset, presets A to F on the page, snapshots 1 to 8, previous and next bank, previous and next setlist, and setlists 1 to 4. The Host MIDI Control window has them in five tabs.
- **Back to the last preset (Pro)**: one pedal switches between the last two presets.
- **Snapshot while held (Pro)**: with "While held", the snapshot plays while you hold the pedal and the one before comes back on release.
- **Revert to saved (Pro)**: in File and with a right click on the preset, it undoes everything you changed since you last saved it.
- **Snapshots (Pro)**: switching snapshots keeps the changes of each one. Adjust as many as you like and save the preset at the end. Adding, renaming or deleting a snapshot does not touch the file until you save either. A right click on a snapshot lets you go back to discarding the changes when you leave it.
- **Banks A/B/C (Pro)**: switching banks keeps the same snapshot number, and a notice tells you if that bank does not have it.
- **When you open DirectRig again (Pro)** you are still on the same preset, with your changes waiting to be saved.
- **DirectRig**: the plugin is chosen in the same window as in Pro, with search and "Favorites only", and Ctrl+K is in the Tools menu too.
- The loading screen shows when you open a preset from a file, and no longer covers the window during the short loads DirectRig does on its own.
- **Tap tempo (Pro)**: it works in pairs, with the pedal and with the mouse. The first press changes nothing and the second sets the tempo.
- **Host MIDI Control**: what you assign works at once, without closing the window, and the strip at the bottom says what each message does. Each pedal has one action: if you assign it to another one, it moves and you are told. "Group" is now "Page" and "Song" is now "Preset".
- When you connect a sidechain to a plugin, a notice reminds you to turn on its external input.
- When you save into the setlist a preset opened from a file, DirectRig suggests the name of the file.
- Cleaner menus and buttons, with no ellipses.
- **Diagnostics**: support prompt v8.
- **Fixed (Pro)**: saving a preset removes the copy of its changes from the "Unsaved" list.
- **Fixed**: a pedalboard already chosen in Host MIDI Control could not be chosen as the main input too; it went back to "No MIDI".
- **Fixed (Pro)**: a pedalboard unplugged and plugged in again, or connected with the program open, works again by itself.
- **Fixed**: with a device only for control, "Plugins too" did not reach the plugins.
- **Fixed**: Learn no longer picks up by mistake the message the previous pedal sends when released.

---

## [3.0.1] - 2026-12-24

Manual completo y una ventana de Control MIDI más fácil de entender. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Manual**: Ayuda › Manual abre en la web el manual completo, con buscador y en PDF. También lo encuentras con Ctrl+K.

### Cambiado
- **Control MIDI (Pedalera)**: el botón que decide si un mensaje llega también a los plugins dice ahora «Solo DirectRig» o «También plugins», en lugar de «Consumir» y «Pasar: SÍ». La forma de leer el pedal se llama ahora «Al pisar», «Encender / apagar» o «Pedal alterno». Pasa el ratón por esos botones y la ventana te explica qué hacen.
- **Diagnóstico**: prompt de soporte v7.

### Corregido
- **Punto de conexión (Pro)**: la explicación del tipo Mid/Side cortaba mal una línea en español.

### In English
The full manual, and a MIDI control window that is easier to understand. Free update: your license works just the same.
- **Manual**: Help › Manual opens the full manual on the website, with search and as a PDF. Ctrl+K finds it too.
- **Host MIDI Control (Pedalboard)**: the button that decides whether a message also reaches the plugins now reads "DirectRig only" or "Plugins too", instead of "Consume" and "Pass: ON". The way the pedal is read is now called "On press", "On / off" or "Latching pedal". Hover over those buttons and the window explains what they do.
- **Diagnostics**: support prompt v7.
- **Fixed**: the note about the Mid/Side type of the connection point (Pro) broke a line badly in Spanish.

---

## [3.0.0] - 2026-12-23

Bancos A, B y C dentro de cada preset, sidechain, puerta de ruido como módulo, medidores nuevos y un aspecto renovado. Actualización gratuita: tu licencia sirve igual. (English below)

### Añadido
- **Bancos en cada preset (Pro)**: cada preset guarda sus bancos A, B y C, cada uno con sus plugins, cables, entradas, salidas y snapshots. Por ejemplo, A para una guitarra, B para otra y C sin cabina. La letra se mantiene al cambiar de preset; si el siguiente no la tiene, suena su A y te avisa. Con clic derecho en la letra creas un banco a partir de otro, lo intercambias con A, lo vacías o traes el de otro preset.
- **Sidechain (Pro)**: los plugins con entrada auxiliar enseñan un pin SC. Suelta un cable en él y el plugin reacciona a esa señal, aunque silencies su origen.
- **Noise Gate como módulo (Pro)**: ponlo en cualquier punto del patcher, tantos como quieras, con su curva y su propia entrada SC.
- **Medidor grande**: doble clic en un medidor (o Ctrl+Shift+V) abre una ventana con pico, RMS, LUFS y fase, del tamaño que quieras y fijable sobre otros programas.
- **Módulo Medidor (Pro)**: mide en cualquier punto del patcher sin tocar el sonido. Cada medidor tiene su propio modo.
- **Presets y perfiles como archivos**: los presets son ahora `.drig` y los perfiles de audio `.drigp`, y se abren con doble clic desde Windows. En Pro, «Importar presets al setlist» y «Exportar preset».
- **Panel de Gain / Pan (Pro)**: doble clic en el módulo. Puedes tener abiertos a la vez los paneles de varios módulos.
- **Cambiar el nombre de un módulo (Pro)**: con clic derecho, también en los plugins.
- **Punto de conexión suelto (Pro)**: añádelo desde el menú y conéctalo después.

### Cambiado
- **Aspecto**: tarjetas, pines y luces nuevos en el patcher, con un color para cada tipo de módulo, y los mismos colores en todas las ventanas.
- **Barra de presets (Pro)**: presets y snapshots en dos filas, con el tempo y el compás siempre a la vista.
- **Un solo «Guardar preset» (Pro)**: guarda los tres bancos con sus snapshots, y se pone ámbar cuando hay cambios.
- **Modo Escenario (Pro)**: el compás junto al tempo, y paneles de entradas y salidas grandes que abres cuando los necesitas.
- **Medidores**: todas las entradas y salidas enseñan el pico y el nivel medio (RMS).
- **Patcher**: zoom hasta el 300 %. Con el PDC activo, latencia y tiempo de cálculo encima de cada módulo, también de los propios de DirectRig.
- **Snapshots (Pro)**: hasta 8 por banco. Un preset que ya tenga más los conserva.
- **Diagnóstico**: prompt de soporte v6.

### Corregido
- DirectRig Pro podía cerrarse al arrancar o al crear un setlist.
- Si dejabas un preset con cambios, volvías a él y lo guardabas, su snapshot activo se guardaba sin esos cambios.

### Ten en cuenta
- Tus presets, perfiles y setlists se abren igual. La puerta de ruido de una entrada pasa a ser un módulo con el mismo ajuste, y antes de guardar ese preset se deja una copia en la carpeta «Copias».
- La 2.3.0 y anteriores solo ven el banco A de un preset de la 3.0.0, sin el Noise Gate ni sus cables. Si lo guardas allí, se pierden también B y C: actualiza todos tus equipos.

### In English
Banks A, B and C inside every preset, sidechain, the noise gate as a module, new meters and a refreshed look. Free update: your license works just the same.
- **Banks in every preset (Pro)**: each preset keeps its banks A, B and C, each with its own plugins, cables, inputs, outputs and snapshots. For example, A for one guitar, B for another and C with no cab. The letter stays when you change preset; if the next one does not have it, its A plays and DirectRig tells you. Right-click the letter to create a bank from another one, swap it with A, empty it or bring one from another preset.
- **Sidechain (Pro)**: plugins with an auxiliary input show an SC pin. Drop a cable on it and the plugin reacts to that signal, even if you mute its source.
- **Noise Gate as a module (Pro)**: put it anywhere in the patcher, as many as you like, with its curve and its own SC input.
- **Big meter**: double-click a meter (or press Ctrl+Shift+V) to open a window with peak, RMS, LUFS and phase, in any size, and pin it over other programs.
- **Meter module (Pro)**: measures anywhere in the patcher without touching the sound. Each meter has its own mode.
- **Presets and profiles as files**: presets are now `.drig` and audio profiles `.drigp`, and they open from Windows with a double click. In Pro, "Import Presets into the Setlist" and "Export Preset".
- **Gain / Pan panel (Pro)**: double-click the module. The panels of several modules can stay open at once.
- **Rename a module (Pro)**: with a right click, plugins too.
- **Loose connection point (Pro)**: add it from the menu and wire it later.
- **Look**: new cards, pins and lights in the patcher, with a color for each kind of module, and the same colors in every window.
- **Preset bar (Pro)**: presets and snapshots in two rows, with the tempo and the time signature always in sight.
- **A single "Save preset" (Pro)**: it saves the three banks with their snapshots, and turns amber when there are changes.
- **Stage Mode (Pro)**: the time signature next to the tempo, and big input and output panels you open when you need them.
- **Meters**: every input and output shows the peak and the average level (RMS).
- **Patcher**: zoom up to 300%. With PDC on, latency and processing time above every module, DirectRig's own too.
- **Snapshots (Pro)**: up to 8 per bank. A preset that already has more keeps them.
- **Diagnostics**: support prompt v6.
- **Fixed**: DirectRig Pro could close at startup or when creating a setlist.
- **Fixed**: leaving a preset with changes, coming back to it and saving it stored its active snapshot without them.
- **Please note**: your presets, profiles and setlists open just the same. The noise gate of an input becomes a module with the same settings, and a copy of that preset is left in the "Copias" folder before it is saved.
- **Please note**: 2.3.0 and earlier only see bank A of a 3.0.0 preset, without the Noise Gate and its cables. Saving it there also loses B and C: update all your computers.

---

## [2.3.0] - 2026-12-23

El punto de conexión gana un tipo Mid/Side, un retardo en cada salida y volumen constante en A/B. (English below)

### Añadido
- **Retardo en cada salida del punto de conexión (Pro)**: Delay A y Delay B, de 0 a 50 ms, en los cinco tipos. Sirve para doblar la guitarra en estéreo o para alinear dos amplis por décimas de milisegundo. Puedes moverlo mientras suena, sin clics. El PDC no lo corrige, porque es a propósito.
- **Mid/Side (Pro)**: quinto tipo del punto de conexión. Manda el centro por un cable y los lados por otro. «Mezcla A» y «Mezcla B» eligen cuánto lleva cada salida: solo el centro, solo los lados o cualquier punto intermedio.
- **Mismo volumen en todo el recorrido (Pro)**: opción del tipo A/B para que, al pasar de un sonido a otro con el pedal de expresión, el volumen no suba en el centro. Viene desactivada.

### Cambiado
- **Diagnóstico**: prompt de soporte v5, con las novedades del punto de conexión.

### Ten en cuenta
- Un preset con estas novedades abierto en la 2.2.0 conserva el punto, pero Mid/Side pasa a ser Y, y se pierden el retardo y la opción de volumen.

### In English
The connection point gets a Mid/Side type, a delay on each output and an even volume in A/B.
- **Delay on each output of the connection point (Pro)**: Delay A and Delay B, from 0 to 50 ms, in all five types. Use it to double the guitar in stereo or to line up two amps by tenths of a millisecond. You can move it while it sounds, without clicks. The PDC does not correct it, because it is on purpose.
- **Mid/Side (Pro)**: a fifth type of connection point. It sends the center down one cable and the sides down another. "Mix A" and "Mix B" choose how much each output carries: only the center, only the sides or anything in between.
- **Same volume all the way (Pro)**: an option of the A/B type so that, when you go from one sound to another with the expression pedal, the volume does not rise in the middle. Off by default.
- **Diagnostics**: support prompt v5, with what is new in the connection point.
- **Please note**: a preset that uses these opened in 2.2.0 keeps the point, but Mid/Side becomes Y, and the delay and the volume option are lost.

---

## [2.2.0] - 2026-12-23

Puerta de ruido en cada entrada y puntos de conexión para repartir un cable en dos caminos. (English below)

### Añadido
- **Puerta de ruido (Pro)**: botón GATE en cada entrada de audio del bloque «From DirectRig», con Threshold, Hysteresis, Ratio, Range, Attack, Hold y Release. «Medir ruido» pone el threshold justo por encima del ruido de tu guitarra en dos segundos. Tres puntos de partida (Suave, Normal y Seca), copiar y pegar entre presets y un filtro para que el zumbido de red no abra la puerta. Se guarda con el preset y con cada snapshot.
- **Ajuste general de la puerta (Pro)**: sube o baja hasta 20 dB el threshold de todos los presets a la vez, para otra sala u otra guitarra.
- **Punto de conexión en los cables (Pro)**: clic derecho en un cable para partirlo en dos salidas, A y B. Añadirlo no cambia el sonido y quitarlo vuelve a unir el cable. También junta varios cables en uno. Los ajustes se guardan con el preset y con cada snapshot. Cuatro tipos:
  - Y: a las dos salidas, con balance en cada una y «Centrar» para los plugins mono.
  - A/B: elige a cuál va, o cuánto a cada una, con un pulsador o un pedal de expresión de la pedalera.
  - Crossover: graves a una salida y agudos a la otra, de 25 Hz a 15 kHz.
  - Dynamic: lo que tocas flojo va a una salida y lo fuerte a la otra.

### Cambiado
- **Afinador**: con el Modo Bunker activo sigue siempre a su velocidad normal. La opción que frena los medidores y el espectro ahora se llama «Dibujar menos con el Bunker activo» y dice exactamente qué cambia.
- **Diagnóstico**: prompt de soporte v4, con la puerta de ruido y los puntos de conexión.

### Corregido
- **Sin guardar (Pro)**: cambiar el volumen o el mute de una entrada o una salida en su panel marca el preset como «sin guardar».

### Ten en cuenta
- Un preset con puntos de conexión abierto en la 2.1.0 o anterior pierde el punto y sus cables.

### In English
A noise gate on each input and connection points that send a cable down two paths.
- **Noise gate (Pro)**: a GATE button on each audio input of the "From DirectRig" block, with Threshold, Hysteresis, Ratio, Range, Attack, Hold and Release. "Measure noise" sets the threshold just above your guitar's noise in two seconds. Three starting points (Soft, Normal and Tight), copy and paste between presets, and a filter so mains hum does not open the gate. Saved with the preset and with each snapshot.
- **General gate adjustment (Pro)**: raises or lowers the threshold of every preset at once by up to 20 dB, for another room or another guitar.
- **Connection point on cables (Pro)**: right-click a cable to split it into two outputs, A and B. Adding it does not change the sound, and removing it joins the cable again. It also merges several cables into one. Its settings are saved with the preset and with each snapshot. Four types:
  - Y: to both outputs, with a balance on each and "Center" for mono plugins.
  - A/B: choose where it goes, or how much to each, with a footswitch or an expression pedal on your controller.
  - Crossover: lows to one output and highs to the other, from 25 Hz to 15 kHz.
  - Dynamic: what you play softly goes to one output and what you play hard to the other.
- **Tuner**: it now always runs at its normal speed while Bunker Mode is active. The option that slows down the meters and the spectrum is now called "Draw less while Bunker is active" and says exactly what it changes.
- **Diagnostics**: support prompt v4, with the noise gate and the connection points.
- **Fixed, unsaved changes (Pro)**: changing the volume or mute of an input or output in its panel marks the preset as unsaved.
- **Please note**: a preset with connection points opened in 2.1.0 or earlier loses the point and its cables.

---

## [2.1.0] - 2026-12-22

Looper, presets que se cargan de una vez (también el setlist entero), cambios sin guardar que no se pierden, compás de cada canción y sonidos del clic. (English below)

### Añadido
- **Looper (Pro)**: «Añadir Looper» en el patcher. Un botón para grabar, reproducir y sobregrabar, más Borrar y Pausa; bucle libre o ajustado a compases del tempo, y «Cuenta antes de grabar» de un compás. Hay un bucle para todo el programa: colócalo antes del simulador de ampli y el bucle suena con el sonido de cada preset; los presets sin el módulo lo llevan a tiempo en silencio. Se puede guardar y abrir en archivo WAV, se conserva al cerrar (vuelve en pausa) y al cambiar la frecuencia o la memoria (128, 256 o 512 MB). Con la pedalera: grabar / reproducir / sobregrabar, borrar y pausa.
- **El setlist entero en memoria (Pro)**: en Directo → Presets en memoria, «Todo el setlist» carga todos sus presets al abrirlo y luego cambias de página sin esperas. Si no cabe todo, carga las páginas más cercanas y el resto al abrirlas. «Parar aquí» (o Esc) para la carga.
- **Límite de RAM (Pro)**: en el mismo menú, automático, un tamaño en GB o el máximo, con lo que está en uso. Siempre deja margen a Windows.
- **Sin guardar (Pro)**: si dejas un preset con cambios sin guardar, se guarda una copia y aparece «Sin guardar: N» en el setlist. Desde ahí lo guardas encima, como preset nuevo, lo escuchas o lo descartas. Pulsar un preset vacío abre uno nuevo sin corte de sonido.
- **Compás de cada canción (Pro)**: dos números junto al tempo (clic para elegir, rueda para pasar). Los compases que se usan en música, con sus agrupaciones (5/8 en 2+3, 7/8 en 2+2+3, 9/8 en 2+2+2+3…). Se guarda con el tempo del preset y se envía a los plugins.
- **Sonidos del clic (Pro)**: metrónomo, baquetas o charles suave, con tres acentos: fuerte en el primer tiempo, medio al empezar cada grupo y suave el resto.

### Cambiado
- **Carga de presets (Pro)**: al abrir una página se cargan todos sus presets de una vez, bajo un círculo de progreso. El sonido no se corta, la pedalera funciona y un preset que pises se carga primero. Después, cada cambio es instantáneo y nada se carga por detrás mientras tocas.
- **Plugins que se reutilizan (Pro)**: los plugins ya usados se quedan cargados hasta el límite de RAM, y una página nueva los aprovecha. Medido a 192 kHz / 128 muestras con 14 presets y 72 plugins: 33 s y 8,8 GB de RAM el setlist entero; entre dos páginas ya abiertas, de 0,2 a 0,4 s.
- **Vuelta al preset anterior (Pro)**: instantánea, también mientras suena su cola. Un preset que dejas con cambios vuelve con ellos.
- **Presets en memoria**: el menú queda en «Todo el setlist», «Toda la página activa» (por defecto) y «Ninguno». Las opciones con los presets vecinos pasan a «Toda la página activa».
- **Celdas del setlist**: un círculo que se llena mientras el preset se carga, en vez de «2/6».
- **Bancos B y C**: reutilizan los plugins ya cargados; ya no se mantiene una copia aparte de los del banco A, lo que ahorra RAM.
- **Al cerrar**, la ventana desaparece en cuanto todo está guardado.
- **Textos**: «preset» en lugar de «hueco».
- **Diagnóstico**: el registro dice qué parte de la carga de cada plugin tarda y por qué se paró una carga (la RAM o la memoria reservable de Windows). Prompt de soporte v3.

### Corregido
- **Snapshots**: duplicar, borrar o cambiar la transición se guarda en el preset, como crear o renombrar. Al borrar el snapshot que suena pasa a sonar el que ocupa su sitio, y al borrar otro sigue sonando el mismo.
- **Gain / Pan** añadido con el botón o con Mayús+U: los snapshots lo incluyen y el preset cuenta como editado.

### In English
Looper, presets that load at once (the whole setlist too), unsaved changes that are not lost, a time signature per song and click sounds.
- **Looper (Pro)**: "Add Looper" in the patcher. One button to record, play and overdub, plus Clear and Pause; a free loop or rounded to bars of the tempo, and a one-bar "Count-in before recording". There is one loop for the whole program: place it before the amp sim and the loop plays through each preset's sound; presets without the module keep it in time, silently. It can be saved to and opened from a WAV file, it is kept on closing (it comes back paused) and on changing the sample rate or the memory (128, 256 or 512 MB). From the foot controller: record / play / overdub, clear and pause.
- **The whole setlist in memory (Pro)**: in Live → Presets kept in memory, "The whole setlist" loads all its presets when it is opened, and then you change pages without waiting. If it does not all fit, it loads the nearest pages and the rest when you open them. "Stop here" (or Esc) stops the load.
- **RAM limit (Pro)**: in the same menu, automatic, a size in GB or the most, with what is in use. It always leaves room for Windows.
- **Unsaved (Pro)**: if you leave a preset with unsaved changes, a copy is kept and "Unsaved: N" shows in the setlist. From there you save it over, save it as a new preset, listen to it or discard it. Clicking an empty preset opens a new one with no break in the sound.
- **Time signature per song (Pro)**: two numbers next to the tempo (click to choose, wheel to step). The meters used in music, with their groupings (5/8 as 2+3, 7/8 as 2+2+3, 9/8 as 2+2+2+3…). It is saved with the preset's tempo and sent to plugins.
- **Click sounds (Pro)**: metronome, sticks or soft hi-hat, with three accents: strong on the first beat, medium at the start of each group and soft on the rest.
- **Preset loading (Pro)**: opening a page loads all its presets at once, under a progress ring. The sound never stops, the foot controller works and a preset you select loads first. After that, every switch is instant and nothing loads behind you while you play.
- **Reused plugins (Pro)**: plugins already used stay loaded up to the RAM limit, and a new page reuses them. Measured at 192 kHz / 128 samples with 14 presets and 72 plugins: 33 s and 8.8 GB of RAM for the whole setlist; between two pages already opened, 0.2 to 0.4 s.
- **Back to the previous preset (Pro)**: instant, also while its tail rings. A preset you leave with changes comes back with them.
- **Presets kept in memory**: the menu is now "The whole setlist", "The whole active page" (default) and "None". The neighbour preset options become "The whole active page".
- **Setlist tiles**: a ring that fills up while the preset loads, instead of "2/6".
- **Banks B and C**: they reuse plugins already loaded; a separate copy of bank A's plugins is no longer kept, which saves RAM.
- **On closing**, the window goes as soon as everything is saved.
- **Diagnostics**: the log shows which part of each plugin's load takes the time and why a load stopped (RAM, or the memory Windows can reserve). Support prompt v3.
- **Fixed, snapshots**: duplicating, deleting or changing the transition is saved in the preset, like adding or renaming. Deleting the snapshot that is playing switches to the one in its place; deleting another keeps the same one playing.
- **Fixed, Gain / Pan** added with the button or Shift+U: the snapshots include it and the preset counts as edited.

---

## [2.0.5] - 2026-12-21

Pedal de expresión, clic con cuenta de entrada y tempo grande en el Modo Escenario. (English below)

### Añadido
- **Pedal de expresión en los módulos (Pro)**: clic derecho en un Utility → «Pedal de expresión: volumen...», o en un plugin → «Pedal de expresión: asignar...», mueves en el plugin el control que quieras (wah, pitch, volumen...) y luego el pedal. Sigue el pedal en todo su recorrido, se guarda en el patch, los snapshots no le quitan el control, mover el pedal no cuenta como edición y al cambiar de preset el pedal sigue donde tengas el pie. Si no llega nada por MIDI, DirectRig te lo dice.
- **Duplicar módulos (Pro)**: Ctrl+arrastrar un módulo, o «Duplicar módulo» en su menú, crea una copia con el mismo sonido.
- **Clic con cuenta de entrada (Pro)**: en el menú del tempo, clic de metrónomo con compás, volumen y salida elegibles, y cuenta de un compás. Se puede asignar a MIDI.

### Cambiado
- **Tempo en el Modo Escenario**: grande, a la derecha del nombre del preset, y parpadea en cada pulso (el primer tiempo del compás, más fuerte, con el clic activo). En ese modo la barra ya no repite el botón pequeño.
- **Luz del tempo**: va con el reloj del audio y se enciende cuando suena el pulso, también mientras se cargan plugins. Un preset con tempo propio ya no reinicia el pulso; solo el tap marca dónde cae.
- **Afinador**: un único modo estándar, cromático (12-TET), para afinar cualquier instrumento y afinación, más los modos compensado y de entonación justa.
- **Atajos de DirectRig Pro**: sin Mayús, solo lo del directo (Ctrl+1..6 presets de la página, Alt+1..8 snapshots); con Mayús, lo demás (Ctrl+Mayús+1..9 patches recientes, Alt+Mayús+0..9 dispositivo de audio). Un hueco vacío o un snapshot que no existe ya no abre otro patch ni cambia la interfaz de audio.
- **Ventana de atajos**: cada edición muestra sus propios atajos.

### Corregido
- **DirectRig Pro en pantallas con otro escalado**: los textos, los desplegables y la gráfica se ajustan al mover la ventana.
- Textos sin traducir y la etiqueta «FASE 1» en la ventana de MIDI.

### In English
Expression pedal, metronome click with count-in and a big tempo in Stage Mode.
- **Expression pedal on modules (Pro)**: right-click a Utility → "Expression pedal: volume...", or a plugin → "Expression pedal: assign...", move the control you want in the plugin (wah, pitch, volume...) and then the pedal. It follows the pedal over its whole travel, is saved in the patch, snapshots do not take it over, moving it does not count as an edit, and a new preset starts where your foot is. If nothing arrives over MIDI, DirectRig tells you.
- **Duplicate modules (Pro)**: Ctrl+drag a module, or "Duplicate module" in its menu, makes a copy with the same sound.
- **Click with count-in (Pro)**: in the tempo menu, a metronome click with selectable time signature, volume and output, and a one-bar count-in. It can be assigned to MIDI.
- **Tempo in Stage Mode**: large, to the right of the preset name, flashing on every beat (the first beat of the bar brighter while the click plays). The bar no longer repeats the small button there.
- **Tempo light**: it runs on the audio clock and lights up when the beat sounds, also while plugins load. A preset with its own tempo no longer restarts the beat; only a tap sets where it falls.
- **Tuner**: one standard chromatic mode (12-TET) for any instrument and tuning, plus the compensated and just intonation modes.
- **DirectRig Pro shortcuts**: without Shift, only the live ones (Ctrl+1..6 presets on the page, Alt+1..8 snapshots); with Shift, the rest (Ctrl+Shift+1..9 recent patches, Alt+Shift+0..9 audio device). An empty slot or a missing snapshot no longer opens another patch or changes the audio interface.
- **Shortcuts window**: each edition shows its own shortcuts.
- **DirectRig Pro on displays with different scaling**: text, drop-downs and the graph adjust when the window moves.
- Untranslated text and the "FASE 1" label in the MIDI window.

---

## [2.0.4] - 2026-12-21

Arreglos de estabilidad en Pro, MIDI Out, Optimizar Windows y el desinstalador. (English below)

### Cambiado
- **Activación**: el servidor contesta en el idioma de la aplicación.
- **MIDI Out hacia la pedalera**: es una función de DirectRig Pro y el snapshot que envía es siempre el del banco A.
- **Una sola ventana**: si abres DirectRig o DirectRig Pro otra vez, sale al frente la ventana que ya estaba abierta.

### Corregido
- **MIDI Out**: un cambio que llega desde la pedalera ya no se le devuelve. Si se desconecta el USB, el puerto se cierra y se vuelve a abrir solo al reconectarlo.
- **Cambio de frecuencia desde el panel del driver con Pro abierto**: Pro vuelve a abrir el driver a la frecuencia configurada.
- **Cambios de snapshot sin corte**: más estables al cambiar rápido de preset, de patch o de banco. Crear o abrir un patch cancela la carga de preset que estuviera pendiente.
- **Audio**: los valores no válidos que devuelva un plugin VST3 se convierten en silencio, también en la salida WASAPI. Un VST2 que cambia sus entradas o salidas después de cargarse da silencio en vez de fallar.
- **Control MIDI de plugins VST3** que no tienen entrada de eventos MIDI.
- **Optimizar Windows, «Revertir todo»**: lo que no se pudo restaurar se conserva en la copia para reintentarlo.
- **Modo Bunker**: más margen para activarse en equipos lentos.
- **Licencia**: `license.lic` se guarda de forma segura y un apagón a mitad de escritura no lo deja vacío.
- **Desinstalador**: no continúa si DirectRig está abierto, está traducido al inglés y avisa si algo no se pudo revertir.
- **Patcher**: el menú de los bloques de entradas y salidas de la interfaz tenía la etiqueta al revés.

### In English
Stability fixes in Pro, MIDI Out, Optimize Windows and the uninstaller.
- **Activation**: the server answers in the app's language.
- **MIDI Out to the foot controller**: it is a DirectRig Pro feature, and the snapshot it sends is always bank A's.
- **Single window**: opening DirectRig or DirectRig Pro again brings the open window to the front.
- **MIDI Out**: a change that comes from the foot controller is no longer echoed back to it. If the USB is unplugged, the port closes and reopens by itself when it comes back.
- **Sample rate changed from the driver panel with Pro open**: Pro reopens the driver at the configured rate.
- **Seamless snapshot changes**: steadier when switching presets, patches or banks quickly. Creating or opening a patch cancels a pending preset load.
- **Audio**: invalid values from a VST3 plugin become silence, also on the WASAPI output. A VST2 that changes its inputs or outputs after loading outputs silence instead of failing.
- **MIDI control of VST3 plugins** that have no MIDI event input.
- **Optimize Windows, "Revert all"**: anything that could not be restored stays in the backup so it can be retried.
- **Bunker Mode**: more time to switch on, for slow computers.
- **License**: `license.lic` is saved safely; a power cut mid-save no longer leaves it empty.
- **Uninstaller**: it will not continue while DirectRig is open, it is translated into English, and it warns if something could not be reverted.
- **Patcher**: the menu label on the interface input and output blocks was swapped.

---

## [2.0.3] - 2026-12-19

Cambio interno en la activación de licencias. Las licencias ya activadas no cambian. (English below)

### Cambiado
- **Licencia**: la activación y la comprobación usan solo https://directrig.com. Se retira la dirección antigua, que la 2.0.2 aún probaba como segunda opción.

### In English
Internal change to license activation. Licenses that are already active do not change.
- **License**: activation and checks use only https://directrig.com. The previous address, which 2.0.2 still tried as a second option, is gone.

---

## [2.0.2] - 2026-12-19

Activación de licencias en la dirección nueva y arreglos en Optimizar Windows. (English below)

### Corregido
- **Optimizar Windows**: las explicaciones de cada optimización se leen enteras, sin puntos suspensivos, y el nombre del plan de energía sale en el idioma de la aplicación.
- **Optimizar Windows en inglés**: las pestañas y los títulos con «&» se dibujan bien.
- **Curva de respuesta**: el aviso «Fuera rango» ya no salta por caídas fuera de la banda de la guitarra.

### Cambiado
- **Licencia**: la activación y la comprobación usan https://directrig.com en lugar de la dirección antigua. Si esa dirección no responde, se prueba con la antigua. Las licencias ya activadas no cambian.

### In English
License activation at the new address, and fixes in the Windows optimizer.
- **Windows optimizer**: the description of each optimization can be read in full, and the power plan name follows the app language.
- **Windows optimizer in English**: tabs and titles with "&" are drawn correctly.
- **Response curve**: the out-of-range warning no longer appears for drops outside the guitar band.
- **License**: activation and checks now use https://directrig.com. If it does not answer, the app tries the previous address. Licenses that are already active do not change.

---

## [2.0.1] - 2026-12-19

Corrige un cierre inesperado. Recomendada para todos, sobre todo si usas DirectRig en directo. (English below)

### Corregido
- **Curva de respuesta**: abrirla en modo Sombra podía cerrar DirectRig Pro de golpe, sobre todo con simuladores de ampli y presets en memoria. DirectRig usaba el mismo componente y lleva la misma corrección.
- **Curva de respuesta con cadenas largas**: los plugins de la medición se cargan de uno en uno y esperan tras un cambio de preset, para no frenar la ventana ni la pedalera.
- **Diagnóstico**: los cierres por memoria dañada ahora quedan en el registro y en el ZIP de diagnóstico. Antes no dejaban rastro.
- **Licencia**: tras devolver una ampliación a Pro, el aviso ya no dice que la licencia ha subido a Pro.

### Cambiado
- Los enlaces de la aplicación llevan a la nueva web: https://directrig.com

### In English
Fixes an unexpected crash. Recommended for everyone, especially if you play live with DirectRig.
- **Response curve**: opening it in Shadow mode could close DirectRig Pro without warning, especially with amp simulators and presets kept in memory. DirectRig used the same component and gets the same fix.
- **Response curve with long chains**: the plugins used for measuring load one at a time and wait after a preset change, so the window and the foot controller keep responding.
- **Diagnostics**: crashes caused by damaged memory are now logged and included in the diagnostics ZIP. They used to leave no trace.
- **License**: after refunding an upgrade to Pro, the notice no longer says the license was upgraded.
- Links in the app now open the new website: https://directrig.com

---

## [2.0.0] - 2026-12-18

DirectRig 2 convierte DirectRig Pro en un rig de directo: setlists, snapshots y pedalera MIDI, con cambios de sonido sin cortes. También estrena interfaz y un optimizador de Windows en el que tú eliges cada ajuste. La actualización es gratuita para todas las licencias. (English below)

### Antes de actualizar
- Tu licencia, perfiles (`.drig`), patches (`.drigpatch`) y ajustes se conservan.
- Los menús se han reorganizado: «Optimizar Windows y USB» y «Modo Bunker» están ahora en **Herramientas**; la interfaz y el buffer, en **Audio**.
- En la Trial, la compensación de latencia (PDC) del patcher pasa a necesitar licencia Pro.

### Directo (DirectRig Pro)
- **Setlists**: cada setlist tiene su propia rejilla de presets (`1A 1B 1C…`), con páginas de 3 a 6 huecos. Los presets se mueven arrastrando, también entre páginas.
- **Snapshots** dentro de cada preset: guardan parámetros, bypass, mute y volúmenes, y cambian sin recargar los plugins. Transición opcional de parámetros de 15, 30 o 60 ms.
- **Snapshots con plugins que no avisan de sus cambios**, como algunos simuladores de ampli: DirectRig detecta la edición y guarda su estado completo. El cambio se hace con una segunda copia del plugin, sin corte.
- **Presets en memoria**: los de la página activa se cargan en segundo plano y cambian al instante. Tú eliges cuántos se mantienen cargados y ves la RAM que ocupan.
- **Carga por prioridad**: primero lo que suena; los plugins que están siempre en bypass se cargan después. Cada preset muestra su tiempo de carga y su memoria, medidos en tu equipo.
- **Límite de memoria**: la carga anticipada se detiene antes de dejar a Windows sin RAM.
- **Spillover**: las colas de reverb y delay siguen sonando al cambiar de preset, de 0 a 10 s, y se acortan solas si falta CPU.
- **Modo escenario** (F10): setlist, snapshots, tempo y afinador en grande.
- **Tap Tempo**, con tempo opcional por preset.
- Flechas del teclado: ← → cambian de snapshot y ↑ ↓ de preset.

### MIDI
- **Control desde pedalera** (DirectRig y Pro) con MIDI Learn, Program Change y Control Change.
- **MIDI Out** (Pro): DirectRig envía el preset y el snapshot activos a tu pedalera.
- Corregida la pérdida de mensajes de algunas pedaleras USB-MIDI en Windows 11 (ajuste opcional y reversible del optimizador).

### Bancos A/B/C (DirectRig Pro)
- Cambio más rápido y limpio, sin ecos del sonido anterior.
- Cargar o copiar en un banco ya no detiene el audio.
- El setlist suena siempre en el banco A; B y C conservan lo suyo para comparar.

### Interfaz
- Menús por tarea, cabecera de una sola fila y menús emergentes con el tema de la aplicación.
- Frecuencia de muestreo y buffer desde el menú Audio, solo con los valores que admite tu interfaz.
- **Buscador de comandos** (Ctrl+K): menús, presets, snapshots y plugins.
- Patcher: controles sobre el lienzo, volumen de cable de 0 a 200 % y colocación ordenada de los plugins nuevos.
- Mejor uso con teclado y lector de pantalla, y textos que faltaban por traducir.

### Optimizar Windows
- Un interruptor por optimización: aplica o revierte solo lo que quieras, con una única petición de administrador.
- Núcleos reservados para audio (0, 1 o 2) con recomendación según tu procesador.
- Integridad de memoria de Windows, opcional.
- Copia de seguridad antes de cada cambio y reversión por grupos o completa.

### Estabilidad
- El audio ya no puede reservar memoria cuando un plugin cambia muchos parámetros a la vez.
- Los avisos de reinicio de los plugins solo silencian la salida si cambian sus entradas, salidas o latencia.
- Presets, ajustes y perfiles se guardan de forma segura aunque se corte la corriente.
- El registro de cortes distingue la CPU de los plugins del tiempo que se lleva Windows.
- El patcher usa menos CPU en reposo.
- Las exclusiones de Windows Defender usan la ruta completa del programa.

### Soporte
- El ZIP de diagnóstico incluye `PROMPT-IA.md`, un texto para que tu propia IA te ayude a resolver cortes y dudas. Está también en https://directrig.com/support

### In English
DirectRig 2 turns DirectRig Pro into a live rig. The update is free for every license. Your license, profiles, patches and settings are kept.
- **Before you update**: menus are now grouped by task. "Optimize Windows & USB" and Bunker Mode are under **Tools**; audio device and buffer are under **Audio**. In the Trial, patcher latency compensation (PDC) now needs a Pro license.
- **Live (Pro)**: setlists, each with its own preset grid; snapshots; presets kept in memory for instant switching; plugins that sound load first; reverb and delay tails across presets (spillover, 0 to 10 s); Stage Mode (F10); Tap Tempo; arrow keys.
- **Snapshots with plugins that do not report their edits**, such as some amp simulators: DirectRig detects the edit, stores their full state and switches without a gap.
- **MIDI**: foot controller support with MIDI Learn, PC and CC (DirectRig and Pro), and MIDI Out (Pro). Fixed lost messages from some USB-MIDI foot controllers on Windows 11.
- **A/B/C banks (Pro)**: faster, cleaner switching, with no echoes of the previous sound. Loading or copying into a bank no longer stops the audio.
- **Interface**: one-row header, themed menus, sample rate and buffer in the Audio menu, command search (Ctrl+K), cable volume up to 200 %, better keyboard and screen reader support.
- **Optimize Windows**: one switch per optimization, reserved audio cores with a recommendation, optional memory integrity setting, and a backup before every change.
- **Stability**: no memory allocation in the audio thread on large parameter changes, no needless muting when a plugin restarts, safe saving of presets and settings, and lower idle CPU use.
- **Support**: the diagnostics ZIP includes `PROMPT-IA.md`, a text for your own AI to help you solve dropouts. Also at https://directrig.com/support

---

## [1.0.1 – 1.0.6] - 2026-12-14 / 2026-12-15

- DirectRig en español e inglés, según el idioma de Windows o el que elijas en el menú Ayuda.
- «Buscar actualizaciones» descarga e instala la versión nueva, y comprueba su firma antes de instalarla.
- Activación de la licencia por internet; después, el programa funciona sin conexión.
- «Exportar diagnóstico» crea un ZIP para pedir ayuda. Tú decides si incluye los volcados de memoria.
- Un plugin que falla al escanearse se aparta solo, y puedes reintentarlo.
- El desinstalador puede revertir las optimizaciones de Windows.
- Ventanas y avisos con el tema oscuro y mejor manejo con el teclado.

### In English
- DirectRig in Spanish and English, following Windows or your choice in the Help menu.
- "Check for updates" downloads and installs the new version, and checks its signature first.
- License activation over the internet; after that, the program works offline.
- "Export diagnostics" creates a ZIP for when you need help. You choose whether it includes memory dumps.
- A plugin that fails while being scanned is set aside, and you can try it again.
- The uninstaller can revert the Windows optimizations.
- Dark windows and messages, and better keyboard use.

---

## [1.0.0] - 2026-12-14

Primera versión: DirectRig y DirectRig Pro para Windows de 64 bits.

- Plugins VST3 y VST2 de 64 bits con audio ASIO y WASAPI.
- Patcher con varias entradas y salidas, compensación de latencia (PDC) y bancos A/B/C (Pro).
- Afinador cromático, analizador espectral y curva de respuesta.
- Optimizador de Windows con copia de seguridad y reversión, y Modo Bunker.

### In English
First version: DirectRig and DirectRig Pro for 64-bit Windows.
- 64-bit VST3 and VST2 plugins with ASIO and WASAPI audio.
- Patcher with several inputs and outputs, latency compensation (PDC) and A/B/C banks (Pro).
- Chromatic tuner, spectrum analyzer and response curve.
- Windows optimizer with backup and revert, and Bunker Mode.
