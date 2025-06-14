# 🧱 Estructura del Proyecto

En esta sección se documenta la organización del repositorio **PokeAPI**, detallando las carpetas y archivos más importantes para facilitar la colaboración y comprensión del sistema.

---

## 🗂️ Estructura del repositorio

```plaintext
pokeapi/
├── .github/workflows/        # Automatización de CI/CD (GitHub Actions)
├── FrontEnd/                 # Código del frontend (Jinja2, HTML, CSS, JS)
├── src/                      # Backend en FastAPI (rutas, lógica principal)
├── static/                   # Recursos estáticos (estilos, imágenes)
├── tests/                    # Archivos de pruebas
├── .gitignore                # Archivos a excluir del repositorio
├── Dockerfile                # Imagen para contenedor Docker
├── README.md                 # Descripción general del proyecto
├── images.png                # Imagen referencial usada en documentación
└── requirements.txt          # Lista de dependencias para FastAPI
