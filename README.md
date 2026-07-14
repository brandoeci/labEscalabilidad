# Reto Final: Escalabilidad, Alta Disponibilidad y Observabilidad en AWS

**Asignatura:** Arquitecturas de Software
**Estudiante:** Hildebrando Peña
**Plataforma:** AWS Academy Learner Lab
**Región:** us-east-1 (N. Virginia)

---

## 1. Diagrama de arquitectura implementada

```
Usuario / Navegador / curl
          |
          v
Application Load Balancer (alb-scalability-ha)
DNS público
          |
          v
Target Group (tg-scalability-ha)
Health check: /health
          |
     +----+----+----+
     v    v    v
   EC2   EC2   EC2
  Web A Web B Web C
 AZ-1a  AZ-1b (si escala)

Auto Scaling Group (asg-web-scalability)
Min: 2 | Max: 3 | Desired: 2
Politica: Target Tracking - CPU promedio 50%
```

Componentes creados:

| Elemento | Nombre | Función |
|---|---|---|
| Security Group ALB | `alb-scalability-sg` | HTTP (80) desde `0.0.0.0/0` |
| Security Group EC2 | `ec2-scalability-sg` | HTTP (80) únicamente desde `alb-scalability-sg` |
| AMI | `ami-web-scalability-arsw-v2` | Imagen base con Apache, stress-ng y servicio systemd de identidad dinámica |
| Launch Template | `lt-web-scalability` (v2) | Plantilla de lanzamiento para el ASG |
| Target Group | `tg-scalability-ha` | Registro automático de instancias, health check en `/health` |
| Load Balancer | `alb-scalability-ha` | Internet-facing, distribuye tráfico HTTP |
| Auto Scaling Group | `asg-web-scalability` | Min 2, Max 3, Desired 2, política de CPU al 50% |

---

## 2. Captura del Auto Scaling Group

<img width="1581" height="388" alt="image" src="https://github.com/user-attachments/assets/d5dd16dd-9c37-4d16-96ca-78a5d2664b81" />


---

## 3. Captura del Load Balancer

<img width="1617" height="283" alt="image" src="https://github.com/user-attachments/assets/bcc7091e-aba0-4338-860a-65923ce5fb22" />

---

## 4. Captura del Target Group con targets Healthy

<img width="1628" height="282" alt="image" src="https://github.com/user-attachments/assets/ff1b2245-52fa-4057-9bb1-479e7a712278" />

---

## 5. Evidencia de respuesta desde varias instancias

