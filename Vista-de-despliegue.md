# Vista de despliegue — Trotamundos

Esta vista muestra en qué servidores (nodos) corre cada parte de Trotamundos y cómo se conectan entre sí.
Reúne lo decidido en la Iteración 1 (réplicas, balanceador y monitor de salud), la Iteración 2 (broker de
mensajes) y la Iteración 4 (dos regiones, cache y read replicas).

<img width="800" alt="vista-despliegue" src="https://github.com/user-attachments/assets/7e17d22c-38e0-49f2-987a-f6a4dc97e236" />

## Leyenda

- **Caja en 3D:** nodo, es decir, un servidor o un grupo de servidores.
- **Rectángulo violeta:** microservicio que corre dentro del nodo.
- **Cilindro violeta:** base de datos.
- **Recuadro azul:** región del mundo donde se despliega el sistema.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Nodo naranja:** broker de mensajes. **Nodo rosa:** cache en memoria distribuida.
- **"×N":** el componente corre en varias instancias.
- **Flecha continua:** comunicación por red (HTTP/HTTPS).
- **Flecha gruesa:** eventos (publicar y consumir).
- **Flecha de puntos:** health check del monitor de salud.
- **Flecha de guiones:** replicación de datos.

## Tabla de nodos

| Nodo | Qué corre | Drivers |
|---|---|---|
| Navegador web / Celular | La aplicación web y la aplicación móvil (con su cache local). | CONST-1, QA-3 |
| Enrutador global (DNS) | Envía a cada usuario a la región más cercana y, si una cae, a la otra. | QA-4, QA-11 |
| Balanceador de carga | Reparte las solicitudes entre los servidores del API Gateway. | QA-4, QA-5 |
| Servidores del API Gateway | El API Gateway con el Validador de Intercepción, en varias instancias. | QA-5, QA-8 |
| Cluster de servidores de aplicación | Los seis microservicios, cada uno en varias instancias. Se agregan instancias en los picos. | QA-4, QA-5 |
| Broker de mensajes | El broker, en 3 instancias para no perder eventos si una falla. | QA-1, QA-5 |
| Cache del panel | La cache en memoria distribuida del panel, una por región. | QA-2 |
| Monitor de salud | Revisa las instancias y reinicia las que no responden. | QA-4 |
| BD principales (Región 1) | Las bases de datos de cada servicio; reciben todas las escrituras. | UC-4 |
| BD Viajes read replica | Réplicas de lectura del panel, una en cada región. | QA-2, QA-5 |
| Réplicas de las BD (Región 2) | Copias de todas las bases; si cae la Región 1, pasan a ser las principales. | QA-4 |

## Aclaraciones

- Las dos regiones tienen los mismos nodos. Las escrituras de la Región 2 viajan a la Región 1, donde están
  las bases principales.
- Cada microservicio tiene su propia base de datos; en el diagrama se dibujan agrupadas para que se lea mejor.
- Los servicios de Correo e Integraciones se conectan por internet con los sistemas externos desde las dos
  regiones.
