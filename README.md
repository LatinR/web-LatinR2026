## LatinR Website

Made with Quarto and R, by the LatinR organizing team.


- Español: <https://latinr.org/>

- Português: <https://latinr.org/pt/>

- English: <https://latinr.org/en/>


### Instructions to build all languages locally (Instrucciones para generar todos los lenguajes localmente)

Si realizaste un cambio en la web, envia esos cambios con un Pull Request.  Antes de enviarlo, por favor chequea que
la pagina se construye de forma correcta en los 3 lenguages, para ello:

1. Pararte en la rama del PR.
2. En la terminal de tu IDE ejecutar:

* `quarto render --profile es`
* `quarto render --profile pt`
* `quarto render --profile en`
  
3. Abrir en el navegador:

* `docs/index.html`
* `docs/pt/index.html`
* `docs/en/index.html`

En este repo los perfiles están definidos así:

* inglés genera en `docs/en`
* portugués genera en `docs/pt`
* español va a `docs/`

### Cómo actualizar el Comité Organizador y el Comité Científico

La información de ambos comités se carga desde Google Sheets y se procesa con funciones de R. Para actualizarla:

1. **Editar los datos en el Google Sheet correspondiente:**
   - Comité Organizador: sheet usado por `update_info_team()` en `R/functions-team.R`.
   - Comité Científico: sheet usado por `get_info_committe()` en `R/functions-team.R`.
   - Agregar/editar filas con nombre, afiliación institucional y redes (GitHub, LinkedIn, sitio web, etc.). Las columnas vacías se muestran en blanco automáticamente.

2. **Si cambió quién integra los Chairs o Chairs Locales**, actualizar la lista de nombres hardcodeada dentro de `get_info_team()` en `R/functions-team.R`:

   ```r
   category = dplyr::case_when(
     name_complete %in% c("Nombre 1", "Nombre 2", "Nombre 3") ~ "chairs",
     name_complete %in% c("Nombre Local 1", "Nombre Local 2") ~ "chairs_locales",
     TRUE ~ "organizacion"
   )
   ```

   Cualquier persona del sheet de equipo que no esté en esas listas se clasifica automáticamente como `organizacion` (Comité Organizador).

3. **Renderizar `sobre/equipo/index.qmd`** (o el sitio completo con `quarto render --profile es` como se indica arriba). Al renderizar:
   - Se descargan los datos actualizados del sheet de equipo (`update_info_team()` + `get_info_team()`) y se guardan en `sobre/equipo/team.rds` / `prepared_team.rds`.
   - Se descargan los datos del Comité Científico (`get_info_committe()`) y se guardan en `sobre/equipo/comite.rds`.
   - Si los sheets no son públicos, puede ser necesario autenticarse con `googlesheets4::gs4_auth()` en vez de usar `gs4_deauth()`.

4. Revisar que las tablas de Chairs, Chairs Locales, Comité Organizador y Comité Científico se vean correctamente en los 3 idiomas antes de abrir el Pull Request.
