# Reto Tecnico NTT DATA - Ejercicio Performance 1

## Objetivo

Este proyecto contiene un plan de prueba JMeter para el servicio de login de `https://fakestoreapi.com/auth/login`, de acuerdo con el enunciado del archivo `Ejercicio Performance 1.docx`.

El plan implementado busca:

- Parametrizar usuarios y contrasenas desde un archivo CSV.
- Ejecutar una prueba de carga sobre el endpoint de login.
- Intentar sostener al menos `20 TPS`.
- Validar funcionalmente la respuesta del servicio.
- Marcar como incumplidos los tiempos de respuesta mayores a `1500 ms`.

## Archivos incluidos

- `login_20tps_test_plan.jmx`: plan de prueba JMeter.
- `login_users.csv`: datos de entrada parametrizados.
- `conclusiones.txt`: hallazgos y conclusiones de la validacion ejecutada.

## Prerequisitos

- Sistema operativo Windows.
- Java instalado y disponible en `PATH`.
- Version validada localmente: `Java 21.0.9 LTS`.
- Apache JMeter `5.6.3`.
- Ruta validada localmente: `C:\\Users\\fabio\\Documents\\JMeter\\apache-jmeter-5.6.3\\bin\\jmeter.bat`.
- Acceso a Internet para consumir `https://fakestoreapi.com`.

## Parametrizacion del plan

El archivo `login_users.csv` contiene las columnas:

- `user`
- `passwd`

El plan usa esas credenciales en cada invocacion del login.

Propiedades configurables por linea de comandos:

- `thread_count`: cantidad de hilos. Valor por defecto `200`.
- `ramp_up_sec`: rampa de subida. Valor por defecto `30`.
- `test_duration_sec`: duracion de la prueba. Valor por defecto `180`.

El objetivo de throughput esta configurado dentro del plan para `20 TPS` por medio de un `Constant Throughput Timer`.

## Ubicacion de trabajo

Antes de ejecutar los comandos, ubicarse en esta carpeta:

```powershell
Set-Location "$HOME\Documents\Reto*DATA\JMeter_NTT_DATA_Reto_Tecnico"
```

## Como ejecutar en modo GUI

```powershell
& 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
  -t '.\login_20tps_test_plan.jmx'
```

## Como ejecutar en modo no GUI

```powershell
& 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
  -n `
  -t '.\login_20tps_test_plan.jmx' `
  -l '.\results.jtl'
```

## Como generar reporte HTML

```powershell
& 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
  -n `
  -t '.\login_20tps_test_plan.jmx' `
  -l '.\results.jtl' `
  -e `
  -o '.\html-report'
```

## Ejemplo de ejecucion corta

```powershell
& 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
  -n `
  -t '.\login_20tps_test_plan.jmx' `
  -Jthread_count=20 `
  -Jramp_up_sec=5 `
  -Jtest_duration_sec=30 `
  -l '.\smoke_results.jtl'
```

## Validaciones implementadas

- Codigo HTTP exitoso `20x`.
- Presencia del texto `token` en la respuesta.
- Tiempo maximo por peticion de `1500 ms` mediante `Duration Assertion`.

## Notas

- El endpoint de `Fake Store API` respondio con codigo `201 Created` durante la validacion realizada el `13 de abril de 2026`.
- Si el tiempo real del servicio supera ampliamente el SLA, JMeter marcara la muestra como fallida por incumplimiento de tiempo, aunque la operacion funcional haya sido correcta.
