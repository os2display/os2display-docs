# Microsoft 365-administratorvejledning: OS2display Graph-kalenderfeed

Denne vejledning beskriver, hvordan du som Microsoft Entra ID- og Exchange Online-administrator klargør Microsoft 365 til brug med OS2displays **MS Graph kalender**-feed.

Vejledningen gennemgår oprettelse af applikationen, tildeling af rettigheder og afgrænsning af adgangen til de lokalepostkasser, der skal kunne vises i OS2display.

## 1. Klargør udvælgelsen af lokaler

Først skal du oprette en gruppe, der definerer, hvilke lokaler OS2display skal have adgang til.

1. Vælg en eksisterende Entra-gruppe, eller opret en ny til formålet. Gruppen kan f.eks. hedde **OS2display Calendar Display**. Hvis der er behov for at opdele lokalerne i flere grupper, er det også muligt.
2. Tilføj de relevante lokalepostkasseobjekter som **direkte medlemmer** af gruppen. Medlemmer af indlejrede grupper medtages ikke.
3. Kontrollér, at lokalerne findes i Microsoft Graphs lokalekatalog, og at deres mailadresser stemmer overens med `mail`-værdierne på de tilsvarende objekter. Alle brugermedlemmer skal have en udfyldt `mail`-værdi. Hvis blot ét brugermedlem mangler en læsbar mailadresse, mislykkes hele lokaleopslaget.
4. Find og notér gruppens **Object ID** i Entra ID. Det er et GUID og må ikke forveksles med gruppens navn eller e-mailadresse.

Den samme gruppe bruges senere til at begrænse applikationens kalenderadgang i Exchange.

## 2. Registrér applikationen

OS2display skal bruge en applikationsregistrering i Microsoft Entra ID til at få adgang til Microsoft Graph.

