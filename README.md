# QA Automation Playwright - Juan Chavez - Soaint 🤖

Repositorio del proyecto de automatización de pruebas de **Frontend** para SauceDemo 🤖 desarrollado con el framework Playwright y Cucumber, implementando el patrón de diseño Page Object Model (POM).

## Estructura del proyecto

El proyecto está organizado con la siguiente estructura de directorios:
```
PRUEBAFRONT/
├── node_modules/                  # Librerías y dependencias instaladas
├── screenshots/                   # Imágenes capturadas automáticamente en caso de fallos o para evidencias
├── src/
│   └── test/
│       ├── features/              # Documentos Gherkin (.feature) que contienen los escenarios de prueba
│       │   ├── login.feature
│       │   └── shoppingCart.feature
│       ├── pageObjects/          # Clases del patrón Page Object Model (POM)
│       │   ├── appPage.ts        # Clase base o principal con funciones compartidas de navegación
│       │   └── loginPage.ts      # Clase dedicada a las interacciones de la página de inicio de sesión
│       ├── steps/                # Implementación de pasos de Cucumber vinculados a los features
│       │   ├── login_step.ts
│       │   └── shoppingCart_step.ts
│       └── utiles/               # Utilidades de soporte como hooks, fixtures, entre otros
│           ├── hooks.ts          # Hooks globales de Cucumber (before, after, etc.)
│           └── pageFixture.ts    # Gestión e inicialización del contexto compartido de Playwright
├── .env                           # Configuración de variables de entorno
├── .gitignore                     # Definición de archivos y directorios excluidos de Git
├── cucumber-report.html           # Informe de ejecución generado por Cucumber
├── cucumber.json                  # Resultados y configuración de pruebas en formato JSON
├── package.json                   # Información del proyecto, scripts y dependencias
├── package-lock.json              # Control de versiones exactas de dependencias
├── playwright.config.ts           # Archivo de configuración de Playwright
├── README.md                      # Documentación general del proyecto
└── tsconfig.json                  # Configuración del compilador TypeScript
```

- El archivo `.env`: Contiene las variables globales necesarias para el proyecto. Si requieres ejecutar en un entorno de `qa` o `dev`, puedes ajustar estas variables según tus necesidades. Para este proyecto se utilizan las proporcionadas en la prueba técnica.

- La carpeta `screenshots`: Almacena las capturas de pantalla generadas durante la ejecución de los tests.

- La carpeta `src/test/features`: Incluye los archivos feature con escenarios escritos en lenguaje Gherkin, que posteriormente son implementados en los steps.

- La carpeta `src/test/pagesObjects`: Contiene las clases que inicializan los elementos del FrontEnd junto con métodos reutilizables en los steps.

- La carpeta `src/test/steps`: Agrupa los archivos de definición de pasos con extensión `.steps.ts`, implementando las acciones de los escenarios declarados en los features.

- El archivo `hooks.ts`: Define hooks de Cucumber que establecen acciones a ejecutar antes o después de cada escenario de prueba.

- El archivo `pagefixture.ts`: Establece un objeto `fixture` utilizado para compartir instancias comunes entre distintas secciones del proyecto.

## Inicialización del proyecto

Para ejecutar este proyecto en tu equipo, realiza los siguientes pasos:

1. **Clonar el Repositorio**

Clona este repositorio en tu equipo local ejecutando el siguiente comando:
```bash
git clone https://github.com/MonoSama/SoaintFrontQA.git
```

2. **Instalar Dependencias**

Después de clonar el repositorio, abre el proyecto en Visual Studio Code (VS Code) y ejecuta en una nueva terminal dentro del proyecto:
```bash
npm install
```

3. **Configuración del navegador**

En el archivo `hooks.ts` se establece el navegador a utilizar, el cual puedes configurar según tus preferencias:
```ts
Before(async function(){
    browser = await chromium.launch({
        headless: false,
        //channel: 'msedge' <==DESCOMENTA ESTA LÍNEA SI DESEAS USAR EDGE U OTRO NAVEGADOR
    });
    context = await browser.newContext()
    page = await context.newPage()
    pageFixture.page = await page;
    page.setViewportSize({
        width: 1500,
        height: 700,
    });
})
```

En el archivo `playwright.config.ts` encontrarás las opciones de navegadores disponibles.

4. **Ejecutar Proyecto**

Para ejecutar todos los escenarios de prueba, ingresa en la terminal:
```bash
npm run test
```

Si necesitas ejecutar un escenario específico, utiliza el siguiente comando en la terminal:
```bash
npx cucumber-js --tags="@Scenario03"
```

5. **Reporte HTML**

Para generar el reporte se ha implementado un After en el archivo `hooks.ts`, el cual actualiza automáticamente el archivo `cucumber-report.html` después de cada ejecución, incluyendo capturas de pantalla que evidencian la correcta ejecución de los tests.