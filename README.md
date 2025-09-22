# Speech Translation

Este proyecto implementa una solución de **Traducción de Voz** utilizando los servicios de Azure AI Language. Permite convertir el habla en texto y traducirlo a diferentes idiomas en tiempo real.

## Tecnologías utilizadas
- ☁️ Azure Speech Service
- 🐍 Python
- 📦 SDK de Azure Cognitive Services
- 💻 Azure CLI

## 🧩 ¿Qué es el Servicio de voz de Azure?
**Azure AI Speech** incluye una API de traducción de voz que puede usar para traducir el lenguaje hablado. 

🗣️ ***Text-to-Speech (TTS)***: Convierte texto en voz natural y expresiva.

🎙️ ***Speech-to-Text (STT)***: Reconoce y transcribe voz en tiempo real.

🌍 ***Traducción de voz***: Traduce voz en diferentes idiomas de manera instantánea.

## 📌 Características del proyecto

✔️ Se recibe un mensaje mediante voz.
✔️ Se devuelve el mensaje traducido en texto y voz.
✔️ Tres idiomas elegibles para mostrar la traducción.

### 📂 Estructura del proyecto
```bash
speech-translation/
│── translator.py      # Código principal del traductor de voz
│── requirements.txt   # Dependencias del proyecto
│── README.md          # Documentación del proyecto
```

## 📖 Recursos
- 📌 [Documentación oficial de Azure Speech](https://learn.microsoft.com/es-mx/azure/ai-services/speech-service/)
- 📌 [SDK de Azure para Python](https://pypi.org/project/azure-cognitiveservices-speech/)