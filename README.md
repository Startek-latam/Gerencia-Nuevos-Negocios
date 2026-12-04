# Gerencia Desarrollo de Negocios y Marca Corporativa

Landing interna de Startek Argentina que consolida los frentes de trabajo de la Gerencia: rol, base de datos, EPC, ELD, propuesta narrativa, puntos de contacto, manual de prospección y próximos pasos.

## Páginas

- `index.html`: landing con tarjetas, status, responsables y tareas
- `rol.html`: resumen ejecutivo del rol
- `epc.html`: Ejecutivo de Prospección Comercial
- `eld.html`: Ejecutivo de Licitaciones y Documentación
- `narrativa.html`: Propuesta Narrativa · Paquete Pyme
- `manual.html`: Manual de Prospección Comercial
- `radar.html`: Agente de Radar · barrido semanal de prospectos
- `crm/`: CRM del equipo (pipeline, carga de prospectos y hoja de vida). Usa Supabase con login: `crm/config.js` tiene la URL y la clave pública del proyecto, y `crm/setup.sql` crea la tabla, el equipo habilitado y las políticas de acceso
- `presentacion/`: landing de presentación de la Gerencia
- `docs/`: documentos completos en formato web

HTML estático, sin dependencias (salvo el CRM, que carga supabase-js desde CDN). Se publica con GitHub Pages desde la rama `main`.

## Acceso

Las páginas del sitio (salvo el CRM, que tiene su propio login) están cifradas con AES-GCM. Se abren con el usuario y la contraseña que comparte la Gerencia; sin ellos el contenido no es legible, ni en la web ni en este repositorio.
