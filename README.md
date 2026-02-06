# 🧪 Automatización de Pruebas: Evaluación Módulos 12 y 13

Este repositorio contiene la solución técnica para la evaluación final de los módulos 12 y 13. Se trata de un framework de automatización de pruebas funcionales desarrollado con **Python** y **Selenium**, diseñado bajo estándares de calidad y buenas prácticas de ingeniería de software.

---

## 🎯 Objetivo del Proyecto
Validar los flujos críticos de la plataforma objetivo mediante pruebas automatizadas robustas, asegurando que las funcionalidades principales respondan correctamente ante diferentes escenarios de usuario.

## 🏗️ Arquitectura y Patrón de Diseño
El proyecto utiliza el patrón **Page Object Model (POM)**. Esta elección garantiza:
* **Mantenibilidad:** Si un elemento de la web cambia, solo se actualiza en un lugar (la Page).
* **Legibilidad:** Los tests se leen como acciones de usuario, no como scripts de código técnico.
* **Reutilización:** Los métodos creados en las "Pages" pueden ser usados en múltiples casos de prueba.

---

## 🛠️ Stack Tecnológico
* **Lenguaje:** [Python](https://www.python.org/)
* **Driver de Automatización:** [Selenium WebDriver](https://www.selenium.dev/)
* **Runner de Pruebas:** [Pytest](https://docs.pytest.org/)
* **Reportes:** Pytest-HTML (opcional para visualización de resultados).

---

## 📂 Organización del Repositorio

Tarea-Evaluacion-Modulo-12-13/
├── pages/                # Clases que representan las páginas web (Locators y Acciones)
│   ├── base_page.py      # Contiene funciones genéricas (clics, esperas, escrituras)
│   └── login_page.py     # Ejemplo: Interacciones específicas de la página de Login
├── tests/                # Scripts de prueba que contienen las aserciones (Asserts)
│   └── test_compra.py    # Escenarios de prueba de extremo a extremo
├── conftest.py           # Configuración global de Fixtures (inicio y cierre del navegador)
├── requirements.txt      # Listado de dependencias del proyecto
└── README.md             # Documentación principal
🚀 Guía de Configuración Local
1. Requisitos Previos
Tener instalado Python 3.8+.

Tener instalado el navegador (Chrome/Firefox) y su respectivo Driver.

2. Instalación del Entorno
Clona el repositorio y configura las dependencias:



# Clonar repositorio
git clone [https://github.com/fernaando2/Tarea-Evaluacion-Modulo-12-13.git](https://github.com/fernaando2/Tarea-Evaluacion-Modulo-12-13.git)

# Entrar al directorio
cd Tarea-Evaluacion-Modulo-12-13

# Instalar las librerías necesarias
pip install -r requirements.txt
3. Ejecución de las Pruebas
Puedes ejecutar los tests de diferentes maneras:

Ejecución estándar:


pytest
Ejecución con reporte en consola (detallado):



pytest -v
Ejecución de un test específico:



pytest tests/test_nombre_especifico.py
⚙️ Mejores Prácticas Implementadas
Esperas Explícitas: Uso de WebDriverWait en lugar de sleep para evitar pruebas frágiles (flaky tests).

Fixtures: Gestión eficiente del ciclo de vida del navegador para asegurar que cada test sea independiente.

Modularización: Separación clara entre la lógica de negocio y los datos de prueba.

✒️ Autor
Fernando - Desarrollo y Automatización - fernaando2
