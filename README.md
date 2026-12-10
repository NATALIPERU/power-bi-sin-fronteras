
# 🚀 Power BI sin fronteras

## Cómo utilizar Notebooks en Fabric y construir dashboards en Power BI

Material de la ponencia presentada durante la celebración
del tercer aniversario de Microsoft Fabric.

📅 **Fecha:** 28 de noviembre de 2026  
📍 **Lugar:** Microsoft Perú - Lima, Perú  
🎤 **Ponente:** Natali Luján Allende  
💚 **Comunidad:** Fabric User Group Lima Perú

---

## 🎯 Objetivo del proyecto

Demostrar cómo integrar Microsoft Fabric, Python,
Machine Learning y Power BI para transformar datos
en información de valor para el negocio.

Como caso práctico, trabajamos la segmentación de
clientes mediante la metodología RFM y el algoritmo
de clustering K-Means.

## 🛠️ Tecnologías utilizadas

- Microsoft Fabric
- Microsoft Fabric Notebooks
- Lakehouse
- Python
- Machine Learning
- K-Means
- Power BI

## 🏗️ Flujo de trabajo

```mermaid
graph TD
    A[Datos de ventas] --> B[Microsoft Fabric Lakehouse]
    B --> C[Notebook - Python]
    C --> D[Análisis RFM]
    D --> E[Entrenamiento K-Means]
    E --> F[Inferencia y segmentación]
    F --> G[Resultados en Lakehouse]
    G --> H[Power BI]
    H --> I[Dashboard interactivo]
```

## 📊 Metodología RFM

La metodología RFM permite segmentar clientes
considerando tres dimensiones:

| Variable | Descripción |
|---|---|
| Recency | Tiempo transcurrido desde la última compra. |
| Frequency | Frecuencia de compra del cliente. |
| Monetary | Valor monetario de las compras del cliente. |

Estas variables permiten identificar diferentes
perfiles de clientes y contribuir al diseño de
estrategias comerciales y de fidelización.

## 🤖 Machine Learning: K-Means

K-Means es un algoritmo de aprendizaje no supervisado
que permite agrupar clientes con características
similares.

Su aplicación sobre las variables RFM permite
explorar segmentos de clientes según sus patrones
de comportamiento de compra.

## 📂 Contenido del repositorio

| Archivo | Descripción |
|---|---|
| NB_RFM_KMeans.ipynb | Notebook de entrenamiento del modelo. |
| NB_RFM_KMeans_Inference.ipynb | Notebook de inferencia y segmentación de clientes. |

## 🚀 Pasos para reproducir el proyecto

1. Crear un Workspace en Microsoft Fabric.
2. Crear un Lakehouse.
3. Cargar los datos de ventas.
4. Importar los Notebooks disponibles en este repositorio.
5. Configurar las conexiones y rutas de los datos.
6. Ejecutar el Notebook de entrenamiento.
7. Ejecutar el Notebook de inferencia.
8. Almacenar los resultados en el Lakehouse.
9. Conectar Power BI con los resultados.
10. Construir un dashboard interactivo.

## 💡 Aplicaciones de negocio

- Segmentación de clientes.
- Identificación de clientes de alto valor.
- Estrategias de fidelización.
- Personalización de campañas comerciales.
- Identificación de oportunidades de reactivación.
- Toma de decisiones basada en datos.

## 🎓 Recursos de aprendizaje

- [Microsoft Fabric](https://learn.microsoft.com/fabric/)
- [Microsoft Fabric Notebooks](https://learn.microsoft.com/fabric/data-engineering/how-to-use-notebook)
- [Power BI](https://learn.microsoft.com/power-bi/)
- [Scikit-learn](https://scikit-learn.org/)

## 👩‍💻 Sobre la autora

**Natali Luján Allende**

- Data Lead
- Líder de Fabric User Group Lima Perú
- Líder de BI Expert Community
- Women Techmakers Ambassador
- Speaker y mentora en tecnología y datos

## 💚 Nuestra comunidad

Te invitamos a seguir aprendiendo y compartiendo
con Fabric User Group Lima Perú.

- [Microsoft Fabric Community](https://community.fabric.microsoft.com/group/fabricusergrouplima)
- [LinkedIn](https://www.linkedin.com/in/fug-lima-peru/)
- [YouTube](https://www.youtube.com/@FUGLimaPer%C3%BA)
- [Todas nuestras redes sociales](https://linktr.ee/fuglimaperu)

---

⭐ Si este material te resultó útil, te invito a darle
una estrella al repositorio y compartirlo con
otros profesionales de la comunidad.

**¡Sigamos aprendiendo, compartiendo y construyendo
comunidad juntos!** 💚
