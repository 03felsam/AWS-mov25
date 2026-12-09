# V48 – Central monitorering och Cloud Native

**Av:** Felix Samuelsson  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## 1. Inledning och syfte

Syftet med denna uppgift är att bygga vidare på den skalbara AWS-lösningen från vecka 47 och införa central monitorering med Amazon CloudWatch. Målet är att kunna övervaka systemets prestanda, samla loggar centralt och få larm när viktiga resurser når kritiska nivåer.

Uppgiften omfattar även en introduktion till cloud native genom att undersöka hur en del av lösningen kan köras med AWS Lambda, som är en serverless-tjänst.

Genom central monitorering blir det enklare att upptäcka problem, följa systemets belastning och agera innan problemen påverkar användarna.

## 2. Central monitorering med CloudWatch

### 2.1 Övervakning av EC2 och Auto Scaling

Först öppnade jag Amazon CloudWatch och navigerade till **Metrics** och därefter **Classic metrics**.

Under Browse valde jag EC2 och sedan **By Auto Scaling Group**. Där kunde jag hitta mätvärdet `CPUUtilization`, som visar hur mycket processorkapacitet webbservrarna använder.

Genom att visa mätvärdet i en graf kan jag följa CPU-användningen över tid och se om belastningen ökar. Eftersom lösningen använder Auto Scaling är det viktigt att övervaka hela servergruppen och inte bara en enskild EC2-instans.

### 2.2 Övervakning av lastbalanseraren

Jag hämtade först lastbalanserarens ARN med följande kommando:

```bash
aws elbv2 describe-load-balancers --names novatrix-alb --query "LoadBalancers[0].LoadBalancerArn" --output text
```

Därefter gick jag tillbaka till CloudWatch och valde **Classic metrics → ApplicationELB → Per AppELB, per TG Metrics**. Jag sökte efter de sista siffrorna i ARN-numret för att hitta rätt lastbalanserare och målgrupp.

Jag lade till följande mätvärden:

- **Request Count:** Visar antalet förfrågningar som lastbalanseraren tar emot. Statistik ändrades till `Sum`.
- **Target Response Time:** Visar hur lång tid det tar för målinstanserna att svara. Statistik ändrades till `Average`.
- **Healthy Host Count:** Visar antalet fungerande målservrar. Statistik ändrades till `Maximum`.
- **Unhealthy Host Count:** Visar antalet målservrar som inte fungerar som de ska. Statistik ändrades till `Maximum`.

![](image.png)

Dessa mätvärden gör det möjligt att följa både trafikmängden och hälsostatusen för webbservergruppen.

## 3. Installation och konfiguration av CloudWatch Agent

För att kunna övervaka minne och diskutrymme behöver EC2-instanserna en CloudWatch Agent. Standardmätvärden från EC2 innehåller bland annat CPU-användning, men minnes- och diskdata behöver samlas in med agenten.

### 3.1 Behörigheter för EC2-rollen

Först behövde jag ge IAM-rollen `novatrix-ec2-s3-read` tillgång till CloudWatch Agent-serverpolicyn. Detta gjordes genom att lägga till `CloudWatchAgentServerPolicy` i våran Uppdateradewebb.yaml fil.

![test](image-1.png)


Jag skapade därefter en ändringsuppsättning med följande kommando:

```bash
aws cloudformation deploy --template-file Uppdateradwebb.yaml --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=novatrix-key DataBucket=novatrix-data-03felsam-01 BackupBucket=novatrix-backup-03felsam --no-execute-changeset
```

Innan ändringen genomfördes kontrollerade jag att CloudFormation planerade att ändra den befintliga rollen och inte ersätta den.

```bash
CS=$(aws cloudformation list-change-sets --stack-name novatrix-webb --query "Summaries[0].ChangeSetName" --output text); echo "CS=$CS"; aws cloudformation describe-change-set --stack-name novatrix-webb --change-set-name "$CS" --query "Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]" --output table
```

Om resultatet visar `Modify` för `WebRole` och `False` för ersättning innebär det att rollen ändras utan att ersättas.

![](image-2.png)

När ändringen var kontrollerad genomförde jag den med följande kommando:

```bash
aws cloudformation execute-change-set --stack-name novatrix-webb --change-set-name "$CS" && aws cloudformation wait stack-update-complete --stack-name novatrix-webb && echo "novatrix-webb UPDATE_COMPLETE"
```

För att kontrollera att policyn kopplats till rollen använde jag:

```bash
aws iam list-attached-role-policies --role-name novatrix-ec2-s3-read --query "AttachedPolicies[].PolicyName" --output table
```

När `CloudWatchAgentServerPolicy` visas i resultatet är behörigheten kopplad till rollen.

### 3.2 Skapa konfiguration i Parameter Store

Nästa steg var att skapa en parameter i AWS Systems Manager Parameter Store. Parametern används för att lagra CloudWatch Agent-konfigurationen så att instanserna kan hämta samma inställningar.

Jag skapade en parameter med följande inställningar:

- **Name:** `AmazonCloudWatch-novatrix`
- **Tier:** Standard
- **Type:** String
- **Data type:** text
- **Value:** Innehållet från filen `agent-config.json`

När AWS frågade om JSON-typen valde jag att använda värdet utan den extra typen, för att undvika en eventuell extra kostnad.

![](image-3.png)

För att kontrollera att parametern skapats och innehåller data använde jag följande kommando:

```bash
aws ssm get-parmeter --name AmazonCloudWatch-novatrix --query "Parameter.[Name,Version,Value]" --output text | head -5
```

Resultatet visar parameterns namn, version och innehåll.
![](image-4.png)

### 3.3 Skapa centrala loggrupper

För att samla webbserverloggar centralt skapade jag två loggrupper i CloudWatch under **Log management → Create log group**.

Följande loggrupper skapades:

| Log group | Retention |
|---|---|
| `/novatrix/httpd/access` | 14 dagar |
| `/novatrix/httpd/error` | 14 dagar |

Access-loggen innehåller information om inkommande HTTP-förfrågningar, medan error-loggen innehåller felmeddelanden från webbservern.

Genom att samla loggarna centralt kan jag söka efter fel och följa vad som händer på flera instanser från samma plats.

### 3.4 Uppdatera Launch Template

För att installera CloudWatch Agent automatiskt på instanserna uppdaterade jag den befintliga Launch Template.

Jag gick till **EC2 → Launch Templates**, valde den befintliga mallen och sedan **Actions → Modify (create new version)**.

Jag angav beskrivningen `Cloud watch agent` och använde version 1 som källmall.

Under Advanced settings och User data lade jag till följande:

```bash
#!/bin/bash
dnf install -y amazon-cloudwatch-agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config \
-m ec2 -s -c ssm:AmazonCloudWatch-novatrix
```

Därefter skapade jag den nya versionen av Launch Template och satte version 2 som standardversion.

Jag gick sedan till Auto Scaling Group och uppdaterade dess Launch Template så att den använde version 2.

### 3.5 Instance Refresh

Eftersom befintliga EC2-instanser inte automatiskt kör den nya User Data-konfigurationen behövde jag uppdatera instanserna.

Jag navigerade till Auto Scaling Group och valde fliken **Instance Refresh**.

Jag valde följande inställningar:

- **Strategy:** Terminate and launch
- **Healthy Percentage:** 50 %

Därefter startade jag Instance Refresh.

Detta gör att Auto Scaling Group successivt ersätter de gamla instanserna med nya instanser som använder den uppdaterade Launch Template.

När uppdateringen var klar kunde jag se en ny mätvärdeskategori i CloudWatch som heter `CWAgent`. Där visas bland annat information om minne och disk.

Jag kunde även se att nya log streams skapades i de centrala loggrupperna. Detta bekräftade att instanserna skickade sina loggar till CloudWatch.

## 4. Central loggning och Log Analytics

När CloudWatch Agent var installerad kunde jag samla loggar från webbservrarna på ett centralt ställe.

Jag använde CloudWatch Logs och navigerade till **Log Analytics** för att söka i loggarna.

Där valde jag vilken log group jag ville undersöka. För att göra sökningarna enklare använde jag färdiga sökfrågor från filen `log-insights.txt`.

Central loggning är särskilt användbart när lösningen består av flera EC2-instanser. I stället för att ansluta till varje server separat kan jag undersöka loggarna från samtliga instanser i CloudWatch.