Se realizaron múltiples peticiones consecutivas al DNS del balanceador (`alb-scalability-ha-1358457427.us-east-1.elb.amazonaws.com`). Las respuestas alternaron correctamente entre instancias distintas, cada una reportando su propio Instance ID y zona de disponibilidad (us-east-1a / us-east-1b), confirmando el balanceo de carga activo.

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0a7ed8951abb252c9</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1a</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0cc72f984f2fa0062</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1b</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0a7ed8951abb252c9</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1a</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0cc72f984f2fa0062</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1b</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0a7ed8951abb252c9</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1a</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0cc72f984f2fa0062</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1b</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>                                                                       
 <p><strong>Instance ID:</strong> <code>i-0a7ed8951abb252c9</code></p>                                                                                           
 <p><strong>Availability Zone:</strong> <code>us-east-1a</code></p>                                                                                              
 <p><strong>Estado:</strong> Servicio disponible</p>                                                                                                             
 </div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
 <title>Laboratorio de Escalabilidad</title>
 <style>
 body { font-family: Arial, sans-serif; background: #f4f7fb; color: #1f2937; padding: 40px; }
 .card { background: white; border-radius: 12px; padding: 30px; max-width: 760px; margin: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
 h1 { color: #2563eb; }
 code { background: #f3f4f6; padding: 4px 8px; border-radius: 6px; }
 .badge { display: inline-block; background: #dbeafe; color: #1d4ed8; padding: 6px 12px; border-radius: 20px; font-weight: bold; }
 </style>
</head>
<body>
 <div class="card">
 <span class="badge">ARSW - Escalabilidad</span>
 <h1>Aplicacion Web Escalable</h1>
 <p>Esta respuesta fue generada por una instancia EC2 dentro de un Auto Scaling Group.</p>
 <p><strong>Instance ID:</strong> <code>i-0cc72f984f2fa0062</code></p>
 <p><strong>Availability Zone:</strong> <code>us-east-1b</code></p>
 <p><strong>Estado:</strong> Servicio disponible</p>
 </div>
</body>
</html>

---

## 6. Evidencia de escalamiento

Se generó carga artificial de CPU con `stress-ng --cpu 2 --timeout 300s` ejecutado simultáneamente en las dos instancias activas del Auto Scaling Group, usando EC2 Instance Connect.

Resultado del escalamiento (`describe-scaling-activities`):

```
Successful | Launching a new EC2 instance: i-0a7ed8951abb252c9
```

El grupo pasó de `DesiredCapacity = 2` a `DesiredCapacity = 3` automáticamente, y la nueva instancia quedó `InService` / `Healthy` en el Target Group sin intervención manual.

<img width="623" height="170" alt="image" src="https://github.com/user-attachments/assets/2956bc2d-4997-48e6-800f-1bd67e094027" />

---

## 7. Evidencia de métricas en CloudWatch

**Métrica CPUUtilization (namespace AWS/EC2, dimension AutoScalingGroupName):**

| Hora | CPU promedio |
|---|---|
| 21:00 | 0.44% |
| 21:05 | 0.45% |
| 21:10 | 23.86% |
| 21:15 | 76.61% |
| 21:20 | 0.45% |
| 21:25 | 0.38% |

La curva muestra claramente el pico generado por `stress-ng` y el retorno a reposo una vez terminó la prueba.
<img width="921" height="449" alt="image" src="https://github.com/user-attachments/assets/14c2b93f-85a8-4a81-8085-126f57ce7a9f" />

<img width="921" height="446" alt="image" src="https://github.com/user-attachments/assets/8419a734-d012-42dd-ac52-97295737d52f" />

<img width="921" height="411" alt="image" src="https://github.com/user-attachments/assets/7cc0f079-332e-425a-9ba2-6f3e2edb852b" />

---

## 8. Evidencia de falla simulada y recuperación

Se terminó manualmente la instancia `i-023f9fa9b711e9c01` con `aws ec2 terminate-instances`, simulando una falla real (a diferencia de un simple `stop`, esto imita la pérdida completa de una instancia).

Resultado inmediato:

```
i-023f9fa9b711e9c01 | Terminating | Unhealthy
i-0a7ed8951abb252c9 | InService   | Healthy
i-0cc72f984f2fa0062 | InService   | Healthy   <- instancia nueva, lanzada automáticamente
```

El Auto Scaling Group detectó la pérdida de capacidad y lanzó automáticamente una instancia de reemplazo (`i-0cc72f984f2fa0062`), sin ninguna acción manual adicional. El Target Group confirmó ambas instancias sobrevivientes como `healthy`, y el ALB continuó respondiendo sin interrupciones durante todo el proceso (6 de 6 peticiones de prueba exitosas, alternando entre instancias).

<img width="599" height="168" alt="image" src="https://github.com/user-attachments/assets/632f846b-0991-4ed0-858d-ce38a8efcd6a" />

<img width="382" height="134" alt="image" src="https://github.com/user-attachments/assets/3c68b797-3ad2-452b-b6b6-07603afd64f1" />


---

## 9. Análisis de escalabilidad

El Auto Scaling Group implementado usa una política de **target tracking** sobre la métrica `ASGAverageCPUUtilization`, con un valor objetivo de 50%. Cuando la carga generada por `stress-ng` elevó el promedio de CPU del grupo a 76.6%, CloudWatch disparó la alarma asociada y el ASG lanzó automáticamente una tercera instancia, sin que existiera intervención manual del administrador.

Es importante notar que la capacidad máxima configurada (`MaxSize = 3`) actuó como techo: el sistema no habría podido escalar más allá de 3 instancias sin importar cuánto se sostuviera la carga, lo cual es una limitación deliberada para controlar costos dentro del entorno de AWS Academy, pero que en producción debe dimensionarse según el tráfico esperado.

Una limitación real observada es que **CPU no es garantía de salud percibida por el usuario**: una aplicación puede sufrir cuellos de botella de memoria, I/O de disco, o latencia de red sin que la CPU se dispare, dejando al sistema sin reaccionar a tiempo. Por eso, en un escenario de producción conviene combinar esta política con métricas orientadas a la experiencia real, como `RequestCountPerTarget` o `TargetResponseTime`.

También se observó **scale-in automático**: al finalizar el `stress-ng`, el promedio de CPU volvió a niveles bajos y el Auto Scaling Group retiró la instancia adicional, regresando de 3 a 2, demostrando que la elasticidad funciona en ambas direcciones sin trabajo manual.

---

## 10. Análisis de alta disponibilidad

La arquitectura combina tres mecanismos para sostener la disponibilidad:

1. **Distribución en múltiples zonas de disponibilidad** (us-east-1a y us-east-1b), de forma que la pérdida de una zona completa no tumba el servicio.
2. **Health checks activos** del Target Group sobre `/health`, que detectan en segundos cuando una instancia deja de responder.
3. **Recuperación automática vía Auto Scaling Group**: a diferencia de un ALB sin Auto Scaling (como en el laboratorio de alta disponibilidad anterior), aquí el sistema no solo deja de enviar tráfico a una instancia caída, sino que **repone la capacidad perdida lanzando una instancia nueva automáticamente**.

Durante la prueba de falla simulada, el servicio nunca dejó de responder: el 100% de las peticiones de prueba fueron atendidas por las instancias sanas mientras la nueva instancia terminaba su proceso de arranque y validación de salud. Esto evidencia la diferencia entre **ocultar una falla** (dejar de enviar tráfico a lo que falló) y **recuperarse de una falla** (restaurar la capacidad perdida sin intervención humana) — la segunda es la que realmente sostiene la disponibilidad a largo plazo sin depender de que un operador esté disponible para reaccionar.

---

## 11. Análisis de observabilidad

Las métricas revisadas en CloudWatch permitieron correlacionar tres señales independientes con un mismo evento:

- **CPUUtilization** (AWS/EC2): mostró el pico de carga generado artificialmente, subiendo de ~0.4% a 76.6% y volviendo a la normalidad tras finalizar la prueba.
- **HealthyHostCount** (AWS/ApplicationELB, por Target Group y zona): mostró el incremento real del número de instancias saludables, confirmando visualmente que el escalamiento no solo fue una decisión interna del ASG, sino que efectivamente se tradujo en más capacidad disponible para el balanceador.
- **Scaling Activities** (Auto Scaling): permitió rastrear con timestamps exactos cuándo se lanzó y cuándo se terminó cada instancia, correlacionando esos eventos con las variaciones de CPU.

La observabilidad implementada es básica (sin CloudWatch Agent, por restricción del entorno), por lo que solo se tiene visibilidad de métricas de infraestructura (CPU, red, conteo de hosts) y no de métricas internas de la aplicación (uso de memoria del proceso, latencia interna, errores de aplicación). En producción, esto se complementaría con logs estructurados y trazas distribuidas para observabilidad de extremo a extremo.

---

## 12. Propuesta de mejora para producción

- **HTTPS con AWS Certificate Manager (ACM):** agregar un listener HTTPS (443) con certificado gestionado, redirigiendo todo el tráfico HTTP a HTTPS.
- **Instancias en subnets privadas:** eliminar las IP públicas de las instancias EC2, dejando el ALB como único punto de entrada, con un NAT Gateway para tráfico saliente.
- **Métrica de escalamiento más representativa:** combinar la política de CPU con `RequestCountPerTarget`, que refleja mejor la carga real percibida por los usuarios en aplicaciones web.
- **CloudWatch Alarms y notificaciones:** configurar alarmas explícitas (además de las creadas automáticamente por la política de target tracking) que notifiquen a un canal de operaciones ante eventos de escalamiento o caídas de instancias.
- **Logs centralizados:** habilitar access logs del ALB hacia S3, y agregar el CloudWatch Agent (cuando el entorno lo permita) para métricas de memoria y logs de aplicación.
- **Despliegues sin downtime:** usar Instance Refresh (como se hizo para corregir la AMI durante este laboratorio) como mecanismo estándar de despliegue, reemplazando instancias de forma gradual con `MinHealthyPercentage` controlado.
- **Base de datos altamente disponible:** si la aplicación tuviera persistencia, incorporar Amazon RDS Multi-AZ o Aurora, evitando que la base de datos se convierta en el nuevo punto único de falla.
- **Infraestructura como código:** migrar la creación manual (CLI/consola) a Terraform o CloudFormation, para reproducibilidad y control de versiones de la infraestructura.

---
