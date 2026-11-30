# Microsoft 365-administratorvejledning: OS2display Graph-kalenderfeed

Denne vejledning er til administratorer af Microsoft Entra ID og Exchange Online, som klargør en
applikation til OS2displays **MS Graph kalender**-feed.

## 1. Klargør udvælgelsen af lokaler

1. Vælg eller opret en Entra-gruppe, der indeholder de lokalepostkasser, som skal være tilgængelige
   i OS2display. Hvis muligt, bør gruppen kun bruges til disse lokaler.
2. Tilføj lokalepostkasseobjekterne som **direkte medlemmer**. Medlemmer af indlejrede grupper
   medtages ikke.
3. Kontrollér, at lokalerne vises i Microsoft Graphs lokalkatalog, og at deres medlemsværdier for
   `mail` stemmer overens med lokalernes e-mailadresser i kataloget. Kontrollér, at hvert brugermedlem har
   en ikke-tom `mail`-værdi: Hvis blot ét brugermedlem mangler en læsbar mailværdi, mislykkes hele
   lokaleopslaget.
4. Notér gruppens **Object ID** (et GUID) fra Entra ID. Det er ikke gruppens navn eller e-mailadresse.

Gruppen må gerne være tom, men så tilbyder OS2display ingen lokaler.

## 2. Registrér applikationen

