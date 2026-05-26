```markdown
**Title**: Redundancia Multi-Satelital para Asegurar Continuidad Operativa en Misiones Críticas de Smart Cities mediante Backups Satelitales

**Description**: El trabajo propone un marco arquitectónico de redundancia multi-satelital basado en constelaciones LEO/MEO para proporcionar backups orbitales y garantizar continuidad operativa en aplicaciones críticas de Smart Cities. La solución integra orquestación inteligente multi-constelación, protocolos de failover automático y mecanismos de almacenamiento RAID orbital. Mediante modelado estocástico y más de 5000 simulaciones, se demuestra disponibilidad superior al 99.99%, latencia competitiva (15-45 ms) y mejoras significativas frente a enfoques mono-satelitales y O-RAID, abordando vulnerabilidades de las infraestructuras terrestres 5G/6G ante fallos masivos.

**General Objective**: Desarrollar y evaluar un marco de redundancia multi-satelital que asegure la continuidad operativa de misiones críticas en entornos de Smart Cities mediante backups distribuidos en órbita.

**Specific Objectives**: 
- Diseñar una arquitectura híbrida de capas que integre redes terrestres 5G/6G con múltiples constelaciones satelitales.
- Definir protocolos de orquestación y mecanismos de failover proactivo multi-constelación.
- Implementar y validar modelos estocásticos de disponibilidad, latencia y handover en escenarios urbanos.
- Analizar cuantitativamente el desempeño del sistema frente a baselines existentes (mono-LEO y O-RAID).
- Identificar trade-offs técnicos, limitaciones e implicaciones prácticas para despliegue en ciudades inteligentes.

**Justification**: Las Smart Cities dependen críticamente de comunicaciones terrestres vulnerables a desastres naturales, ciberataques y sobrecargas. Esta investigación aborda una necesidad técnica prioritaria al proporcionar resiliencia física mediante aislamiento orbital, contribuyendo a la protección de servicios esenciales como gestión de emergencias, monitoreo energético y control distribuido. Su relevancia social radica en mejorar la seguridad ciudadana y la continuidad de operaciones urbanas ante eventos disruptivos cada vez más frecuentes.

**Methodology**: Se empleó un enfoque de investigación aplicada basado en modelado estocástico, simulación de eventos discretos y análisis Monte Carlo (5000 corridas). Se desarrolló un modelo arquitectónico en capas con protocolos de orquestación proactiva y mecanismos RAID orbital adaptados. La evaluación incluyó métricas de disponibilidad, latencia, throughput y tiempo de recuperación bajo tres escenarios reales de Smart City (operación normal, fallo masivo terrestre y desastre natural), utilizando trazas orbitales realistas y geometría estocástica.

**Scope**: Evaluación mediante simulación de una arquitectura multi-satelital híbrida LEO/MEO para Smart Cities de tamaño medio-grande (hasta 500 km² y 10.000 nodos IoT críticos). No incluye implementación orbital real ni análisis económico completo.

**Activities**: 
1. Revisión del estado del arte en constelaciones LEO y técnicas de redundancia.
2. Diseño de la arquitectura propuesta (modelo de capas, protocolos y backups orbitales).
3. Desarrollo de modelos de simulación estocástica y definición de métricas.
4. Ejecución de experimentos y análisis comparativo de resultados.
5. Discusión de implicaciones, limitaciones y trabajos futuros.

**Resources**: 
- Herramientas de simulación (motor de eventos discretos y trazas orbitales).
- Modelos de geometría estocástica para constelaciones LEO/MEO.
- Software de análisis numérico y visualización de datos.
- Literatura especializada en integración satelital 5G/6G e IoT.

**Limitations**: Los resultados se basan exclusivamente en simulación y no han sido validados en hardware orbital real. El estudio no profundiza en aspectos económicos, regulatorios ni en el impacto de interferencias dinámicas extremas o restricciones de sostenibilidad orbital a largo plazo.
```