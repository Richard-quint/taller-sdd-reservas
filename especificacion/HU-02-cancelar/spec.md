# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar una reserva de laboratorio que ya no voy a utilizar **para** liberar el espacio y evitar sanciones o bloqueos de cupo.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado un estudiante con una reserva activa, cuando solicita cancelarla con suficiente anticipación antes de la hora de inicio, entonces la reserva se cancela. [NECESITA ACLARACIÓN: ¿con cuánta anticipación mínima se puede cancelar una reserva?] [NECESITA ACLARACIÓN: después de cancelar, ¿qué pasa con el laboratorio y con el límite de reservas del estudiante?]
- **CA-07 · Cancelación tardía.** Dado un estudiante con una reserva activa, cuando intenta cancelarla sin la anticipación mínima requerida o cuando ya inició, entonces el sistema rechaza la cancelación con el mensaje «[NECESITA ACLARACIÓN: ¿cuál es el mensaje exacto de rechazo por cancelación tardía?]».
- **CA-08 · Reserva de otra persona.** Dado un estudiante y una reserva registrada a nombre de otro estudiante, cuando intenta cancelarla, entonces el sistema rechaza la operación. [NECESITA ACLARACIÓN: ¿puede un estudiante cancelar la reserva de otro? ¿Qué mensaje se muestra?]
- **CA-09 · Reserva inexistente.** Dado un identificador de reserva que no existe en el sistema, cuando un estudiante intenta cancelarlo, entonces el sistema rechaza la cancelación con el mensaje «[NECESITA ACLARACIÓN: ¿cuál es el mensaje exacto cuando la reserva no existe?]».

## Fuera de alcance

- Modificar o reprogramar el horario de una reserva existente (debe cancelarse y crearse una nueva).
- Cancelación de reservas por parte de docentes o administradores.
