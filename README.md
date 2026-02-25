# U1_ApuntesdeClase

# Unidad I 

## Introducción

La Interfaz Gráfica de Usuario (GUI, por sus siglas en inglés *Graphical User Interface*) es el medio mediante el cual los usuarios interactúan con un sistema informático a través de elementos visuales como ventanas, botones, íconos, menús y cuadros de texto. Su objetivo principal es facilitar el uso del software, haciendo la interacción más intuitiva, eficiente y accesible.

En esta unidad se analizan los conceptos fundamentales relacionados con la creación de interfaces gráficas, los tipos de eventos, su manejo y el control de los componentes gráficos.

---

# 1.1 Creación de Interfaz Gráfica para Usuarios

La creación de una interfaz gráfica consiste en diseñar y estructurar visualmente una aplicación para facilitar la interacción del usuario. Para ello, se utilizan contenedores, filas, columnas, botones y cuadros de texto, cuidando la organización, alineación y presentación visual.
## Programa: Calculadora TAP  
**Tema:** 1.1 Creación de Interfaz Gráfica para Usuarios  

En este programa se desarrolló una calculadora básica con el objetivo de representar el tema **1.1 Creación de Interfaz Gráfica para Usuarios**. La aplicación fue diseñada utilizando el framework Flet, el cual permite crear interfaces gráficas modernas, organizadas y visualmente intuitivas.

La calculadora cuenta con un diseño estructurado mediante contenedores, filas y columnas, lo que facilita la correcta distribución de los elementos gráficos en la pantalla. Se implementaron botones para los números del 0 al 9, operadores matemáticos básicos, un botón de limpieza y un display para mostrar los valores ingresados y los resultados obtenidos.

Durante el desarrollo de la interfaz, se consideraron principios fundamentales del diseño gráfico, tales como la claridad visual, la organización, la alineación y la consistencia en el uso de colores y tamaños. Esto permite que el usuario pueda interactuar con la aplicación de manera sencilla, rápida y sin confusión.

La creación de esta calculadora demuestra la importancia del diseño adecuado de interfaces gráficas, ya que una buena organización visual mejora la experiencia del usuario y facilita la comprensión del funcionamiento del sistema. Por lo tanto, este programa representa de manera práctica el tema **1.1 Creación de Interfaz Gráfica para Usuarios**.
### 📌 Fragmento de código relacionado:

```python
seccion_display = ft.Container(
    content=txt_display,
    bgcolor=ft.Colors.BLACK,
    height=70,
    padding=10,
    alignment=ft.Alignment(1, 0)
)
```
Este bloque crea el área visual del display de la calculadora, estableciendo el diseño, tamaño, color y alineación. Representa claramente la creación de la interfaz gráfica, ya que define cómo se verá la aplicación.
```python
page.add(
    ft.Column(
        controls=[seccion_display, seccion_numeros, seccion_operaciones],
        spacing=15
    )
)
```
Este fragmento organiza los elementos visuales dentro de la ventana, aplicando principios de diseño visual, orden y estructura, fundamentales en la creación de interfaces gráficas.
### Imgenes 
<img width="1257" height="624" alt="image" src="https://github.com/user-attachments/assets/5316c9b7-9c73-4cbb-815a-8a561fac417f" />

# 1.2 Tipos de Eventos

Un **evento** es cualquier acción o suceso que ocurre dentro de una aplicación y que es detectado por el sistema. Los eventos son fundamentales en el desarrollo de interfaces gráficas, ya que permiten que la aplicación responda de manera dinámica a las acciones del usuario y a los cambios internos del sistema.

En una interfaz gráfica, los eventos son generados principalmente por la interacción del usuario con los distintos componentes gráficos, como botones, cuadros de texto, ventanas y menús. Sin embargo, también pueden ser provocados por el propio sistema, como temporizadores, llegada de mensajes o cambios en el estado de una ventana.

Los eventos hacen posible que una aplicación sea **interactiva**, ya que permiten ejecutar diferentes acciones dependiendo de lo que el usuario haga en la interfaz.

---

