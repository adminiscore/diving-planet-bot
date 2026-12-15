# Reglas oficiales del almacenamiento de GitHub Actions y GitHub Packages (cuenta personal GitHub Free, repositorio privado; consultado el 27-nov-2026)

Nota de método: las páginas de docs.github.com no muestran fecha de actualización; se consultaron el 27-nov-2026 y se toman como las reglas vigentes. Las citas en inglés salen de la herramienta de lectura web, que a veces resume. Si una frase va a decidir algo, conviene cotejarla en la página. Lo que sale de foros (GitHub Community Discussions, DEV Community) va marcado **[NO OFICIAL]**.

## 1. Cuánto almacenamiento incluye GitHub Free, y si artefactos, cachés y Packages comparten la cuota

### Takeaway
GitHub Free incluye 500 MB de almacenamiento, una sola bolsa que comparten los artefactos de Actions y GitHub Packages. Las cachés de Actions no entran en esa bolsa: tienen una asignación aparte de 10 GB por repositorio, sin coste.

### Cited Findings
- Tabla de cuotas incluidas de Actions: GitHub Free: 500 MB de almacenamiento de artefactos, 12 $ de cómputo incluido al mes y 10 GB de caché por repositorio. GitHub Pro: 1 GB, 18 $ y 10 GB. Team: 2 GB. Enterprise Cloud: 50 GB — [GitHub Actions billing (docs.github.com)](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- «The artifact storage amounts shown are **shared** with GitHub Packages.» y «Actions artifacts and GitHub Packages storage share the same pooled allowance.» — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- «Actions cache storage is a separate allowance of 10 GB per repository.» La caché no se comparte con los artefactos ni con Packages — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- La página de Packages da para GitHub Free 500 MB de almacenamiento y 1 GB de transferencia al mes. Dice que «The storage amounts shown are shared with GitHub Actions artifacts» y que el total de Packages más artefactos «cannot exceed the included amount for your plan» — [GitHub Packages billing (docs.github.com)](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- El almacenamiento se mide en gigabytes binarios (GiB) — [fuente raw de la página de facturación de Actions, repositorio github/docs](https://raw.githubusercontent.com/github/docs/main/content/billing/concepts/product-billing/github-actions.md)
- Caché: «By default, the limit is 10 GB per repository.» El dueño o administrador puede subirla hasta 10 TB en repositorios de usuario. GitHub borra «any cache entries that have not been accessed in over 7 days». Al llegar al límite se borra por orden de último acceso, «from oldest to most recent» — [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- Ajustes de caché del repositorio: retención de hasta 90 días en repositorios públicos y 365 en privados (7 por defecto); tamaño de hasta 10.000 GB por repositorio (10 GB por defecto); «When this limit is exceeded, older caches will be evicted to make room for new caches.» — [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)
- Novedad del 20-nov-2025: «Repositories can go beyond the previous 10 GB per-repository cache cap using a pay-as-you-go model.» Además: «All repositories will continue to receive access to 10 GB, which is provided at no additional cost.» y «Enterprise, Organization, and Repository admins can increase these limits.» Según la lectura de la página, pasar de 10 GB exige «a valid Pro, Team, or Enterprise account» — [GitHub Changelog, 2025-11-20](https://github.blog/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/)
- **[NO OFICIAL, y contradice la documentación]** Un artículo de DEV Community dice que los logs y las cachés también cuentan para la cuota de artefactos. La documentación oficial separa la caché, y no encontré ninguna página oficial que diga que cuentan los logs — [DEV Community](https://dev.to/devactivity/the-phantom-quota-reclaiming-github-actions-storage-for-peak-software-developer-efficiency-3ekk)

### Inferences
- En una cuenta Free personal con repositorio privado, el tope que bloquea las subidas de artefactos es la bolsa de 500 MB compartida con Packages. Borrar cachés no libera esa bolsa: la caché va aparte y el desalojo solo actúa dentro de sus 10 GB.
- Según el changelog, una cuenta Free no puede pasar de 10 GB de caché, porque eso exige Pro o superior. Dentro de los 10 GB la caché no se cobra ni bloquea nada: cuando se llena, desaloja las entradas más viejas.

### Gaps
- No encontré ninguna frase oficial que diga si los logs de los runs cuentan para la bolsa de 500 MB. La documentación de facturación solo nombra artefactos y Packages.
- No verifiqué si las imágenes de contenedor de GitHub Container Registry (ghcr.io) en repositorios privados cuentan dentro de esa misma bolsa. La página de Packages habla de «Packages» en general.

## 2. Cómo se calcula el uso: total del momento, muestras por hora, GB-horas o media del mes

### Takeaway
Oficialmente, el almacenamiento se acumula por horas en GB-horas, y la factura del mes las convierte en GB-meses dividiendo por las horas del mes. La cuota incluida (500 MB) se compara con ese acumulado, no con lo que ocupa el almacenamiento en un momento dado. Es, en la práctica, la media del mes.

### Cited Findings
- «Storage charges accrue every hour based on your actual usage throughout the month.» Además: «Your monthly bill converts GB-Hours to GB-Months by dividing by the hours in the month.» Un GB-hora es 1 GB guardado durante una hora. Ejemplo: 3 GB durante 10 días = 720 GB-horas — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Packages: «Charges accrue continuously throughout the month based on your hourly usage» y «GitHub calculates your storage usage for each month based on hourly usage per GB during that month.» Ejemplo: «720 GB-Hours + 6,048 GB-Hours = 6,768 total GB-Hours», dividido entre 744 horas al mes. Además: «At the end of the month», el almacenamiento se redondea al MB más cercano — [GitHub Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- Texto del error: «Failed to CreateArtifact: Artifact storage quota has been hit. Unable to upload any new artifacts. Usage is recalculated every 6-12 hours.» — citado en [Community Discussion #162223 (9-jun-2025)](https://github.com/orgs/community/discussions/162223) y en [#169789 (14-ago-2025)](https://github.com/orgs/community/discussions/169789)
- README de actions/upload-artifact (oficial, de GitHub): «You may also be limited by Artifacts if you have exceeded your shared storage quota.» y «Storage is calculated every 6-12 hours.» — [actions/upload-artifact README](https://github.com/actions/upload-artifact)
- **[NO OFICIAL, de segunda mano]** Un usuario cuenta que soporte de GitHub le explicó que el almacenamiento se factura por el uso por horas a lo largo del mes, así que borrar artefactos no deshace lo acumulado. Sus opciones: esperar a fin de mes, poner presupuesto o hacer público el repositorio (31-oct-2025). Otro usuario explica lo mismo en GB-horas (30-abr-2026) — [Community Discussion #162223](https://github.com/orgs/community/discussions/162223)

### Inferences
- Cuenta aproximada: la cuota de 500 MB-mes equivale a unas 0,5 GiB × 744 h ≈ 372 GB-horas en un mes de 31 días (360 en uno de 30). Por ejemplo, 1 GB guardado ~15,5 días, o 2 GB ~7,75 días, agota la cuota del mes aunque luego se borre. Esto sale de la fórmula oficial y de lo que cuenta soporte; no hay ninguna página oficial que diga que el bloqueo se dispara con el acumulado y no con el tamaño del momento.
- «Recalculated every 6-12 hours» se refiere a cada cuánto se actualiza el contador acumulado, no a que borrar devuelva cuota. Así se entiende que muchos usuarios borren y sigan bloqueados durante días.

### Gaps
- Ninguna documentación oficial explica cómo funciona la comprobación interna de la cuota: si compara el acumulado de GB-horas con 500 MB × horas del mes, si proyecta el uso o si usa el máximo. Lo que se sabe es la fórmula de facturación y las explicaciones de soporte contadas por usuarios.

## 3. Cuándo se recalcula y cuándo se reinicia; ciclo de una cuenta personal; plataforma de facturación nueva

### Takeaway
El uso medido (Actions, Packages) tiene un periodo fijo que empieza a las 00:00:00 UTC del día 1 de cada mes, y lo incluido se reinicia al empezar cada ciclo. En una cuenta personal, el cobro va en su propia fecha de facturación, aunque la medida se hace por mes natural. El contador de la cuota se actualiza cada 6-12 horas según el error y el README; los usuarios cuentan retrasos mucho mayores.

### Cited Findings
- Los productos medidos «have a fixed billing period that starts at 00:00:00 UTC on the first day of each month». El uso se calcula a fin de mes y se cobra en la fecha de facturación, que en cuentas personales es «typically the day you started a paid plan (not necessarily when the account was created)» — [Billing cycles (docs.github.com)](https://docs.github.com/en/billing/concepts/billing-cycles)
- Sobre lo incluido: «This value resets to the full amount at the start of each billing cycle.» — [Billing cycles](https://docs.github.com/en/billing/concepts/billing-cycles). Para el almacenamiento: «The included amount resets at the start of each billing cycle», y el almacenamiento acumulado también vuelve a cero al empezar cada ciclo — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- La página de ciclos solo da una fecha, el 1-dic-2025: desde entonces, las cuentas GitHub Enterprise Cloud autogestionadas, medidas y pagadas con tarjeta pasan a cobrarse el día 1 de cada mes. Es para Enterprise, no para cuentas personales — [Billing cycles](https://docs.github.com/en/billing/concepts/billing-cycles)
- Recálculo: «Usage is recalculated every 6-12 hours» (texto del error) y «Storage is calculated every 6-12 hours» (README) — [actions/upload-artifact](https://github.com/actions/upload-artifact)
- **[NO OFICIAL]** Esperas contadas por usuarios tras borrar: ~30 h (24-sep-2025), más de 24 h, «about a week» (19-dic-2025), 72 h (15-ene-2026), ~36 h en plan Team (11-feb-2026), «resets in 5 days not 6-12 hours» (27-jul-2026). Un usuario dice que no hay «no supported method to force an instant recount» — [Community Discussion #169789](https://github.com/orgs/community/discussions/169789)
- **[NO OFICIAL, de segunda mano]** Según un usuario, soporte le dijo que los límites «reset the next billing cycle» (29-oct-2025) — [Community Discussion #162223](https://github.com/orgs/community/discussions/162223)

### Inferences
- En una cuenta Free personal sin plan de pago no hay fecha de facturación propia. Lo razonable, por la regla del periodo fijo, es que la cuota de almacenamiento se reinicie el día 1 de cada mes a las 00:00 UTC. Hoy es 27-nov-2026, así que el siguiente reinicio sería el 1-dic-2026 a las 00:00 UTC (01:00 en España peninsular).
- La página de ciclos de facturación ya describe el modelo nuevo (presupuestos en lugar de «spending limit», periodo de uso medido el día 1). No encontré ninguna página que compare el sistema antiguo con el nuevo en cuanto al almacenamiento de las cuentas personales.

### Gaps
- No encontré ninguna frase oficial que diga, para una cuenta Free personal sin fecha de facturación de pago, que la cuota se reinicia el día 1. Se deduce de la regla del «fixed billing period» de los productos medidos.
- No encontré ninguna explicación oficial de por qué el recálculo tarda más de 12 horas.

## 4. Qué pasa al borrar artefactos: si se libera al momento, con retraso o en el ciclo siguiente

### Takeaway
Oficialmente, borrar baja el almacenamiento actual y evita cargos futuros, pero no devuelve las GB-horas ya acumuladas del ciclo. Si el bloqueo se debe al acumulado del mes, borrar no desbloquea hasta el siguiente ciclo. Como mucho evita que siga creciendo.

### Cited Findings
- «Deleting artifacts reduces your current storage and prevents future charges», pero «does not remove charges already recorded for the time the storage existed.» El almacenamiento acumulado del ciclo sigue apareciendo en la factura y vuelve a cero al empezar cada ciclo — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Se puede «reclaim used GitHub Actions storage by deleting artifacts before they expire on GitHub». También: «When a workflow run is deleted all artifacts associated with the run are also deleted from storage.» y «Once you delete an artifact, it cannot be restored.» — [Remove workflow artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts)
- **[NO OFICIAL]** Varios usuarios borraron artefactos y cachés, bajaron la retención a 1 día y siguieron bloqueados más de 24 h. Uno lo resume en que borrar «does not immediately free up space» y en que no hay «no manual override» (11-feb-2026) — [#162223](https://github.com/orgs/community/discussions/162223), [#169789](https://github.com/orgs/community/discussions/169789)

### Inferences
- «Reclaim storage» (página de borrar artefactos) y «does not remove charges already recorded» (página de facturación) encajan: se recupera el espacio actual, no la cuota ya gastada del mes.
- Si un repositorio ya consumió más de ~372 GB-horas este mes, borrar hoy no le devuelve la cuota de noviembre. Solo hace que diciembre empiece con menos almacenamiento acumulándose.

### Gaps
- Ninguna página oficial explica en detalle el texto «Usage is recalculated every 6-12 hours» del error. Solo aparece en el propio error y, con otras palabras, en el README de upload-artifact.

## 5. Al 100 %: sin forma de pago, con forma de pago y presupuesto, precio por GB y desbloqueo

### Takeaway
Sin forma de pago válida, el uso se bloquea al agotar la cuota. Con forma de pago, el exceso de la bolsa compartida (artefactos y Packages) cuesta 0,25 $ por GB al mes y lo limitan los presupuestos que tenga la cuenta. Que un presupuesto mayor que 0 desbloquee al momento solo lo dicen usuarios; GitHub no lo confirma.

### Cited Findings
- «If your account does not have a valid payment method on file, usage is blocked once you use up your quota.» Y: «If you have a valid payment method on file, spending may be limited by one or more budgets.» Se pueden recibir avisos por correo al 90 % y al 100 % de lo incluido — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions); el mismo bloqueo en [GitHub Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- El texto reutilizado del comportamiento por defecto (reusables/billing/default-over-quota-behavior) dice lo mismo: sin forma de pago se corta al llegar a la cuota; con forma de pago, los presupuestos pueden limitar el gasto, así que hay que comprobar que estén a la medida del uso — [github/docs, reusable](https://raw.githubusercontent.com/github/docs/main/data/reusables/billing/default-over-quota-behavior.md)
- Precios por encima de lo incluido: bolsa compartida de artefactos y Packages, 0,25 $ por GB al mes; caché de Actions, 0,07 $ por GB al mes — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Caché por encima del límite: «Any usage beyond 10 GB is billed to your account.» Si se pasa el presupuesto, «your cache will become read-only until your billing status is resolved» — [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching). Según el changelog, la caché pasa a «read-only for all repositories making use of higher limits until the next billing cycle» — [Changelog 2025-11-20](https://github.blog/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/)
- **[Solo en el resumen del buscador; no leí la página]** Una página de docs en portugués diría que la caché extra se cobra por el uso máximo de cada hora (por ejemplo, con un pico de 15 GB se cobran los 5 GB sobre los 10 incluidos en esa hora) y que solo se cobra si el límite del repositorio se ha puesto por encima de lo incluido — resultados de búsqueda que apuntan a [docs.github.com/pt](https://docs.github.com/pt/billing/concepts/product-billing/github-actions)
- **[NO OFICIAL]** Varios usuarios cuentan que poner un presupuesto pequeño de Actions (0,50 $ o 1 $) quitó el bloqueo «immediately» (29-oct-2025, 11-feb-2026, 31-mar-2026, 12-abr-2026). Otro, con facturación activa, siguió con el error (14-ago-2026). Otro dice que pagar el exceso sube la cuota pero no acelera el recálculo — [#162223](https://github.com/orgs/community/discussions/162223), [#169789](https://github.com/orgs/community/discussions/169789)

### Inferences
- En el peor caso, el exceso cuesta poco: pasarse en 1 GB-mes de la bolsa compartida son 0,25 $. Un presupuesto de 1 $ cubriría unos 4 GB-mes de exceso.
- El desbloqueo inmediato al poner presupuesto cuadra con el modelo (ya hay con qué cobrar el exceso), pero solo hay testimonios de usuarios, y al menos uno contradictorio.

### Gaps
- No encontré ninguna página oficial que diga cuánto tarda en desbloquearse la subida de artefactos tras añadir forma de pago y presupuesto.
- No verifiqué en la documentación de presupuestos qué presupuesto (SKU de almacenamiento de Actions, Actions en general o Packages) controla el exceso de almacenamiento compartido, ni si la cuenta Free trae por defecto un presupuesto de 0 $ que lo pare.

## 6. Retención de artefactos (retention-days, ajustes del repositorio) y su efecto en la cuota

### Takeaway
La retención no cambia la regla de la cuota. Solo decide cuántas horas sigue cada artefacto acumulando GB-horas. Una retención más corta reduce el acumulado futuro, pero solo vale para artefactos nuevos, no para los que ya existen.

### Cited Findings
- Por defecto, «GitHub stores build logs and artifacts for 90 days, and this retention period can be customized», a nivel de repositorio, organización y empresa. Cada artefacto puede tener la suya con `actions/upload-artifact` — [Remove workflow artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts)
- Rangos: en repositorios públicos, «anywhere between 1 day or 90 days»; en privados, «anywhere between 1 day or 400 days». El cambio «only applies to new checks, workflow runs, commit statuses, artifacts, and log files» y «does not retroactively apply to existing objects». El máximo no puede pasar del límite de la organización o la empresa — [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)
- `retention-days`: «0 means using default retention», «Minimum 1 day», «Maximum 90 days unless changed from the repository settings page», «Optional. Defaults to repository settings.» El README va por la v7 — [actions/upload-artifact](https://github.com/actions/upload-artifact)
- La fecha de borrado de cada artefacto se ve en el campo `expires_at` de la API REST — [Remove workflow artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts)
- **[NO OFICIAL]** Un artículo de DEV Community dice que entre que un artefacto caduca y se borra físicamente puede pasar bastante tiempo — [DEV Community](https://dev.to/devactivity/the-phantom-quota-reclaiming-github-actions-storage-for-peak-software-developer-efficiency-3ekk)

### Inferences
- Cada subida de N MB con retención de D días consume como mucho N × 24 × D MB-horas, si no se borra antes. Con 500 MB-mes, la suma de (tamaño × horas vivas) de todos los artefactos y paquetes del mes no puede pasar de ~372 GB-horas. Bajar `retention-days` a 1 limita cada subida a 24 horas de acumulado.
- Cambiar la retención del repositorio no acorta los artefactos que ya existen. Para cortar su acumulado hay que borrarlos (a mano o por la API).

### Gaps
- No encontré ningún dato oficial sobre cuánto tarda en borrarse físicamente un artefacto caducado, ni sobre si sigue acumulando GB-horas mientras tanto.
