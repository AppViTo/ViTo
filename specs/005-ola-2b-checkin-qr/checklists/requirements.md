# Specification Quality Checklist: Ola 2b del contrato — check-in con QR dinámico

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-10
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- Igual que las specs 003 y 004, esta nombra servicios dueños (`checkin-service`, `event-service`),
  ADR y principios de la constitución, y fija el algoritmo de firma (ES256) y el canal WS existente.
  Son decisiones de contrato y de seguridad que los leads tomaron como entrada de la ola, no detalles
  de implementación; el cómo (librerías, almacenamiento, aviso entre servicios) queda para el plan.
- SC-003 cita los 200 ms p99 del servidor porque es un SLO vinculante de la constitución (Principio VII);
  el criterio para el usuario es el de 1 segundo del escaneo al resultado.
- Sin marcadores [NEEDS CLARIFICATION]: los valores sin decidir tienen un valor por defecto en
  Assumptions (ventana de puertas, límite de cambios de teléfono, plazo de borrado, dueño del personal
  de puerta) y se revisan en `/speckit-clarify`.
- Punto a revisar en `/speckit-clarify`: FR-012 hace que, en línea, el servidor verifique la firma en
  la misma operación que marca el uso (un solo viaje). La descripción original pedía verificar la firma
  en el escáner antes de consultar; eso exige que el escáner tenga las llaves públicas, que es la lista
  blanca del modo P2.
