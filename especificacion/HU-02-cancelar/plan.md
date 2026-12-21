# Plan técnico · HU-02

## Decisiones

- Método nuevo en `ServicioReservas`: `public void cancelar(int idReserva, String estudiante, LocalDateTime ahora)`.
- Cómo se obtiene la hora actual (ver principio 6 de la constitución): se recibe explícitamente por parámetro (`LocalDateTime ahora`), sin usar `LocalDateTime.now()`.
- Qué excepción se lanza en cada criterio de rechazo (CA-07, CA-08, CA-09):
  - `CA-09` (reserva inexistente) lanza `IllegalArgumentException`.
  - `CA-07` (cancelación tardía, con menos de 1 hora de anticipación) y `CA-08` (reserva perteneciente a otro estudiante) lanzan `IllegalStateException`.
- Constante `ANTICIPACION_MINIMA_HORAS = 1` para no repetir números mágicos en el código.

## Pruebas

- Archivo de pruebas: `src/test/java/reservas/CancelarTest.java`, con al menos una prueba por criterio (`CA-06` a `CA-09`).
