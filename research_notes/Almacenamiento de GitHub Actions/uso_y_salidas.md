# Almacenamiento de GitHub Actions: cómo ver el uso real y salidas cuando la cuota de artefactos está llena

Notas de investigación (27-nov-2026). Fuentes oficiales primero; lo de comunidad va marcado como **[comunidad]**. Las comprobaciones locales se hicieron solo con lecturas (GET) desde el gh autenticado del portátil; no se cambió el token, no se borró nada y no se relanzó nada. No se citan nombres de cuenta ni de repositorio.

## 1. Cómo leer el uso y la cuota de almacenamiento (web, REST, gh, permisos y lo que está retirado)

### Takeaway
La única vía oficial vigente es el informe de uso medido: en la web, `github.com/settings/billing` (pestañas por producto, «View details», vista «Usage/Metered usage» con filtros y agrupación), y por API `GET /users/{username}/settings/billing/usage` (o `/usage/summary`, en vista previa), que solo puede leer **el titular de la cuenta** con un token clásico (no vale uno de grano fino); la cabecera de la API pide el permiso `user`. Los endpoints antiguos `/settings/billing/actions`, `/packages` y `/shared-storage` (los de `estimated_storage_for_month` y `days_left_in_billing_cycle`) están **retirados desde el 26-sep-2025**.

