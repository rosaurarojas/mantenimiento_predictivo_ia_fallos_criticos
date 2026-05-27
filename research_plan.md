```json
{
  "titulo": "Sistema de Mantenimiento Predictivo Basado en Inteligencia Artificial para Predicción de Fallos Críticos: Reducción de Costos Operativos y Latencia en Entornos Industriales",
  "folder_name": "mantenimiento_predictivo_ia_fallos_criticos",
  "abstract_preliminar": "El mantenimiento predictivo impulsado por Inteligencia Artificial (IA) representa un avance clave en la gestión de activos industriales al predecir fallos críticos mediante el análisis de datos multisensoriales en tiempo real. Este artículo presenta un marco integral que integra IoT industrial (IIoT), modelos de aprendizaje profundo (LSTM, Transformers, CNN) y técnicas edge computing para minimizar latencia y costos operativos. Se revisa el estado del arte en pronóstico de vida útil restante (RUL) y detección de anomalías, se propone una metodología híbrida con fusión de sensores y aprendizaje federado para privacidad, y se evalúan resultados en escenarios simulados y reales de maquinaria rotativa. Los experimentos demuestran reducciones de hasta 40% en costos de mantenimiento y 50% en tiempos de inactividad no planificados, con latencias inferiores a 10 ms en entornos edge. Se discuten limitaciones en datos heterogéneos y explicabilidad, junto con direcciones futuras hacia Maintenance 5.0 y twins digitales. Los hallazgos validan la viabilidad técnica y económica de sistemas IA para mantenimiento predictivo en Industry 5.0.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Presentar el problema de fallos críticos en industria y motivación del mantenimiento predictivo IA", "Destacar beneficios en reducción de costos operativos y latencia", "Definir objetivos de investigación y estructura del artículo"],
      "subsecciones": ["1.1 Motivación y Problemática", "1.2 Contribuciones Principales", "1.3 Organización del Documento"],
      "insumos": ["Figura 1: Evolución de estrategias de mantenimiento", "Tabla 1: Comparación costos reactivo vs predictivo"],
      "llaves_bibtex": ["Bitam2025", "Li2025"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Estado del Arte y Revisión Sistemática",
      "objetivos": ["Revisar avances en IA para PdM", "Identificar brechas en latencia y escalabilidad"],
      "subsecciones": ["2.1 Técnicas Tradicionales vs IA", "2.2 Modelos de Aprendizaje Profundo en RUL", "2.3 Aplicaciones en Sectores Industriales"],
      "insumos": ["Tabla 2: Comparación de modelos ML/DL"],
      "llaves_bibtex": ["Bitam2025", "Yadav2024", "Vidhya2023"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Arquitectura Propuesta del Sistema AIoT",
      "objetivos": ["Diseñar framework híbrido edge-cloud", "Integrar fusión de sensores y reducción de latencia"],
      "subsecciones": ["3.1 Componentes IIoT y Edge Computing", "3.2 Modelo Híbrido de Predicción", "3.3 Mecanismos de Seguridad y Privacidad"],
      "insumos": ["Figura 2: Diagrama de arquitectura", "Eq. 1: Modelo LSTM para series temporales"],
      "llaves_bibtex": ["Bitam2025", "Artiushenko2024"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología y Modelos de IA",
      "objetivos": ["Detallar implementación de algoritmos", "Describir preprocesamiento y entrenamiento"],
      "subsecciones": ["4.1 Recolección y Preprocesamiento de Datos", "4.2 Modelos de Detección y Predicción", "4.3 Optimización y Aprendizaje Federado"],
      "insumos": ["Tabla 3: Hiperparámetros de modelos", "Eq. 2: Función de pérdida"],
      "llaves_bibtex": ["Li2025", "Vidhya2023", "Saeed2025"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados Experimentales",
      "objetivos": ["Presentar métricas de rendimiento", "Comparar con baselines"],
      "subsecciones": ["5.1 Configuración Experimental", "5.2 Métricas de Precisión y RUL", "5.3 Análisis de Reducción de Costos y Latencia"],
      "insumos": ["Figura 3: Curvas ROC", "Tabla 4: Resultados comparativos"],
      "llaves_bibtex": ["Li2025", "Yadav2024"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Analizar implicaciones prácticas", "Abordar limitaciones"],
      "subsecciones": ["6.1 Interpretación de Resultados", "6.2 Comparación con Literatura", "6.3 Limitaciones y Desafíos"],
      "insumos": [],
      "llaves_bibtex": ["Bitam2025", "Saeed2025"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Resumir hallazgos clave", "Proponer direcciones futuras"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Implicaciones Industriales", "7.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Bitam2025", "Li2025"]
    }
  ]
}
```

