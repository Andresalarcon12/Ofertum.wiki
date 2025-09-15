# Reglas para controladores
- Cada función controla un caso de uso claro.
- Validar silenciosamente parámetros inválidos en las búsquedas de filtros

# Reglas para Vistas
- Toda vista extiende de base.html
- Todas las vistas se apuntan a una ruta válida
- Mostrar oferta activa y reseñas; permitir reseñar a autenticados

# Reglas para Rutas
- Toda ruta está asociada a un url
- Cada ruta pública debe solo exponer productos visibles


# Reglas para Autenticación
- Se debe seguir la estructura del tutorial
- @login_required en flujos de usuario autenticado
- @user_passes_test(is_admin) para vistas de moderación y acciones de aprobación/rechazo
- Vistas protegidas por decoradores