### Cited Findings
- Web, cuenta personal: abrir la página de facturación en https://github.com/settings/billing; tiene una vista con pestañas y un resumen del uso de cada producto, con «View details» para el detalle. La vista «Usage»/«Metered usage» tiene un cuadro de filtros, agrupación (las opciones dependen del filtro) y «Time Frame». La página no menciona expresamente Packages ni el almacenamiento — [GitHub Docs: View product/license use](https://docs.github.com/en/billing/how-tos/products/view-productlicense-use)
- Endpoints de uso para usuarios, documentados hoy: `GET /users/{username}/settings/billing/usage` (parámetros `year`, `month`, `day`; devuelve `usageItems` con `date`, `product`, `sku`, `quantity`, `unitType`, `pricePerUnit`, `grossAmount`, `discountAmount`, `netAmount` y, opcional, `repositoryName`; nota: «This endpoint is only available to users with access to the enhanced billing platform») y `GET /users/{username}/settings/billing/usage/summary` (parámetros `year`, `month`, `day`, `repository` en formato `owner/repo`, `product`, `sku`; devuelve `usageItems` con `grossQuantity`, `discountQuantity`, `netQuantity`, `netAmount`, etc.; «public preview and subject to change»). Además hay endpoints de uso de solicitudes premium y de créditos de IA. La documentación usa la cabecera `X-GitHub-Api-Version: 2026-03-10` — [GitHub Docs: REST API billing usage](https://docs.github.com/en/rest/billing/usage)
- En la cabecera de esa misma página se dice que los endpoints de usuario «are only applicable if the user has purchased their own Copilot plan»; parece que se refiere a los de Copilot, pero la redacción es ambigua — [GitHub Docs: REST API billing usage](https://docs.github.com/en/rest/billing/usage)
- Token: «The billing usage endpoints do not support fine-grained personal access tokens»: hace falta un token clásico, y los informes de usuario exigen ser el titular de la cuenta. El tutorial no nombra el permiso clásico concreto — [GitHub Docs: Automate usage reporting](https://docs.github.com/en/billing/tutorials/automate-usage-reporting)
- Retirada de los endpoints antiguos: el changelog del 26-sep-2025, marcado «Retired», anuncia el cierre de `/settings/billing/actions`, `/settings/billing/packages` y `/settings/billing/shared-storage` (para empresas, organizaciones y usuarios), que pasan a «no longer supported», y los sustituye por el endpoint de uso consolidado — [GitHub Changelog 2025-09-26](https://github.blog/changelog/2025-09-26-product-specific-billing-apis-are-closing-down); también [Changelog 2025-09-25](https://github.blog/changelog/2025-09-25-product-specific-billing-apis-are-closing-down)
- La página REST «billing» de hoy ya no lista esos endpoints de usuario: solo queda el de Advanced Security de organizaciones — [GitHub Docs: REST billing](https://docs.github.com/en/rest/billing/billing)
- Precedente: en febrero de 2025 ya se cerraron los endpoints «Get workflow usage» y «Get workflow run usage» de Actions al pasar a la plataforma nueva — [GitHub Changelog 2025-02-02](https://github.blog/changelog/2025-02-02-actions-get-workflow-usage-and-get-workflow-run-usage-endpoints-closing-down)
- **Comprobación local (solo lectura, 27-nov-2026)**:
  - `gh auth status`: permisos del token = `gist`, `read:org`, `repo`, `workflow` (no tiene `user` ni `read:packages`). El usuario autenticado **no es** el dueño del repo privado del proyecto: el dueño es otra cuenta personal (tipo `User`), y el usuario autenticado es colaborador.
  - `gh api user --jq .plan` → vacío (el campo `plan` no viene con estos permisos).
  - `GET users/{yo}/settings/billing/actions`, `/packages`, `/shared-storage`, `/usage`, `/usage/summary` y `/premium_request/usage` → todos **HTTP 404**, con las cabeceras `X-Accepted-OAuth-Scopes: user` y `X-OAuth-Scopes: gist, read:org, repo, workflow`; ninguna trae `Deprecation`, `Sunset` ni `Warning`, y el `documentation_url` de los antiguos aún apunta a anclas como `#get-shared-storage-billing-for-a-user`. Contra la cuenta dueña dan también 404 (no es mi cuenta).
  - En Windows con Git Bash, `gh api /user` falla porque MSYS reescribe la ruta (`"C:/Program Files/Git/user"`): hay que quitar la barra inicial (`gh api user`) o exportar `MSYS_NO_PATHCONV=1`.

### Inferences
- El 404 con `X-Accepted-OAuth-Scopes: user` quiere decir que a este token le falta el permiso `user` (GitHub contesta 404 en vez de 403 cuando falta un permiso). Para los endpoints retirados no se puede distinguir entre «falta permiso» y «ya no existe»; según la documentación están retirados y no hay que contar con `estimated_storage_for_month` ni con `days_left_in_billing_cycle`.
- La lectura la tiene que hacer **el titular de la cuenta dueña del repo** (el uso compartido de almacenamiento es de la cuenta dueña), no un colaborador. Comandos para el titular, sin probar aquí porque no se podía refrescar el token:
  - `gh auth refresh -h github.com -s user` (pide `user`, el permiso que anuncia la cabecera; ojo: `user` también da escritura sobre el perfil. No se probó si `read:user` basta, y la cabecera solo acepta `user`).
  - `gh api "users/<dueño>/settings/billing/usage?year=2026&month=11" --jq '[.usageItems[] | {product, sku, unitType, quantity, netAmount}] | group_by(.sku) | map({sku: .[0].sku, unit: .[0].unitType, qty: (map(.quantity)|add), net: (map(.netAmount)|add)})'`; se agrupa por SKU para no tener que adivinar los nombres exactos.
  - O `gh api "users/<dueño>/settings/billing/usage/summary?year=2026&month=11&product=actions"` (vista previa).
- La vía más simple y sin tocar tokens: que el titular abra `https://github.com/settings/billing` → Usage y filtre por Actions o por almacenamiento.

### Gaps
- No encontré documentado el nombre exacto del SKU ni de la `unitType` del almacenamiento de artefactos en el informe nuevo (algo como «actions_storage» o «GigabyteHours» está sin verificar); por eso el `jq` agrupa en vez de filtrar.
- Ninguna fuente oficial consultada dice si `read:user` basta; la única prueba es la cabecera `X-Accepted-OAuth-Scopes: user`.
- No confirmé que la cuenta dueña esté en la «enhanced billing platform», condición que la documentación pone para `/usage` (lo normal es que sí, porque los endpoints antiguos se retiraron para todos los usuarios, pero no lo verifiqué).
- No hay en la documentación una ruta del menú literal («Settings → Billing and licensing → Usage») para cuentas personales: solo la URL `github.com/settings/billing`.

## 2. Nivel de repositorio: `/actions/artifacts` y `/actions/cache/usage`, y si reflejan la cuota

### Takeaway
Los dos endpoints de repo dan una **foto del almacenamiento actual de ese repo**, no la cuota. La cuota de artefactos se mide en GB-hora acumuladas durante el mes en todos los repos de la cuenta dueña (y se comparte con Packages), y la caché va en un cupo aparte. Sirven para inventariar y borrar, no para saber si la próxima subida va a fallar.

### Cited Findings
- `GET /repos/{owner}/{repo}/actions/artifacts` devuelve `size_in_bytes`, `expired`, `created_at`, `expires_at` y `workflow_run` (`id`, `head_branch`, `head_sha`…). Basta acceso de lectura al repo; en repos privados, el token clásico necesita `repo`. `DELETE /repos/{owner}/{repo}/actions/artifacts/{artifact_id}` → 204 (permiso `repo`). No hay endpoint de uso ni de política de retención — [GitHub Docs: REST artifacts](https://docs.github.com/en/rest/actions/artifacts)
- «Cache storage is not shared with artifacts or GitHub Packages»; el cupo de caché es de 10 GB por repo y solo se cobra si se sube el límite por encima de eso — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- El almacenamiento de artefactos se comparte con GitHub Packages, y los logs y los resúmenes largos de los trabajos no cuentan — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- **Comprobación local (solo lectura)**:
  - Repo privado del proyecto: 7 artefactos, ninguno caducado, de ~50 MB cada uno, **355,4 MB** en total; `expires_at` = creación + 90 días (caducan entre el 13 y el 21 de febrero de 2027). `cache/usage`: `active_caches_size_in_bytes: 0`, `active_caches_count: 0`.
  - El otro repo visible de la misma cuenta es público y tiene 0 artefactos y 0 de caché. Listar los paquetes de la cuenta dueña da 403: «You need at least read:packages scope».
  - Registro del último fallo del flujo de imagen: `##[error]Failed to CreateArtifact: Artifact storage quota has been hit. Unable to upload any new artifacts. Usage is recalculated every 6-12 hours.` (el enlace del mensaje apunta a la URL antigua `.../about-billing-for-github-actions#calculating-minute-and-storage-spending`). El paso usa `actions/upload-artifact@v4` con `retention-days: 14`.

### Inferences
- Un colaborador solo ve los repos que tiene compartidos: si la cuenta dueña tiene más repos privados con artefactos, o paquetes privados que no sean de contenedor, gastan del mismo cupo y no aparecen en esta suma. Solo el informe de facturación del titular da el total de la cuenta.

### Gaps
- No hay endpoint de repo ni de usuario que dé el «almacenamiento de artefactos de la cuenta» como foto; las organizaciones tienen endpoints de caché a su nivel, pero no se encontró equivalente para artefactos de usuario.

## 3. ¿Puede fallar la subida con 355 MB guardados de un cupo de 500 MB? ¿Por qué?

### Takeaway
Sí. El cupo no compara lo guardado ahora con 500 MB: compara las **GB-hora acumuladas en el mes** (500 MB = 0,5 GB-mes ≈ 360–372 GB-h) con lo incluido. Los datos de este proyecto lo confirman: se subieron imágenes con **2,3 GB guardados** (el 18 y el 23 de noviembre) sin error, y empezó a fallar el 26-nov, cuando lo acumulado pasó de ~372 GB-h. Hoy van ~520 GB-h aunque solo queden 355 MB guardados, así que el bloqueo sigue hasta que empiece el ciclo nuevo (1-dic 00:00 UTC) o se ponga presupuesto.

### Cited Findings
- El almacenamiento se acumula cada hora en GB-hora, y la factura mensual lo pasa a GB-mes dividiendo por las horas del mes — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- «GitHub calculates your storage usage for each month based on hourly usage per GB during that month»; ejemplo: 6.768 GB-h / 744 h ≈ 9,097 GB-mes — [GitHub Docs: Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- «GitHub updates your artifact storage usage within 6 to 12 hours». Borrar artefactos reduce el almacenamiento actual y evita cargos futuros; lo ya acumulado en el ciclo se queda — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Sin método de pago, el uso se bloquea al agotar lo incluido — [GitHub Docs: Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages); [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- El periodo de uso medido empieza «00:00:00 UTC on the first day of each month», y lo incluido «resets to the full amount at the start of each billing cycle» (lo dice expresamente para los minutos de Actions y el cómputo; para el almacenamiento no lo dice) — [GitHub Docs: Billing cycles](https://docs.github.com/en/billing/concepts/billing-cycles)
- **[comunidad]** Un usuario de plan Team, con menos de 0,7 de 2 GB, seguía bloqueado tras ~36 h; concluyó que la causa era «the accumulated artifact amount held over time» (el uso del mes, no el guardado), y subir unos dólares el presupuesto de Actions «immediately resolved the issue». Otros cuentan lo mismo con un presupuesto de 1 $, y hay reportes de esperas de 30 h a una semana; ninguna respuesta del hilo es de personal de GitHub — [GitHub Community #169789](https://github.com/orgs/community/discussions/169789)
- **Comprobación local (solo lectura, reconstrucción con `gh run list` y la historia del flujo)**:
  - El flujo de imagen corre en cada push a `main` y sube un `docker save | gzip` de ~50 MiB. Entre el 15 y el 23 de noviembre hubo 44 ejecuciones correctas (9, 3, 11, 19, 1 y 1 por día). Los 44 se guardaron 90 días hasta el 26-nov ~22:30 UTC, cuando se borraron 37 (los no desplegados) y se bajó la retención a 14 días (lo dice el mensaje del commit del flujo). El primer fallo fue el 26-nov a las 14:24 UTC; después, 6 fallos en 6 de 6 intentos.
  - Estimación (50 MiB ≈ 0,0524 GB por imagen):

    | Momento | Guardado | GB-h acumuladas en noviembre |
    |---|---|---|
    | 16-nov 00:00 | 0,47 GB | 9 |
    | 18-nov 23:59 | 2,20 GB (subidas OK) | 83 |
    | 23-nov 22:31 (última subida OK) | 2,31 GB | 350 |
    | 26-nov 14:25 (primer fallo) | 2,31 GB | 497 |
    | 27-nov 09:30 (ahora) | 0,37 GB | 520 |
    | 30-nov fin de mes (con los 7) | 0,37 GB | 552 |

  - Lo incluido en Free es 0,5 GB-mes = 360 GB-h (noviembre tiene 720 h) o 372 GB-h (divisor de 744 h de la documentación).

### Inferences
- El patrón cuadra con un control sobre lo **acumulado del mes** con 6–12 h de retraso: subidas aceptadas con 2,3 GB guardados (muy por encima de 500 MB) mientras lo acumulado iba por debajo de ~360 GB-h, y rechazos desde que pasó de ese umbral (la última subida OK fue con ~350 GB-h, y la siguiente, ya con ~497). Un control por foto habría fallado ya el 15-16 de noviembre.
- Otras explicaciones posibles, que se suman o se descartan:
  - (i) Otros repos privados o paquetes de la cuenta dueña que no se ven desde aquí: suman, pero no hacen falta para explicarlo.
  - (ii) El retraso de 6–12 h en recalcular: explica que borrar no desbloquee al momento, pero no el bloqueo con 355 MB.
  - (iii) La caché: descartada, el repo tiene 0 y además va en otro cupo.
- Consecuencia práctica: borrar los 37 no desbloquea noviembre, porque lo acumulado ya pasa de lo incluido. Lo previsible es que vuelva a subir en algún momento del 1-dic (horas después de las 00:00 UTC por el recálculo; en la comunidad hay esperas más largas).

### Gaps
- No hay frase oficial que diga literalmente «el bloqueo de artefactos se decide con las GB-hora acumuladas del mes»: es una deducción de la medición en GB-hora, del bloqueo «al agotar lo incluido», de los relatos de la comunidad y de los datos de este repo.
- La hora exacta en que se borraron los 37 artefactos es una aproximación (la del commit, 26-nov 22:31 UTC); las cifras de GB-h pueden variar unas decenas.
- Sin el informe del titular no se puede confirmar la cifra real de GB-h que lleva GitHub.

## 4. Salidas: coste y efectos de cada una

### Takeaway
Lo más barato y con menos cambios: **(e)** retención de 1–3 días, más borrar o no guardar más de 1–2 imágenes largas (la vuelta atrás puede vivir en el propio servidor), y, si se quiere margen, **(b)** método de pago con un presupuesto pequeño (0,25 $/GB-mes; este mes el exceso habría costado céntimos). **(d)** GHCR privado hoy no gasta del cupo, pero obliga a poner un token de lectura de paquetes en el servidor. **(f)** build fuera + `docker save | gzip | ssh … docker load` quita GitHub de en medio, pero se pierde la imagen hecha por la CI o hay que dar a la CI una clave SSH. **(c)** Pro cuesta más que el exceso y no desbloquea al momento.

### Cited Findings
- (a) Esperar: el periodo medido empieza el día 1 a las 00:00 UTC — [GitHub Docs: Billing cycles](https://docs.github.com/en/billing/concepts/billing-cycles). El uso se recalcula en 6–12 h — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions). **[comunidad]** Esperas de 30 h a una semana, y no hay forma manual de forzarlo — [GitHub Community #169789](https://github.com/orgs/community/discussions/169789)
- (b) Método de pago y presupuesto: almacenamiento compartido (artefactos y Packages) a **0,25 $/GB-mes**, caché a 0,07 $/GB-mes; con método de pago, el gasto lo limitan los presupuestos — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions). Los presupuestos se ajustan por tipo (producto o SKU) y alcance (cuenta o repos), y pueden bloquear el uso al llegar al límite, pero «you may exceed your budget in the first billing cycle after you create your budget» — [GitHub Docs: Budgets and alerts](https://docs.github.com/en/billing/concepts/budgets-and-alerts). **[comunidad]** Subir el presupuesto de Actions a 1 $ desbloqueó al instante — [GitHub Community #169789](https://github.com/orgs/community/discussions/169789)
- (c) GitHub Pro: la página de Actions da **1 GB** de artefactos para Pro (Free 500 MB, Team 2 GB) — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions); en cambio, las de Packages y planes dan **2 GB** de Packages para Pro (y 10 GB de transferencia) — [GitHub Docs: Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages); [GitHub Docs: GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). Las dos cifras chocan. La página de planes ya da el cómputo de Actions en dólares (Free «$12 USD of included compute usage per month», Pro 18 $), no en minutos — [GitHub Docs: GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). github.com/pricing no muestra Pro — [GitHub Pricing](https://github.com/pricing). **[comunidad]** Pasar a Pro no limpia el bloqueo al instante — [GitHub Community #169789](https://github.com/orgs/community/discussions/169789)
- (d) GHCR: «Container image storage and bandwidth for the Container registry is currently free», con aviso de al menos un mes antes de cualquier cambio; Packages es gratis para paquetes públicos; la transferencia desde un flujo que entra con `GITHUB_TOKEN` no cuenta para el repo — [GitHub Docs: Packages billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- (e) Retención y borrado: la retención por defecto es de 90 días; en repos públicos se puede poner entre 1 y 90 días, y en privados entre 1 y 400. Una retención nueva «only applies to new … artifacts» y «does not retroactively apply to existing objects»; también se puede fijar por artefacto en el flujo — [GitHub Docs: Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository). Borrar: `DELETE /repos/{owner}/{repo}/actions/artifacts/{id}` — [GitHub Docs: REST artifacts](https://docs.github.com/en/rest/actions/artifacts). Borrar evita cargos futuros, no los ya acumulados — [GitHub Docs: Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Dato local: los 7 artefactos que quedan conservan su caducidad de 90 días (febrero de 2027) aunque el flujo ya diga `retention-days: 14`, lo que cuadra con la regla de que no es retroactiva.
- (f) Build fuera y SSH: `docker save myimage:latest | gzip > myimage_latest.tar.gz` es el ejemplo oficial — [Docker Docs: docker image save](https://docs.docker.com/reference/cli/docker/image/save/); `docker load` carga «from a tar archive (even if compressed with gzip, bzip2, xz or zstd) from a file or STDIN» — [Docker Docs: docker image load](https://docs.docker.com/reference/cli/docker/image/load/)
- (g) Registro propio o almacenamiento de objetos: no consulté fuentes de precio ni de configuración (ver Gaps).

### Inferences
- **Cuentas para el mes que viene (diciembre, 744 h; incluido 0,5 GB-mes ≈ 372 GB-h; imagen ≈ 0,0524 GB)**:
  - Si se dejan los 7 artefactos de 90 días, gastan ~273 GB-h (~73 % del cupo) y quedan ~99 GB-h: unas **5–6 imágenes nuevas a 14 días** (17,6 GB-h cada una), ~26 a 3 días o ~78 a 1 día. Con el ritmo de noviembre (44 en 9 días) se volvería a bloquear a mediados de diciembre.
  - Si solo se guardan 2 imágenes largas (la que corre y la de vuelta atrás; ~78 GB-h), quedan ~294 GB-h: ~16 imágenes a 14 días, ~78 a 3 días o ~230 a 1 día.
  - Si no se guarda ninguna larga y se usa retención de 1 día: ~295 imágenes al mes.
- (a) Esperar: no cuesta nada, pero no hay subidas hasta el 1-dic (y quizá unas horas más), y sin tocar la retención vuelve a pasar en diciembre. Solo vale combinada con (e).
- (b) Pago y presupuesto: el exceso de noviembre sería ≈ (552 − 372)/744 ≈ 0,24 GB-mes × 0,25 $ ≈ **0,06 $**. Aun guardando 2,3 GB todo un mes: (2,3 − 0,5) × 0,25 ≈ 0,45 $; con 10 GB, ≈ 2,4 $. En dinero es casi nada, y según la comunidad desbloquea en el momento. Lo que cuesta es poner una tarjeta en la cuenta dueña, y que un presupuesto puede pasarse en el primer ciclo. Conviene un presupuesto acotado (p. ej. 1–2 $ para Actions o almacenamiento) con alertas. Ojo con la nota de memoria: la infra personal se quiere gratis; aquí es la cuenta de GitHub del proyecto, y lo decide el titular.
- (c) Pro: con 1 GB-mes (744 GB-h), noviembre (~552 GB-h) habría cabido, pero el precio (históricamente unos 4 $/mes, sin verificar en esta sesión) es mucho mayor que el exceso real de (b), y según la comunidad no desbloquea al instante. Solo tiene sentido si se quiere Pro por otros motivos.
- (d) GHCR privado: hoy no gasta del cupo de 500 MB (es oficial que el almacenamiento del registro de contenedores es gratis por ahora). El flujo podría publicar con `GITHUB_TOKEN` (`permissions: packages: write`), pero el servidor necesitaría un token con `read:packages` para bajar una imagen privada, y eso choca con el principio del flujo actual («no registry credential lives anywhere»). Bajar artefactos de un repo privado también exige un token, así que más que añadir una credencial nueva se cambia de tipo. Una imagen pública no necesita credencial, pero publica el código y el contenido del negocio que lleva dentro: no parece aceptable. Riesgo: GitHub puede empezar a cobrar con un mes de aviso.
- (e) Retención corta (1–3 días) y borrar las viejas: coste cero y es un cambio de una línea, si el script de despliegue baja la imagen poco después de crearse y el servidor se queda con las últimas N imágenes cargadas para volver atrás (`docker image ls`), en vez de depender de artefactos de 90 días. Hay que borrar a mano (o con un paso de limpieza) los 7 de 90 días, porque el cambio de retención no les afecta. Contra: si se despliega una versión con más días que la retención, el artefacto ya no está y hay que volver a ejecutar el flujo.
- (f) Build fuera de GitHub y copia por SSH (`docker save img | gzip | ssh servidor docker load`, unos 50 MB por despliegue): no gasta nada de GitHub.
  - Hecho en el servidor (git pull y docker build), se pierde «la imagen hecha y probada en la CI» y se carga CPU y RAM del servidor de PRE mientras construye.
  - Hecho en el portátil (Windows), depende de esa máquina, de la arquitectura (tiene que ser amd64) y de que sea reproducible.
  - Hecho desde la CI con SSH al servidor, la clave SSH queda como secreto en GitHub y el runner tiene que poder llegar al servidor (red o Tailscale), y eso también va contra el principio de acceso mínimo.
- (g) Registro propio (p. ej. el registro de Docker en el servidor o en la Pi con Tailscale) o almacenamiento de objetos: gratis en hardware propio, pero pide TLS, autenticación, mantenimiento y que la CI pueda llegar a él. Para un único servidor de despliegue parece demasiado comparado con (e) o (f).
- Recomendación que se deduce, para que la decidan: **(e)** ya, con retención de 1–2 días y la vuelta atrás desde las imágenes que el servidor ya tiene cargadas, borrando los 7 de 90 días (o dejando solo el que corre), y **(b)** si el titular acepta poner una tarjeta con presupuesto de 1 $ para salir del bloqueo antes del 1-dic. (d) y (f) solo si se decide cambiar el modelo de despliegue.

### Gaps
- No he podido verificar en una fuente oficial el precio actual de GitHub Pro (la página de precios no lo muestra); lo de «unos 4 $/mes» viene de memoria.
- Para Pro no está resuelto el choque entre 1 GB (Actions) y 2 GB (Packages y planes).
- No encontré documentado si, con método de pago y un presupuesto mayor que 0, el bloqueo de artefactos se levanta al momento o tras el recálculo de 6–12 h; lo de «al instante» es de la comunidad.
- No encontré documentado si existe un presupuesto por defecto de 0 $ en cuentas personales con tarjeta.
- No consulté precios de almacenamiento de objetos (R2, B2, etc.) ni la documentación del registro de Docker, porque no se pedía coste concreto y se priorizó lo de GitHub; queda para otra búsqueda si se elige (g).
- No sé desde qué máquina corre el script de despliegue ni con qué token baja los artefactos: eso decide cuánto cambia la superficie de credenciales en (d) y (f).
