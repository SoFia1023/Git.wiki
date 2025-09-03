# Modelo verbal definitivo – CABA Pro

## 1. ¿En qué consiste el proyecto?
**CABA Pro** es un sistema web para la Asociación CABA de Baloncesto.  
Su objetivo es reemplazar procesos manuales (Excel, WhatsApp, llamadas) por una plataforma centralizada que permita:

- Gestionar árbitros (perfiles, especialidades, escalafones y disponibilidad).  
- Programar torneos y partidos con reglas automáticas de validación.  
- Asignar árbitros a partidos, garantizando disponibilidad y especialidades correctas.  
- Automatizar notificaciones y el ciclo de vida de las asignaciones (aceptar/rechazar).  
- Generar tarifas, liquidaciones y reportes de pago de forma precisa y transparente.  

---

## 2. Actores principales
### Administrador
- Crea, edita y elimina perfiles de árbitros.  
- Define torneos (con fecha inicio/fin, estado automático).  
- Gestiona partidos dentro de cada torneo.  
- Asigna árbitros a partidos, con validaciones automáticas.  
- Define tarifas y genera liquidaciones de pago.  

### Árbitro
- Solo inicia sesión (no se registra por sí mismo).  
- Modifica foto de perfil y disponibilidades.  
- Recibe notificaciones por correo de nuevas asignaciones.  
- Acepta o rechaza asignaciones.  
- Consulta el estado de sus pagos (Pendiente / Pagado).  

---

## 3. Seguridad y rutas
- El sistema usa **Spring Security** para proteger rutas:  
  - `/admin/**` → exclusivas para administradores.  
  - Los árbitros solo acceden a su perfil, asignaciones y disponibilidad.  
- Un árbitro no puede registrarse; el administrador crea su usuario con datos iniciales.  

---

## 4. Torneos y partidos
- Un torneo debe tener **fecha de inicio y fin válidas** (la fecha fin nunca puede ser anterior a la de inicio).  
- Un **scheduler** cambia automáticamente el estado del torneo a **Finalizado** cuando termina.  
- Dentro de cada torneo, se pueden **crear, editar o eliminar partidos**.  
- Los partidos deben tener fecha dentro del intervalo del torneo.  

---

## 5. Asignación de árbitros
- El administrador asigna árbitros a partidos con las siguientes reglas:  
  - **Un árbitro por especialidad** en cada partido.  
  - Árbitros no disponibles en la fecha → **deshabilitados**.  
  - Árbitros cuya especialidad ya está cubierta → **deshabilitados**.  
  - Árbitros ya asignados al mismo partido → **deshabilitados**.  
- Solo quedan seleccionables los árbitros realmente disponibles.  
- Tras la asignación, el árbitro recibe un **correo con opción de aceptar o rechazar**.  

---

## 6. Gestión de árbitros
- Al crear un árbitro:  
  - Se valida que el correo sea único.  
  - Todos los campos son obligatorios.  
- Al eliminar un árbitro:  
  - Se eliminan también sus asignaciones y relaciones (fechas disponibles, etc.).  

---

## 7. Tarifas, liquidaciones y pagos
1. Solo se generan liquidaciones para árbitros con **asignaciones aceptadas**.  
2. No se permiten liquidaciones duplicadas (si ya se pagó o facturó, no se repite).  
3. Una vez marcado como pagado, el árbitro ve el estado actualizado en su perfil.  
4. Tarifas y escalafones:  
   - Categorías de torneo:  
     - **Universitario** → 4.500.000  
     - **Amateur** → 3.000.000  
     - **Profesional** → 6.000.000  
   - Escalafones (porcentaje sobre la categoría):  
     - Internacional FIBA → +30%  
     - Profesional Nacional → +25%  
     - Semiprofesional → +20%  
     - Regional → +15%  
     - En formación → +10%  

---

## 8. Beneficios del sistema
- **Eficiencia** → menos tiempo en la programación de partidos y generación de pagos.  
- **Reducción de errores** → reglas de validación aplicadas tanto en interfaz como en back-end.  
- **Transparencia** → los árbitros ven el estado de sus asignaciones y pagos.  
- **Comunicación centralizada** → notificaciones automáticas por correo en lugar de canales dispersos.  
