 #Laboratorio de Git y Github
 
 Practica de ramas, merge y colaboracion

<div align="center">
  <h1>Git y GitHub Avanzado</h1>
  <p>Repositorio de prácticas sobre flujos de trabajo colaborativos, control de versiones e integración en GitHub.</p>
</div>

---

### Contenido del repositorio

* **Git_Avanzado.md:** Apuntes, comandos y conceptos clave de control de versiones avanzado.
* **test.txt:** Archivo de pruebas para operaciones de seguimiento y cambios en ramas.

---

### Temas cubiertos

| Concepto | Descripción |
| :--- | :--- |
| **Forks y Sincronización** | Bifurcación de repositorios remotos y actualización con el repositorio original (*upstream*). |
| **Ramas y Fusión** | Gestión de ramas (*branching*), *merge* y resolución de conflictos. |
| **Historial y Cambios** | Inspección de commits, *rebase*, *stash* y reversión segura de cambios. |
| **Colaboración en GitHub** | Flujo de trabajo mediante *Pull Requests* y revisión de código. |

---

### Comandos básicos de referencia

```bash
# Clonar el repositorio
git clone <url-del-repositorio>

# Verificar estado y ramas
git status
git branch -a

# Sincronizar cambios remotos
git fetch upstream
git merge upstream/main