## Clasificación de los tipos de eventos

Los eventos pueden clasificarse en diferentes categorías, según su origen y la forma en que se generan.

---

## 1) Eventos del mouse

Los eventos del mouse se producen cuando el usuario interactúa con el ratón o dispositivo apuntador. Son los eventos más comunes en las interfaces gráficas.

### Ejemplos:
```python
on_click=btn_click

```
- Clic simple
- Doble clic
- Movimiento del mouse
- Arrastrar y soltar
- Presionar y soltar botones del mouse

### Uso:
Estos eventos permiten activar botones, seleccionar elementos, mover objetos en pantalla y ejecutar acciones específicas.

---

## 2) Eventos del teclado

Los eventos del teclado ocurren cuando el usuario presiona o libera una tecla del teclado.

### Ejemplos:
```python
on_submit=send_message_click
```
- Presionar una tecla
- Soltar una tecla
- Combinaciones de teclas (Ctrl + C, Ctrl + V, etc.)
- Presionar la tecla Enter para enviar información

### Uso:
Se utilizan principalmente para capturar texto, ejecutar comandos rápidos y confirmar acciones, como el envío de formularios o mensajes.

---

## 3) Eventos de ventana

Estos eventos están relacionados con el estado y comportamiento de las ventanas dentro de una aplicación.

### Ejemplos:
- Abrir una ventana
- Cerrar una ventana
- Minimizar
- Maximizar
- Cambiar el tamaño de la ventana
- Mover la ventana de posición

### Uso:
Permiten controlar el comportamiento visual de la aplicación y gestionar el uso correcto de los recursos del sistema.

---

## 4) Eventos de componentes gráficos

Se generan cuando el usuario interactúa directamente con un componente gráfico específico.

### Ejemplos:
- Presionar un botón
- Seleccionar una opción en una lista desplegable
- Activar una casilla de verificación
- Cambiar el valor de un control
- Escribir en un cuadro de texto

### Uso:
Permiten ejecutar acciones concretas dentro de la aplicación, como realizar cálculos, validar datos, mostrar mensajes o cambiar la información mostrada en pantalla.

---

## 5) Eventos del sistema

Son eventos generados automáticamente por el sistema o por procesos internos de la aplicación.

### Ejemplos:
```python
page.pubsub.subscribe(on_message)

```
- Temporizadores
- Recepción de mensajes
- Actualización automática de información
- Conexión o desconexión de usuarios
- Notificaciones internas

### Uso:
Permiten que la aplicación responda a situaciones que no dependen directamente del usuario, manteniendo su correcto funcionamiento.

---

## Importancia de los eventos en las interfaces gráficas

Los eventos son esenciales para lograr que una aplicación sea **dinámica, interactiva y funcional**. Sin el uso de eventos, una interfaz gráfica sería estática y no podría responder a las acciones del usuario.

Gracias a los eventos, es posible:

- Ejecutar acciones automáticamente.
- Actualizar información en tiempo real.
- Mejorar la experiencia del usuario.
- Aumentar la eficiencia del sistema.
- Permitir la comunicación entre diferentes partes de una aplicación.

Por lo tanto, el estudio de los tipos de eventos es fundamental para comprender el funcionamiento de las interfaces gráficas modernas.

# 1.3 Manejo de Eventos  
**Programa relacionado: Chat Grupal**

## Introducción

El manejo de eventos es uno de los conceptos fundamentales en el desarrollo de interfaces gráficas, ya que permite que una aplicación responda de manera dinámica a las acciones realizadas por el usuario y a los procesos internos del sistema. Un evento ocurre cuando el usuario interactúa con algún componente gráfico, por ejemplo, al hacer clic en un botón, escribir texto, presionar una tecla o enviar información.

El manejo de eventos consiste en programar funciones específicas, llamadas *manejadores de eventos*, que se ejecutan automáticamente cuando ocurre una acción determinada. Gracias a este mecanismo, las aplicaciones pueden actualizar su contenido en tiempo real, mostrar mensajes, validar información y realizar múltiples tareas sin necesidad de recargar la interfaz.

