# POV: Quiero introducir mis cambios de mi rama local a la rama de main

0. Antes de empezar comitear todos los cambios.
1. git switch main
2. git pull (no debería haber conflictos)
3. git switch MI-ISSUE
4. git merge main
5. Ir al icono de Git de Visual Studio e ir resolviendo los conflictos. Escoger para cada conflicto con qué versión del código me quedo
6. git add .
7. git commit -m"solved conflicts" (alternativamente, para paso 6 y 7 se puede hacer desde Visual Studio)
8. git push
9. Pedir al _project manager_ de incluir los cambios de tu rama a la rama main en GitHub