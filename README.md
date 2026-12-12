# Clasificación de expresiones faciales con FER2013

[Abrir en Google Colab](https://colab.research.google.com/github/Alejandro-Santos7/facial-expression-colab/blob/main/Facial-Expression.ipynb)

Una red neuronal convolucional clasifica tres expresiones visibles (alegría, tristeza y enojo). El resultado no determina cómo se siente una persona.

## Cómo ejecutarlo

1. Abre el cuaderno y conecta un entorno de ejecución. Una GPU puede acelerar el entrenamiento.
2. Ejecuta las secciones 1 a 5 en orden. El cuaderno descarga FER2013 desde [Kaggle](https://www.kaggle.com/datasets/deadskull7/fer2013), entrena durante 10 épocas y muestra la evaluación.
3. Ejecuta la sección 6. Pulsa **Activar cámara** y concede el permiso del navegador, o usa **Elegir foto** con un JPG o PNG. Pulsa **Apagar cámara** para detener el envío de fotogramas a Colab.

La sección 6 reconstruye automáticamente `/content/facial-expression.html` desde el propio cuaderno. No hace falta subir el HTML ni clonar este repositorio. El archivo HTML separado permite consultar la interfaz y depende del código Python de Colab para clasificar. Si lo modificas, actualiza también la copia integrada.

El repositorio no incluye pesos entrenados. Cada entorno nuevo necesita ejecutar el entrenamiento. Las imágenes de la cámara se procesan en la memoria del entorno de Colab.
