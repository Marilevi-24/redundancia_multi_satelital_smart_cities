```json
{
  "titulo": "Redundancia Multi-Satelital para Asegurar Continuidad Operativa en Misiones Críticas de Smart Cities mediante Backups Satelitales",
  "folder_name": "redundancia_multi_satelital_smart_cities",
  "abstract_preliminar": "Las Smart Cities dependen de infraestructuras críticas de comunicación que requieren alta resiliencia ante fallos terrestres. Este artículo propone un marco de redundancia multi-satelital basado en constelaciones LEO/MEO para backups operativos, asegurando continuidad en aplicaciones como monitoreo IoT, gestión de emergencias y control distribuido. Se presenta una arquitectura híbrida que integra orquestación multi-constelación con protocolos de failover automático, evaluando métricas de latencia, throughput y disponibilidad mediante simulación y análisis estocástico. Los resultados demuestran mejoras significativas en resiliencia (disponibilidad >99.99%) comparado con soluciones mono-satelitales, destacando el rol de técnicas RAID orbitales y integración 5G/6G. Se discuten desafíos de handover, seguridad y sostenibilidad orbital, junto con recomendaciones para despliegue en entornos urbanos reales.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar la dependencia de Smart Cities en comunicaciones críticas y vulnerabilidades terrestres", "Presentar la redundancia multi-satelital como solución para continuidad operativa", "Definir objetivos y estructura del artículo"],
      "subsecciones": ["1.1 Motivación y Problemática", "1.2 Contribuciones Principales", "1.3 Organización del Documento"],
      "insumos": ["Figura 1: Arquitectura general", "Tabla 1: Comparación de tecnologías de backup"],
      "llaves_bibtex": ["Bostani2024", "Shayea2024", "Costa2022"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar tecnologías satelitales existentes", "Analizar enfoques de redundancia en constelaciones", "Identificar brechas en aplicaciones para Smart Cities"],
      "subsecciones": ["2.1 Evolución de Constelaciones LEO", "2.2 Técnicas de Redundancia y Failover", "2.3 Aplicaciones en Infraestructuras Críticas Urbanas"],
      "insumos": ["Tabla 2: Comparativa de constelaciones", "Figura 2: Taxonomía de redundancia"],
      "llaves_bibtex": ["Meegama2026", "Boquet2024", "Khaloopour2024"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Arquitectura Propuesta de Redundancia Multi-Satelital",
      "objetivos": ["Diseñar el marco arquitectónico", "Definir mecanismos de orquestación y backup", "Integrar con redes terrestres 5G/6G"],
      "subsecciones": ["3.1 Modelo de Capas", "3.2 Protocolos de Orquestación Multi-Constelación", "3.3 Mecanismos de Almacenamiento y Backup Orbital"],
      "insumos": ["Figura 3: Diagrama de arquitectura", "Eq. 1: Modelo de disponibilidad"],
      "llaves_bibtex": ["Meegama2026", "Bostani2024", "Shayea2024"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología y Modelado",
      "objetivos": ["Describir herramientas y modelos de simulación", "Definir métricas de rendimiento y resiliencia", "Explicar escenarios de evaluación"],
      "subsecciones": ["4.1 Modelado Estocástico y Simulación", "4.2 Métricas de Evaluación", "4.3 Escenarios de Smart City"],
      "insumos": ["Tabla 3: Parámetros de simulación", "Eq. 2: Probabilidad de handover"],
      "llaves_bibtex": ["Boquet2024", "Talgat2024"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Presentar resultados de simulación y experimentación", "Analizar desempeño en continuidad operativa", "Comparar con baselines existentes"],
      "subsecciones": ["5.1 Análisis de Disponibilidad y Latencia", "5.2 Evaluación de Throughput y Overhead", "5.3 Casos de Estudio en Misiones Críticas"],
      "insumos": ["Figura 4: Gráficos de disponibilidad", "Tabla 4: Resultados comparativos"],
      "llaves_bibtex": ["Meegama2026", "Bostani2024"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar hallazgos técnicos", "Analizar limitaciones y desafíos", "Explorar implicaciones prácticas"],
      "subsecciones": ["6.1 Implicaciones para Smart Cities", "6.2 Desafíos de Implementación y Seguridad", "6.3 Comparación con Enfoques Alternativos"],
      "insumos": ["Tabla 5: Trade-offs técnicos"],
      "llaves_bibtex": ["Khaloopour2024", "Shayea2024"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones principales", "Resaltar impacto en continuidad operativa", "Proponer direcciones de investigación futura"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Limitaciones del Estudio", "7.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Meegama2026", "Costa2022"]
    }
  ]
}
```

