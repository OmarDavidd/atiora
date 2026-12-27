# Portadas en Supabase Storage

Las portadas se guardan en el bucket `book-covers`. Con estas políticas, cada persona solo puede ver, subir, cambiar y borrar sus propias imágenes.

La ruta de cada archivo es `{user_id}/{book_id}/{archivo}.jpg`. Las políticas comprueban que la primera carpeta sea el identificador de quien inició sesión.

Para aplicarlas, ejecuta este SQL en el editor SQL de tu proyecto:

```sql
-- =============================================
-- POLÍTICAS DEL BUCKET BOOK-COVERS
-- =============================================

-- 1. ELIMINAR políticas anteriores (si existen)
DROP POLICY IF EXISTS "Public Access" ON storage.objects;
DROP POLICY IF EXISTS "Allow All" ON storage.objects;
DROP POLICY IF EXISTS "anon can read" ON storage.objects;
DROP POLICY IF EXISTS "anon can upload" ON storage.objects;

-- 2. SELECT: Solo el propietario puede ver sus propias imágenes
CREATE POLICY "Owner can view own covers"
ON storage.objects
FOR SELECT
TO authenticated
USING (
  bucket_id = 'book-covers' 
  AND (storage.foldername(name))[1] = auth.uid()::text
);

-- 3. INSERT: Solo el propietario puede subir imágenes
CREATE POLICY "Owner can upload own covers"
ON storage.objects
FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'book-covers' 
  AND (storage.foldername(name))[1] = auth.uid()::text
);

-- 4. UPDATE: Solo el propietario puede modificar sus imágenes
CREATE POLICY "Owner can update own covers"
ON storage.objects
FOR UPDATE
TO authenticated
USING (
  bucket_id = 'book-covers' 
  AND (storage.foldername(name))[1] = auth.uid()::text
);

-- 5. DELETE: Solo el propietario puede eliminar sus imágenes
CREATE POLICY "Owner can delete own covers"
ON storage.objects
FOR DELETE
TO authenticated
USING (
  bucket_id = 'book-covers' 
  AND (storage.foldername(name))[1] = auth.uid()::text
);
```
