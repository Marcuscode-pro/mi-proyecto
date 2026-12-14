<div align="center">

# Gestión de personas e intereses con Laravel

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

![Periodo](https://img.shields.io/badge/Periodo-2026--2-blue?style=flat-square) ![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square) ![Commits](https://img.shields.io/github/commit-activity/t/Marcuscode-pro/mi-proyecto?style=flat-square&label=Commits)

</div>

---

## Capturas / Demo

<p align="center">
  <img src="docs/screenshots/main.png" alt="Vista principal" width="750">
</p>

> Pantallas de dashboard, registro de personas, intereses y usuarios.

## Funcionalidad

- [x] **Base del proyecto:** proyecto Laravel con autenticación (Fortify) [Commit](https://github.com/Marcuscode-pro/mi-proyecto/commit/936da90)
- [x] **Intereses:** migración y modelo para la tabla de intereses y su relación con personas [Commit](https://github.com/Marcuscode-pro/mi-proyecto/commit/790abd8)
- [x] **Vistas y seguridad:** rediseño de vistas, corrección de zona horaria y protección de rutas [Commit](https://github.com/Marcuscode-pro/mi-proyecto/commit/a51917c)
- [x] **Rutas nuevas:** dashboard y CRUD de usuarios [Commit](https://github.com/Marcuscode-pro/mi-proyecto/commit/3929d27)

## Tecnologías

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white) ![Blade](https://img.shields.io/badge/Blade-F05340?style=for-the-badge&logo=laravel&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

`PHP` | `Laravel` | `Blade` | `MySQL` | `Vite`

## Ejecución

```bash
# Instrucciones paso a paso
git clone https://github.com/Marcuscode-pro/mi-proyecto.git
cd mi-proyecto
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues/PRs fusionados | 1/1 |
| Cobertura de pruebas | No aplica (sin pruebas automatizadas) |
| Última actualización | 2026-12-14 |

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** Construir una aplicación web con el patrón MVC: rutas, controladores, modelos y vistas.
- **Qué funcionó bien:** Las migraciones permitieron crear y versionar la base de datos desde el código.
- **Qué se podría mejorar:** Agregar pruebas automáticas y proteger todas las rutas con autenticación.
- **Conceptos clave aplicados de la materia:** Programación orientada a objetos, ORM (Eloquent), relaciones muchos a muchos y separación de responsabilidades.
