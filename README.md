# Detección de emociones faciales con FER2013

[Abrir en Google Colab](https://colab.research.google.com/github/Alejandro-Santos7/facial-expression-colab/blob/main/emotion-detector.ipynb)

Una red neuronal convolucional basada en MobileNetV2 (preentrenada en ImageNet y ajustada con *fine-tuning*) clasifica siete emociones: enojo, disgusto, miedo, alegría, neutral, tristeza y sorpresa. El resultado es una estimación, no determina cómo se siente una persona.

## Cómo ejecutarlo

1. Abre `emotion-detector.ipynb` y conecta un entorno de ejecución. Se recomienda una GPU (por ejemplo, T4) para acelerar el entrenamiento.
2. Coloca el dataset de FER2013, obtenido desde [Kaggle](https://www.kaggle.com/datasets/deadskull7/fer2013), en `/content/dataset_fer2013/` con las carpetas `train/` y `test/`, cada una con una subcarpeta por clase.
3. Ejecuta la celda de entrenamiento: entrena primero la cabeza nueva durante 8 épocas y luego realiza *fine-tuning* de las últimas capas durante hasta 12 épocas con parada anticipada. Al finalizar muestra la precisión sobre el conjunto de prueba (alrededor del 55%) y guarda el modelo en `/content/modelo_emociones_mobilenet.keras`.
4. Ejecuta la celda de la interfaz: detecta el rostro más grande con un cascade de Haar y muestra la emoción, su confianza y las probabilidades de las siete clases.

La interfaz usa Gradio. Puedes activar la **cámara en vivo** (transmisión continua) o **subir una foto** JPG/PNG. La celda genera un enlace público de Gradio con `share=True`, válido durante aproximadamente una semana; no lo compartas si la cámara puede mostrar información sensible.

El repositorio no incluye pesos entrenados: cada entorno nuevo necesita ejecutar el entrenamiento. Los rostros se procesan en la memoria del entorno de Colab.
