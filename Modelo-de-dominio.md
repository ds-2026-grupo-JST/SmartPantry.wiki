# Modelo de dominio

## Operaciones principales del sistema

1. **Buscar y consultar productos:** Buscar alimentos por código de barras o texto en Open Food Facts y consultar su detalle (ingredientes, alérgenos, marcas).
2. **Gestionar despensa personal:** Agregar productos al inventario del usuario especificando cantidades y fechas de vencimiento, o marcar ítems como consumidos.
3. **Configurar preferencias y perfil alimentario:** Registrar alérgenos e ingredientes a vigilar para contrastar contra los productos.
4. **Evaluar advertencias y vencimientos:** Detectar incompatibilidades entre alimentos y preferencias del usuario, así como alertar sobre productos próximos a caducar.
5. **Registrar notas personales:** Guardar observaciones privadas asociadas a los productos almacenados en la despensa.

## Diagrama conceptual de clases
<img width="1878" height="1557" alt="Class Diagram0" src="https://github.com/user-attachments/assets/1d6f9943-74f8-44e9-8901-3a2ca5dcde56" />
[Descargar archivo editable (.asta)](https://drive.google.com/file/d/1JJ2RUZbMRq8V5KyaqS3DJ1ExCtCuyWv_/view?usp=sharing)

## Justificación del Domain Service
Se incorpora `DietaryWarningDomainService` para evaluar de forma desacoplada la coincidencia entre los ingredientes y alérgenos de un `Product` contra las restricciones declaradas en un `UserProfile`, regla de negocio que involucra múltiples Aggregates y no pertenece naturalmente a uno solo.

## Invariantes del modelo
1. **Validez de cantidades:** Toda cantidad (`Quantity`) asociada a un ítem de despensa debe ser estrictamente positiva (`amount > 0`) y contar con una unidad definida.
2. **Aislamiento por usuario:** Cada despensa (`Pantry`) pertenece de manera exclusiva a un usuario (`userId`), impidiendo modificaciones por parte de terceros.
3. **Unicidad de catálogo interno:** Un producto persistido en la base interna se identifica unívocamente por su código de barras (`Barcode`), evitando registros duplicados para un mismo código.
4. **Advertencias con base en datos disponibles:** Una advertencia alimentaria solo se calcula sobre alérgenos o ingredientes explícitamente provistos por el producto; ante datos faltantes se reporta como no verificable.
5. **Trazabilidad de consumos:** Los productos consumidos no se destruyen automáticamente de la base de datos, sino que cambian su estado (`status`) para preservar el historial del usuario.