# Informe Práctica 12
# Práctica 12 - Implementación de requerimientos e historias de usuario en Java

## 1. Tabla de control de implementaciones

| REQUERIMIENTO          | HISTORIA DE USUARIO             | ARCHIVO(S) DE JAVA       | ESTADO ACTUAL |
|------------------------|--------------------------------|-------------------------|---------------|
| Crear repositorio       | Subir prácticas a GitHub       | N/A                     | Completado |
| Crear ramas             | Gestionar versiones            | N/A                     | Completado |
| Primer commit           | Evidenciar cambios             | N/A                     | Completado |
| Manejo de errores       | Evitar fallos                  | src/ArchivoManager.java | Completado |
| Colecciones             | Guardar datos en memoria       | src/ListaNombres.java   | Completado |
| Operaciones matemáticas | Implementar calculadora        | src/Calculadora.java    | Completado |
| Leer/escribir archivos  | Persistencia de datos          | src/ArchivoManager.java | Completado |
| Control de versiones    | Histórico de cambios           | N/A                     | Completado |

---

## 2. Git Flow / Flujo de trabajo

1. **main**: Rama principal donde siempre está la versión estable del proyecto.  
2. **develop**: Rama de desarrollo donde se integran las nuevas funcionalidades antes de pasarlas a `main`.  
3. **feature/nombre-funcionalidad**: Ramas temporales para desarrollar nuevas funciones.  
4. **bugfix/nombre-error**: Ramas temporales para corregir errores detectados en `develop` o `main`.  
5. **release/nombre-version**: Rama para preparar nuevas versiones antes de fusionarlas con `main`.  
6. **merge**: Se hacen merges de `feature` a `develop`, de `develop` a `release` y finalmente `release` a `main`.  
7. **tags**: Se crean tags en `main` para marcar versiones oficiales.

Este flujo asegura control de versiones, integración continua y gestión clara de ramas.

---

## 3. Anexos

- Evidencias de archivos Java implementados: `src/Calculadora.java`, `src/ListaNombres.java`, `src/ArchivoManager.java`.  
- Capturas de pantalla del historial de commits y ramas creadas en Git.  
- Evidencias de pruebas de las funcionalidades implementadas.
