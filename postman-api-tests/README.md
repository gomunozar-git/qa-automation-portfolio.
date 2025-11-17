# Postman API Tests

Este proyecto contiene colecciones para pruebas automatizadas de API usando **Postman** y ejecución con **Newman**.

## ✅ Objetivo
Validar endpoints, respuestas y flujos de negocio mediante pruebas automatizadas.

## 🛠 Tecnologías
- Postman
- Newman (para ejecución desde línea de comandos)
- Node.js (para instalar Newman)

## 🚀 Cómo ejecutar
1. **Importar la colección en Postman**:
   - Abre Postman.
   - Importa el archivo `.json` desde la carpeta `collections`.

2. **Configurar entorno**:
   - Importa el archivo de entorno `.json` desde la carpeta `environments`.
   - Ajusta las variables según tu API.

3. **Ejecutar con Newman**:
   ```bash
   npm install -g newman
   newman run collections/tu-coleccion.json -e environments/tu-entorno.json --reporters cli,html
