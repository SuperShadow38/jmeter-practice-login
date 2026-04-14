Proyecto: JMeter_NTT_DATA_Reto_Tecnico

Objetivo:
Este proyecto contiene un plan de prueba JMeter para el endpoint:
https://fakestoreapi.com/auth/login

El plan busca:
- parametrizar usuarios desde un CSV
- ejecutar una prueba de carga sobre login
- intentar sostener al menos 20 TPS
- validar funcionalmente la respuesta
- marcar como fallidas las respuestas mayores a 1500 ms

Archivos incluidos:
- login_20tps_test_plan.jmx
- login_users.csv
- conclusiones.txt
- resultados.jtl
- README.md

Prerequisitos:
- Windows
- Java instalado y disponible en PATH
- JMeter 5.6.3
- acceso a Internet hacia https://fakestoreapi.com

Paso a paso para ejecutar:
1. Abrir una terminal de Windows PowerShell.

2. Ir a la carpeta del proyecto:
   Set-Location "$HOME\Documents\Reto*DATA\JMeter_NTT_DATA_Reto_Tecnico"

3. Verificar que Java este disponible:
   java -version

4. Verificar la ruta de JMeter en tu equipo.
   Ejemplo de ruta validada:
   C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat

5. Confirmar que estas en la carpeta correcta:
   Get-ChildItem

   Debes ver, entre otros archivos:
   - login_20tps_test_plan.jmx
   - login_users.csv
   - README.md

6. Ejecutar el plan en modo GUI:
   & 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
     -t '.\login_20tps_test_plan.jmx'

7. Ejecutar el plan en modo no GUI:
   & 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
     -n `
     -t '.\login_20tps_test_plan.jmx' `
     -l '.\resultados.jtl'

8. Si quieres una corrida corta de validacion:
   & 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
     -n `
     -t '.\login_20tps_test_plan.jmx' `
     -Jthread_count=20 `
     -Jramp_up_sec=5 `
     -Jtest_duration_sec=30 `
     -l '.\resultados.jtl'

9. Si quieres generar reporte HTML:
   & 'C:\Users\fabio\Documents\JMeter\apache-jmeter-5.6.3\bin\jmeter.bat' `
     -n `
     -t '.\login_20tps_test_plan.jmx' `
     -l '.\resultados.jtl' `
     -e `
     -o '.\html-report'

10. Esperar a que termine la ejecucion.
    Si finaliza correctamente, JMeter dejara evidencia en el archivo JTL y, si usaste -e -o, en la carpeta html-report.

Propiedades configurables:
- thread_count: cantidad de hilos. Valor por defecto 200
- ramp_up_sec: rampa de subida. Valor por defecto 30
- test_duration_sec: duracion de la prueba. Valor por defecto 180

Validaciones implementadas:
- codigo HTTP exitoso 20x
- presencia del texto token en la respuesta
- tiempo maximo por peticion de 1500 ms

Archivos de salida esperados:
- resultados.jtl
- html-report

Notas utiles:
- la primera ejecucion puede tardar mas si el equipo esta cargando Java o JMeter por primera vez
- el endpoint publico respondio con codigo 201 Created en la validacion realizada el 13 de abril de 2026
- si el servicio supera 1500 ms, JMeter marcara la muestra como fallida aunque funcionalmente devuelva token

Ver mas detalle en README.md y conclusiones.txt