1. Åbn [Microsoft Entra admin center](https://entra.microsoft.com/), og gå til **Identity →
   Applications → App registrations → New registration**.
2. Giv applikationen et genkendeligt navn, f.eks. `OS2display calendar feed`. Hvis den kun skal
   bruges i organisationen, skal du vælge **Accounts in this organizational directory only**. Dette
   feed kræver ingen redirect URI.
3. Notér **Directory (tenant) ID** og **Application (client) ID** fra siden Overview.
4. Gå til **Certificates & secrets → Client secrets**, og opret en hemmelighed. Gem dens **Value**
   sikkert, når den oprettes. Det er ikke dens **Secret ID**, og værdien kan ikke ses igen senere.
5. Notér udløbsdatoen, og udpeg en ansvarlig for rotation. Feedet understøtter i øjeblikket en
   client secret, ikke godkendelse med certifikat eller managed identity.

Aktivér ikke public-client flows, og opret ikke en brugeradgangskode til dette feed. Beskyt
client secret som en adgangskode; send den aldrig i almindelig e-mail, supportsager, kildekode eller
logs.

## 3. Tildel Microsoft Graph-rettigheder

Gå til **API permissions → Add a permission → Microsoft Graph → Application permissions** i
applikationsregistreringen, og tilføj:

| Applikationsrettighed | Formål |
| --- | --- |
| `GroupMember.Read.All` | Læse den konfigurerede gruppes direkte medlemmer. |
| `User.ReadBasic.All` | Læse brugermedlemmers grundlæggende egenskaber, herunder `mail` og `displayName`. |
| `Place.Read.All` | Læse lokalerne i kataloget. |

Vælg **Grant admin consent**, og kontrollér, at samtykket er givet. Det skal være
**applikationsrettigheder**, ikke delegerede rettigheder. Feedet kræver ikke `Calendars.ReadWrite`
eller andre skriverettigheder.

Brug **én** af følgende Exchange-metoder til kalenderadgang. Tal med Exchange-administratoren, før
du giver en kalenderrettighed, der gælder for hele lejeren:

- **Anbefalet: Exchange Online Application RBAC.** Tildel den afgrænsede Exchange-rolle
  `Application Calendars.Read` som beskrevet nedenfor. Tildel **ikke** samtidig en uafgrænset
  Microsoft Graph-applikationsrettighed `Calendars.Read` i Entra til denne app: Tildelingerne er
  additive, så Entra-rettigheden kan omgå RBAC-afgrænsningen.
- **Eksisterende application access policy:** Hvis organisationen bruger de ældre Exchange
  application access policies, skal du tildele Microsoft Graph-applikationsrettigheden
  `Calendars.Read`, give administratorsamtykke og begrænse adgangen med en Exchange
  `RestrictAccess`-politik, der omfatter de godkendte lokaler. Microsoft anbefaler Application RBAC til
  nye konfigurationer. Følg [Microsofts vejledning](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac),
  og kontrollér den faktiske effektive adgang. Gå ikke ud fra, at en udvælgelsesgruppe fungerer som
  en sikkerhedspolitik.

Andre eksisterende Graph-rettigheder eller Exchange-rolletildelinger kan også udvide adgangen.
Gennemgå alle effektive tildelinger, ikke kun rettighederne ovenfor.

## 4. Afgræns postkasseadgang med Exchange Application RBAC

Følgende er et eksempel, ikke en kommando, der skal køres uden tilpasning. Det kræver Exchange Online
PowerShell-modulet samt passende administratorroller i Exchange og Entra. Se Microsofts
[forudsætninger og vejledning til Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac).

Beslut, hvordan **kun** de godkendte lokalepostkasser skal identificeres. En organisation kan f.eks.
reservere en ubrugt Exchange-tilpasset attribut til formålet. Eksemplet forudsætter, at
`CustomAttribute1` allerede er sat til `OS2displayRoom` på netop de lokalepostkasser. Overskriv ikke
en attribut, som et andet system bruger. En passende administreret administrativ enhed er også et
understøttet afgrænsningsområde.

Gå til **Enterprise applications → your application → Properties**, og find **Object ID** for
enterprise application's service principal. Det er et andet ID end **Object ID** på
applikationsregistreringen. Brug service principalens Object ID og applikationens/clientens ID
herunder:

```powershell
Connect-ExchangeOnline

$appId = '<application-client-id>'
$servicePrincipalId = '<enterprise-application-object-id>'

# Kontrollér det foreslåede afgrænsningsområde, før adgangen tildeles.
Get-Recipient -Filter "CustomAttribute1 -eq 'OS2displayRoom'" |
    Format-Table Name, RecipientTypeDetails, PrimarySmtpAddress

New-ManagementScope -Name "OS2display room calendars" `
    -RecipientRestrictionFilter "CustomAttribute1 -eq 'OS2displayRoom'"
New-ServicePrincipal -AppId $appId -ObjectId $servicePrincipalId `
    -DisplayName "OS2display calendar feed"
New-ManagementRoleAssignment -App $servicePrincipalId `
    -Role "Application Calendars.Read" `
    -CustomResourceScope "OS2display room calendars"
```

Kontrollér, om der allerede findes en Exchange-service-principalreference eller et afgrænsningsområde,
før du opretter dubletter. Vedligehold afgrænsningen, når lokaler tilføjes eller fjernes. Både
udvælgelsesgruppen og Exchange-afgrænsningen skal omfatte hvert lokale, der skal bruges.

Test en godkendt lokalepostkasse og en uvedkommende postkasse:

```powershell
Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource 'room@example.com'
Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource 'outside@example.com'
```

For `Application Calendars.Read` skal `InScope` være `True` for lokalet og `False` for den
uvedkommende postkasse. **Denne cmdlet medregner ikke rettigheder, der er tildelt separat i Entra.**
Gennemgå disse rettigheder, og test faktiske Graph-kalenderopslag med appen: Et godkendt lokale skal
kunne læses, mens adgang til en uvedkommende postkasse skal afvises. Log ikke adgangstokens,
hemmeligheder eller kalenderindhold. Microsoft oplyser, at ændringer i Exchange-godkendelse kan
tage 30 minutter til to timer om at slå igennem, selvom test-cmdletten omgår denne cache.

## 5. Beslut, hvad der må vises på skærme

Feedet læser emner og tidspunkter for begivenheder. Det erstatter emnet med `Optaget` for
begivenheder markeret som `private`, emner der indeholder `Privat` (uanset store/små bogstaver) og
tomme emner. Dette er ikke en generel garanti for databeskyttelse eller privatliv. Vurdér, om
emnerne i lokalkalenderne er passende til de påtænkte skærme.

Exchange-lokalepostkasser kan fjerne emner, når kalenderen behandler invitationer. Hvis organisationen
udtrykkeligt godkender visning af de faktiske emner, skal de eksisterende indstillinger gennemgås,
før de ændres. Følgende påvirker f.eks. behandlingen af **fremtidige** invitationer til det angivne
lokale:

```powershell
Get-CalendarProcessing -Identity 'room@example.com' |
    Format-List DeleteSubject, AddOrganizerToSubject
Set-CalendarProcessing -Identity 'room@example.com' `
    -DeleteSubject $false -AddOrganizerToSubject $false
```

Feedet viser ikke arrangøren separat. Eksisterende begivenheder kan kræve særskilt håndtering.
Kontrollér resultatet med et testmøde i stedet for at antage, at ældre begivenheder ændres.

## 6. Overdrag oplysningerne, og kontrollér opsætningen

Giv OS2display-administratoren følgende fire værdier via en godkendt sikker kanal:

| Felt i OS2displays feedkilde | Værdi |
| --- | --- |
| Directory (tenant) ID | Entra-katalogets tenant-ID |
| Application (client) ID | Applikations-ID'et fra applikationsregistreringen |
| Client Secret | Hemmelighedens **Value** |
| M365 Group object ID | Object ID for gruppen, der bruges til at udvælge lokaler |

OS2display-administratoren opretter en **MS Graph kalender**-feedkilde, gemmer værdierne, vælger de
ønskede lokaler på et kalenderslide og kontrollerer, at et kendt testmøde vises. Både
lokaleudvælgelsen og kalenderadgangen skal fungere. Test mindst ét godkendt lokale, og bekræft, at
adgang til en uvedkommende postkasse afvises som beskrevet ovenfor.

Resultater fra gruppe- og lokaleopslag gemmes i cachen i op til en time, kalenderdata som standard i
fem minutter og tokens indtil kort før udløb. Ændringer i Exchange-godkendelse kan tage længere tid
om at slå igennem.
Aftal eventuel rydning af cache med OS2display-operatøren; se
[vejledningen til feedkonfiguration](./ms-graph-feed.md).

Rotér hemmeligheden, før den udløber: Opret en erstatning, send dens værdi sikkert til
OS2display-administratoren, opdatér feedkilden, kontrollér at den virker, og tilbagekald derefter
den gamle hemmelighed. Hvis en hemmelighed bliver eksponeret, skal den tilbagekaldes hurtigt, og
organisationens procedure for sikkerhedshændelser skal følges.

## Fejlfinding

| Symptom | Kontrollér |
| --- | --- |
| Tokenforespørgsel mislykkes med `invalid_client` | Client ID, hemmelighedens **Value**, udløbsdato og tenant-ID. |
| Ingen lokaler vises, eller lokaleopslaget mislykkes | Gruppens Object ID, direkte medlemskab, gruppe-/bruger-/Places-rettigheder og samtykke. Kontrollér `mail` for hvert brugermedlem og medlemskab i lokalkataloget. En tom gruppe er tilladt, men giver ingen lokaler. |
| Lokaler vises, men kalenderopslag fejler med HTTP 403 | Kalenderrettighed, effektiv Exchange-afgrænsning, andre politikker og udbredelse af ændringer. Kontrollér et faktisk opslag i kalenderen for et lokale. |
| Møder vises som `Optaget` | Kontrollér følsomhedsmarkeringen `private`, emnet og lokalekalenderens behandlingsindstillinger. |
| Ændringer vises ikke med det samme | Kontrollér cachen for OS2displays tokens, gruppemedlemskab og kalenderdata samt udbredelsen af Exchange-godkendelsesændringer. |
| HTTP 429 | Graph begrænser antallet af forespørgsler. OS2display-operatøren kan øge feedets cachevarighed. |

Bed OS2display-operatøren om at kontrollere `feed`-logfilerne for den fejlede handling. Del ikke
loginoplysninger, adgangstokens, rå svar eller mødedata i supportsager.

## Microsoft-referencer

- [List group members](https://learn.microsoft.com/en-us/graph/api/group-list-members?view=graph-rest-1.0)
- [List places](https://learn.microsoft.com/en-us/graph/api/place-list?view=graph-rest-1.0)
- [List calendarView](https://learn.microsoft.com/en-us/graph/api/user-list-calendarview?view=graph-rest-1.0)
- [Exchange Online Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
