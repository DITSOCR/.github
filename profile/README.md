<p align="center">
  <img src="./assets/logo-ditso.png" alt="Ditsö" width="320"/>
</p>

# Ditsö ERP

**Hemos fusionado Experiencia y Tecnología para crear un ERP de valor que sea un factor clave para el crecimiento de nuestros clientes.**

## Acerca de Ditsö

Inspirado en la palabra *"ditsö"*, que significa **semilla** en el lenguaje bribri de Costa Rica, nuestro software de gestión empresarial está diseñado para impulsar el crecimiento y la prosperidad de tu negocio. Optimizamos procesos de producción, gestionamos inventarios con precisión y llevamos a las empresas al siguiente nivel. Desarrollado en Costa Rica 🇨🇷.

En el área de consultoría e ingeniería, este espacio organiza el desarrollo de aplicaciones **Fiori, MDK y CAP** sobre el ecosistema SAP para nuestros clientes.

### Misión
Ofrecer al mercado de empresas locales e internacionales un software eficiente y rentable que satisfaga las necesidades de nuestros clientes, impulsando así su crecimiento y éxito empresarial.

### Visión
Posicionarnos como la opción líder de ERP en el mercado internacional, reconocidos por nuestra excelencia en la entrega de soluciones empresariales innovadoras y orientadas al cliente.

### Nuestros valores

| Valor | Descripción |
|---|---|
| **Innovación** | Impulsamos constantemente la innovación en nuestros productos y servicios para satisfacer las cambiantes necesidades del mercado. |
| **Calidad** | Mantenemos los más altos estándares de calidad, desde el desarrollo de software hasta la atención al cliente. |
| **Integridad** | Actuamos con honestidad, transparencia y ética en todas nuestras relaciones comerciales. |
| **Rentabilidad** | Maximizamos el retorno de inversión de nuestros clientes con soluciones rentables. |

🔗 [ditso.cr](https://ditso.cr/)

---

## 🧭 Cómo está organizado este espacio

Cada cliente tiene su propio **team** dentro de la organización, con acceso aislado a sus repositorios. Dentro de cada cliente, los repos se dividen por stack técnico:

- **`front-<cliente>`** — apps Fiori y MDK
- **`back-<cliente>`** — apps CAP, RAP y desarrollos ABAP

## 📦 Convención de nombres de repositorio

```
<cliente>-<módulo-sap>-<tipo>-<proyecto>
```

**Ejemplo:** `qdl-mm-fiori-almacen-armar`

| Segmento | Significado | Ejemplos |
|---|---|---|
| `cliente` | Prefijo del cliente | `qdl` |
| `módulo-sap` | Módulo SAP involucrado | `sd`, `mm`, `pp`, `fi`, `ewm` |
| `tipo` | Tecnología del repo | `fiori`, `mdk`, `cap`, `rap` |
| `proyecto` | Nombre corto del proyecto/app | `almacen-armar`, `hojasproceso` |

Además, cada repo lleva **topics** con la función de negocio (ej. `gestion-almacen`, `hojas-proceso-reproceso`) para facilitar la búsqueda sin depender del nombre técnico.

## 🗂️ Índice de clientes

| Cliente | Team | Repositorios |
|---|---|---|
| QDL | [`QDL`](https://github.com/orgs/DITSOCR/teams/qdl) | [Front](https://github.com/orgs/DITSOCR/teams/qdl-front-repositories/repositories) · [Back](https://github.com/orgs/DITSOCR/teams/qdl-back-repositories/repositories) |

_Este índice se actualiza conforme se incorporan nuevos clientes._

## 🔐 Autenticación en GitHub

GitHub ya no acepta contraseña simple por HTTPS para git. Usa uno de estos métodos:

- **Personal Access Token (PAT):** Settings → Developer settings → Personal access tokens. Úsalo como contraseña al hacer `git push`. Guarda tus credenciales con `git config --global credential.helper store` para no reingresarlas cada vez.
- **SSH (recomendado):** genera una llave una sola vez y usa el remote en formato `git@github.com:DITSOCR/<repo>.git`.

Si la organización tiene SSO activado, autoriza tu token desde tu lista de tokens personales ("Configure SSO").

## 🔄 Ciclo de vida de un repositorio

- **Proyecto nuevo del mismo cliente:** se crea el repo con la convención de nombres y se agrega al subteam correspondiente (`front-<cliente>` o `back-<cliente>`). No se crean teams nuevos.
- **Proyecto que termina:** el repo se **archiva** (Settings → Archive this repository), queda de solo lectura para consulta/auditoría.
- **Acceso a ambos lados (fullstack):** si un dev necesita ver front y back de un proyecto, se le agrega manualmente a ambos subteams del cliente.

## ⚙️ CI/CD

El código fuente vive en GitHub; la ejecución de pipelines corre en **SAP CI/CD Service**, activado vía webhook. La configuración vive en `.pipeline/config.yml` dentro de cada repo, más la configuración correspondiente en la UI de SAP CI/CD Service.

## 🧑‍💻 Stack y herramientas

- **Fiori / SAPUI5** — frontend web
- **MDK** — apps móviles (Business Application Studio)
- **CAP** — backend Node.js/Java sobre BTP
- **RAP / ABAP** — desarrollos backend on-premise o S/4HANA Cloud
- **SAP BTP · Cloud Foundry · cTMS** — infraestructura y transporte

---

_Última actualización: julio 2026_
