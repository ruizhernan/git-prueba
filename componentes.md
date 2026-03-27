# Guía Detallada: Componentes en React Native

En React Native, el desarrollo se basa en **Componentes**. Un componente es una pieza de la interfaz (un botón, una barra de navegación, una tarjeta de usuario) que puedes reutilizar en diferentes partes de tu aplicación.

---

## 1. Componentes Creados por el Desarrollador (Reutilización)

Antes de ver los componentes que vienen con React Native, es fundamental entender cómo crear los tuyos propios para no repetir código.

### ¿Qué es un componente personalizado?
Es una función de JavaScript que devuelve elementos visuales. Imagina que quieres un botón con un diseño específico en 5 pantallas distintas. En lugar de escribir el código 5 veces, creas un componente llamado `MiBoton`.

### Uso de Props (Propiedades)
Las **Props** son la forma en que pasamos información a un componente. Funcionan exactamente igual que los argumentos de una función en JavaScript.

#### Ejemplo: Creando un componente reutilizable (`TarjetaUsuario.js`)
```javascript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

// Recibimos "props" como argumento de la función
export default function TarjetaUsuario(props) {
  return (
    <View style={styles.card}>
      {/* Usamos las propiedades que nos pasen */}
      <Text style={styles.nombre}>{props.nombre}</Text>
      <Text>{props.profesion}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { backgroundColor: 'white', padding: 15, borderRadius: 10, margin: 10 }
});
```

#### Ejemplo: Importando y usando el componente en otra pantalla (`App.js`)
```javascript
import React from 'react';
import { View } from 'react-native';
import TarjetaUsuario from './TarjetaUsuario'; // Importamos nuestro componente

export default function App() {
  return (
    <View>
      {/* Reutilizamos el componente pasándole diferentes datos */}
      <TarjetaUsuario nombre="Juan Pérez" profesion="Diseñador" />
      <TarjetaUsuario nombre="Ana Gómez" profesion="Desarrolladora" />
    </View>
  );
}
```

---

## 2. Componentes de Estructura y Contenedores (Nativos)

### `View` (El equivalente a `<div>`)
Es el componente más fundamental. Se usa para agrupar otros componentes, aplicar estilos de diseño (Flexbox) y crear la estructura de la interfaz.

*   **Cuándo usarlo:** Siempre que necesites un contenedor, una caja o una fila/columna de elementos.
*   **Dato técnico:** Por defecto, todos los `View` tienen `flexDirection: 'column'`.

```javascript
<View style={{ backgroundColor: 'blue', padding: 20 }}>
  {/* Otros componentes aquí */}
</View>
```

### `SafeAreaView` (El contenedor inteligente)
Los teléfonos modernos tienen "muescas" (notches), cámaras frontales y barras de inicio que pueden tapar tu contenido. `SafeAreaView` añade automáticamente el margen necesario para que tu app se vea bien en la zona segura de la pantalla.

---

## 3. Componentes de Contenido

### `Text` (El equivalente a `<span>`, `<p>`, `<h1>`)
En React Native **es obligatorio** que cualquier texto esté dentro de un componente `<Text>`. 

*   **Cuándo usarlo:** Títulos, párrafos, etiquetas de botones, etc.
*   **Nota:** Los estilos de texto (color, fuente, tamaño) solo funcionan en este componente.

```javascript
<Text style={{ fontSize: 20, fontWeight: 'bold' }}>
  Este es un título nativo
</Text>
```

### `Image` (El equivalente a `<img>`)
Se utiliza para mostrar imágenes locales o desde una URL de internet.

*   **Imágenes Locales:** Usas `require('./ruta/imagen.png')`.
*   **Imágenes Remotas:** Usas un objeto con la propiedad `uri` y **debes** definir un `width` y `height`.

```javascript
<Image 
  source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }} 
  style={{ width: 50, height: 50 }} 
/>
```

---

## 4. Componentes de Interacción y Entrada

### `Pressable` (El equivalente moderno a `<button>`)
Es un contenedor que detecta toques. Puedes meter dentro de un `Pressable` cualquier cosa para hacerla "clickeable".

```javascript
<Pressable onPress={() => alert("Hola!")}>
  <Text>PRESIONAR AQUÍ</Text>
</Pressable>
```

### `TextInput` (El equivalente a `<input>`)
Permite al usuario escribir. Usa `onChangeText` para capturar lo que se escribe.

```javascript
const [texto, setTexto] = useState('');

<TextInput
  placeholder="Escribe algo..."
  onChangeText={(nuevoTexto) => setTexto(nuevoTexto)}
  style={{ borderBottomWidth: 1 }}
/>
```

---

## 5. Componentes de Listas y Desplazamiento

### `ScrollView`
Permite que el contenido se pueda desplazar. Útil para pantallas cortas o formularios.

### `FlatList` (La lista optimizada)
Es el componente ideal para listas largas (contactos, mensajes). Solo dibuja lo que se ve en pantalla, ahorrando memoria.

```javascript
<FlatList
  data={miArrayDeDatos}
  renderItem={({ item }) => <Text>{item.nombre}</Text>}
/>
```

---

## 6. Resumen: ¿Qué usar y cuándo?

| Necesidad | Componente a usar |
| :--- | :--- |
| Crear una pieza reutilizable (Tarjeta, Botón propio) | **Componente Personalizado + Props** |
| Agrupar elementos o crear una fila/columna | `View` |
| Mostrar cualquier tipo de texto | `Text` |
| Mostrar una foto o icono | `Image` |
| Crear un elemento que se pueda tocar | `Pressable` |
| Permitir que el usuario escriba algo | `TextInput` |
| Una lista larga de elementos repetitivos | `FlatList` |
| Evitar que el contenido se tape con el notch | `SafeAreaView` |
