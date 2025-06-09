📝 Proyecto de Encuestas Anónimas - FCAD UNER

Este proyecto fue desarrollado como parte de la carrera Tecnicatura Universitaria en Desarrollo Web de la Facultad de Ciencias de la Administración (FCAD), Universidad Nacional de Entre Ríos (UNER).

El sistema permite realizar encuestas anónimas online, accediendo mediante un token único y seguro enviado por email. Está compuesto por un backend robusto y un frontend moderno y responsivo.

🚀 Tecnologías utilizadas

Backend

 NestJS

















Frontend







🧠 Objetivo del Proyecto

Brindar una plataforma segura y anónima para que los estudiantes y docentes puedan completar encuestas sin necesidad de iniciar sesión, utilizando un token único de acceso al dashboard, enviado vía email mediante Nodemailer.

Las encuestas son respondidas de forma anónima y sus resultados se almacenan en una base de datos relacional.

🔐 Seguridad y Acceso

No se utiliza autenticación JWT.

Cada encuesta genera un token UUID único para acceder a un dashboard privado.

El acceso al dashboard se realiza mediante link seguro enviado al email.

Cada token se cachea por tiempo limitado usando Node-Cache para mayor rendimiento.

🧱 Arquitectura General

Frontend (Angular + Tailwind)
      ↓
Backend (NestJS + TypeORM + PostgreSQL)
      ↓
Nodemailer (envío de tokens por email)
      ↓
Token UUID ↔ Node-Cache ↔ Base de Datos

📸 Imágenes del Proyecto

📊 Dashboard Privado de Resultados



📝 Formulario de Encuesta



📩 Email con Link Seguro



Reemplazá los links por las URLs reales de tus capturas.

📦 Estructura de Carpetas Backend

src/
├── auth/            # Lógica de acceso con UUID
├── mail/            # Envío de correos
├── encuesta/        # Módulos de creación y respuesta de encuestas
├── dashboard/       # Visualización privada de resultados
├── common/          # Pipes, DTOs, etc.
├── main.ts          # Archivo de arranque

📋 Instalación Rápida

1. Clonar el proyecto

git clone https://github.com/tu-usuario/encuestas-anonimas.git

2. Instalar dependencias

pnpm install

3. Configurar archivo .env

DATABASE_URL=postgres://user:password@localhost:5432/db
MAIL_USER=...
MAIL_PASS=...

4. Levantar servidor

pnpm start:dev

5. Frontend

Ubicado en la carpeta /frontend. Ejecutar:

pnpm install
pnpm dev

📖 Documentación Swagger

Accedé a la documentación de la API en:

http://localhost:3000/api/docs

Incluye endpoints, DTOs, respuestas esperadas y ejemplos.

📬 Contacto

Cualquier duda o consulta técnica:

📧 contacto@fcad.uner.edu.ar

🌐 https://fcad.uner.edu.ar

✅ Estado del Proyecto

MVP funcional aprobado por la cátedra. Listo para escalar con autenticación, roles, estadísticas y mejoras visuales.