En este tema se desarrolló un **chat grupal**, el cual representa de manera práctica el manejo de eventos, ya que su funcionamiento depende completamente de la detección y respuesta a las acciones de los usuarios.

---

## Relación del Programa con el Tema 1.3

El programa de **chat grupal** permite la comunicación entre varios usuarios en tiempo real, mediante la detección y gestión de distintos eventos, tales como el envío de mensajes, el ingreso de nuevos usuarios y la recepción de mensajes.

A continuación, se presentan los principales fragmentos del código que representan el manejo de eventos.

---

### 1) Evento de clic en botón (on_click)

```python
def join_chat_click(e):
    if not join_user_name.value:
        join_user_name.error_text = "¡El nombre no puede estar vacío!"
        page.update()

```
Este fragmento se ejecuta cuando el usuario hace clic en el botón Entrar. El evento on_click activa la función join_chat_click, la cual valida la información ingresada y permite el acceso al chat. Esto representa claramente el manejo de eventos del mouse.
### 2) Evento de teclado (on_submit)
```python
new_message = ft.TextField(
    hint_text="Escribe algo...", 
    expand=True, 
    on_submit=send_message_click
)

```
Este bloque detecta cuando el usuario presiona la tecla Enter al escribir un mensaje. El evento on_submit ejecuta la función send_message_click, permitiendo el envío inmediato del mensaje. Esto corresponde al manejo de eventos del teclado.
### 3) Manejo del evento de envío de mensajes
```python
def send_message_click(e):
    if new_message.value != "":
        page.pubsub.send_all(
            Message(
                user_name=state["name"], 
                text=new_message.value, 
                message_type="chat_message"
            )
        )

```
Este fragmento gestiona el evento de envío de mensajes, procesando el texto ingresado y transmitiéndolo a todos los usuarios conectados. Representa el manejo lógico del evento y la ejecución de la acción correspondiente.
### 4) Evento del sistema (recepción de mensajes)
```python
page.pubsub.subscribe(on_message)
def on_message(message: Message):
    if message.message_type == "chat_message":
        m = ChatMessage(message)
    chat.controls.append(m)
    page.update()

```
Este bloque detecta automáticamente la llegada de nuevos mensajes mediante un evento del sistema. Al recibir un mensaje, se ejecuta la función on_message, la cual actualiza la interfaz gráfica en tiempo real. Esto demuestra el manejo de eventos generados internamente por la aplicación.

---
### Importancia del Manejo de Eventos en el Chat

El correcto manejo de eventos permite que el chat funcione de manera dinámica, interactiva y eficiente, ya que:

Permite el envío y recepción inmediata de mensajes.

Detecta acciones del usuario en tiempo real.

Actualiza automáticamente la interfaz gráfica.

Mejora la experiencia del usuario.

### Imagenes 
<img width="287" height="218" alt="image" src="https://github.com/user-attachments/assets/fb9d8791-93d2-4a1c-8053-0fbed8518649" />


# 1.4 – Manejo de Componentes Gráficos de Control

## Introducción

El manejo de componentes gráficos de control es una parte fundamental en el desarrollo de interfaces gráficas de usuario (GUI), ya que permite que el usuario interactúe directamente con la aplicación. Estos componentes hacen posible la entrada, salida y manipulación de la información dentro del sistema, logrando que los programas sean más dinámicos, intuitivos y fáciles de utilizar.

Los componentes gráficos incluyen elementos como botones, cuadros de texto, etiquetas, listas desplegables, casillas de verificación y otros controles visuales que permiten ejecutar acciones y mostrar resultados en pantalla.

En este tema se desarrolla un programa que emplea distintos componentes gráficos de control, demostrando cómo se integran dentro de una aplicación para facilitar la interacción con el usuario.

---

## Objetivo

Comprender el funcionamiento y la correcta utilización de los componentes gráficos de control dentro de una interfaz gráfica, así como su integración en programas funcionales que permitan una comunicación clara y eficiente entre el usuario y el sistema.

---