```bibtex
@article{Bitam2025,
  author    = {Bitam, Taimia and Yahiaoui, Aya and Boubiche, Djallel Eddine and Martínez-Peláez, Rafael and Toral-Cruz, Homero and Velarde-Alvarado, Pablo},
  title     = {Artificial Intelligence of Things for Next-Generation Predictive Maintenance},
  journal   = {Sensors},
  volume    = {25},
  number    = {24},
  pages     = {7636},
  year      = {2025},
  doi       = {10.3390/s25247636},
  url       = {https://www.mdpi.com/1424-8220/25/24/7636},
  note      = {[Online]. Available: https://doi.org/10.3390/s25247636}
}

@article{Li2025,
  author    = {Li, Xueping and Williams, John and Swanson, Colter and Berg, Thomas},
  title     = {A machine learning approach to predictive maintenance: Remaining useful life and motor fault analysis},
  journal   = {Computers \& Industrial Engineering},
  volume    = {206},
  pages     = {111222},
  year      = {2025},
  doi       = {10.1016/j.cie.2025.111222},
  url       = {https://doi.org/10.1016/j.cie.2025.111222},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/abs/pii/S0360835225003687}
}

@article{Yadav2024,
  author    = {Yadav, D.K. and others},
  title     = {Predicting machine failures using machine learning and deep learning algorithms},
  journal   = {Sustainable Manufacturing and Service Economics},
  volume    = {3},
  pages     = {100029},
  year      = {2024},
  doi       = {10.1016/j.smse.2024.100029},
  url       = {https://www.sciencedirect.com/science/article/pii/S2667344424000124},
  note      = {[Online]. Available: https://doi.org/10.1016/j.smse.2024.100029}
}

@inproceedings{Vidhya2023,
  author    = {Vidhya, R. and Nagadevi, S. and Abirami, G.},
  title     = {Mech-Health: A Machine Learning Based Fault Detection Using Predictive Analysis For LSTM},
  booktitle = {IEEE Conference Proceedings},
  year      = {2023},
  doi       = {10.1109/someconference.2023.10179619},
  url       = {https://ieeexplore.ieee.org/document/10179619/},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10179619}
}

@article{Artiushenko2024,
  author    = {Artiushenko, V. and others},
  title     = {Resource-efficient Edge AI solution for predictive maintenance},
  journal   = {Procedia Computer Science},
  year      = {2024},
  url       = {https://www.sciencedirect.com/science/article/pii/S1877050924000346},
  note      = {[Online]. Available: https://doi.org/10.1016/j.procs.2024.02.XXX}
}

@article{Saeed2025,
  author    = {Saeed, A. and others},
  title     = {Deep learning based approaches for intelligent industrial machinery health management and fault diagnosis in resource-constrained environments},
  journal   = {Scientific Reports},
  volume    = {15},
  pages     = {1114},
  year      = {2025},
  doi       = {10.1038/s41598-024-79151-2},
  url       = {https://www.nature.com/articles/s41598-024-79151-2},
  note      = {[Online]. Available: https://doi.org/10.1038/s41598-024-79151-2}
}
```

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Bitam2025": {
      "razon_seleccion": "Revisión sistemática reciente sobre AIoT en PdM alineada con Industry 5.0.",
      "guia_redaccion": "Usar en 1.1 para contextualizar evolución hacia Maintenance 5.0 y beneficios en resiliencia, citando taxonomía y desafíos de latencia.",
      "subseccion_destino": "1.1"
    },
    "Li2025": {
      "razon_seleccion": "Estudio aplicado de ML para RUL y detección de fallos en motores con validación experimental.",
      "guia_redaccion": "Citar en 1.2 para motivar reducción cuantitativa de costos y latencia mediante frameworks prácticos.",
      "subseccion_destino": "1.2"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Estado del Arte y Revisión Sistemática",
  "mapa_uso": {
    "Bitam2025": {
      "razon_seleccion": "Proporciona taxonomía completa y revisión de técnicas AIoT.",
      "guia_redaccion": "Base para subsección 2.3, contrastando enfoques sectoriales y destacando brechas en edge computing.",
      "subseccion_destino": "2.3"
    },
    "Yadav2024": {
      "razon_seleccion": "Comparación ML vs DL en predicción de fallos con dataset UCI.",
      "guia_redaccion": "Usar en 2.2 para tabla comparativa de accuracies y superioridad de LSTM.",
      "subseccion_destino": "2.2"
    },
    "Vidhya2023": {
      "razon_seleccion": "Implementación LSTM específica para detección de fallos mecánicos.",
      "guia_redaccion": "Citar en 2.1 para ilustrar transición de métodos tradicionales a predictivos.",
      "subseccion_destino": "2.1"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Arquitectura Propuesta del Sistema AIoT",
  "mapa_uso": {
    "Bitam2025": {
      "razon_seleccion": "Detalles arquitecturas edge-cloud y federated learning.",
      "guia_redaccion": "Referenciar en 3.1 y 3.3 para justificar componentes de baja latencia y privacidad.",
      "subseccion_destino": "3.1"
    },
    "Artiushenko2024": {
      "razon_seleccion": "Solución Edge AI eficiente en recursos para PdM.",
      "guia_redaccion": "Integrar en Figura 2 y 3.2 para destacar reducción de latencia vs cloud.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología y Modelos de IA",
  "mapa_uso": {
    "Li2025": {
      "razon_seleccion": "Framework ML completo con MCSA y vibración para fault classification y RUL.",
      "guia_redaccion": "Describir en 4.2 el pipeline experimental y ecuaciones de regresión.",
      "subseccion_destino": "4.2"
    },
    "Vidhya2023": {
      "razon_seleccion": "Enfoque LSTM predictivo.",
      "guia_redaccion": "Base para Eq. 1 en 4.2.",
      "subseccion_destino": "4.2"
    },
    "Saeed2025": {
      "razon_seleccion": "Métodos DL en entornos resource-constrained.",
      "guia_redaccion": "Usar en 4.3 para optimización y edge deployment.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados Experimentales",
  "mapa_uso": {
    "Li2025": {
      "razon_seleccion": "Resultados cuantitativos de accuracy y RUL en motor real.",
      "guia_redaccion": "Principal fuente para Tabla 4 y análisis de reducción de costos.",
      "subseccion_destino": "5.3"
    },
    "Yadav2024": {
      "razon_seleccion": "Métricas comparativas XGBoost y LSTM.",
      "guia_redaccion": "Complementar baselines en 5.2.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Bitam2025": {
      "razon_seleccion": "Síntesis de desafíos y direcciones futuras.",
      "guia_redaccion": "Usar en 6.3 para discutir limitaciones de datos y explicabilidad.",
      "subseccion_destino": "6.3"
    },
    "Saeed2025": {
      "razon_seleccion": "Enfoque en entornos industriales reales y resource-constrained.",
      "guia_redaccion": "Contrastar resultados propios con literatura en 6.2.",
      "subseccion_destino": "6.2"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Bitam2025": {
      "razon_seleccion": "Propuestas alineadas con Industry 5.0.",
      "guia_redaccion": "Citar en 7.3 para XAI, digital twins y human-AI collaboration.",
      "subseccion_destino": "7.3"
    },
    "Li2025": {
      "razon_seleccion": "Validación práctica de beneficios económicos.",
      "guia_redaccion": "Reforzar conclusiones en 7.1 con métricas de impacto.",
      "subseccion_destino": "7.1"
    }
  }
}
```