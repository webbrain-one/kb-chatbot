

# 🧠 Chatbot de Base de Conocimientos Impulsado por IA

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)](https://streamlit.io)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)](https://langchain.com)
[![Claude](https://img.shields.io/badge/Anthropic-Claude--3.5--Haiku-purple.svg)](https://anthropic.com)

*Transforma tus documentos en una base de conocimientos inteligente y conversacional*

</div>

## 🚀 Resumen

Este **Chatbot de Base de Conocimientos Impulsado por IA** revoluciona la forma en que las organizaciones interactúan con sus repositorios de documentos. Construido con tecnologías de vanguardia, permite conversaciones en lenguaje natural con tus documentos PDF y de texto, proporcionando respuestas instantáneas y contextuales respaldadas por citas de fuentes.

**Ideal para:**

- 📊 **Equipos de Datos** - Consultar artículos de investigación, documentación y informes
- 🏢 **Gestión Empresarial del Conocimiento** - Inteligencia documental centralizada
- 🎯 **Inteligencia de Negocios** - Extraer información clave de documentos corporativos
- 📚 **Investigación y Desarrollo** - Acelerar el descubrimiento de información

## ✨ Características Principales

### 🔍 **Procesamiento Inteligente de Documentos**

- **Soporte Multiformato**: Ingesta de documentos PDF y TXT
- **Fragmentación Inteligente**: Segmentación optimizada de texto para una mejor recuperación
- **Incrustaciones Vectoriales**: Transformadores de última generación para búsqueda semántica

### 💬 **Interfaz de IA Conversacional**

- **Consultas en Lenguaje Natural**: Formula preguntas en español sencillo
- **Respuestas con Contexto**: Mantiene el historial de conversación para interacciones coherentes
- **Atribución de Fuentes**: Cada respuesta incluye citas relevantes de los documentos
- **Procesamiento en Tiempo Real**: Respuestas instantáneas con indicadores visuales de carga

### 🛠 **Arquitectura Lista para Empresas**

- **Base de Datos Vectorial Escalable**: ChromaDB para búsqueda eficiente de similitudes
- **Integración Avanzada de LLM**: Impulsado por Anthropic's Claude 3.5 Haiku
- **Gestión de Memoria**: Búfer de conversación para retención de contexto
- **Diseño Modular**: Separación limpia de responsabilidades para facilitar el mantenimiento

### 🎨 **Experiencia de Usuario Intuitiva**

- **Interfaz de Streamlit**: Aplicación web moderna y receptiva
- **Carga Arrastrando y Soltando**: Gestión de documentos sin esfuerzo
- **Historial de Chat**: Hilos de conversación persistentes
- **Exploración de Fuentes**: Vistas previas expandibles de documentos de referencia

## 🖥️ Interfaz

![Knowledge Base Chatbot Demo](snapshot.png)

## 🏗 Arquitectura Técnica

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Streamlit UI  │───▶│  Document Loader │───▶│   Text Splitter │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Claude 3.5    │◀───│  Retrieval Chain │◀───│  Vector Store   │
│     Haiku       │    │   (LangChain)    │    │   (ChromaDB)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 🚀 Primeros Pasos

### Prerrequisitos

- Python 3.11 o superior
- Clave API de Anthropic

### Instalación

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/yourusername/kb-chatbot.git
   cd kb-chatbot
   ```

2. **Configurar el entorno de Python**

   ```bash
   # Usando uv (recomendado)
   uv sync
   ```

3. **Configurar variables de entorno**

   ```bash
   cp .env.example .env
   # Edita .env y agrega tu clave API de Anthropic
   echo "ANTHROPIC_API_KEY=your_api_key_here" >> .env
   ```

4. **Iniciar la aplicación**

   ```bash
   streamlit run app.py
   ```

5. **Acceder a la interfaz**
   Abre tu navegador en `http://localhost:8501`

### Guía de Inicio Rápido

1. **Subir Documentos**: Usa la barra lateral para cargar archivos PDF o TXT
2. **Procesar Documentos**: Haz clic en "Procesar Documentos" para crear la base de conocimientos
3. **Comenzar a Chatear**: Formula preguntas sobre tus documentos en lenguaje natural
4. **Explorar Fuentes**: Haz clic en las citas de las fuentes para ver fragmentos relevantes de los documentos

## 📋 Ejemplos de Uso

### Consultas de Inteligencia de Negocios

```
"¿Cuáles son las métricas clave de rendimiento mencionadas en el informe del Q3?"
"Resume los principales riesgos identificados en nuestra documentación de cumplimiento"
"¿Cuáles fueron las asignaciones presupuestarias discutidas para el departamento de marketing?"
```

### Investigación y Desarrollo

```
"¿Qué metodologías se utilizaron en los artículos de investigación de aprendizaje automático?"
"Compara los resultados experimentales entre diferentes estudios"
"¿Cuáles son las limitaciones mencionadas en la documentación técnica?"
```

### Políticas y Cumplimiento

```
"¿Cuáles son los requisitos para el cumplimiento de la privacidad de datos?"
"Resume las políticas del manual del empleado sobre el trabajo remoto"
"¿Qué protocolos de seguridad se describen en nuestra documentación de TI?"
```

## 🔧 Configuración

### Variables de Entorno

```env
ANTHROPIC_API_KEY=your_anthropic_api_key
```

### Opciones de Personalización

- **Tamaño del Fragmento**: Modifica `chunk_size` en `chatbot.py:57`
- **Cantidad de Recuperación**: Ajusta el parámetro `k` en `chatbot.py:65`
- **Selección de Modelo**: Cambia el modelo Claude en `chatbot.py:26`

## 🛠 Desarrollo

### Estructura del Proyecto

```
kb-chatbot/
├── app.py              # Interfaz web de Streamlit
├── chatbot.py          # Lógica principal del chatbot
├── pyproject.toml      # Dependencias del proyecto
└── .env.example        # Plantilla de entorno
```

### Componentes Clave

- **`KnowledgeBaseChatbot`**: Clase principal del chatbot que maneja el procesamiento de documentos y las consultas
- **Cargadores de Documentos**: Utilidades para procesar archivos PDF y de texto
- **Almacenamiento Vectorial**: Integración con ChromaDB para búsqueda semántica
- **Cadena de Conversación**: Orquestación con LangChain para generación aumentada por recuperación (RAG)

## 🚀 Despliegue

### Desarrollo Local

```bash
streamlit run app.py
```

### Despliegue con Docker

```bash
docker build -t kb-chatbot .
docker run -p 8501:8501 kb-chatbot
```

Aún en construcción

### Despliegue en la Nube

Compatible con:

- Streamlit Cloud
- AWS EC2/ECS
- Google Cloud Run
- Azure Container Instances

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas!

1. Haz un fork del repositorio
2. Crea una rama para tu funcionalidad
3. Realiza tus cambios
4. Agrega pruebas si es aplicable
5. Envía un pull request

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

## 🙏 Agradecimientos

- **Anthropic** por el LLM Claude 3.5 Haiku
- **LangChain** por el marco de trabajo RAG
- **LangGraph** por el marco de trabajo RAG
- **Streamlit** por la interfaz web
- **ChromaDB** por el almacenamiento vectorial
- **Hugging Face** por los modelos de incrustación

## 📞 Soporte

- 📧 Discord: andreaschandra#4851
- 💬 Issues: [GitHub Issues](https://github.com/andreaschandra/kb-chatbot/issues)
- 📖 Documentación: [Wiki](https://github.com/andreaschandra/kb-chatbot/wiki)

---

<div align="center">

**Construido con ❤️ para la interacción inteligente con documentos**

[⭐ Da estrella a este repositorio](https://github.com/andreaschandra/kb-chatbot) si te resulta útil.

</div>