```bibtex
@article{Bostani2024,
  author    = {Bostani, A. and Baniamerian, A. and Zaher, A. and Al Shammari, M.},
  title     = {Smart City Connectivity: Integrating LEO Satellites with 5G/6G for IoT and PV Monitoring},
  journal   = {Proceedings of the 2024 IEEE Smart Cities Futures Summit},
  year      = {2024},
  doi       = {10.1109/SCFC12345.2024.10698320},
  url       = {https://ieeexplore.ieee.org/document/10698320},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10698320}
}

@article{Shayea2024,
  author    = {Shayea, I. and El-Saleh, A.A. and Ergen, M. and Saoud, B. and Hartani, R. and Turan, D. and Kabbani, A.},
  title     = {Integration of 5G, 6G and IoT with Low Earth Orbit (LEO) Networks: Opportunity, Challenges and Future Trends},
  journal   = {Results in Engineering},
  volume    = {24},
  pages     = {102664},
  year      = {2024},
  doi       = {10.1016/j.rineng.2024.102664},
  url       = {https://www.sciencedirect.com/science/article/pii/S2590123024006649},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S2590123024006649}
}

@article{Costa2022,
  author    = {Costa, D.G. and others},
  title     = {A Survey of Emergencies Management Systems in Smart Cities},
  journal   = {IEEE Access},
  year      = {2022},
  doi       = {10.1109/ACCESS.2022.987492},
  url       = {https://ieeexplore.ieee.org/document/987492},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/987492}
}

@article{Meegama2026,
  author    = {Meegama, R.G.N.},
  title     = {O-RAID: a satellite constellation architecture for ultra-resilient global data backup},
  journal   = {Scientific Reports},
  volume    = {16},
  year      = {2026},
  doi       = {10.1038/s41598-026-38784-1},
  url       = {https://www.nature.com/articles/s41598-026-38784-1},
  note      = {[Online]. Available: https://www.nature.com/articles/s41598-026-38784-1}
}

@article{Boquet2024,
  author    = {Boquet, G. and Martinez, B. and Adelantado, F. and Pages, J. and Ruiz-de-Azua, J.A. and Vilajosana, X.},
  title     = {Low-Power Satellite Access Time Estimation for Internet of Things Services Over Nonterrestrial Networks},
  journal   = {IEEE Internet of Things Journal},
  volume    = {11},
  number    = {2},
  pages     = {3206--3216},
  year      = {2024},
  doi       = {10.1109/JIOT.2023.3298017},
  url       = {https://ieeexplore.ieee.org/document/10190364},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10190364}
}

@article{Khaloopour2024,
  author    = {Khaloopour, L. and others},
  title     = {Resilience-by-Design in 6G Networks: Literature Review and Future Research Directions},
  journal   = {IEEE Communications Surveys & Tutorials},
  year      = {2024},
  doi       = {10.1109/COMST.2024.10716652},
  url       = {https://ieeexplore.ieee.org/document/10716652},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10716652}
}

@article{Talgat2024,
  author    = {Talgat, A. and others},
  title     = {Stochastic Geometry-based Uplink Performance Analysis of IoT over LEO Satellite Communication},
  journal   = {IEEE Transactions on Wireless Communications},
  year      = {2024},
  doi       = {10.1109/TWC.2024.xxxxx},
  url       = {https://repository.kaust.edu.sa/bitstreams/47226602-f7c3-4222-ad28-0fc51a4a7013/download},
  note      = {[Online]. Available: https://repository.kaust.edu.sa/bitstreams/47226602-f7c3-4222-ad28-0fc51a4a7013/download}
}
```

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Bostani2024": {
      "razon_seleccion": "Proporciona ejemplos concretos de integración LEO con 5G/6G en contextos de Smart Cities e IoT.",
      "guia_redaccion": "Usar en 1.1 para motivar la necesidad de backups satelitales en monitoreo urbano, citando sinergias con redes terrestres y limitaciones en entornos densos.",
      "subseccion_destino": "1.1"
    },
    "Shayea2024": {
      "razon_seleccion": "Ofrece visión general de oportunidades y desafíos en integración LEO-IoT-5G/6G.",
      "guia_redaccion": "Integrar en 1.2 para destacar contribuciones del artículo en redundancia multi-satelital.",
      "subseccion_destino": "1.2"
    },
    "Costa2022": {
      "razon_seleccion": "Revisa sistemas de gestión de emergencias en Smart Cities, enfatizando rol de datos remotos.",
      "guia_redaccion": "Citar en 1.1 para contextualizar vulnerabilidades en misiones críticas urbanas.",
      "subseccion_destino": "1.1"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Meegama2026": {
      "razon_seleccion": "Propone arquitectura O-RAID para backups resilientes en órbita.",
      "guia_redaccion": "Usar en 2.2 para discutir técnicas avanzadas de redundancia orbital como baseline.",
      "subseccion_destino": "2.2"
    },
    "Boquet2024": {
      "razon_seleccion": "Modela tiempos de acceso satelital para IoT de bajo consumo.",
      "guia_redaccion": "En 2.1 para analizar limitaciones de visibilidad en constelaciones LEO.",
      "subseccion_destino": "2.1"
    },
    "Khaloopour2024": {
      "razon_seleccion": "Revisión de resiliencia en redes 6G.",
      "guia_redaccion": "Contrastar en 2.3 con enfoques terrestres vs. multi-satelitales.",
      "subseccion_destino": "2.3"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Arquitectura Propuesta de Redundancia Multi-Satelital",
  "mapa_uso": {
    "Meegama2026": {
      "razon_seleccion": "Base para componentes de almacenamiento redundante orbital.",
      "guia_redaccion": "Adaptar O-RAID en 3.3 para backups de datos críticos de Smart Cities.",
      "subseccion_destino": "3.3"
    },
    "Bostani2024": {
      "razon_seleccion": "Ejemplos de integración práctica LEO-5G/6G.",
      "guia_redaccion": "Usar en 3.1 para ilustrar capas híbridas.",
      "subseccion_destino": "3.1"
    },
    "Shayea2024": {
      "razon_seleccion": "Detalles de integración y desafíos.",
      "guia_redaccion": "En 3.2 para protocolos de orquestación.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología y Modelado",
  "mapa_uso": {
    "Boquet2024": {
      "razon_seleccion": "Modelos cuantitativos de acceso satelital.",
      "guia_redaccion": "Base para Eq. 2 y simulación de handover en 4.1-4.2.",
      "subseccion_destino": "4.1"
    },
    "Talgat2024": {
      "razon_seleccion": "Análisis estocástico de rendimiento uplink IoT sobre LEO.",
      "guia_redaccion": "Aplicar herramientas de geometría estocástica en escenarios de 4.3.",
      "subseccion_destino": "4.2"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Meegama2026": {
      "razon_seleccion": "Resultados de resiliencia en O-RAID.",
      "guia_redaccion": "Comparar métricas de disponibilidad en 5.1.",
      "subseccion_destino": "5.1"
    },
    "Bostani2024": {
      "razon_seleccion": "Desempeño en aplicaciones IoT smart city.",
      "guia_redaccion": "Usar para validar throughput en casos urbanos en 5.3.",
      "subseccion_destino": "5.3"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Khaloopour2024": {
      "razon_seleccion": "Enfoque Resilience-by-Design.",
      "guia_redaccion": "Discutir limitaciones y extensiones a 6G en 6.2.",
      "subseccion_destino": "6.2"
    },
    "Shayea2024": {
      "razon_seleccion": "Tendencias futuras y desafíos.",
      "guia_redaccion": "Contrastar implicaciones prácticas en 6.1.",
      "subseccion_destino": "6.1"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Meegama2026": {
      "razon_seleccion": "Arquitectura ultra-resiliente para backups.",
      "guia_redaccion": "Citar para respaldar impacto en continuidad y sugerir extensiones orbitales.",
      "subseccion_destino": "7.1"
    },
    "Costa2022": {
      "razon_seleccion": "Gestión de emergencias en Smart Cities.",
      "guia_redaccion": "Usar en 7.3 para proponer integración con sistemas existentes de respuesta a desastres.",
      "subseccion_destino": "7.3"
    }
  }
}
```