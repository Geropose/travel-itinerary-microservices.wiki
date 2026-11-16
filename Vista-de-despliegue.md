# Vista de despliegue — Trotamundos

Esta vista muestra en qué servidores (nodos) corre cada parte de Trotamundos y cómo se conectan entre sí.
Reúne lo decidido en la Iteración 1 (réplicas, balanceador y monitor de salud), la Iteración 2 (broker de
mensajes), la Iteración 4 (dos regiones, cache y read replicas), la Iteración 6 (datos personales por región
y analítica anonimizada) y la Iteración 7 (Asistente Virtual).

<img width="3200" height="2400" alt="vista-despliegueNueva-corregida" src="https://github.com/user-attachments/assets/41f98043-ddd3-4a2f-a8e7-600200371cc1" />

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
| Enrutador global (DNS) | Envía a cada usuario a su región de origen. | CONST-6, QA-11 |
| Balanceador de carga | Reparte las solicitudes entre los servidores del API Gateway. | QA-4, QA-5 |
| Servidores del API Gateway | El API Gateway con el Validador de Intercepción, en varias instancias. | QA-5, QA-8 |
| Cluster de servidores de aplicación | Los siete microservicios (Usuarios, Autenticación, Correo, Viajes, Integraciones, Analítica y Asistente Virtual), cada uno en varias instancias. Se agregan instancias en los picos. | QA-4, QA-5 |
| Broker de mensajes | El broker, en 3 instancias para no perder eventos si una falla. | QA-1, QA-5 |
| Cache del panel | La cache en memoria distribuida del panel, una por región. | QA-2 |
| Monitor de salud | Revisa las instancias y reinicia las que no responden. | QA-4 |
| BD principales (cada región) | Las bases de datos de cada servicio con los usuarios de esa región; reciben sus escrituras. | UC-4, CONST-6 |
| Read replicas (otro centro de datos de la misma región) | Responden las lecturas y, si falla la principal, pasan a ser la principal. | QA-2, QA-4, QA-5 |
| Base de analítica y procesadores Map-Reduce (una región) | Histórico anonimizado de todas las regiones y procesadores paralelos bajo demanda para consultas pesadas. | UC-7, QA-2, QA-5, CONST-6 |

## Aclaraciones

- Las dos regiones tienen los mismos nodos. Cada región guarda solo los datos de sus usuarios (CONST-6) y su respaldo está en un segundo centro de datos de la misma región.
- Cada microservicio tiene su propia base de datos; en el diagrama se dibujan agrupadas para que se lea mejor.
- Los servicios de Correo e Integraciones se conectan por internet con los sistemas externos desde las dos
  regiones.
- La base de analítica no guarda datos personales (el Anonimizador los quita en cada región antes de enviarlos), por lo que puede alojarse en una sola región sin incumplir CONST-6.