Los componentes gráficos de control son elementos visuales que permiten al usuario interactuar con una aplicación. Estos controles reciben datos, ejecutan acciones y muestran información de manera clara y organizada.

### Principales Componentes Gráficos

- **Label (Etiqueta):** Muestra texto informativo en pantalla.
- **Entry (Campo de texto):** Permite al usuario ingresar información.
- **Button (Botón):** Ejecuta una acción al ser presionado.
- **ComboBox (Lista desplegable):** Permite seleccionar una opción entre varias.
- **CheckButton (Casilla de verificación):** Permite seleccionar múltiples opciones.
- **RadioButton:** Permite seleccionar una sola opción entre varias alternativas.

El uso correcto de estos componentes mejora la experiencia del usuario, ya que facilita la comprensión del sistema y permite una interacción clara con la aplicación.

---

## Relación con el Programa

En el programa desarrollado se emplean diferentes componentes gráficos de control que permiten al usuario:

- Introducir datos mediante campos de texto.
- Ejecutar acciones por medio de botones.
- Visualizar resultados mediante etiquetas.
- Controlar la interacción con la interfaz gráfica.

Cada componente cumple una función específica dentro del flujo del programa y contribuye al correcto funcionamiento de la aplicación.

---

## Ejemplo de Código – Componentes Gráficos de Control

```python
import tkinter as tk

# Crear ventana principal
ventana = tk.Tk()
ventana.title("Ejemplo Componentes Gráficos")
ventana.geometry("350x250")

# Etiqueta
label = tk.Label(ventana, text="Ingresa tu nombre:")
label.pack(pady=5)

# Campo de texto
entrada = tk.Entry(ventana)
entrada.pack(pady=5)

# Función asociada al botón
def mostrar_nombre():
    nombre = entrada.get()
    resultado.config(text=f"Hola, {nombre}")

# Botón
boton = tk.Button(ventana, text="Mostrar", command=mostrar_nombre)
boton.pack(pady=10)

# Etiqueta de salida
resultado = tk.Label(ventana, text="")
resultado.pack(pady=10)

ventana.mainloop()
```
### Explicación del Código

Label: Se utiliza para mostrar texto informativo al usuario.

Entry: Permite ingresar datos desde el teclado.

Button: Ejecuta una acción al ser presionado.

command=mostrar_nombre: Asocia una función al botón.

resultado.config(): Permite modificar dinámicamente el texto mostrado en pantalla.

Estos componentes hacen posible una interacción clara y sencilla con la aplicación.

### Importancia del Manejo de Componentes Gráficos

El correcto manejo de los componentes gráficos:

Mejora la experiencia del usuario.

Facilita el uso del sistema.

Permite desarrollar aplicaciones más interactivas.

Ayuda a crear interfaces claras, ordenadas y funcionales.
### Imagenes 
<img width="1248" height="517" alt="image" src="https://github.com/user-attachments/assets/744a6bae-e711-4fa3-abea-ddbb14efa51a" />