1. Åbn [Microsoft Entra admin center](https://entra.microsoft.com/), og gå til **Identity → Applications → App registrations → New registration**.
2. Giv applikationen et genkendeligt navn, f.eks. `OS2display calendar feed`. Hvis applikationen kun skal bruges i organisationen, skal du vælge **Accounts in this organizational directory only**. Der skal ikke angives en Redirect URI.
3. Åbn applikationens **Overview**, og notér:
   - **Directory (tenant) ID**
   - **Application (client) ID**
4. Gå til **Certificates & secrets → Client secrets**, og opret et nyt secret. Gem secretets **Value** et sikkert sted med det samme. Det er vigtigt at bruge Value og ikke Secret ID. Værdien kan ikke vises igen, når du har forladt oprettelsessiden.
5. Notér secretets udløbsdato, og sørg for, at der er udpeget en ansvarlig for at forny det inden udløb.

Feedet understøtter i øjeblikket kun godkendelse med client secret. Certifikater og managed identity understøttes ikke.

Du skal ikke aktivere public-client flows eller oprette en brugeradgangskode til applikationen.

**Vigtigt:** Behandl client secret som en adgangskode. Send det aldrig via almindelig e-mail, i supportsager, i kildekode eller i logfiler.

## 3. Tildel Microsoft Graph-rettigheder

Applikationen skal have følgende rettigheder for at kunne finde de relevante lokaler og læse deres oplysninger.

Gå til **API permissions → Add a permission → Microsoft Graph → Application permissions** i applikationsregistreringen, og tilføj:

| Applikationsrettighed | Formål |
| --- | --- |
| `GroupMember.Read.All` | Giver adgang til at læse den konfigurerede gruppes direkte medlemmer. |
| `User.ReadBasic.All` | Giver adgang til at læse grundlæggende brugeroplysninger, herunder `mail` og `displayName`. |
| `Place.Read.All` | Giver adgang til at læse lokalerne i Microsoft Graphs lokalekatalog. |

Vælg derefter **Grant admin consent**, og kontrollér, at administratorsamtykket er gennemført.

Det er vigtigt, at du vælger **Application permissions** og ikke Delegated permissions.

Feedet har ikke behov for `Calendars.ReadWrite` eller andre skriverettigheder.

### Vælg metode til kalenderadgang

Der skal også konfigureres adgang til lokalernes kalendere i Exchange Online. Brug én af følgende to metoder:

**Anbefalet: Exchange Online Application RBAC**

Brug Exchange Application RBAC til at tildele applikationen den afgrænsede rolle `Application Calendars.Read`. På den måde kan kalenderadgangen begrænses til de lokalepostkasser, der er medlemmer af den valgte Entra-gruppe.

Se afsnit 4 for vejledning til opsætningen.

Du må **ikke samtidig tildele den tilsvarende ubegrænsede Microsoft Graph-applikationsrettighed `Calendars.Read` i Entra ID**. Rettighederne er additive, og Entra-rettigheden kan derfor give adgang ud over den afgrænsning, der er konfigureret med RBAC.

**Alternativ: Eksisterende Application Access Policy**

Hvis organisationen allerede anvender Exchange Application Access Policies, kan denne metode bruges i stedet.

I så fald skal du:

- Tilføje Microsoft Graph-applikationsrettigheden `Calendars.Read`.
- Give administratorsamtykke til rettigheden.
- Oprette en Exchange `RestrictAccess`-politik, der begrænser adgangen til de godkendte lokalepostkasser.

Microsoft anbefaler Application RBAC til nye konfigurationer. Se [Microsofts vejledning](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac), og kontrollér altid den faktiske adgang efter opsætningen.

**Vigtigt:** Brug kun én af metoderne. Kombinationen af en ubegrænset Entra-rettighed og en afgrænset Exchange-tildeling kan give utilsigtet adgang til flere postkasser end tilsigtet.

Andre eksisterende Graph-rettigheder eller Exchange-rolletildelinger kan også udvide adgangen. Gennemgå derfor alle effektive tildelinger – ikke kun dem, der er beskrevet i denne vejledning.

## 4. Afgræns postkasseadgangen med Exchange Application RBAC

Exchange Application RBAC bruges til at begrænse applikationens kalenderadgang til de lokalepostkasser, der er medlemmer af den valgte Entra-gruppe.

I denne opsætning bruges den samme gruppe både til at udvælge lokaler i OS2display og til at afgrænse applikationens adgang i Exchange. Dermed skal administratoren kun vedligeholde ét gruppemedlemskab.

Fremgangsmåden består af fire trin:

1. Registrér applikationens service principal i Exchange.
2. Opret et afgrænsningsområde baseret på Entra-gruppen.
3. Tildel applikationen kalenderlæserettigheden inden for afgrænsningsområdet.
4. Kontrollér, at applikationen kun har adgang til de godkendte lokalepostkasser.

### 4.1 Registrér applikationen i Exchange

Exchange skal have en reference til applikationens service principal i Microsoft Entra ID.

Gå til **Enterprise applications → din applikation → Properties** i Entra admin center, og find applikationens **Object ID**.

Du skal bruge to ID'er:

- **Application (client) ID** fra applikationsregistreringen.
- **Object ID** fra Enterprise application (service principal).

De to ID'er er forskellige. Brug følgende kommando til at registrere applikationen i Exchange:

```powershell
$appId = '<application-client-id>'
$servicePrincipalId = '<enterprise-application-object-id>'

New-ServicePrincipal -AppId $appId `
    -ObjectId $servicePrincipalId `
    -DisplayName "OS2Display Calendar Display"
```

### 4.2 Opret et afgrænsningsområde baseret på Entra-gruppen

Exchange bruger gruppens Distinguished Name (DN) til at identificere de lokalepostkasser, der skal omfattes af afgrænsningen.

Find først gruppens Distinguished Name ved hjælp af gruppens Object ID:

```powershell
$groupObjectId = '<m365-group-object-id>'

$dn = (Get-Recipient $groupObjectId).DistinguishedName
```

Kontrollér derefter, hvilke postkasser der bliver omfattet af afgrænsningen:

```powershell
Get-Recipient -RecipientPreviewFilter "MemberOfGroup -eq '$dn'"
```

Kontrollér, at resultatet indeholder de forventede lokalepostkasser og ikke andre postkasser.

Opret derefter afgrænsningsområdet:

```powershell
New-ManagementScope -Name "OS2Display Calendar Resources" `
    -RecipientRestrictionFilter "MemberOfGroup -eq '$dn'"
```

Afgrænsningen omfatter direkte medlemmer af gruppen. Medlemmer af indlejrede grupper medtages ikke.

### 4.3 Tildel kalenderlæserettigheden

Tildel nu applikationen rollen `Application Calendars.Read` inden for det afgrænsningsområde, du netop har oprettet.

```powershell
New-ManagementRoleAssignment `
    -App $appId `
    -Role "Application Calendars.Read" `
    -CustomResourceScope "OS2Display Calendar Resources"
```

Applikationen har nu fået kalenderlæserettighed til de ressourcer, der er omfattet af gruppen.

**Vigtigt:** Tildel ikke samtidig den ubegrænsede Microsoft Graph-applikationsrettighed `Calendars.Read` i Entra ID. Entra-rettigheder og Exchange Application RBAC-tildelinger er additive. En ubegrænset Entra-rettighed kan derfor give adgang til postkasser uden for det definerede afgrænsningsområde.

### 4.4 Kontrollér adgangsbegrænsningen

Brug følgende kommando til at kontrollere, om applikationen har adgang til en lokalepostkasse i gruppen:

```powershell
Test-ServicePrincipalAuthorization `
    -Identity $appId `
    -Resource 'ress1234@kommune.dk'
```

Erstat e-mailadressen med en lokalepostkasse, der er medlem af gruppen.

Kontrollér også en postkasse, som ikke er medlem af gruppen. Den skal ikke være omfattet af afgrænsningen.

For rollen `Application Calendars.Read` skal resultatet være:

- **InScope = True** for en lokalepostkasse i gruppen.
- **InScope = False** for en postkasse uden for gruppen.

Bemærk, at testen kun kontrollerer Exchange Application RBAC-tildelingen. Den medregner ikke eventuelle yderligere rettigheder, der er tildelt direkte i Entra ID.

Kontrollér derfor også applikationens øvrige rettigheder, og foretag et faktisk kalenderopslag via Microsoft Graph. Et godkendt lokale skal kunne læses, mens adgang til en uvedkommende postkasse skal afvises.

Ændringer i Exchange-godkendelsen kan tage mellem 30 minutter og 2 timer om at slå igennem i Microsoft Graph.

### Vedligeholdelse

Når et lokale tilføjes eller fjernes fra OS2display, skal dets medlemskab i Entra-gruppen opdateres.

Da den samme gruppe bruges til både lokaleudvælgelse og Exchange-afgrænsning, følger adgangsbegrænsningen automatisk gruppens medlemskab. Der er ikke behov for at vedligeholde separate Exchange-attributter på lokalepostkasserne.

## 5. Beslut, hvilke kalenderoplysninger der må vises

Inden kalenderne tages i brug, bør organisationen tage stilling til, hvilke oplysninger der må vises på skærmene.

Feedet henter begivenhedernes emner og tidspunkter. For at begrænse visningen af private oplysninger erstatter feedet emnet med `Optaget`, hvis:

- Begivenheden er markeret som `private`.
- Emnet indeholder ordet `Privat` (uanset store og små bogstaver).
- Emnet er tomt.

Dette er en begrænset beskyttelse og ikke en generel garanti for, at følsomme oplysninger ikke vises. Organisationen skal derfor selv vurdere, om emnerne i lokalernes kalendere er egnede til visning på de påtænkte skærme.

### Exchange-lokalepostkassernes behandling af emner

Exchange kan være konfigureret til automatisk at fjerne emner fra møder, når invitationer behandles i lokalepostkassen.

Hvis organisationen ønsker at vise de faktiske mødeemner, skal de eksisterende indstillinger gennemgås, inden de eventuelt ændres.

Følgende indstillinger påvirker eksempelvis behandlingen af **fremtidige invitationer** til det angivne lokale:

```powershell
# Kontrollér de nuværende indstillinger.
Get-CalendarProcessing -Identity 'room@example.com' |
    Format-List DeleteSubject, AddOrganizerToSubject

# Bevar mødeemnet og undlad at tilføje arrangøren til emnet.
Set-CalendarProcessing -Identity 'room@example.com' `
    -DeleteSubject $false -AddOrganizerToSubject $false
```

Feedet viser ikke arrangøren separat.

Vær opmærksom på, at ændringerne ikke nødvendigvis påvirker eksisterende kalenderbegivenheder. Test derfor resultatet med et nyt testmøde, inden løsningen tages i brug.

## 6. Overdrag oplysningerne, og test opsætningen

Når Microsoft 365-konfigurationen er færdig, skal du give OS2display-administratoren følgende fire oplysninger via en godkendt, sikker kanal:

| Felt i OS2displays feedkilde | Oplysning |
| --- | --- |
| Directory (tenant) ID | Tenant-ID fra Entra ID |
| Application (client) ID | Applikations-ID fra applikationsregistreringen |
| Client Secret | Secretets Value |
| M365 Group object ID | Object ID for Entra-gruppen, der bruges til at udvælge lokaler |

OS2display-administratoren skal herefter:

1. Oprette en ny **MS Graph kalender**-feedkilde i OS2display.
2. Indtaste og gemme de fire oplysninger.
3. Vælge de ønskede lokaler på et kalenderslide.
4. Kontrollere, at et kendt testmøde vises korrekt.

Testen skal bekræfte både, at lokaleudvælgelsen fungerer, og at applikationen har adgang til de tilhørende kalendere.

Test som minimum ét godkendt lokale, og kontrollér samtidig, at applikationen ikke kan læse kalenderen for en uvedkommende postkasse.

### Cache og opdateringer

OS2display cacher forskellige oplysninger for at begrænse antallet af forespørgsler til Microsoft Graph:

- Gruppe- og lokaleoplysninger caches i op til én time.
- Kalenderdata caches som standard i fem minutter.
- Adgangstokens caches frem til kort før deres udløb.

Det betyder, at ændringer i gruppemedlemskab og kalenderindhold ikke nødvendigvis kan ses med det samme. Ændringer i Exchange-godkendelsen kan desuden tage længere tid om at slå igennem.

### Fornyelse af client secret

Client secret skal fornyes, inden det udløber.

Følg denne fremgangsmåde:

1. Opret et nyt client secret i Entra ID.
2. Send den nye Value sikkert til OS2display-administratoren.
3. Få opdateret secretet i feedkilden.
4. Kontrollér, at feedet fortsat fungerer.
5. Tilbagekald det gamle secret.

Hvis et secret bliver kompromitteret eller utilsigtet eksponeret, skal det tilbagekaldes hurtigst muligt, og organisationens procedure for sikkerhedshændelser skal følges.

Tabellen nedenfor beskriver typiske fejl og de vigtigste ting, du bør kontrollere.

| Symptom | Kontrollér |
| --- | --- |
| Tokenforespørgslen fejler med `invalid_client` | At Client ID og Tenant ID er korrekte, at du bruger secretets **Value** og ikke Secret ID, og at secretet ikke er udløbet. |
| Ingen lokaler vises, eller lokaleopslaget fejler | Gruppens Object ID, direkte medlemskab, Graph-rettigheder og administratorsamtykke. Kontrollér også, at alle brugermedlemmer har en udfyldt `mail`-værdi, og at lokalerne findes i lokalekataloget. En tom gruppe er tilladt, men giver ingen lokaler. |
| Lokaler vises, men kalenderopslag fejler med HTTP 403 | Kalenderrettigheder, den effektive Exchange-afgrænsning, øvrige adgangspolitikker og udbredelsen af ændringer. Test et konkret kalenderopslag for et godkendt lokale. |
| Møder vises som `Optaget` | Om begivenheden er markeret som `private`, om emnet indeholder `Privat`, og om lokalepostkassens behandlingsindstillinger fjerner emnet. |
| Ændringer vises ikke med det samme | Cachetiderne for tokens, gruppemedlemskab og kalenderdata samt udbredelsen af ændringer i Exchange-godkendelsen. |
| HTTP 429 | Microsoft Graph begrænser antallet af forespørgsler. OS2display-operatøren kan øge feedets cachevarighed for at reducere antallet af forespørgsler. |

Hvis problemet fortsætter, kan OS2display-operatøren undersøge `feed`-logfilerne for den handling, der fejler.

Del aldrig loginoplysninger, adgangstokens, client secrets, rå API-svar eller mødedata i supportsager.

## Microsoft-referencer

- [List group members](https://learn.microsoft.com/en-us/graph/api/group-list-members?view=graph-rest-1.0)
- [List places](https://learn.microsoft.com/en-us/graph/api/place-list?view=graph-rest-1.0)
- [List calendarView](https://learn.microsoft.com/en-us/graph/api/user-list-calendarview?view=graph-rest-1.0)
- [Exchange Online Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
