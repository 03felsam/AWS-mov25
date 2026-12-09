# Nordvik Fastigheter AB – AWS-infrastruktur - v49

**Av:** Felix Samuelsson  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

##  Inledning

Företaget Nordvik har hyrt in oss för att driftsätta och konfigurera deras nya aws miljö och användarportal. Detta involverar planering och hantedring av budget samt infrastruktur från deras krav. Därför kommer jag argumentera för det positiva och negativa som vi kan designa denna miljö runt. 

## AWS-tjänster och virtualisering

### Compute

Compute omfattar de AWS-tjänster som används för att köra applikationer och bearbeta information.

I Nordviks miljö används Amazon EC2 för att köra WordPress-webbservrarna. Auto Scaling Group hanterar antalet instanser och kan starta eller ersätta servrar efter behov. Application Load Balancer fördelar inkommande trafik mellan webbservrarna.

### Network

Network omfattar tjänster och funktioner som styr hur resurser kommunicerar med varandra och med internet.

I miljön används VPC(Virtual Private Cloud) för att skapa ett isolerat nätverk. VPC delas upp i 2 publika och 2 privata subnät i två Availability Zones. Internet Gateway ger internetåtkomst till de publika subnäten. Security Groups och Network ACL används för att begränsa nätverkstrafiken genom regler om internettrafik vilket finns i våran natverk2.yaml.

### Storage

Storage omfattar tjänster för lagring av filer, databaser och säkerhetskopior.

Nordvik använder Amazon RDS med MariaDB för webbplatsens databas. Amazon EFS används för delade WordPress-filer vilket automatiskt ökar och minskar i storlek och Amazon S3 General purpose buckets för säkerhetskopiorlagring. RDS och EFS är krypterade och databasen är placerad i privata subnät utan internet åtkomst.

### Skapa backup av databasen

````
mysqldump --single-transaction -h <din endpoint> -u admin -p wordpress >wordpress-<datum>.sql
````

Ladda därefter upp backup-filen till S3:

````
aws s3 cp wordpress-<datum>.sql s3://novatrix-backup-<namn>-01/backup/
````

Ta bort lokala kopian
````
rm wordpress-2026-11-23.sql
````

### Varför central monitorering är viktig

I Nordviks miljö används flera webbservrar som kan startas och ersättas automatiskt av Auto Scaling. Därför är det viktigt att övervaka hela miljön centralt i stället för att kontrollera varje server manuellt.

CPU-övervakning visar om processorkapaciteten börjar bli otillräcklig. Minnesövervakning upptäcker om applikationen använder för mycket RAM. Diskövervakning varnar när lagringsutrymmet börjar ta slut. Central loggning gör det möjligt att samla och söka efter fel från flera servrar på samma plats.

Med CloudWatch-larm och aviseringar via SNS kan driftansvariga få information när gränsvärden överskrids. Det gör att problem kan upptäckas och åtgärdas tidigare, vilket minskar risken för avbrott och försämrad prestanda.

##  Deployment 

I detta avsnitt dokumenteras installationen i den ordning som CloudFormation-stackarna driftsätts. Varje YAML-fil bygger vidare på resurser från tidigare steg.

 För att deploya är att helt enkelt att köra varje kommando efter tidigare steg har laddats klart med de uppskapade resurser som behövs.

### Steg 1 – `network2.yaml`

**Deployment:** Skapa nätverksinfrastrukturen. 

I detta testmiljö använder jag min ip adress för access till ssh anslutningar. Medans uppgiften vill att all från ett företags subnätet 198.51.100.0/24. Därför har jag två kommandon nedanför beroende på vilken som ska användas i miljön.

