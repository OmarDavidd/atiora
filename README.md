# Atiora

App móvil para registrar lo que lees, tu avance y las notas de cada libro. Hecha con Flutter.

| Inicio | Biblioteca | Estadísticas |
|:-:|:-:|:-:|
| <img src="docs/images/inicio.webp" width="220" alt="Inicio con los libros en curso y la actividad del mes"> | <img src="docs/images/biblioteca.webp" width="220" alt="Biblioteca con el avance de cada libro"> | <img src="docs/images/estadisticas.webp" width="220" alt="Estadísticas del mes y totales"> |

*Las capturas usan datos de ejemplo.*

## Qué hace

- Registra libros con autor, género, páginas y portada.
- Guarda el avance de lectura y cuatro estados: leyendo, completado, pausado y pendiente.
- Guarda notas por libro, con número de página.
- Muestra estadísticas del mes y totales.
- Funciona sin internet: los cambios quedan pendientes y se envían al volver la conexión.
- Tema claro y oscuro.

## Estado

La versión actual usa una cuenta y Supabase. La siguiente abrirá sin registro y guardará todo en el teléfono con Drift (SQLite).

## Tecnologías

| Parte | Tecnología |
|---|---|
| App | Flutter y Dart |
| Estado | BLoC |
| Dependencias | get_it |
| Datos en el teléfono | Hive, cifrado |
| Nube | Supabase: cuentas, base de datos y portadas |
| Gráficas | fl_chart |

## Ejecutar

Necesitas Flutter con Dart 3.10.7 o superior y un proyecto de Supabase.

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/OmarDavidd/atiora.git
   cd atiora
   flutter pub get
   ```

2. Crea un archivo `.env` en la raíz con los datos de tu proyecto:

   ```bash
   SUPABASE_URL=https://tu-proyecto.supabase.co
   SUPABASE_ANON_KEY=tu-clave-publica
   ```

3. Abre la app con `flutter run`.

El archivo `.env` también hace falta para correr las pruebas, porque forma parte de los recursos de la app.

## Pruebas

```bash
flutter analyze
flutter test
```

## Estructura

```text
lib/
├── core/        navegación, tema, almacenamiento y utilidades
├── data/        modelos compartidos
└── features/    auth, books, dashboards, library y profile
test/            pruebas de blocs, repositorios, modelos y casos de uso
```

## Seguridad

- Cada persona solo puede leer y cambiar sus propios datos, con reglas en la base de datos (RLS). Las de las portadas están en [`docs/portadas-supabase.md`](docs/portadas-supabase.md).
- Los datos guardados en el teléfono están cifrados.
- La contraseña nunca se guarda en el teléfono.

Hecho por [Omar García](https://github.com/OmarDavidd).
