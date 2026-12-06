# Nordvik Fastigheter AB – AWS-infrastruktur

##  Inledning

Nordvik har en 

##  Deployment 

I detta avsnitt dokumenteras installationen i den ordning som CloudFormation-stackarna driftsätts. Varje YAML-fil bygger vidare på resurser från tidigare steg.

 För att deploya är att helt enkelt att köra varje kommando efter tidigare steg har laddats klart med de uppskapade resurser som behövs.

### Steg 1 – `network2.yaml`

**Deployment:** Skapa nätverksinfrastrukturen.

```bash
aws cloudformation deploy --template-file network2.yaml --stack-name nordvik-natverk --parameter-overrides MyIp=$(curl -s https://checkip.amazonaws.com)/32
```

**Innehåll**

- VPC som utgör det privata nätverket i AWS.
- Två publika subnät och två privata subnät i olika Availability Zones.
- Internet Gateway och routning för de publika subnäten.
- Security Groups och Network ACL-regler som styr nätverkstrafiken.

**Förklaring**

 Genom att använda två Availability Zones minskar risken att hela lösningen påverkas om en zon får problem. Publika och privata subnät separerar resurser med olika säkerhetsbehov.

### Steg 2 – `database2.yaml`

**Deployment:** Skapa databas och gemensam fillagring.

```bash
aws cloudformation deploy --template-file database2.yaml --stack-name nordvik-databas
```

**Innehåll**

- En MariaDB-databas i ett privat subnät.
- En databashemlighet i AWS Secrets Manager med genererat lösenord.
- Ett krypterat EFS-filsystem med mount targets i båda privata subnäten.

**Förklaring**

Databasen innehåller webbplatsens information och ska inte kunna nås direkt från internet. Backup av databas är i denna testmiljö 1 dag på grund av free tier i AWS men borde vara 30 i en riktig miljö. Secrets Manager hanterar databasuppgifterna utan att lösenord behöver skrivas in direkt i konfigurationsfiler(Förutom nwordpress konfiguration). EFS ger webbservrarna tillgång till samma delade filer, exempelvis WordPress uppladdningar och tillägg.

### Steg 3 – `iam.yaml`

**Deployment:** Skapa behörigheter för EC2-servrarna.

**Förkrav** En skapad databucket och en skapad backup bucket med en backup folder i. 

```bash
aws cloudformation deploy --template-file iam.yaml --stack-name nordvik-iam --parameter-overrides DataBucket=nordvik-data-03felsam BackupBucket=nordvik-backup-03felsam --capabilities CAPABILITY_NAMED_IAM
```

**Innehåll**

- En IAM-roll för EC2.
- En Instance Profile som kopplar rollen till EC2-instanserna.
- Behörigheter för CloudWatch Agent.
- Behörigheter för att läsa databasuppgifter från Secrets Manager.
- Begränsade behörigheter för att läsa och skriva säkerhetskopior i S3.

**Förklaring**

Servrarna behöver kunna kommunicera med andra AWS-tjänster utan att lagra åtkomstnycklar lokalt. IAM använder principen om minsta möjliga behörighet. Webbservrarna får exempelvis läsa och skriva backupfiler men inte radera dem.

### Steg 4 – `monitoring.yaml`

**Deployment:** Skapa övervakning och larm.

```bash
aws cloudformation deploy --template-file monitoring.yaml --stack-name nordvik-monitoring --parameter-overrides AlarmEmail=DIN_EPOSTADRESS
```

**Innehåll**

- En SNS-topic för larm.
- En e-postprenumeration för driftansvarig.
- CloudWatch Log Groups för webbserverloggar.
- En konfiguration för CloudWatch Agent i Systems Manager Parameter Store.
- CloudWatch-larm för CPU, minne och diskutrymme.

**Förklaring**

Övervakningen gör det möjligt att upptäcka problem innan de påverkar webbplatsen. Larm skickas när resursanvändningen överstiger de valda gränsvärdena. E-postprenumerationen måste bekräftas via länken som AWS skickar.

### Steg 5 – `compute.yaml`

**Deployment:** Skapa webbservrar, lastbalanserare och automatisk skalning.


**Förkrav** För den första installationen används en instans för att genomföra WordPress-installationen som sedan ändras till standard värden för att Wordpress konfigrationen inte ska krocka.

```bash
aws cloudformation deploy --template-file compute.yaml --stack-name nordvik-compute --parameter-overrides MinSize=1 DesiredCapacity=1 MaxSize=1 KeyName=novatrix-key
```

**Innehåll**

- En Application Load Balancer (ALB).
- En Target Group med hälsokontroll för webbservrarna.
- En Launch Template som beskriver hur EC2-instanserna ska skapas.
- En Auto Scaling Group som hanterar antalet webbservrar.
- User Data som installerar webbserver, PHP, WordPress och CloudWatch Agent samt ansluter EFS och RDS.

**Förklaring**

ALB fördelar inkommande trafik mellan webbservrarna. Auto Scaling Group kan starta fler instanser när behovet ökar och ersätta instanser som slutar fungera. Launch Template säkerställer att nya instanser får samma grundkonfiguration.


**Fortsätt konfiguration** 

Efter skripten har deployats måste WordPress installerats och konfigureras manuellt för en fungerande miljö. Detta innebär att ansluta databasen med följande parametrar.

- Database name: wordpress
- Username: admin
- Password: Databas genererade secret 
- Database host: Din DBendpoint output från databas stacken
- Table prefix: wp_

