# GovPay EC Client 2.0.3

Maintenance release sulla linea 2.x (Spring Boot 4.x / Spring Framework 7.x). Aggiunge `GovPayEcApiClient` per i payload legacy, allinea l'API Ente Creditore al contratto del core (soglie `RIDOTTO` e `SCONTATO`, campi facoltativi nullable), riduce le dipendenze a quelle usate dal client e allinea il parent POM alla 2.0.6 del BOM. La 2.0.2 non e' stata pubblicata su Maven Central: questa release ne include le modifiche. Per i cambiamenti maggiori (migrazione a Spring Boot 4 e Jackson 3) vedere le [note di rilascio della 2.0.0](https://github.com/link-it/govpay-ec-client/releases/tag/2.0.0).

## Novita' della 2.0.3

- **`GovPayEcApiClient`**: estensione del client generato per i payload legacy privi di `tipoRiferimento` nelle voci e nei documenti. Funziona sia con il template predefinito sia con un `RestTemplate` fornito dal chiamante, senza modificare i mapper condivisi; per abilitare la compatibilita' occorre usarlo al posto di `ApiClient` (vedi README).
- **Soglie di pagamento**: aggiunti `RIDOTTO` e `SCONTATO` a `TipoSogliaVincoloPagamento` (oltre a `ENTRO` e `OLTRE`) e reso facoltativo `VincoloPagamento.giorni`, che le due nuove soglie non valorizzano (#7).
- **Campi nullable nello YAML dell'API Ente Creditore**: i campi facoltativi che GovPay invia a null nella notifica e quelli della pendenza restituita dall'ente in verifica (link-it/govpay#889, link-it/govpay#903). Il client Java generato e' invariato; cambia per i client generati in linguaggi con tipi valore, ad esempio C#.
- **Dipendenze ridotte**: `spring-boot-starter-webflux` sostituito da `spring-web` e `jackson-databind`, perche' il client usa `RestTemplate`. Ai progetti che usano la libreria non arrivano piu' Reactor, Netty e gli starter di Spring Boot; tolti anche validation, `swagger-annotations`, lombok e `spring-boot-configuration-processor`.
- **Rimossa la classe `Costanti`**, non usata dalla libreria ne' dai progetti GovPay.
- **Parent POM `govpay-bom` allineato alla 2.0.6** (era 2.0.3): Spring Boot 4.1.3, Spring Framework 7.0.11, Jackson 3.3.0, con le correzioni di sicurezza delle release 2.0.4, 2.0.5 e 2.0.6 del BOM. OWASP Dependency-Check usa il default del BOM, con l'analisi sul solo database NVD.
- **Pipeline**: upload dell'SBOM su Dependency-Track, `sonarqube-scan-action@v8`, pipeline attiva anche sui rami di linea `3.10.x` e `3.11.x`.

## Funzionalita'

Client generato automaticamente da OpenAPI (`openapi-generator-maven-plugin`, libreria `resttemplate`, Jakarta EE, Jackson 3, Spring Boot 4) sulla specifica **GovPay - API Notifica e Verifica v2.1.1**:

- **Verifica pendenze**: `getAvviso`, `verifyPendenza`, `verifyPendenzaMod4`
- **Notifica ricevute**: `notificaRicevuta` (ricevute di pagamento pagoPA)
- **Notifica rendicontazioni**: `notificaRendicontazione` (singola rendicontazione di un flusso pagoPA)

## Stack tecnologico

- Java 21
- Spring Web (`RestTemplate`) e Jackson `jackson-databind`, senza starter di Spring Boot
- Spring Boot 4.1.3, Spring Framework 7.0.11 (versioni gestite dal BOM)
- Jackson 3.3.0 (groupId `tools.jackson`)
- Parent POM `org.gov4j.govpay:govpay-bom:2.0.6`
- OpenAPI Generator 7.28.0 con `useSpringBoot4=true`, `useJackson3=true`, `openApiNullable=false`
- Build con Maven 3.8.1 o successivo (richiesto dal BOM)

## Artefatto Maven

```xml
<dependency>
    <groupId>org.gov4j.govpay</groupId>
    <artifactId>govpay-ec-client</artifactId>
    <version>2.0.3</version>
</dependency>
```

# GovPay EC Client 2.0.2

Maintenance release sulla linea 2.x (Spring Boot 4.x / Spring Framework 7.x). Allinea il parent POM alla nuova release del BOM. Per i cambiamenti maggiori (breaking changes, migrazione a Spring Boot 4 e Jackson 3, fix di sicurezza Netty) vedere le [note di rilascio della 2.0.0](https://github.com/link-it/govpay-ec-client/releases/tag/2.0.0).

## Novita' della 2.0.2

- **Parent POM `govpay-bom` allineato alla 2.0.3** (era 2.0.1). Principale aggiornamento portato dal BOM: **Jackson 3.1.4 → 3.2.1**. Spring Boot 4.1.0, Spring Framework 7.0.8 e OWASP Dependency-Check 12.2.2 restano invariati.

## Funzionalita'

Client generato automaticamente da OpenAPI (`openapi-generator-maven-plugin`, libreria `resttemplate`, Jakarta EE, Jackson 3, Spring Boot 4) sulla specifica **GovPay - API Notifica e Verifica v2.1.1**:

- **Verifica pendenze**: `getAvviso`, `verifyPendenza`, `verifyPendenzaMod4`
- **Notifica ricevute**: `notificaRicevuta` (ricevute di pagamento pagoPA)
- **Notifica rendicontazioni**: `notificaRendicontazione` (singola rendicontazione di un flusso pagoPA)

## Stack tecnologico

- Java 21
- Spring Boot 4.1.0 (WebFlux + Validation)
- Spring Framework 7.0.8
- Jackson 3.2.1 (groupId `tools.jackson`)
- Parent POM `org.gov4j.govpay:govpay-bom:2.0.3`
- Netty 4.2.15.Final (transitivo, nessun override)
- OpenAPI Generator con `useSpringBoot4=true`, `useJackson3=true`, `openApiNullable=false`

## Pipeline CI/CD

- Build, test e code coverage (JaCoCo)
- Analisi qualita' codice su SonarCloud
- Verifica vulnerabilita' dipendenze: OWASP Dependency-Check (NVD + OSS Index) e OSV Scanner (SARIF)
- Analisi compatibilita' licenze
- Generazione **SBOM CycloneDX** (json + xml) tramite `cyclonedx-maven-plugin`
- Gating obbligatorio `build + osv-scan + sbom` prima di ogni step di deploy o release
- Cache OWASP Dependency-Check versionata sulla `owasp.plugin.version` (bump del plugin → cache invalidata) e refresh notturno del DB NVD via workflow schedulato
- Pubblicazione SNAPSHOT su Maven Central su push in `main`
- Release automatica su tag con JAR firmato e archivio `release-reports-{tag}.zip` contenente report OWASP, JaCoCo, OSV, SBOM e licenze

## Artefatto Maven

```xml
<dependency>
    <groupId>org.gov4j.govpay</groupId>
    <artifactId>govpay-ec-client</artifactId>
    <version>2.0.2</version>
</dependency>
```

## Licenza

GNU GPL v3 — Copyright (c) 2014-2026 Link.it srl