### Codigo Calculadora 
```python
import flet as ft

def main(page: ft.Page):
    page.title = "Calculadora TAP"
    page.window_width = 280
    page.window_height = 550
    page.window_resizable = False
    page.padding = 15

    txt_display = ft.Text("0", size=30, color="white")

    seccion_display = ft.Container(
        content=txt_display,
        bgcolor=ft.Colors.BLACK,
        height=70,
        padding=10,
        alignment=ft.Alignment(1, 0), 
        border=ft.border.all(1, ft.Colors.RED),
        border_radius=5
    )

    # LÓGICA DE LA CALCULADORA
    def btn_click(e):
        valor = e.control.content.value
        
        if valor == "C":
            txt_display.value = "0"
        elif valor == "=":
            try:
                # eval() calcula la operación matemática escrita en el texto
                txt_display.value = str(eval(txt_display.value))
            except:
                txt_display.value = "Error"
        else:
            if txt_display.value == "0" or txt_display.value == "Error":
                txt_display.value = valor
            else:
                txt_display.value += valor
        
        page.update()

    def crear_boton(texto, color="blue", expand=1):
        return ft.Container(
            content=ft.Text(texto, size=20, weight="bold"),
            expand=expand, 
            height=50, 
            bgcolor=color, 
            border=ft.border.all(1, "white"),
            alignment=ft.Alignment(0, 0), 
            border_radius=5,
            on_click=btn_click
        )

    # SECCIÓN DE NÚMEROS
    seccion_numeros = ft.Column(
        controls=[
            ft.Row(controls=[crear_boton("7"), crear_boton("8"), crear_boton("9")]),
            ft.Row(controls=[crear_boton("4"), crear_boton("5"), crear_boton("6")]),
            ft.Row(controls=[crear_boton("1"), crear_boton("2"), crear_boton("3")]),
            # AQUÍ ESTÁ EL CAMBIO: El 0, la C y el = juntos
            ft.Row(controls=[
                crear_boton("0", color="blue"), 
                crear_boton("C", color="blue"), 
                crear_boton("=", color="blue")
            ]),
        ],
        spacing=10
    )

    seccion_operaciones = ft.Row(
        controls=[
            crear_boton("+", "green"),
            crear_boton("-", "green"),
            crear_boton("*", "green"),
            crear_boton("/", "green"),
        ]
    )

    page.add(
        ft.Column(
            controls=[
                seccion_display,
                ft.Text("Números y Controles:", size=12, weight="bold"),
                seccion_numeros,
                ft.Divider(),
                ft.Text("Operaciones:", size=12, weight="bold"),
                seccion_operaciones
            ],
            spacing=15
        )
    )

if __name__ == "__main__":
    ft.app(target=main)
```
### Codigo Chat Grupal
```python
import flet as ft
from dataclasses import dataclass

@dataclass
class Message:
    user_name: str
    text: str
    message_type: str

class ChatMessage(ft.Row):
    def __init__(self, message: Message):
        super().__init__()
        self.message = message
        self.vertical_alignment = ft.CrossAxisAlignment.START
        self.controls = [
            ft.CircleAvatar(
                content=ft.Text(self.get_initials(self.message.user_name)),
                color=ft.Colors.WHITE,
                bgcolor=self.get_avatar_color(self.message.user_name),
            ),
            ft.Column(
                tight=True,
                spacing=5,
                controls=[
                    ft.Text(self.message.user_name, weight=ft.FontWeight.BOLD),
                    ft.Text(self.message.text, selectable=True),
                ],
            ),
        ]

    def get_initials(self, user_name: str):
        return user_name[:1].capitalize() if user_name else "?"

    def get_avatar_color(self, user_name: str):
        colors_lookup = [ft.Colors.AMBER, ft.Colors.BLUE, ft.Colors.BROWN, ft.Colors.CYAN, 
                         ft.Colors.GREEN, ft.Colors.INDIGO, ft.Colors.LIME, ft.Colors.ORANGE, 
                         ft.Colors.PINK, ft.Colors.PURPLE, ft.Colors.RED, ft.Colors.TEAL]
        return colors_lookup[hash(user_name) % len(colors_lookup)]

def main(page: ft.Page):
    page.horizontal_alignment = ft.CrossAxisAlignment.STRETCH
    page.title = "Chat Grupal"

    # --- CAMBIO CLAVE: Variable local dentro de main ---
    # Esto hace que 'my_user_name' sea UNICO para cada pestaña o celular
    state = {"name": ""} 

    def on_message(message: Message):
        if message.message_type == "chat_message":
            m = ChatMessage(message)
        elif message.message_type == "login_message":
            m = ft.Text(message.text, italic=True, color=ft.Colors.BLACK_45, size=12)
        chat.controls.append(m)
        page.update()

    page.pubsub.subscribe(on_message)

    def join_chat_click(e):
        if not join_user_name.value:
            join_user_name.error_text = "¡El nombre no puede estar vacío!"
            page.update()
        else:
            # Guardamos el nombre solo para ESTA conexión
            state["name"] = join_user_name.value
            welcome_dlg.open = False
            new_message.prefix = ft.Text(f"{state['name']}: ")
            page.pubsub.send_all(
                Message(
                    user_name=state["name"], 
                    text=f"{state['name']} se ha unido al chat.", 
                    message_type="login_message"
                )
            )
            page.update()

    def send_message_click(e):
        if new_message.value != "":
            # Usamos el nombre guardado en el estado de esta página
            page.pubsub.send_all(
                Message(
                    user_name=state["name"], 
                    text=new_message.value, 
                    message_type="chat_message"
                )
            )
            new_message.value = ""
            new_message.focus()
            page.update()

    join_user_name = ft.TextField(label="Tu nombre", autofocus=True, on_submit=join_chat_click)
    welcome_dlg = ft.AlertDialog(
        open=True,
        modal=True,
        title=ft.Text("¡Bienvenido!"),
        content=ft.Column([join_user_name], width=300, height=70, tight=True),
        actions=[ft.ElevatedButton("Entrar", on_click=join_chat_click)],
    )

    chat = ft.ListView(expand=True, spacing=10, auto_scroll=True)
    new_message = ft.TextField(hint_text="Escribe algo...", expand=True, on_submit=send_message_click)

    page.overlay.append(welcome_dlg)
    page.add(
        ft.Container(content=chat, border=ft.Border.all(1, ft.Colors.OUTLINE), border_radius=5, padding=10, expand=True),
        ft.Row([new_message, ft.IconButton(icon=ft.Icons.SEND_ROUNDED, on_click=send_message_click)]),
    )

# Recuerda usar tu IP real en lugar de 0.0.0.0 si quieres probar directo
ft.app(target=main, view=ft.AppView.WEB_BROWSER, host="0.0.0.0", port=8000)
```
### Codigo Formulario

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Registro de Estudiantes"
    page.bgcolor = "#FDFBE3" 
    page.padding = 30
    page.theme_mode = ft.ThemeMode.LIGHT

    color_base = "#4D2A32"

    # --- CONTROLES DE ENTRADA ---
    txt_nombre = ft.TextField(label="Nombre", expand=True, border_color=color_base)
    txt_control = ft.TextField(label="Número de control", expand=True, border_color=color_base)
    txt_email = ft.TextField(label="Email", border_color=color_base, hint_text="ejemplo@gmail.com")

    dd_carrera = ft.Dropdown(
        label="Carrera",
        expand=True,
        border_color=color_base,
        options=[
            ft.dropdown.Option("Ingeniería en Sistemas"),
            ft.dropdown.Option("Ingeniería Civil"),
            ft.dropdown.Option("Ingeniería Industrial"),
        ]
    )

    dd_semestre = ft.Dropdown(
        label="Semestre",
        expand=True,
        border_color=color_base,
        options=[ft.dropdown.Option(str(i)) for i in range(1, 13)]
    )

    opciones_genero = ft.RadioGroup(
        content=ft.Row([
            ft.Radio(value="Masculino", label="Masculino", fill_color=color_base),
            ft.Radio(value="Femenino", label="Femenino", fill_color=color_base),
        ])
    )

    lbl_error_genero = ft.Text("", color="red", size=12, weight="bold")

    # --- FUNCIÓN PARA CERRAR LA VENTANITA ---
    def cerrar_dialogo(e):
        dlg_datos.open = False
        page.update()

    # --- DEFINICIÓN DE LA VENTANITA (AlertDialog) ---
    dlg_datos = ft.AlertDialog(
        title=ft.Text("Resumen de Registro"),
        content=ft.Text(""), # Aquí se inyectarán los datos
        actions=[
            ft.TextButton("Entendido", on_click=cerrar_dialogo),
        ],
    )

    # Agregamos el diálogo a la página desde el inicio para que esté listo
    page.overlay.append(dlg_datos)

    def validar(e):
        hay_error = False

        # Resetear errores
        campos = [txt_nombre, txt_control, txt_email, dd_carrera, dd_semestre]
        for campo in campos:
            campo.error_text = None
            campo.border_color = color_base
        lbl_error_genero.value = ""

        # Validaciones
        if not txt_nombre.value:
            txt_nombre.error_text = "Obligatorio"
            txt_nombre.border_color = "red"
            hay_error = True
        
        if not txt_control.value:
            txt_control.error_text = "Obligatorio"
            txt_control.border_color = "red"
            hay_error = True
            
        email_val = txt_email.value.lower().strip()
        if not email_val or not email_val.endswith("@gmail.com"):
            txt_email.error_text = "Usa una cuenta @gmail.com"
            txt_email.border_color = "red"
            hay_error = True

        if not dd_carrera.value:
            dd_carrera.error_text = "Selecciona carrera"
            dd_carrera.border_color = "red"
            hay_error = True

        if not dd_semestre.value:
            dd_semestre.error_text = "Selecciona semestre"
            dd_semestre.border_color = "red"
            hay_error = True

        if not opciones_genero.value:
            lbl_error_genero.value = "Selecciona un género"
            hay_error = True

        # --- MOSTRAR VENTANITA SI NO HAY ERRORES ---
        if not hay_error:
            # Armamos el mensaje
            dlg_datos.content.value = (
                f"Estudiante: {txt_nombre.value}\n"
                f"No. Control: {txt_control.value}\n"
                f"Correo: {txt_email.value}\n"
                f"Carrera: {dd_carrera.value}\n"
                f"Semestre: {dd_semestre.value}\xb0\n"
                f"Género: {opciones_genero.value}"
            )
            dlg_datos.open = True # Activamos
            page.update() # Refrescamos para que se vea
        else:
            page.update() # Refrescamos para ver los errores en rojo

    btn_enviar = ft.ElevatedButton(
        content=ft.Text("Enviar Datos", color="white", weight="bold"),
        bgcolor=color_base,
        width=400,
        style=ft.ButtonStyle(shape=ft.RoundedRectangleBorder(radius=8)),
        on_click=validar
    )

    page.add(
        ft.Column([
            ft.Text("Formulario de Registro", size=28, weight="bold", color=color_base),
            txt_nombre,
            txt_control,
            txt_email,
            ft.Row([dd_carrera, dd_semestre], vertical_alignment=ft.CrossAxisAlignment.START),
            ft.Column([
                ft.Text("Género:", weight="bold", size=16, color=color_base),
                opciones_genero,
                lbl_error_genero 
            ], spacing=5),
            ft.Divider(height=10, color="transparent"),
            btn_enviar
        ], spacing=15)
    )

