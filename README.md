# Balanceo_carga

## La salida de nginx -t en los tres contenedores (rundash-lb, rundash-web-1 y rundash-web-2).
![CAP1](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(8).png)
![CAP2](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(3).png)
![CAP3](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(6).png)
## La ejecución del bucle de 6 peticiones demostrando la alternancia rundash-web-1 / rundash-web-2 en la cabecera X-Served-By.
![CAP4](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(10).png)
## La prueba de tolerancia a fallos tras detener Nginx en rundash-web-1, mostrando que rundash-web-2 asume todo el tráfico sin errores.
![CAP5](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(11).png)
![CAP6](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(12).png)

## La salida de docker port en los tres contenedores demostrando el aislamiento de la capa backend.
![CAP7](https://github.com/Ismail-wq2/Balanceo_carga/blob/main/Practica3_Balanceo/Imagen%20pegada%20(14).png)
