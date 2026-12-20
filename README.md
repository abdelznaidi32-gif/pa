# TURBO RACING

Juego arcade 3D para navegador, con circuito de ciudad nocturna y una primera integración de salas multijugador.

## Funciones actuales
- Circuito 3D nocturno, coche deportivo y cámara en tercera persona.
- Controles: W/A/S/D o flechas; espacio para freno de mano; R para reiniciar.
- Registro e inicio de sesión con Supabase Auth (correo y contraseña).
- Crear una sala o unirse mediante código.
- Salas con capacidad máxima de 8 pilotos.
- Lista de participantes actualizada en tiempo real.
- Posiciones de los coches transmitidas mediante Supabase Realtime.

## Servicios
- Frontend: `index.html`.
- Backend: Supabase, proyecto TURBO-RACING.
- Base de datos: `race_rooms`, `race_players` y `race_results`.
- Realtime: canal privado por sala, con políticas de acceso para sus miembros.

## Ejecutar
Publica `index.html` en un servidor web estático o GitHub Pages. Necesita conexión a internet para cargar Three.js, Supabase JS y comunicarse con Supabase.

## Pendiente
- Probar carreras simultáneas con varios navegadores/cuentas.
- Añadir sincronización autoritativa del estado de carrera, colisiones y reglas anti-trampas.
- Añadir cuenta atrás, inicio y final de carrera y escritura validada de resultados.
- Mejorar conducción, sonidos, móviles y accesibilidad.
- Monetización opcional después de validar el juego.

**Estado:** la integración de cuentas, salas y transporte Realtime está conectada en el código. Aún requiere pruebas multijugador reales; no se debe considerar un sistema competitivo/anti-trampas terminado.