Det gör det enklare att hitta återkommande fel, undersöka problem och följa upp händelser i systemet.

## 5. Skapa larm med SNS och CloudWatch

För att kunna få information när något går fel skapade jag larm i CloudWatch. Larmen kopplades till Amazon SNS, som skickar e-postmeddelanden när ett larm aktiveras.

### 5.1 Skapa SNS-topic

Jag öppnade Amazon Simple Notification Service och skapade ett nytt topic med följande inställningar:

- **Type:** Standard
- **Name:** `novatrix-larm`

Efter att topicet skapats lade jag till en subscription:

- **Protocol:** Email
- **Endpoint:** Min skolmejladress

För att e-postaviseringarna skulle fungera behövde jag bekräfta prenumerationen via länken som skickades till min e-postadress.

### 5.2 CPU-larm

Jag skapade ett CloudWatch-larm för CPU-användningen i webbservergruppen.

Inställningarna var:

- **Datasource:** Metrics
- **Type:** Classic
- **Metric:** EC2 → By Auto Scaling Group → CPUUtilization
- **AutoScalingGroupName:** `novatrix-web-asg`
- **Statistic:** Average
- **Period:** 5 Minutes
- **Threshold Type:** Static
- **Condition:** CPU utilization greater than 70 %

Jag kopplade larmet till SNS-topicet `novatrix-larm` och valde att få aviseringar när larmet går till både `ALARM` och `OK`.

Larmet fick namnet `novatrix-cpu-hog`.

Beskrivningen är: `Average CPU in the web group is high check scaling and Activity`.

Larmet gör det möjligt att upptäcka hög CPU-belastning och undersöka om Auto Scaling behöver starta fler instanser.

### 5.3 Minneslarm

Därefter skapade jag ett larm för minnesanvändningen.

Inställningarna var:

- **Datasource:** Metrics
- **Type:** Classic
- **Metric:** CWAgent → AutoScalingGroupName → mem_used_percent
- **AutoScalingGroupName:** `novatrix-web-asg`
- **Statistic:** Maximum
- **Period:** 5 Minutes
- **Threshold Type:** Static
- **Condition:** mem_used_percent greater than 85 %

Larmet kopplades till SNS-topicet `novatrix-larm`.

Jag döpte larmet till `novatrix-minne`.

Beskrivningen är: `used memory for web instans is greater than 85%`.

Minnesövervakning är viktig eftersom en server kan få problem även om CPU-användningen är låg. Om minnet tar slut kan applikationen bli långsam eller sluta fungera.

### 5.4 Disklarm

Jag skapade även ett larm för diskutrymmet.

Inställningarna var:

- **Datasource:** Metrics
- **Type:** Classic
- **Metric:** CWAgent → AutoScalingGroupName → disk_used_percent
- **AutoScalingGroupName:** `novatrix-web-asg`
- **Statistic:** Maximum
- **Period:** 5 Minutes
- **Threshold Type:** Static
- **Condition:** disk_used_percent greater than 85 %

Larmet kopplades till SNS-topicet `novatrix-larm` och fick namnet `novatrix-disk`.

Beskrivningen är: `used diskpace for web instans is greater than 85%`.

Diskövervakning är viktig eftersom loggar, programfiler och annan data kan fylla upp diskutrymmet. Om disken blir full kan webbservern få problem med att skriva filer och fungera korrekt.

### 5.5 Larm för unhealthy hosts

För att övervaka webbservernas hälsostatus skapade jag ett larm för antalet unhealthy hosts i Application Load Balancer.

Inställningarna var:

- **Datasource:** Metrics
- **Type:** Classic
- **Metric:** ApplicationELB → Per AppELB, per TG Metrics
- **Metric:** UnHealthyHostCount
- **Target Group:** `targetgroup/novatrix-web-tg/`
- **Statistic:** Maximum
- **Period:** 1 Minute
- **Threshold Type:** Static
- **Condition:** UnHealthyHostCount greater than 1
- **Datapoints to alarm:** 3 out of 3
- **Treat missing data:** not breaching threshold

Larmet kopplades till SNS-topicet `novatrix-larm` och fick namnet `novatrix-unhealthy`.

