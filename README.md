# 🎨 Generador de Paletas de Colores - Go

Una aplicación web moderna construida en **Go** que genera hermosas paletas de colores interactivas.

## 🚀 Características

- ✨ Genera paletas aleatorias de 5 colores
- 🎯 Interfaz web moderna y responsiva
- 📋 Copiar colores en formato HEX y RGB
- ⬇️ Descargar paletas
- 🔄 Regenerar paletas instantáneamente
- 📱 Compatible con móviles
- ⚡ Rápido y eficiente (backend en Go)

## 📋 Requisitos

- **Go 1.21** o superior
- Un navegador web moderno

## 🏃 Cómo ejecutar

### 1. Navega a la carpeta del proyecto
```bash
cd "c:\Users\valen\trabajo sena\Go"
```

### 2. Ejecuta la aplicación
```bash
go run main.go
```

### 3. Abre tu navegador
Visita: **http://localhost:8080**

## 📡 API Endpoints

### Generar paleta de 5 colores
```
GET /api/palette
```

**Response:**
```json
{
  "data": {
    "id": "1702900800000000000",
    "colors": [
      {
        "hex": "#FF6B6B",
        "rgb": "rgb(255, 107, 107)"
      },
      ...
    ]
  }
}
```

### Generar paleta personalizada
```
GET /api/palette/custom?count=10
```

Parámetro `count`: número de colores (1-20, default: 5)

## 🛠️ Desarrollo

### Estructura
- `main.go` - Aplicación principal con servidor HTTP
- `go.mod` - Configuración del módulo Go

### Funcionalidades principales
- **generateRandomColor()** - Genera un color aleatorio en HEX y RGB
- **generatePalette()** - Crea una paleta de 5 colores
- **handleGeneratePalette()** - Endpoint para generar paletas
- **handleColorCount()** - Endpoint para paletas personalizadas

## 🎨 Tecnologías

- **Backend:** Go (net/http)
- **Frontend:** HTML5, CSS3, JavaScript Vanilla
- **Estilos:** CSS moderno con gradientes y animaciones

## 📦 Build para producción

```bash
go build -o colorpalette.exe main.go
./colorpalette.exe
```

## 📝 Notas

- La aplicación genera colores completamente aleatorios
- Todos los datos se procesan en el servidor
- Sin dependencias externas (Go standard library)
- CORS habilitado para solicitudes desde otros orígenes

## 👨‍💻 Autor

Creado para tu portafolio de proyectos

---

**¡Disfruta generando paletas hermosas! 🎨**