Detta följs av skapande av ett admin konto. Slutligen konfigureras sidan så du vill att den ska vara tills vi därefter ändras kapaciteten till två instanser genom att deploya våran compute fil igen:

```bash
aws cloudformation deploy --template-file compute.yaml --stack-name nordvik-compute --parameter-overrides MinSize=2 DesiredCapacity=2 MaxSize=4 KeyName=novatrix-key
```

Detta ger två webbservrar som standard och möjlighet att skala upp till fyra.

### Steg 6 – Manuell konfiguration och kontroll

Efter deployment genomförs de moment som inte ingår i CloudFormation:
- Skapa användare
- S3 Bucket livecycle rules för 30 dagar
- Verifiera Cloudwatch agent och alarm fungerar
- Skapa alarm Dashboard

## Planering och motivering av arkitekturen

### Kapacitetsbehov

Uppgiften anger cirka 2 600 besök per dag och en genomsnittlig besöksstorlek på 2 MB. Normal belastning uppskattas till 10–20 samtidiga besökare, med trafiktoppar på upp till 120 samtidiga besökare.

Enligt uppgiftens uppskattning klarar en `t3.micro` ungefär 30 samtidiga besökare vid 70 procent CPU-belastning. Därför används 2 till 4 instanser i en Auto Scaling Group i stället för en ensam webbserver. Teoretiskt sätt skulle detta klara upp till ungefär 165 användare samtidigt vid 100% CPU usage för 4 instanser. Detta är dock inte hållbart utan borde ändras till 5 max instanser vid ökat behov men 4 instanser kan hantera 120 användare. 

### Tillgänglighet och skalbarhet

Lösningen använder två Availability Zones för att minska beroendet av en enskild zon. ALB fördelar trafiken mellan webbservrarna och Auto Scaling Group kan ersätta felaktiga instanser.

Det är viktigt att skilja mellan att ha två zoner och att vara fullt dimensionerad för ett zonbortfall. Med högst fyra instanser totalt är det inte automatiskt garanterat att återstående zon kan hantera alla 120 samtidiga besökare efter ett zonbortfall.

### Nätverksdesign

VPC delas upp i publika och privata subnät. Webbservrarna placeras i publika subnät i den nuvarande labbkonfigurationen för att få utgående internetåtkomst utan NAT Gateway. Databasen och EFS ligger i privata subnät som inte kan nås av internet för säkerhetsanledningar.

Detta är en förenklad labblösning. I en mer säker produktionslösning bör webbservrarna normalt ligga i privata subnät bakom en publik lastbalanserare men är fortfarande säker på grund av våra NACL regler och säkerhetsgrupper.

### Säkerhet och behörigheter

Security Groups begränsar trafiken mellan resurserna. Databasen accepterar endast anslutningar från webbservrarna och är inte publikt tillgänglig. SSH begränsas till kontorets IP-adress men är just nu i denna miljö baserad på min.

IAM-rollen ger EC2-instanserna de behörigheter de behöver utan att åtkomstnycklar lagras på servrarna.

### Databas, filer och säkerhetskopior

RDS används för WordPress-databasen och EFS för delade webbplatsfiler. S3 används för säkerhetskopior utanför webbservrarna.

Databasens automatiska säkerhetskopiering och S3-lagringens livscykelregler behöver kontrolleras mot kravet på 30 dagars lagring. EFS och RDS är krypterade.

### Övervakning

CloudWatch Agent skickar information om CPU, minne, diskutrymme och webbserverloggar till CloudWatch. Larm skickas via SNS när gränsvärdena överskrids.

## Tester och verifiering

Dokumentera resultatet av följande kontroller:

- CloudFormation-stackarna har status `CREATE_COMPLETE` eller `UPDATE_COMPLETE`.
- ALB har minst två friska mål när två webbservrar är igång.
- Webbplatsen går att nå via ALB.
- WordPress kan ansluta till RDS.
- RDS är inte publikt tillgänglig.
- EFS är monterat på webbservrarna.
- CloudWatch Agent skickar mätvärden och loggar.
- SNS skickar larm till den bekräftade e-postadressen.
- En webbserver kan tas ur drift utan att webbplatsen slutar fungera.

Lägg gärna in skärmbilder från AWS Console som visar stackstatus, ALB:s friska mål, EC2-instanserna och CloudWatch-larmen.

## Begränsningar och framtida förbättringar

Den nuvarande lösningen är en labbimplementation och har vissa begränsningar:

- Webbservrarna ligger i publika subnät.
- ALB har i nuläget HTTP och behöver kompletteras med HTTPS och ett ACM-certifikat.
- RDS är konfigurerad som Single-AZ och har därför inte automatisk Multi-AZ-failover.
- Fyra webbservrar totalt garanterar inte helt kapacitet för 120 samtidiga besökare efter att en hel Availability Zone försvunnit.
- EFS-monteringen delar WordPress `wp-content`; WordPress kärnfiler och `wp-config.php` ligger lokalt på respektive EC2-instans.

Framtida förbättringar är att flytta webbservrarna till privata subnät, införa HTTPS, aktivera Multi-AZ för RDS och dimensionera Auto Scaling Group för att klara kraven även vid ett zonbortfall.

## Slutsats

Lösningen bygger på separata CloudFormation-stackar för nätverk, datalagring, IAM, övervakning och beräkning. Genom att dela upp infrastrukturen blir den lättare att driftsätta, felsöka och vidareutveckla.

Arkitekturen använder AWS-tjänster för lastbalansering, automatisk skalning, databas, gemensam fillagring, säkerhetskopiering och övervakning. De kvarvarande begränsningarna dokumenteras som förbättringsområden.