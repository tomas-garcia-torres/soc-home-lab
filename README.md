# SOC Home Lab & Network Monitoring

Laboratorio práctico diseñado para simular escenarios de red reales, monitoreo continuo de eventos de seguridad, análisis de tráfico y detección temprana de amenazas.

## Arquitectura del Laboratorio

* **SIEM / XDR (`192.168.68.65`):** Wazuh Server v4.14.11 (Manager, Indexer y Dashboard) desplegado para centralizar telemetría, monitoreo de integridad de archivos (FIM) y correlación de alertas.
* **Nodo de Defensa y DNS (`192.168.68.55` - Debian):**
  * **AdGuard Home:** Filtrado DNS local y registro de consultas de red en formato JSON.
  * **Suricata IDS:** Inspección de paquetes en tiempo real con reglas *Emerging Threats Open* integradas a Wazuh mediante `eve.json`.
  * **Wazuh Agent:** Recolección de logs del sistema, DNS y alertas de red.
* **Endpoint Monitoreado (Windows 11):** Agente Wazuh activo para monitoreo de eventos de sistema, auditoría y procesos.
* **Entorno Ofensivo (Kali Linux):** Ejecución de pruebas controladas de reconocimiento (Nmap), fuerza bruta (Hydra) y simulación de tráfico HTTP malicioso para validar reglas de detección.

## Capacidades Implementadas

* **Integración IDS + SIEM:** Ingesta y parseo de alertas JSON de Suricata (`eve.json`) dentro de Wazuh Dashboard.
* **Detección de Ataques:** Validación de alertas ante escaneos de puertos, intentos fallidos de autenticación SSH y firmas de tráfico sospechoso.
* **Hardening y Redes:** Segmentación con IPs estáticas, configuración de reglas UFW, administración de servicios por SSH y diagnóstico de conectividad.
