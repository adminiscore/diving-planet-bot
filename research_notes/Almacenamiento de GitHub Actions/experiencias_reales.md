# Experiencias reales con «Artifact storage quota has been hit» tras borrar artefactos

Notas de investigación (27-nov-2026). Fuentes etiquetadas como **[OFICIAL]** (docs.github.com o el propio texto del error), **[SOPORTE, de segunda mano]** (lo que un usuario dice que le contestó el soporte de GitHub) o **[COMUNIDAD]** / **[BLOG]**. En ninguno de los hilos leídos contestó nadie con la insignia de *Staff* de GitHub: todo lo de los hilos es comunidad salvo que se diga otra cosa. Fechas en formato del hilo.

## 1. ¿Cuánto duró el bloqueo tras borrar los artefactos? (cronologías concretas)

### Takeaway
En casi ningún caso se desbloqueó a las 6-12 h que promete el mensaje: los informes van de más de 12 h a más de una semana, y los casos que acabaron bien lo hicieron poniendo un presupuesto mayor que 0 o, por lo que parece, al empezar el mes siguiente. Nadie cuenta un desbloqueo a las 6-12 h de borrar cuando el mes ya llevaba lo incluido consumido.

### Cited Findings
- El propio mensaje de error dice «Usage is recalculated every 6-12 hours» (texto citado en el hilo; el mensaje lo genera GitHub, pero no promete desbloquear, solo recalcular) [OFICIAL: texto del error] — [Discusión #201847, 14-jul-2026](https://github.com/orgs/community/discussions/201847)
- **#162223 (jun-2025 a abr-2026, COMUNIDAD):** el autor borró todos los artefactos y esperó más de 12 h sin cambio (9-jun-2025); otro usuario borró ejecuciones, puso `retention-days` a 1 y esperó «well over 24 hours» (24-oct-2025); otro, dos días seguidos con el error (25-nov-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223)
- **#162213 (9-jun-2025, COMUNIDAD, antiguo):** cuenta subida de plan; más de 18 h después de subir de plan seguía bloqueada; «It did recalculate and then attempted to build again but it failed for the same reason». Cerrada sin respuesta — [Discusión #162213](https://github.com/orgs/community/discussions/162213)
- **#169789 (ago-2025 a oct-2026, COMUNIDAD), la recopilación más larga:** autor >48 h (cuenta personal sin facturación); 30 h de 48 (24-sep-2025, «6-12 hour message does not reflect reality»); ~30 h (25-nov-2025); >24 h tras borrar la caché (15-dic-2025); ~12 h sin cambio (19-dic-2025); «we had to wait about a week» (19-dic-2025); «72 hours and counting» (15-ene-2026); plan Team, por debajo de 0,7 de 2 GB, ~36 h bloqueado (11-feb-2026); «up to a week» (12-abr-2026); «the usage limit resets in 5 days not 6-12 hours», con captura (27-jul-2026); con facturación activa, tras borrar artefactos y cachés, seguía el error (14-ago-2026) — [Discusión #169789](https://github.com/orgs/community/discussions/169789)
- **#201847 (14-jul-2026, COMUNIDAD):** GitHub Free, 2 repos privados; borró artefactos, todas las cachés y ejecuciones, esperó «several days»; el resumen de facturación seguía en «0.5 GB used / 0.5 GB included» mientras la vista de uso mostraba 0 GB-hr durante varios días; la API REST daba solo 151.471.019 bytes (~144,5 MiB) en 5 artefactos. El 12-oct-2026 otra cuenta Free con un solo repo contó lo mismo. Sin resolver — [Discusión #201847](https://github.com/orgs/community/discussions/201847)
- **#202506 (21-jul-2026, COMUNIDAD):** cuenta personal, no está en ninguna organización; borró los artefactos de todos los repos, esperó ~1 semana y volvió a fallar; un día después borró varias GB de cachés y siguió fallando. La API daba `total_count: 0` artefactos. Sin resolver — [Discusión #202506](https://github.com/orgs/community/discussions/202506)
- **#208520 (22-sep-2026, COMUNIDAD):** organización con repos privados, 0,5 GB incluidos; tras borrar artefactos y bajar la retención, incluso una subida de prueba de 1 KB falló; el autor dice que el ciclo se reinicia «en unos 9 días» (es decir, el 1-oct). Sin resolver — [Discusión #208520](https://github.com/orgs/community/discussions/208520)
- **#210164 (13-oct-2026, COMUNIDAD):** cuenta personal; dejó ~132 MB en 3 repos, sin cachés ni paquetes; más de 12 h después la facturación seguía en «0.5 GB used / 0.5 GB included». Sin resolver — [Discusión #210164](https://github.com/orgs/community/discussions/210164)
- **#210936 (22-oct-2026, COMUNIDAD):** repo privado, APK de Android como artefacto; 3-4 días tras borrar sin cambio, y el 24-oct «more than a week». Un comentarista acabó diciendo que se desbloquearía el 2026-11-01; el autor no confirmó nada después — [Discusión #210936](https://github.com/orgs/community/discussions/210936)

### Inferences
- Encaje con el mes natural: «resets in 5 days» escrito el 27-jul = 1-ago; «unos 9 días» el 22-sep = 1-oct; la predicción de #210936 = 1-nov; y el «about a week» de quien estaba bloqueado el 24-25-nov-2025 cae hacia el 1-dic. Esto apunta a que el bloqueo dura hasta el día 1 del mes siguiente, no 6-12 h. Pero es una deducción a partir de fechas: nadie escribió «se desbloqueó el día 1».
- Hay muchas más cronologías de «sigue bloqueado» que de «se arregló». La mayoría de los hilos quedan «Unanswered» y sin seguimiento del autor.

### Gaps
- No encontré ningún informe explícito del tipo «se desbloqueó el día 1 a tal hora (UTC)», ni cuánto tarda el contador en reflejar el reinicio del mes (si también hay 6-12 h de retraso tras el día 1).
- No encontré hilos en Stack Overflow con este error: la búsqueda solo devolvió GitHub Community y blogs.

## 2. ¿Explica GitHub (personal o documentación) el mecanismo?

### Takeaway
En los hilos no hay ni una respuesta del personal de GitHub. El mecanismo sí está en la documentación oficial: el almacenamiento se acumula por horas (GB-hora) durante el mes, y borrar artefactos no resta lo ya acumulado. Dos usuarios cuentan que el soporte les dijo lo mismo: hay que esperar al ciclo siguiente o poner presupuesto.

### Cited Findings
- [OFICIAL] «Storage charges accrue every hour based on your actual usage throughout the month.» «Your bill reflects the total storage used throughout the month, measured in GB-Hours.» «Your monthly bill converts GB-Hours to GB-Months by dividing by the hours in the month.» — [Docs: How use of GitHub Actions is measured](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [OFICIAL] «Deleting artifacts reduces your current storage and prevents future charges, but does not remove charges already recorded for the time the storage existed.» y «Deleting artifacts frees up space for current storage, but does not reduce your accrued storage usage» — [Docs: How use of GitHub Actions is measured](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [OFICIAL] Almacenamiento incluido: Free 500 MB, Pro 1 GB, Team 2 GB. «The artifact storage amounts shown are shared with GitHub Packages.» «Cache storage is not shared with artifacts or GitHub Packages» (10 GB de caché por repo, aparte). «For private repositories, usage is measured against two parts of your plan.» Sin método de pago, «usage is blocked once you consume the included» uso — [Docs: How use of GitHub Actions is measured](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [OFICIAL] «At the start of each billing cycle, your accrued storage total resets to zero.» «If your account does not have a valid payment method on file, usage is blocked once you use up your quota.» «GitHub Packages usage is free for public packages.» — [Docs: How use of GitHub Packages is measured](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- [SOPORTE, de segunda mano, oct-2025] Un usuario abrió una incidencia y el soporte solo le explicó la cuota: «it is billed based on hourly usage of artifacts throughout the month». Opciones que le dieron: esperar a fin de mes, añadir presupuesto de almacenamiento o hacer público el repo. Le dijeron también que ni la caché ni un recálculo en el servidor eran la causa (31-oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223)
- [SOPORTE, de segunda mano, oct-2025] Otro usuario reenvió una respuesta del soporte: los límites se reinician en el ciclo de facturación siguiente, no a las 6-12 h (29-oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223)
- [COMUNIDAD] Explicaciones de la comunidad que coinciden con la documentación: «Actions storage is metered over the billing cycle as GB-hours» y el sistema «recalculates the accrued sum; it doesn't refund it… not a display bug» (13-oct-2026) — [Discusión #210164](https://github.com/orgs/community/discussions/210164). En #210936 un comentarista corrigió lo que había dicho: la cuota va por GB-hora acumuladas, borrar no las baja y las subidas vuelven el día 1 del mes siguiente (25-oct-2026) — [Discusión #210936](https://github.com/orgs/community/discussions/210936). Otro cita el texto de la documentación «does not reduce your accrued storage usage for the current billing cycle» (30-abr-2026) — [Discusión #162223](https://github.com/orgs/community/discussions/162223)
- [COMUNIDAD, contradice lo anterior] Otros lo achacan a un contador atascado o a un recálculo con retraso: «stale current Actions artifact storage counter» y «only GitHub can repair the account-level state» (jul-2026) — [Discusión #201847](https://github.com/orgs/community/discussions/201847); «storage usage can take several hours to update after deletion» (15-oct-2026) — [Discusión #210164](https://github.com/orgs/community/discussions/210164); «Support can force a recalculation» (3-ago-2026, sin pruebas) — [Discusión #202506](https://github.com/orgs/community/discussions/202506)
- [COMUNIDAD, antiguo, jun-2025] «GitHub's storage limits are separate from plan tiers and reset every 6-12 hours» — [Discusión #162213](https://github.com/orgs/community/discussions/162213). Lo contradicen la documentación oficial y las experiencias posteriores.

### Inferences
- La lectura que mejor encaja con todo: los 500 MB incluidos son 0,5 GB-mes, es decir, 0,5 × horas del mes en GB-hora (360 GB-h en un mes de 30 días, 372 en uno de 31). Cuando la suma del mes llega a ese tope, una cuenta sin presupuesto queda bloqueada hasta el reinicio. El «0.5 GB used / 0.5 GB included» sería lo acumulado del mes, no lo guardado ahora. Eso explica que la API diga 144 MiB y la facturación siga llena (#201847), y que la vista de uso marque 0 GB-hr nuevas tras borrar. El «recalculated every 6-12 hours» solo refresca el contador: no devuelve lo ya gastado.
- La documentación oficial describe la acumulación para la factura. No dice con esas palabras que el bloqueo de subida se decida con lo acumulado y no con lo guardado. Eso se deduce de que poner presupuesto desbloquea al momento (ver la pregunta 3) y de lo que cuentan del soporte.

### Gaps
- No hay ninguna cita de alguien de GitHub con insignia de *Staff* en los hilos. En #169789 solo intervino un «Maintainer» (22-oct-2026) para pedir que se marcara una respuesta.
- No está claro en la documentación si «billing cycle» es el mes natural o la fecha de facturación de la cuenta. La página de Packages usa las dos expresiones sin aclararlo. Las fechas de los hilos apuntan al día 1 del mes natural.

## 3. ¿Qué desbloqueó a la gente?

### Takeaway
Lo único que se cuenta como desbloqueo inmediato es poner un presupuesto de Actions mayor que 0 (0,50-1 $), lo que exige método de pago; hay tres casos. Si no, toca esperar al ciclo siguiente. Borrar cachés no sirve, porque son otra bolsa. Subir de plan no lo arregló al momento en el único caso contado. El soporte explicó la cuota pero no reinició nada. Bajar la retención solo sirve para que no vuelva a pasar.

### Cited Findings
- **Presupuesto > 0 (funcionó, COMUNIDAD):** «I added some $ to my Actions budget and it immediately resolved the issue» (plan Team, 11-feb-2026); otro con 1 $ en Settings → Billing and Licensing → Budgets and alerts → Actions (31-mar-2026) — [Discusión #169789](https://github.com/orgs/community/discussions/169789). Con un presupuesto de unos 0,50 $, «resolved immediately» (29-oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223)
- **Presupuesto (recomendado, sin confirmación del autor, COMUNIDAD):** añadir método de pago y un presupuesto de Actions distinto de cero (13-oct-2026) — [Discusión #210164](https://github.com/orgs/community/discussions/210164); un presupuesto de 0 $ con «Stop usage» bloquea, y con método de pago y un presupuesto pequeño «will immediately lift the upload block», sin esperar al ciclo (23-sep-2026) — [Discusión #208520](https://github.com/orgs/community/discussions/208520)
- **[OFICIAL] Presupuestos:** en cuentas personales, al crear un presupuesto aparece la opción de parar el uso al llegar al límite; si no se marca, «you will be notified by email if you exceed your budget, but usage will not be stopped». La misma página dice también que la opción «is not available for user-level budgets, which always enforce a hard stop»; parece referirse a presupuestos por usuario dentro de una empresa, pero la página no lo aclara — [Docs: Set up budgets](https://docs.github.com/en/billing/how-tos/set-up-budgets)
- **Esperar al ciclo siguiente:** es lo que dijo el soporte, de segunda mano (oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223); el «resets in 5 days» (27-jul-2026) y el «about a week» (dic-2025) — [Discusión #169789](https://github.com/orgs/community/discussions/169789)
- **Hacer público el repo:** opción que dio el soporte, de segunda mano (31-oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223); la documentación oficial solo mide el uso «for private repositories» — [Docs Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- **Subir a Pro (no lo arregló al momento):** «Upgrading to GitHub Pro won't instantly clear artifact storage» (COMUNIDAD); el autor recalculó y volvió a fallar, y el hilo se cerró sin respuesta (jun-2025, antiguo) — [Discusión #162213](https://github.com/orgs/community/discussions/162213)
- **Soporte:** a uno solo le explicaron la cuota, sin reinicio (oct-2025) — [Discusión #162223](https://github.com/orgs/community/discussions/162223). Un usuario Free dice que las cuentas Free ya no parecen poder abrir incidencias (15-jul-2026) — [Discusión #201847](https://github.com/orgs/community/discussions/201847)
- **Borrar cachés (no funciona):** la documentación dice que la caché es otra bolsa [OFICIAL] — [Docs Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions). Hubo quien borró varias GB de cachés y siguió bloqueado (jul-2026) — [Discusión #202506](https://github.com/orgs/community/discussions/202506); con artefactos y cachés borrados, seguía el error (ago-2026) — [Discusión #169789](https://github.com/orgs/community/discussions/169789)
- **Borrar paquetes:** recomendado porque Packages comparte bolsa (oct-2026, COMUNIDAD) — [Discusión #210936](https://github.com/orgs/community/discussions/210936). [OFICIAL] El almacenamiento del Container registry (ghcr.io) «is currently free» — [Docs Packages](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- **Bajar `retention-days` / subir a Releases / subir solo si falla:** se recomiendan para prevenir (#210164, #210936, #202506). [BLOG] Un caso Free con 26 vídeos MP4 que sumaban 438 MB y retención de 14 días: la arregló bajándola a 2 días y borrando, «freed the 438MB immediately», con un pico esperado de unos 80 MB. No dice cuánto duró el bloqueo ni si los repos eran privados (dev.to, jul-2026) — [MORINAGA en dev.to](https://dev.to/morinaga/four-github-actions-artifact-storage-moves-after-hitting-the-500mb-free-quota-bah)

### Inferences
- Con lo que hay, en una cuenta personal Free con repos privados que ya llegó al tope del mes, las salidas reales son dos: (a) método de pago y un presupuesto de Actions de unos pocos dólares, con desbloqueo inmediato según tres testimonios, pagando lo que pase de lo incluido a 0,25 $/GB-mes según la documentación; o (b) dejar de subir artefactos hasta el día 1 del mes siguiente. Hacer público el repo también figura, pero en un repo de negocio no es una opción razonable.
- Que poner presupuesto desbloquee al momento, mientras que borrar no lo hace, cuadra con que el bloqueo se decide por lo acumulado y no por lo guardado.

### Gaps
- No hay ningún testimonio de que Pro o Team desbloqueen el mismo mes: el caso de #162213 no tiene desenlace.
- En la documentación oficial no encontré si hace falta método de pago para poner un presupuesto mayor que 0; lo dice la comunidad (#210164).
- No pude comprobar en la página que «geekyeggo/delete-artifact» arreglara #169789: solo salía en el resumen de una búsqueda.

## 4. Casos de cuentas personales Free con repos privados e imágenes Docker (tar de ~50 MB por push)

### Takeaway
No encontré ningún caso concreto de tarballs de imágenes Docker. Sí hay varios de cuentas personales Free con repos privados y artefactos grandes (APK, paquetes de menos de 100 MB, MP4): siguen el mismo patrón de bloqueo hasta el mes siguiente.

### Cited Findings
- Free, 2 repos privados, `actions/upload-artifact@v4`, bloqueada varios días (jul-2026) — [Discusión #201847](https://github.com/orgs/community/discussions/201847)
- Cuenta personal, paquete comprimido de menos de 100 MB por ejecución, bloqueada más de una semana (jul-2026) — [Discusión #202506](https://github.com/orgs/community/discussions/202506)
- Repo privado con un APK como artefacto en cada build, bloqueado más de una semana (oct-2026) — [Discusión #210936](https://github.com/orgs/community/discussions/210936)
- [BLOG] Un MP4 diario con 14 días de retención: «At roughly one video a day, 14 days of retention is enough on its own to fill the quota» — [MORINAGA en dev.to](https://dev.to/morinaga/four-github-actions-artifact-storage-moves-after-hitting-the-500mb-free-quota-bah)
- [OFICIAL] El Container registry (ghcr.io) es «currently free» — [Docs Packages](https://docs.github.com/en/billing/concepts/product-billing/github-packages)

### Inferences
- Cuenta aproximada, mía y no de las fuentes: un tar de 50 MB (~0,05 GB) guardado una hora suma ~0,05 GB-h, es decir, ~1,2 GB-h al día mientras exista. Con la retención por defecto de 90 días, P subidas al día dejan tras N días unas ~0,6·P·N² GB-h acumuladas. Con el tope de 360 GB-h de un mes de 30 días, el bloqueo llega hacia N ≈ √(600/P): unos 7-8 días con 10 subidas al día y unos 5-6 días con 20. Desde ahí, borrar ya no devuelve nada hasta el día 1.
- Lo mismo con `retention-days: 1`: cada tar suma como mucho ~1,2 GB-h, así que cabrían unas 300 subidas al mes. Subir las imágenes a ghcr.io en lugar de como artefacto las sacaría de la cuota, porque la documentación dice que el Container registry hoy es gratis.

### Gaps
- No encontré ningún informe, en issues de actions/upload-artifact, actions/toolkit, blogs o Stack Overflow, que hable de tarballs `docker save` subidos como artefacto con esta cuota.
- No miré los issues de actions/upload-artifact en GitHub uno a uno: la búsqueda no devolvió ninguno relevante con este error.

## 5. ¿Hay informes de «cuota fantasma» (cuenta almacenamiento ya borrado ese mes)?

### Takeaway
Sí, varios. La documentación oficial lo explica como normal: lo acumulado antes de borrar sigue contando todo el mes. Hay además un caso más raro de una organización que acumulaba GB-hora con artefactos ya caducados; ahí la comunidad habla de un fallo del servidor, sin confirmación de GitHub.

### Cited Findings
- [OFICIAL] Borrar «does not remove charges already recorded for the time the storage existed» — [Docs Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Facturación en «0.5 GB used» con ~144,5 MiB guardados, o con 0 artefactos según la API (jul-2026) — [Discusión #201847](https://github.com/orgs/community/discussions/201847); [Discusión #202506](https://github.com/orgs/community/discussions/202506)
- **#188964 (8-mar-2026, COMUNIDAD):** organización con ~45 GB-hora al día en un repo que llevaba «over 10 months» sin ejecutar Actions; ~2 GB de artefactos ya caducados en la interfaz, con retención de 1 día. Explicaciones de la comunidad sin fuente: «a known backend glitch where GitHub marks artifacts as 'expired' in the UI» pero deja los ficheros, y borrar las ejecuciones lo arreglaría «instantly». Cerrado sin respuesta ni confirmación — [Discusión #188964](https://github.com/orgs/community/discussions/188964)
- [BLOG] Resumen de ese hilo con el nombre de «phantom quota»: «"expired" doesn't always mean "deleted" in the immediate, billable sense». No enlaza ninguna documentación oficial (devActivity, 25 de marzo, sin año; por el hilo sería 2026) — [devActivity en dev.to](https://dev.to/devactivity/the-phantom-quota-reclaiming-github-actions-storage-for-peak-software-developer-efficiency-3ekk)

### Inferences
- Hay dos fenómenos distintos que se confunden: (1) lo acumulado antes de borrar sigue contando ese mes, que está documentado y es lo que ve casi todo el mundo; (2) artefactos caducados que siguen sumando GB-hora, que solo cuenta la comunidad y no está confirmado. En el caso (2), borrar las ejecuciones a mano sería lo prudente.

### Gaps
- GitHub no ha confirmado ni desmentido el caso (2) en ninguna fuente que encontré.
