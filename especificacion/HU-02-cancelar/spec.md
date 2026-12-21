# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar una reserva de laboratorio que ya no voy a utilizar **para** liberar el espacio y recuperar mi cupo de reservas.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado un estudiante con una reserva activa, cuando solicita cancelarla al menos 1 hora antes de la hora de inicio (incluyendo exactamente 1 hora antes), entonces la reserva se cancela, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite del estudiante.
- **CA-07 · Cancelación tardía.** Dado un estudiante con una reserva activa, cuando intenta cancelarla con menos de 1 hora de anticipación antes de la hora de inicio o cuando ya inició, entonces el sistema rechaza la cancelación con el mensaje «Solo se puede cancelar con al menos una hora de anticipación».
- **CA-08 · Reserva de otra persona.** Dado un estudiante y una reserva registrada a nombre de otro estudiante, cuando intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «Solo el que hizo la reserva puede cancelarla».
- **CA-09 · Reserva inexistente.** Dado un identificador de reserva que no existe en el sistema, cuando un estudiante intenta cancelarlo, entonces el sistema rechaza la cancelación con el mensaje «La reserva no existe».

## Fuera de alcance

- Modificar o reprogramar el horario de una reserva existente (debe cancelarse y crearse una nueva).
- Cancelación de reservas por parte de docentes o administradores.
