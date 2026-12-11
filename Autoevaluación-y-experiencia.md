## Plantilla de autoevaluación

```
## <Nombre>

### Aportaciones
-

### Dificultades y aprendizajes
-

### Valoración del trabajo en equipo
-

### Autoevaluación (nota)
-
```
## Abraham Escalona Seco de Herrera

### Aportaciones

Durante el proyecto me he encargado principalmente de cuidar que todo estuviera en orden a nivel de configuración, ramas y versiones. He llevado el día a día del flujo Git Flow (`feature/CU-NN`, `release/X.Y.Z` y `hotfix`), cuidando los commits convencionales asociados a cada *issue* y las subidas de versión. Además, he implementado casos de uso completos tanto en servidor como en cliente. Cuando tocó conectar de verdad la interfaz con el servidor, me encargué del *hotfix* de migración a un servidor HTTP/JSON real —con su *login* por rol, filtrado de pestañas, tablas de resultados y el proxy sobre `HttpClient`—, y dejé lista la integración continua (CI), incluyendo la publicación automática del Javadoc en GitHub Pages y la separación del *job* de despliegue.

### Dificultades y aprendizajes

Lo que más me costó fue lidiar con el volumen de código que generamos apoyándonos en IA: revisarlo todo con calma para mantener la calidad y encajar las piezas de todo el equipo llevó bastante esfuerzo. Además, aunque al principio planificamos muy bien, en la recta final nos faltó algo de tiempo para probar el programa a fondo y quedaron algunos flecos sueltos en la primera integración. De todo esto me llevo un aprendizaje muy claro: haber dejado una base bien estructurada desde el principio nos salvó al final, porque permitió sacar el *hotfix* muy rápido y terminar con un proyecto funcional y bien organizado.

### Valoración del trabajo en equipo

Trabajar con el equipo ha sido muy cómodo. La comunicación por Teams fue buena, y siempre que había riesgo de pisarnos en alguna interfaz compartida lo hablábamos antes para evitar problemas.

### Autoevaluación (nota)

Me pongo un **9,0 sobre 10**. Creo que he cumplido bien con mis casos de uso y con mi papel manteniendo el repositorio limpio, el *build* en verde y todo documentado. Me guardo ese punto porque sé que podríamos haber anticipado mejor la integración final para evitar algunos conflictos de *merge*, y porque metí la pata con un par de *tags* que luego me tocó rehacer.