Beskrivningen är: `Unhealthy hosts have been detected!`.

Detta larm gör det möjligt att upptäcka om webbservrarna inte längre svarar korrekt på lastbalanserarens hälsokontroller.

## 6. Verifiering av larm

För att kontrollera att larmkedjan fungerade använde jag följande kommando för att manuellt sätta CPU-larmet i ALARM-läge:

```bash
aws cloudwatch set-alarm-state --alarm-name novatrix-cpu-hog \
    --state-value ALARM --state-reason "Test av larmkedjan"
```

Efter testet fick jag ett e-postmeddelande med anledningen `Test av larmkedjan`.

![](image-6.png)

Jag kunde även se att larmets status ändrades i AWS-portalen.

![](image-7.png)

Detta verifierade att CloudWatch kunde ändra larmstatus och att SNS kunde skicka en avisering till den registrerade e-postadressen.

## 7. CloudWatch Dashboard

För att få en samlad överblick över systemets status skapade jag en CloudWatch Dashboard.

Jag navigerade till **CloudWatch → Dashboards → Create dashboard** och döpte dashboarden till `novatrix-drift`.

Jag började med att lägga till en widget för larmstatus. Där valde jag **Datatype: Alarms** och sedan **Alarm status**. Därefter lade jag till de larm som skapats tidigare.

![](image-8.png)

Sedan lade jag till grafer för följande mätvärden:

- **EC2 → By Auto Scaling Group → CPUUtilization:** Average.
- **CWAgent → AutoScalingGroupName → disk_used_percent:** Maximum.
- **CWAgent → AutoScalingGroupName → mem_used_percent:** Maximum.
- **ApplicationELB → Per AppELB, per TG Metrics → UnHealthyHostCount:** Maximum.
- **ApplicationELB → Per AppELB Metrics → RequestCount:** Sum per 60 seconds.

På så sätt samlas de viktigaste mätvärdena och larmen på en och samma plats.

Dashboarden gör det enklare att snabbt se om systemet har hög belastning, om diskutrymmet eller minnet börjar ta slut och om någon webbserver inte fungerar som den ska.

![](image-9.png)

## 8. Cloud Native – AWS Lambda

Som en del av uppgiften undersökte jag hur en del av lösningen kan köras serverless. Jag valde att använda AWS Lambda för att skapa en funktion som kontrollerar om webbplatsen är tillgänglig.

Lambda innebär att kod kan köras utan att jag själv behöver hantera eller underhålla en server. AWS ansvarar för infrastrukturen som kör funktionen.

### 8.1 Skapa Lambda-funktionen

Jag sökte efter AWS Lambda och valde att skapa en funktion med följande inställningar:

- **Author from scratch**
- **Function name:** `novatrix-sajtkoll`
- **Runtime source:** AWS managed runtimes
- **Runtime:** Python 3.12

När funktionen hade skapats öppnade jag fliken **Code** och klistrade in innehållet från filen `sajtkoll.py`. Därefter valde jag Deploy för att publicera koden.

### 8.2 Konfigurera funktionen

Under **Configuration → General configuration → Edit** ändrade jag timeout från 3 sekunder till 20 sekunder.

Därefter gick jag till Environment variables och lade till följande variabler:

| Key | Value |
|---|---|
| `SITE_URL` | HTTP-adressen till webbplatsen |
| `SITE_NAME` | `novatrix` |

Miljövariablerna gör det möjligt att konfigurera vilken webbplats funktionen ska kontrollera utan att behöva ändra själva koden.

![](image-10.png)

### 8.3 Behörigheter för Lambda

För att Lambda-funktionen skulle kunna skicka egna mätvärden till CloudWatch behövde den en IAM-policy med rätt behörigheter.

Jag öppnade fliken **Permissions** och valde rollnamnet som tillhörde funktionen. Rollen hade ett namn i stil med `novatrix-sajtkoll-role-` följt av slumpmässiga tecken.

Jag kopierade den inline-policy som fanns som kommentar i filen `sajtkoll.py`.

Därefter valde jag **Add permissions → Create inline policy**, öppnade JSON-formatet och klistrade in policyn.

![](image-11.png)

Jag döpte policyn till `put-metric` och skapade den.