Din IP:
````bash
aws cloudformation deploy --template-file natverk2.yaml --stack-name nordvik-natverk --parameter-overrides MyIp=$(curl -s https://checkip.amazonaws.com)/32
````

Officiell företags subnet:
````bash
aws cloudformation deploy --template-file natverk2.yaml --stack-name nordvik-natverk --parameter-overrides MyIp=198.51.100.0/24
````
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
aws cloudformation deploy --template-file databas2.yaml --stack-name nordvik-databas
```

**Innehåll**

- En MariaDB-databas i ett privat subnät.
- En databashemlighet i AWS Secrets Manager med genererat lösenord.
- Ett krypterat EFS-filsystem med mount targets i båda privata subnäten.

**Förklaring**

Databasen innehåller webbplatsens information och ska inte kunna nås direkt från internet. Backup av databas är i denna testmiljö 1 dag på grund av free tier i AWS men borde vara 30 i en riktig miljö och är automatiska säkerhetskopior från RDS. Secrets Manager hanterar databasuppgifterna utan att lösenord behöver skrivas in direkt i konfigurationsfiler(Förutom nwordpress konfiguration). EFS ger webbservrarna tillgång till samma delade filer, exempelvis WordPress uppladdningar och tillägg.

### Steg 3 – `iam.yaml`

**Deployment:** Skapa behörigheter för EC2-servrarna.

**Förkrav** En skapad S3 General purpose bucket som heter någonting med databucket och en skapad S3 General purpose bucket vid namn backup bucket men en folder nämnd backup innuti. 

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
- Budgetlarm vid över 120 USD i månaden.

**Förklaring**

Övervakningen gör det möjligt att upptäcka problem innan de påverkar webbplatsen. Larm skickas när resursanvändningen överstiger de valda gränsvärdena, i detta fallet använder vi CPU High, Memory High, Disk used percent som larm. E-postprenumerationen måste bekräftas via länken som AWS skickar.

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

ALB fördelar inkommande trafik mellan webbservrarna. Auto Scaling Group kan starta fler instanser när CPU har varigt över 50% i 300 sekunder och ersätta instanser som slutar fungera. Launch Template säkerställer att nya instanser får samma grundkonfiguration.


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
- Användares säkerhetsgrupper
- Data och backup bucket(borde ha skapats innan steg 3)
- S3 Bucket livecycle rules för 30 dagar
- Verifiera Cloudwatch agent och alarm fungerar
- Skapa alarm Dashboard

Anledningen till att dessa resurser skapas utanför stacken är så att de inte påverkas av rivning av våra stackar. Detat är för att till exempel alla konton och s3 buckets med backups ska finnas kvar och inte kan råkas avinstalleras. Verifiering och dokumentation av detta gårs igenom senare.

### Konsult restriction

Filen Konsult-grupp-nordvik.json är den jag använder för att begränsa accessen till våran konsultgrupp. Vilket jag sedan lägger våran konsult användare i.

Sammanfattning var våran policy inehåller:
![alt text](image-11.png)


Verifiering att kevin inte kan göra vissa actions.


![alt text](image-12.png)

![alt text](image-13.png)

Kan dock fortfarande se Ec2 Instanser som vi sa.
![alt text](image-14.png)


Men han kan lista alla buckets och bara gå in på de två nordvik buckets
![alt text](image-15.png)
## Planering och motivering av arkitekturen

### Kapacitetsbehov

Uppgiften anger cirka 2 600 besök per dag och en genomsnittlig besöksstorlek på 2 MB. Normal belastning uppskattas till 10–20 samtidiga besökare, med trafiktoppar på upp till 120 samtidiga besökare.

Enligt resultatet vi fick från uppgiften klarar en t3.micro cirka 30 samtidiga besökare innan CPU-belastningen överstiger 70 %. Fyra instanser ger därför en uppskattad kapacitet på våran 120 samtidiga besökare vid den uppmätta belastningsnivån och är nog för denna uppgift. Teoretiskt kan instanserna hantera fler besökare med de extra CPU procenten mellan 70-100% men detta är inte säkert att instanserna skalar rätt och borde öka instanserna eller instance type med fler resurser.

Auto Scaling Group är konfigurerad med två instanser som grundkapacitet och kan öka till fyra. Detta ger en rimlig grund för normal trafik och möjlighet att hantera trafiktoppar.

Om en hel Availability Zone försvinner och instanserna är jämnt fördelade mellan zonerna återstår normalt två instanser. Dessa motsvarar cirka 60 samtidiga besökare enligt testvärdet. För att garantera drift för 120 samtidiga besökare även vid ett zonbortfall behövs större instanser eller ytterligare kapacitet i den kvarvarande zonen.

Våran loadbalancer ska hantera 2600 besökare per dag då varje besäkare tar ungefär 2mb av trafik. det är alltså 5,2BG av besökar trafik per dag och ungefär 156 GB per månad. Dock är detta bara med daglig drift utan inräktning från våra 120 besökare dagar i slutet av månaden.

### Tillgänglighet och skalbarhet

Lösningen använder två Availability Zones för att minska beroendet av en enskild zon och få redudans. ALB kan skicka trafik till de webbservrar som fortfarande är friska, och Auto Scaling Group kan ersätta instanser som slutar fungera.

Det finns dock en begränsning i den nuvarande miljön att RDS är Single-AZ, vilket innebär att databasen inte har automatisk failover till en annan zon. Därför kan webbplatsen fortfarande ha fungerande webbservrar men ändå inte kunna visa innehåll om databasen blir otillgänglig vid zonavfall.

För att uppfylla kravet på hög tillgänglighet behöver RDS konfigureras med Multi-AZ. Detta innebär dock en extra kostnad som behöver vägas mot budgetkravet.

### Nätverksdesign

VPC delas upp i 2 publika och 2 privata subnät. Webbservrarna placeras i publika subnät i den nuvarande labbkonfigurationen för att få utgående internetåtkomst och sprids mellan två availability zones genom autoscaling group. Databasen och EFS ligger i privata subnät som inte kan nås av internet för säkerhetsanledningar.

Detta är en förenklad labblösning. I en mer säker produktionslösning bör webbservrarna normalt ligga i privata subnät bakom en publik lastbalanserare men är i våran miljö fortfarande säker på grund av våra NACL regler och säkerhetsgrupper som begränsar kopplingarna.

### Säkerhet och behörigheter

Security Groups för våra resurser används för att begränsa trafiken mellan resurserna. Som exempel accepterar databasen och våran EFS endast anslutningar från webbservrarna genom deras specifika portar och är inte publikt tillgänglig. SSH begränsas till kontorets IP-adress men är just nu i denna miljö baserad på min privata. Samt nästan all internett trafik går igenom våran loadbalancer(inte SSH) innan det når våra webbservrar.

Det ska även skapas grupper för en konsult och nordviks 3 admins. Huvudskillnaderna mellan admin och konsult är att konsult ska bara få läsa Ec2instanser, cloudwatch-larm och loggar medans admins ska kunna modifiera allting i miljön för drift anledningar.  

Det finns ett argument för att konfigurera konsult och  admin säkerhets grupperna genom våran IAM stack. Men personligen tycker jag att rättigheter ska konfigureras för hand så det kan verifieras och inte har någon chans att tas bort.

IAM-rollen ger EC2-instanserna de behörigheter de behöver utan att åtkomstnycklar lagras på servrarna.

### Databas, filer och säkerhetskopior

RDS MariaDB används för WordPress-databasen och EFS för delade webbplatsfiler. S3 används för säkerhetskopior utanför webbservrarna.

Databasens automatiska säkerhetskopiering och S3-lagringens livscykelregler har nått kravet på 30 dagars lagring innan filerna tas bort genom Lifecycle rules. EFS och RDS är krypterade. Loggar har även en retention av 30 dagar.

Angående lagring på databasen valdes 20 GB vilket är betydligt mer än uppgiften behöver men är enkelt att hantera i flera år frammåt. Detta är för att databasen har en satt gräns och borde ha extra plats att växa med miljö till skillnad från EFS som automatiskt växer med det faktiska lagringsbehovet.

### Övervakning

CloudWatch Agent vilket vi har installerade på våran  skickar information om CPU, minne, diskutrymme och webbserverloggar till CloudWatch. Larm har också konfigurerats och skickas via SNS till vald mail när gränsvärdena överskrids.


### Budget

Här är ett försök på en budget planering med det viktigaste delarna. En är hög instans av resurser när i princip allting körs på max medans låg är det som standard average drift på. 

[My AWS price calculator](https://calculator.aws/#/estimate?id=e7fb8658b25402dba1465e5e5ee95ad703195dfa)

## Tester och verifiering

### Övriga Verifierings bilder

Alla stacks deployade:
![alt text](image-8.png)

EC2 Instanser
![alt text](image-7.png)

Autoscaling group
![alt text](image-6.png)

Webbsida som körs:
![alt text](image.png)

Nätverkresurser 
![alt text](image-9.png)

### Cloudwatch

CPU High
![alt text](image-1.png)

Memory High
![alt text](image-2.png)

Disk used percent
![alt text](image-3.png)

Loggruoup Access
![alt text](image-4.png)

Loggroup Error
![alt text](image-5.png)

Monthly budget skapad
![alt text](image-10.png)

Våra admins och konsult
![alt text](image-16.png)
## Begränsningar och framtida förbättringar

Den nuvarande lösningen är en labbimplementation och har vissa begränsningar:

- Webbservrarna ligger i publika subnät.
- ALB har i nuläget HTTP och behöver kompletteras med HTTPS och ett ACM-certifikat.
- RDS är konfigurerad som Single-AZ och har därför inte automatisk Multi-AZ-failover.
- Fyra webbservrar totalt garanterar inte helt kapacitet för 120 samtidiga besökare efter att en hel Availability Zone försvunnit.
- EFS-monteringen delar WordPress `wp-content`; WordPress kärnfiler och `wp-config.php` ligger lokalt på respektive EC2-instans.

Framtida förbättringar är att flytta webbservrarna till privata subnät, införa HTTPS, aktivera Multi-AZ för RDS och dimensionera Auto Scaling Group för att klara kraven även vid ett zonbortfall.

### Cloud Naitive

Nordviks nuvarande miljö använder EC2-servrar för att köra WordPress. För att utveckla cloud native kan Nordvik fokusera på att minska manuellt serverunderhåll, automatisera driftsättningar och använda fler hanterade AWS-tjänster.

### Virtualiseringsnivåer
För att enklare förstå varför containers kan vara vägen frammåt för nordvik måste vi prata om alla virtualiseringsnivåer.

**Virtuella maskiner (VM):** En virtuell maskin fungerar som en egen server med operativsystem och tilldelade resurser. Amazon EC2 är exemplet vi använder i våran nuvarande miljö. Vi kan själva installera och administrera operativsystem och programvara men tar mycket kunskaper och tid att underhålla och sätta upp.

**Containers:** Containers paketerar en applikation tillsammans med dess beroenden. De delar värdsystemets operativsystemkärna och är därför ofta lättare att starta och flytta än traditionella virtuella maskiner. AWS ECS tillsammans med Fargate kan användas för att köra containers utan att själv administrera underliggande servrar. På detta sättet behöver administratörerna för nordvik inte hantera själva servern och operativsystemet utan bara applikationen. Detta gör hantering av Nordviks it miljön enklare då AWS hantera mycket av resursens.

**Serverless:** Serverless innebär att AWS hanterar infrastrukturen som kör koden. Utvecklaren fokuserar på själva funktionen i stället för att administrera servrar genom kod. AWS Lambda är ett exempel där kod kan köras vid händelser eller enligt ett schema. Super enkelt att sätta upp och underhålla då vi inte hanterar någon form av drift. Men kostar per anropelse av koden vilket skulle göra det väldigt dyrt för våran miljö. Dessutom är komplicerade applicationer svårare att bygga på serverless vilket är varför serverless bör användas för enklare arbeten.

### 1. Containrar – ECS och Fargate

WordPress kan flyttas från EC2 till containrar med Amazon ECS och AWS Fargate.

Det minskar behovet av att administrera servrarnas operativsystem och gör det enklare att starta fler instanser vid hög belastning.

### 2. Hanterade tjänster – RDS och AWS Backup

Aktivera Multi-AZ för RDS och använd AWS Backup för automatiserade säkerhetskopior av databasen och EFS.

Vilket förbättrar tillgängligheten och minskar IT-driftens manuella arbete med backup och återställning.


## Slutsats

Lösningen bygger på separata CloudFormation-stackar för nätverk, datalagring, IAM, övervakning och beräkning. Genom att dela upp infrastrukturen blir den lättare att driftsätta, felsöka och vidareutveckla.

Arkitekturen använder AWS-tjänster för lastbalansering, automatisk skalning, databas, gemensam fillagring, säkerhetskopiering och övervakning. De kvarvarande begränsningarna dokumenteras som förbättringsområden.
