# Guía de Inicio: De JavaScript a Aplicaciones Móviles con Expo

Esta guía está diseñada para quienes conocen **HTML, CSS y JavaScript básico** y quieren empezar a crear aplicaciones para celulares (iOS y Android).

---

## 1. El Gran Cambio: Del Navegador al Celular

En el desarrollo web, usas JavaScript para modificar el HTML (el DOM). En el desarrollo móvil, **JavaScript crea la estructura directamente** a través de funciones llamadas "Componentes".

- **Sin HTML:** No existen `<div>`, `<h1>` o `<img>`. Usamos piezas pre-construidas por React Native.
- **Sin Archivos .css:** Los estilos se escriben directamente en JavaScript como objetos.
- **Sin `document.getElementById`:** No manipulamos elementos manualmente. Si un dato cambia en el código, la pantalla se actualiza sola.

---

## 2. Equivalencias Directas

Para ayudarte a empezar, aquí tienes cómo se traduce lo que ya sabes de la web al mundo móvil:

| Si usabas en Web... | En Móvil usas... | ¿Para qué sirve? |
| :--- | :--- | :--- |
| `<div>` | `<View>` | Es una "caja" o contenedor para agrupar elementos. |
| `<h1>`, `<p>`, `<span>` | `<Text>` | **Todo** texto debe ir obligatoriamente aquí. |
| `<button>` | `<Pressable>` | Un área que detecta cuando el usuario la toca. |
| `<img>` | `<Image>` | Para mostrar imágenes locales o de internet. |
| `background-color` | `backgroundColor` | Los estilos usan camelCase (sin guiones). |

---

## 3. ¿Qué es un Componente?

En React Native, una pantalla es simplemente una **función de JavaScript** que devuelve la estructura de la interfaz. 

```javascript
// Una función que representa una parte de la pantalla
function MiPantalla() {
  return (
    <View>
      <Text>Hola, este es mi primer componente</Text>
    </View>
  );
}
```

---

## 4. Manejo de Datos: El "Estado"

En JS básico, usas variables (`let`, `const`). En aplicaciones móviles, para que la pantalla cambie cuando ocurre algo (ej: click en un botón), usamos una función especial llamada `useState`. 

Esto le avisa a la aplicación: *"Este dato cambió, por favor dibuja la pantalla de nuevo"*.

---

## 5. Estilos (CSS en JavaScript)

Los estilos no viven en un archivo separado. Usamos `StyleSheet.create` para definir cómo se ve cada pieza. Es muy parecido a CSS, pero escrito como un objeto de JavaScript.

**Diferencia clave:** En el celular, todo se ordena usando **Flexbox** (columnas y filas). Por defecto, los elementos se apilan uno debajo del otro (columna).

---

## 6. Ejemplo Completo Comentado

Este es el código de una aplicación básica que suma números:

```javascript
import React, { useState } from 'react';
import { View, Text, StyleSheet, Pressable } from 'react-native';

export default function App() {
  // 1. Creamos una variable especial (estado)
  // 'valor' es el dato, 'setValor' es la función para cambiarlo
  const [valor, setValor] = useState(0);

  return (
    <View style={styles.contenedor}>
      <Text style={styles.titulo}>Mi Contador</Text>
      
      <View style={styles.tarjeta}>
        <Text style={styles.numero}>{valor}</Text>

        {/* 2. En lugar de addEventListener, usamos onPress */}
        <Pressable 
          style={styles.boton} 
          onPress={() => setValor(valor + 1)}
        >
          <Text style={styles.textoBoton}>SUMAR 1</Text>
        </Pressable>
      </View>
    </View>
  );
}

// 3. Estilos similares a CSS
const styles = StyleSheet.create({
  contenedor: {
    flex: 1, // Ocupa toda la pantalla
    backgroundColor: '#f5f5f5',
    justifyContent: 'center', // Centra verticalmente
    alignItems: 'center',     // Centra horizontalmente
  },
  titulo: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  tarjeta: {
    backgroundColor: 'white',
    padding: 30,
    borderRadius: 15,
    alignItems: 'center',
    width: '80%',
  },
  numero: {
    fontSize: 48,
    marginBottom: 20,
  },
  boton: {
    backgroundColor: '#007AFF',
    paddingVertical: 12,
    paddingHorizontal: 25,
    borderRadius: 8,
  },
  textoBoton: {
    color: 'white',
    fontWeight: 'bold',
  }
});
```

---

## 7. ¿Qué es Expo y por qué lo usamos?

Si React Native es el motor de tu aplicación, **Expo es la caja de herramientas y el chasis completo**. 

Tradicionalmente, para crear una app móvil necesitabas instalar Android Studio (para Android) o Xcode (para iOS), lo cual requiere computadoras muy potentes y configuraciones que tardan horas. Expo elimina todo eso.

### Los 3 pilares de Expo:

1.  **Expo Go:** Es una aplicación que instalas en tu celular real (está en la Play Store y App Store). Te permite ejecutar tu código de JavaScript en tu teléfono al instante, como si estuvieras abriendo una página web, pero con rendimiento nativo.
2.  **Expo SDK:** Es una librería gigante de funciones listas para usar. ¿Quieres usar la cámara, el acelerómetro, el GPS o las notificaciones? Expo ya tiene una función de JavaScript lista para que no tengas que escribir código complicado en Java o Swift.
3.  **EAS (Expo Application Services):** Cuando termines tu app, Expo tiene servidores que "construyen" el archivo final (`.apk` para Android o `.ipa` para iOS) por ti, para que puedas subirlo a las tiendas.

---

## 8. Guía de Uso: Tu flujo de trabajo diario

Aquí tienes los pasos exactos para empezar a programar:

### Paso 1: Preparación (Solo se hace una vez)
Instala **Node.js** en tu computadora. Esto te dará acceso a `npx`, que es el comando que usaremos para todo.

### Paso 2: Crear el proyecto
Abre una terminal y escribe:
```bash
npx create-expo-app mi-primera-app
```
Esto creará una carpeta con todos los archivos necesarios.

### Paso 3: Iniciar el desarrollo
Entra a la carpeta y arranca el servidor:
```bash
cd mi-primera-app
npx expo start
```
Verás un código QR gigante en tu terminal.

### Paso 4: Verlo en tu celular
1. Abre la app **Expo Go** en tu celular.
2. Escanea el código QR de la terminal.
3. ¡Listo! Cada vez que cambies algo en tu código y guardes el archivo, verás el cambio en tu celular en menos de un segundo (esto se llama *Fast Refresh*).

### Paso 5: Depuración (Consola)
Si haces un `console.log()` en tu código, los mensajes no aparecerán en el celular, sino en la **terminal de tu computadora** donde ejecutaste el servidor.
