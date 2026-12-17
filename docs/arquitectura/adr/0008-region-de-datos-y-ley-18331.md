# ADR-0008 · Datos en Estados Unidos, con consentimiento expreso para la transferencia

- **Estado:** Propuesta. La parte legal la tiene que validar un asesor antes del piloto con datos reales
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0005](0005-criterios-para-elegir-tecnologias.md), [ADR-0007](0007-plataforma-typescript-expo-y-supabase.md), [consentimiento](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/10-consentimiento.md) (modelo C), RNF-PRI-02 (excepción del punto 8), RNF-PRI-03 a 05, [ADR-0012](0012-whatsapp-con-la-cloud-api-de-meta.md), riesgo R8

## Contexto

Los datos de salud son **datos sensibles** (Ley 18.331, art. 18). El art. 23 prohíbe transferirlos a países sin un nivel de protección adecuado, salvo excepciones; una de ellas es el **consentimiento expreso** de la persona.

Lo que encontramos en la investigación del 11/12:

- **Países adecuados para la URCDP** (Resoluciones 23/021 y 63/023): la Unión Europea y el Espacio Económico Europeo, Argentina, Reino Unido, Suiza, Canadá (sector privado), Israel, Japón, Nueva Zelanda, Corea del Sur y otros. **Estados Unidos no lo es en general:** solo las empresas inscritas en el Data Privacy Framework. **Brasil tampoco está en la lista.**
- **Anthropic** guarda los datos en reposo solo en Estados Unidos (la única «workspace geo» disponible) y procesa en EE. UU. o en cualquier región. Según una fuente secundaria, no está inscrita en el Data Privacy Framework (se confirma en dataprivacyframework.gov). **Usar el asistente ya implica una transferencia que necesita consentimiento**, sin importar dónde esté la base.
- **Vercel** sí está inscrita en el Data Privacy Framework. De **Supabase** no encontramos evidencia.

## Opciones consideradas

1. **Unión Europea (Fráncfort):** la base queda en un destino adecuado, pero la IA igual procesa en EE. UU., así que el consentimiento se necesita de todas formas. Mayor latencia desde Uruguay (unos 220 ms).
2. **San Pablo:** menor latencia (unos 40 ms), pero Brasil no es adecuado para la URCDP y la IA igual está en EE. UU.: dos transferencias en vez de una.
3. **Estados Unidos, costa este (us-east-1):** base, archivos, funciones y modelo en el mismo país. Una sola transferencia para explicar y consentir. Latencia aceptable (unos 130 ms).
4. **Todo en la Unión Europea, con Claude por un proveedor de nube con región europea** (propuesta de Martín, 13/12): evitaría la transferencia a EE. UU., pero suma un proveedor de nube y su contrato, y habría que confirmar que Opus 5.5 se puede usar procesando solo en Europa. El 15/12 se mantuvo la opción 3.

## Decisión

Opción 3: **todo en Estados Unidos, costa este**. El modelo se llama con `inference_geo: "us"` (recargo del 10 %) para que tampoco procese fuera de EE. UU.

### Obligaciones que asumimos (checklist legal de R8)

| # | Obligación | Cómo la cumplimos | Cuándo |
| --- | --- | --- | --- |
| 1 | Consentimiento expreso y por escrito para tratar datos de salud y transferirlos a EE. UU. | Modelo C: nombra a cada proveedor, el país y la finalidad. Se registra con fecha y versión, y se puede revocar desde la app | Antes de la etapa 1 del piloto |
| 2 | Contrato de encargado de datos con cada proveedor | Aceptar el DPA de Supabase, Anthropic, Expo, Meta, Sentry, PostHog y el servicio de transcripción | Antes de la etapa 1 |
| 3 | Inscribir la base de datos en la URCDP | Trámite en línea en gub.uy, una vez que exista el responsable legal | Antes de la etapa 1 |
| 4 | Responsable legal de la base | **Hoy no hay empresa (respuesta del 11/12).** Propuesta: constituir una SAS antes de la etapa 1; también la pide Meta para verificar el negocio | En 1 a 2 meses |
| 5 | Delegado de protección de datos (Ley 19.670, art. 40) | Alcanza a las empresas privadas que tratan datos sensibles como actividad principal: designamos a un integrante del equipo | Al constituir la empresa |
| 6 | Avisar a la URCDP de un incidente de seguridad dentro de las 72 horas (Decreto 64/020, art. 4) | Procedimiento escrito en el runbook, con responsable y plantilla de aviso | Antes de la etapa 1 |
| 7 | Derechos de acceso, rectificación y supresión (arts. 14 y 15) | Exportar y borrar los datos de una persona desde la app; el borrado alcanza la base, los archivos y los registros de los proveedores donde se pueda | En el POC |
| 8 | Que cada persona sepa qué viaja por WhatsApp | **Decisión del equipo (11/12): el recordatorio incluye el nombre del medicamento.** Meta lo ve y la vista previa de WhatsApp lo muestra en la pantalla bloqueada, así que el consentimiento lo dice en una frase aparte. Es una excepción a RNF-PRI-02, que sigue valiendo para los avisos push | Antes de la etapa 1 |

**HIPAA no aplica:** es una ley de EE. UU. para prestadores de ese país, y nuestras familias están en Uruguay. Por eso no contratamos los acuerdos HIPAA de Supabase o Vercel, que cuestan cientos de dólares por mes. Aplicamos las mismas buenas prácticas (cifrado, permisos mínimos, auditoría) sin pagar la certificación.

## Consecuencias

- **Más fácil:** un solo país para explicar en el consentimiento y una sola región para operar.
- **Más difícil:** depende del consentimiento. Si una persona lo revoca, se borran sus datos y deja de usar el asistente.
- **A vigilar:** que la URCDP cambie la lista de países adecuados, que Anthropic ofrezca otra región o que Supabase se inscriba en el Data Privacy Framework. Se revisa cada seis meses.
- **Cómo se verifica:** el checklist completo y revisado por un asesor es condición para pasar a la etapa 1 del [piloto](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/09-plan-de-piloto.md).
