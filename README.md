## Flujo de trabajo Gitflow

Gitflow es una estrategia de ramificación que organiza el trabajo en diferentes ramas para facilitar el desarrollo colaborativo, la publicación y la corrección de errores.

### Ramas principales - Generalmente protegidas y cada solucitud de cambio (PR) requiere aprobación -
- `main`: Historial de producción y versiones estables.
- `develop`: Integración de nuevas características y próximas releases.

### Ramas secundarias
- `feature/*`: Nuevas funcionalidades (`enhancement/*` : mejora a una funcionalidad existente, `bugfix/*` : Corrección de un error no grave para producción).
- `release/*`: Preparación para despliegue.
- `hotfix/*`: Correcciones urgentes en producción.


### Pasos para trabajar con Gitflow

1. Crear rama de desarrollo:
   ```bash
   git checkout -b develop main
   git push origin develop
   ```

2. Crear una nueva funcionalidad:
   ```bash
   git pull origin develop
   git checkout -b feature/nueva-funcionalidad develop
   ### desarrollar el feature ###
   # durante el desarrollo se pueden hacer commits y push necesarios sobre la rama de desarrollo del feature
   # algunas empresas tiene políticas sobre el volumen de código modificado por PR en cada feature
   ```