ft.app(target=main)
```
### Bibliografia
# Bibliografía

- Oracle. (2023). *The Java Tutorials – Creating a GUI With Swing*. https://docs.oracle.com/javase/tutorial/uiswing/

- Pressman, R. S., & Maxim, B. R. (2015). *Ingeniería del software: Un enfoque práctico* (8.ª ed.). McGraw-Hill Education.

- Sommerville, I. (2016). *Ingeniería del software* (10.ª ed.). Pearson Educación.

- Python Software Foundation. (2024). *Tkinter — Python interface to Tcl/Tk*. https://docs.python.org/3/library/tkinter.html

- Python Software Foundation. (2024). *GUI Programming in Python*. https://wiki.python.org/moin/GuiProgramming

- Flet. (2024). *Flet Documentation*. https://flet.dev/docs/

- W3Schools. (2024). *Python GUI Programming (Tkinter)*. https://www.w3schools.com/python/python_gui_simple.asp

- GeeksforGeeks. (2024). *Python GUI – Tkinter*. https://www.geeksforgeeks.org/python-gui-tkinter/

- IBM. (2023). *User Interface Design Basics*. https://www.ibm.com/docs/en/engineering-lifecycle-management-suite/lifecycle-optimization-workbench/6.0.5?topic=design-user-interface-basics

- Nielsen, J. (2020). *10 Usability Heuristics for User Interface Design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

- Microsoft. (2023). *Event-driven programming concepts*. https://learn.microsoft.com/en-us/dotnet/standard/events/

- TutorialsPoint. (2024). *Event Handling in Programming*. https://www.tutorialspoint.com/event-handling-in-programming

- Silberschatz, A., Galvin, P. B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley.