Detta gav Lambda-funktionen de behörigheter som behövs för att skicka mätvärden till CloudWatch.

### 8.4 Testa Lambda-funktionen och loggningen

När konfigurationen var klar gick jag tillbaka till Lambda-funktionen och öppnade fliken **Test**.

Jag körde ett test för att kontrollera att funktionen kunde genomföra webbplatskontrollen och returnera detta resultat.
![](image-12.png)

Därefter öppnade jag **Monitoring → View CloudWatch logs** för att se funktionens loggar.

I loggruppen ändrade jag retention-inställningen till två veckor.

Loggarna gör det möjligt att undersöka hur funktionen körs och upptäcka eventuella fel.

### 8.5 Schemalägga funktionen med EventBridge

För att webbplatskontrollen skulle köras automatiskt lade jag till en trigger från Amazon EventBridge.

Jag valde att skapa en ny regel med följande inställningar:

- **Rule name:** `novatrix-sajtkoll-schema`
- **Schedule expression:** `rate(5 minutes)`

Det innebär att Lambda-funktionen körs var femte minut och kontrollerar webbplatsens tillgänglighet.

### 8.6 Skapa larm för webbplatsens tillgänglighet

För att få en avisering om webbplatsen inte är tillgänglig skapade jag ytterligare ett CloudWatch-larm.

Jag valde mätvärdet **Novatrix site check → Available**.

Inställningarna var:

- **Statistic:** Minimum
- **Threshold Type:** Static
- **Condition:** Available less than 1
- **Datapoints to alarm:** 2 out of 2
- **Treat missing data:** bad

Jag kopplade larmet till SNS-topicet `novatrix-larm` och döpte det till `novatrix-sajtkoll`.

Larmet gör att jag kan få en avisering om webbplatskontrollen visar att webbplatsen inte är tillgänglig.

Slutligen gick jag tillbaka till dashboarden `novatrix-drift`, valde Edit och lade till det nya sajtkontrollarmet.

## 9. Varför central monitorering är viktig

Central monitorering är viktig i en skalbar molnmiljö eftersom resurser kan startas, stoppas och ersättas automatiskt. När en lösning använder Auto Scaling kan det finnas flera EC2-instanser samtidigt, vilket gör det svårt att övervaka varje server manuellt.

Med CloudWatch samlas mätvärden och loggar centralt. Det ger driftansvariga möjlighet att följa systemets status från en gemensam plats.

De viktigaste områdena att övervaka är:

- **CPU:** Visar hur hårt processorn arbetar. Hög CPU-användning kan tyda på att servern behöver mer kapacitet.
- **Minne:** Visar hur mycket RAM som används. För hög minnesanvändning kan göra applikationen långsam eller orsaka problem.
- **Disk:** Visar hur mycket diskutrymme som används. En full disk kan göra att webbservern inte kan skriva nya filer eller loggar.
- **Loggar:** Gör det möjligt att undersöka fel, följa händelser och hitta orsaker till driftproblem.

Larm gör att driftansvariga kan få information när tröskelvärden överskrids. Det minskar risken att problem upptäcks först när användarna påverkas.

Genom att kombinera mätvärden, loggar, larm och en gemensam dashboard blir det enklare att upptäcka problem, felsöka och planera kapaciteten.

## 10. Cloud Native och framtida utveckling

I denna uppgift har jag använt AWS Lambda för att köra en återkommande kontroll av webbplatsens tillgänglighet utan att behöva ha en egen server igång för uppgiften.

Det är ett exempel på serverless och ett steg mot cloud native. Lambda-funktionen startas automatiskt via EventBridge och skickar resultat till CloudWatch.

En annan möjlig utveckling är att flytta webbapplikationen från vanliga EC2-instanser till containrar med Amazon ECS och AWS Fargate. Då kan applikationen köras i containrar utan att vi själva behöver administrera servrarnas operativsystem på samma sätt.

Amazon ECR kan användas för att lagra containeravbilder. Det skulle göra det enklare att hantera versioner och distribuera uppdateringar.

Cloud native innebär inte bara att använda fler AWS-tjänster, utan att välja tjänster som minskar manuellt arbete, förbättrar skalbarheten och gör lösningen mer flexibel.
