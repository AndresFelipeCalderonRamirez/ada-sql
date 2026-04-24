1. Scripts SQL Generados
1.1 Creación de Tablas
sql-- ============================================================
-- MentorLink — Esquema inicial de base de datos
-- Migración: inicializar_esquema
-- Motor: PostgreSQL (Supabase)
-- ============================================================

-- Habilitar extensión para UUIDs
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ------------------------------------------------------------
-- Tabla: perfiles
-- Descripción: Almacena la información pública de cada usuario.
-- El campo "id" referencia directamente a auth.users de Supabase.
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.perfiles (
    id          UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    nombre      TEXT NOT NULL CHECK (char_length(nombre) BETWEEN 2 AND 100),
    bio         TEXT CHECK (char_length(bio) <= 500),
    rol         TEXT NOT NULL CHECK (rol IN ('mentor', 'estudiante', 'admin')),
    avatar_url  TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE public.perfiles IS
    'Perfil público de cada usuario registrado en MentorLink.';
COMMENT ON COLUMN public.perfiles.rol IS
    'Rol del usuario: mentor, estudiante o admin.';

-- ------------------------------------------------------------
-- Tabla: sesiones
-- Descripción: Registra cada sesión de mentoría entre un mentor
-- y un estudiante, incluyendo fecha y estado del encuentro.
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.sesiones (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    mentor_id       UUID NOT NULL REFERENCES public.perfiles(id) ON DELETE CASCADE,
    estudiante_id   UUID NOT NULL REFERENCES public.perfiles(id) ON DELETE CASCADE,
    fecha           TIMESTAMPTZ NOT NULL,
    estado          TEXT NOT NULL DEFAULT 'pendiente'
                        CHECK (estado IN ('pendiente', 'confirmada', 'completada', 'cancelada')),
    duracion_min    INTEGER CHECK (duracion_min > 0),
    notas           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Un mentor no puede ser su propio estudiante
    CONSTRAINT sesion_mentor_ne_estudiante CHECK (mentor_id <> estudiante_id)
);

CREATE INDEX IF NOT EXISTS idx_sesiones_mentor_id
    ON public.sesiones(mentor_id);
CREATE INDEX IF NOT EXISTS idx_sesiones_estudiante_id
    ON public.sesiones(estudiante_id);
CREATE INDEX IF NOT EXISTS idx_sesiones_fecha
    ON public.sesiones(fecha);

COMMENT ON TABLE public.sesiones IS
    'Sesiones de mentoría programadas entre mentores y estudiantes.';

-- ------------------------------------------------------------
-- Tabla: mensajes
-- Descripción: Chat asociado a cada sesión de mentoría.
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.mensajes (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    sesion_id       UUID NOT NULL REFERENCES public.sesiones(id) ON DELETE CASCADE,
    remitente_id    UUID NOT NULL REFERENCES public.perfiles(id) ON DELETE CASCADE,
    contenido       TEXT NOT NULL CHECK (char_length(contenido) BETWEEN 1 AND 2000),
    leido           BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_mensajes_sesion_id
    ON public.mensajes(sesion_id);
CREATE INDEX IF NOT EXISTS idx_mensajes_remitente_id
    ON public.mensajes(remitente_id);

COMMENT ON TABLE public.mensajes IS
    'Mensajes de texto intercambiados durante o antes de una sesión.';

-- ------------------------------------------------------------
-- Trigger: actualizar updated_at automáticamente
-- ------------------------------------------------------------
CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_perfiles_updated_at
    BEFORE UPDATE ON public.perfiles
    FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TRIGGER trg_sesiones_updated_at
    BEFORE UPDATE ON public.sesiones
    FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

2. Políticas de Seguridad RLS
2.1 Habilitación de Row Level Security
sql-- ============================================================
-- MentorLink — Políticas de Row Level Security (RLS)
-- ============================================================

-- Habilitar RLS en todas las tablas
ALTER TABLE public.perfiles  ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.sesiones  ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.mensajes  ENABLE ROW LEVEL SECURITY;
2.2 Políticas para perfiles
sql-- Cualquier usuario autenticado puede ver perfiles (directorio público)
CREATE POLICY "perfiles_select_autenticados"
    ON public.perfiles
    FOR SELECT
    TO authenticated
    USING (TRUE);

-- Un usuario solo puede insertar su propio perfil
CREATE POLICY "perfiles_insert_propio"
    ON public.perfiles
    FOR INSERT
    TO authenticated
    WITH CHECK (id = auth.uid());

-- Un usuario solo puede actualizar su propio perfil
CREATE POLICY "perfiles_update_propio"
    ON public.perfiles
    FOR UPDATE
    TO authenticated
    USING (id = auth.uid())
    WITH CHECK (id = auth.uid());

-- Un usuario solo puede eliminar su propio perfil
CREATE POLICY "perfiles_delete_propio"
    ON public.perfiles
    FOR DELETE
    TO authenticated
    USING (id = auth.uid());
2.3 Políticas para sesiones
sql-- Un usuario puede ver solo las sesiones en las que participa
CREATE POLICY "sesiones_select_participante"
    ON public.sesiones
    FOR SELECT
    TO authenticated
    USING (
        mentor_id     = auth.uid() OR
        estudiante_id = auth.uid()
    );

-- Solo un mentor puede crear sesiones donde él sea el mentor
CREATE POLICY "sesiones_insert_mentor"
    ON public.sesiones
    FOR INSERT
    TO authenticated
    WITH CHECK (
        mentor_id = auth.uid() AND
        EXISTS (
            SELECT 1 FROM public.perfiles
            WHERE id = auth.uid() AND rol = 'mentor'
        )
    );

-- Solo los participantes pueden actualizar la sesión
CREATE POLICY "sesiones_update_participante"
    ON public.sesiones
    FOR UPDATE
    TO authenticated
    USING (
        mentor_id     = auth.uid() OR
        estudiante_id = auth.uid()
    )
    WITH CHECK (
        mentor_id     = auth.uid() OR
        estudiante_id = auth.uid()
    );

-- Solo el mentor puede cancelar/eliminar la sesión
CREATE POLICY "sesiones_delete_mentor"
    ON public.sesiones
    FOR DELETE
    TO authenticated
    USING (mentor_id = auth.uid());
2.4 Políticas para mensajes
sql-- Un usuario solo puede leer mensajes de sesiones en las que participa
CREATE POLICY "mensajes_select_participante"
    ON public.mensajes
    FOR SELECT
    TO authenticated
    USING (
        EXISTS (
            SELECT 1 FROM public.sesiones s
            WHERE s.id = sesion_id
              AND (s.mentor_id = auth.uid() OR s.estudiante_id = auth.uid())
        )
    );

-- Solo participantes de la sesión pueden enviar mensajes
CREATE POLICY "mensajes_insert_participante"
    ON public.mensajes
    FOR INSERT
    TO authenticated
    WITH CHECK (
        remitente_id = auth.uid() AND
        EXISTS (
            SELECT 1 FROM public.sesiones s
            WHERE s.id = sesion_id
              AND (s.mentor_id = auth.uid() OR s.estudiante_id = auth.uid())
        )
    );

-- Un usuario solo puede eliminar sus propios mensajes
CREATE POLICY "mensajes_delete_remitente"
    ON public.mensajes
    FOR DELETE
    TO authenticated
    USING (remitente_id = auth.uid());

3. Prompt de IA Utilizado
A continuación se presenta el prompt exacto utilizado para obtener los scripts SQL de este proyecto.


Prompt enviado a Claude (Anthropic):
Actúa como un arquitecto de bases de datos experto en PostgreSQL y Supabase.
Necesito que generes un script SQL completo para una plataforma llamada
"MentorLink" que conecta mentores expertos con estudiantes de tecnología.

Requerimientos específicos:

1. TABLAS (con las siguientes columnas mínimas):
   - perfiles: id (UUID, PK, referencia a auth.users de Supabase), nombre
     (texto, requerido), bio (texto, opcional, máx. 500 chars), rol
     (ENUM: 'mentor', 'estudiante', 'admin'), timestamps.
   - sesiones: id (UUID, PK), mentor_id (FK → perfiles), estudiante_id
     (FK → perfiles), fecha (timestamptz), estado (ENUM: pendiente,
     confirmada, completada, cancelada), timestamps.
   - mensajes: id (UUID, PK), sesion_id (FK → sesiones), remitente_id
     (FK → perfiles), contenido (texto, máx. 2000 chars), timestamps.

2. RESTRICCIONES:
   - Incluir Foreign Keys con ON DELETE CASCADE donde corresponda.
   - Validar que mentor_id ≠ estudiante_id en sesiones (CONSTRAINT).
   - Incluir índices en las columnas de FK más usadas.
   - Trigger automático para updated_at.

3. SEGURIDAD (Row Level Security):
   - Los usuarios solo pueden ver/modificar sus propios perfiles.
   - Los usuarios solo pueden acceder a sesiones en las que participan.
   - Los usuarios solo pueden leer mensajes de sus propias sesiones.
   - Solo un mentor puede crear una sesión donde él figure como mentor.

4. BUENAS PRÁCTICAS:
   - Usar uuid-ossp para generación de UUIDs.
   - Agregar COMMENTs a tablas y columnas importantes.
   - Código limpio con comentarios en español.
   - Compatible con Supabase (esquema public, referencia a auth.users).

Genera primero el DDL de tablas y luego las políticas RLS en bloques
SQL separados y bien comentados.


4. Log de Comandos — Supabase CLI
4.1 Instalación y autenticación (referencia)
bash# Instalar Supabase CLI (macOS con Homebrew)
brew install supabase/tap/supabase

# En Linux / WSL
curl -fsSL https://raw.githubusercontent.com/supabase/supabase/master/install.sh | sh

# Verificar instalación
supabase --version
# → supabase version 1.x.x

# Autenticarse con la cuenta de Supabase Cloud
supabase login
# Abre el navegador y solicita el token de acceso personal
4.2 Inicializar proyecto local
bash# Crear directorio del proyecto
mkdir mentorlink && cd mentorlink

# Inicializar estructura de Supabase local
supabase init
# Crea: supabase/config.toml, supabase/migrations/, supabase/seed.sql

# Vincular con el proyecto remoto en Supabase Cloud
supabase link --project-ref <TU_PROJECT_REF>
# TU_PROJECT_REF se encuentra en: Dashboard → Settings → General → Reference ID
# Pedirá la contraseña de la base de datos
4.3 Crear y aplicar la migración
bash# Crear archivo de migración (genera timestamp automáticamente)
supabase migration new inicializar_esquema

# Output esperado:
# Created new migration at supabase/migrations/20260423120000_inicializar_esquema.sql

# Editar el archivo generado con el SQL de las secciones 1 y 2
# supabase/migrations/20260423120000_inicializar_esquema.sql

# Aplicar migraciones en la base de datos REMOTA (Supabase Cloud)
supabase db push

# Output esperado:
# Applying migration 20260423120000_inicializar_esquema.sql...
# Migration applied successfully.

# ─── ALTERNATIVA: entorno local con Docker ────────────────────
# Levantar Supabase localmente
supabase start

# Aplicar migraciones localmente
supabase db reset
# Recrea la BD local y aplica TODAS las migraciones + seed.sql

# Ver estado de migraciones
supabase migration list
# ┌─────────────────────────────────────┬───────────────────────────────┐
# │ Local                               │ Remote                        │
# ├─────────────────────────────────────┼───────────────────────────────┤
# │ 20260423120000_inicializar_esquema  │ 20260423120000_inicializar_es │
# └─────────────────────────────────────┴───────────────────────────────┘
4.4 Verificación de tablas y políticas
bash# Conectarse al Studio local para inspección visual
supabase studio
# Abre http://localhost:54323 en el navegador

# O conectarse vía psql para verificación directa
psql "postgresql://postgres:postgres@localhost:54322/postgres"

-- Dentro de psql: verificar tablas creadas
\dt public.*

-- Verificar políticas RLS activas
SELECT tablename, policyname, cmd, qual
FROM pg_policies
WHERE schemaname = 'public'
ORDER BY tablename, policyname;

-- Verificar que RLS está habilitado
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';
4.5 Generar tipos TypeScript (integración con frontend)
bash# Generar types.ts para usar en el proyecto Next.js / React
supabase gen types typescript --project-id <TU_PROJECT_REF> \
  --schema public > src/lib/database.types.ts

# Output: archivo con tipos tipados para todas las tablas y enums

5. Guía de Configuración Auth — Google OAuth
Paso 1 — Crear credenciales OAuth en Google Cloud Console

Ir a console.cloud.google.com e iniciar sesión.
Crear un proyecto nuevo (o seleccionar uno existente) → APIs & Services → Credentials.
Hacer clic en "+ CREATE CREDENTIALS" → OAuth client ID.
Seleccionar Application type: Web application y asignarle el nombre MentorLink.
En Authorized redirect URIs, agregar la URL callback de Supabase:

   https://<TU_PROJECT_REF>.supabase.co/auth/v1/callback

Hacer clic en CREATE → Copiar el Client ID y el Client Secret generados.


⚠️ También es necesario habilitar la OAuth consent screen en el mismo panel, configurando el nombre de la app, el email de soporte y el dominio autorizado (supabase.co durante desarrollo, tu dominio en producción).


Paso 2 — Habilitar el proveedor de Google en el Dashboard de Supabase

Ingresar al Dashboard de Supabase → Seleccionar el proyecto MentorLink.
Navegar a Authentication → Providers en el menú lateral izquierdo.
Localizar la tarjeta Google y hacer clic en el toggle para habilitarla.
Pegar los valores obtenidos en el Paso 1:

Client ID (for OAuth): <ID_COPIADO_DE_GOOGLE>
Client Secret: <SECRET_COPIADO_DE_GOOGLE>


Hacer clic en Save para guardar los cambios.


Paso 3 — Integrar el login de Google en el código frontend
Con Supabase JS Client (v2), el flujo de autenticación se implementa así:
typescript// src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js';
import type { Database } from './database.types';

export const supabase = createClient<Database>(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

// ─── Inicio de sesión con Email y Password ────────────────────
export async function signInWithEmail(email: string, password: string) {
  const { data, error } = await supabase.auth.signInWithPassword({
    email,
    password,
  });
  if (error) throw error;
  return data;
}

// ─── Registro con Email y Password ───────────────────────────
export async function signUpWithEmail(email: string, password: string) {
  const { data, error } = await supabase.auth.signUp({
    email,
    password,
    options: {
      // Redirige al usuario tras confirmar su correo
      emailRedirectTo: `${window.location.origin}/auth/callback`,
    },
  });
  if (error) throw error;
  return data;
}

// ─── Inicio de sesión con Google OAuth ───────────────────────
export async function signInWithGoogle() {
  const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
      redirectTo: `${window.location.origin}/auth/callback`,
      queryParams: {
        access_type: 'offline',  // Permite obtener refresh_token
        prompt: 'consent',       // Muestra siempre la pantalla de permisos
      },
    },
  });
  if (error) throw error;
  return data;
}

// ─── Cerrar sesión ────────────────────────────────────────────
export async function signOut() {
  const { error } = await supabase.auth.signOut();
  if (error) throw error;
}
