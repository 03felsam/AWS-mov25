# V47 – Auto Scaling och Load Balancing

**Av:** Felix Samuelsson  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Mål
I denna uppgift ska vi konfigurear auto scaling och load balancing för det vi tidigare har konfigurerat i våran miljö.

## Konfigurera YAML fil
Våran konfiguration börjar i våran natverk.yaml fil vi skapade förra veckan. Då vi nu ska skapa ett nytt public subnät för redudans och failover i olika zoner som kommer användas senare av våran autoscaling.
Detta gör vi genom att skapa följande bit i våran nätverkskod.

![alt text](image-2.png)

Därefter skapar vi en koppling mellan det nya public subnetet och vår NACL.

![alt text](image-1.png)

Skapa även en ALB Security Group med inkommande anslutningar för HTTP och HTTPS. Konfigurera även om vår Web Security Group så att den inte längre har HTTPS öppet direkt till internet. Port 80 ska endast tillåta anslutningar genom ALB Security Group.

![alt text](image.png)

Lägg slutligen även till ID för security gruppen och våran public subnet B som Outputs. Hela koden finns kopierbar i natverk.yaml.

Detta ska deployas på en redan konfigurerad miljö för att inte förlora data av våran databas plus vi ska skapa image-kopior av våran webbserver.

Vi utgår från en konfigurerad miljö från förra veckan och gör sedan ändringarna i vår YAML-fil för nätverket. Därefter använder vi `--no-execute-changeset` för att verifiera att inga resurser tas bort, utan endast modifieras.

Verifiera sedan att allt har skapats korrekt när du deployar våran nya natverk yaml fil, exempelvis i vår VPC:s Resource Map och under Security Groups i EC2, så att ALB och vår Web SG har rätt kopplade inbound rules.

Sista verifieringen att det fungerar är detta kommando för att se om wordpresswebbsidan är avstängd, denna trafik ska inte komma fram då har våran nya säkerhetsgrupp på webbservern gått igenom:

```bash
curl -s -o /dev/null --connect-timeout 5 -w "%{http_code}\n" http://13.49.174.211/
```

## Image

Därefter ska vi skapa en image av vår `novatrix-webb` genom att markera instansen och gå till **Create image**.

Lägg till ett namn och markera sedan **Reboot instance**. Det är det enda vi behöver göra i detta steg.

![alt text](image-3.png)

Vänta sedan tills statusen är **Available** innan du fortsätter.

## Launch template

Denna image ska användas som bas för att skapa våra autoscaling kopior av våran instans. 
Så först behöver gi skapa en template. 

Gå till **Launch Templates** på ec2 och välj sedan **Create launch template**.

Där skapar jag en Launch Template med följande ändringar:

- **Name:** novatrix-web-it
- **Description:** WordPress web server from novatrix-web-v47
- **Auto scaling guidance:** Checked
- **Application and OS images:** novatrix-web-v47
- **Instance Type:** t3.micro
- **Key Pair:** novatrix-key
- **Network settings:** Don't include in launch template (Detta löser lastbalanseraren)
- **Security group:** novatrix-web-sg
- **Resource Tag:**
    - **Key:** Name
    - **Value:** Novatrix-web
    - **Resource Types:** instances
- **IAM Instance profile:** novatrix-ec2-s3-read
- **Detailed CloudWatch monitoring:** Enable (Fungerar bra för tester, men kostar extra så var försiktig.)

Tryck sedan på **Create**.

Ett vanligt misstag är att glömma skapa en ny AMI efter att miljön har rivits. Om du använder en gammal AMI kan den innehålla fel EFS-anslutning eller gamla lösenord. Ett alternativ är att använda User Data för konfigurationen.

## Target Group

Gå sedan till **Target Groups** under EC2 och skapa en Target Group.

Fyll sedan i följande:

- **Target type:** Instance
- **Name:** novatrix-web-tg
- **Protocol:** HTTP, port 80
- **VPC:** novatrix-vpc
- **Health checks:** `/wp-login.php`

Tryck sedan på Next genom stegen och slutligen på **Create target group**.

## Load Balancers

Navigera sedan till Load Balancers och tryck på Create.

Skapa en Application Load Balancer.

Följ sedan denna konfiguration:

- **Name:** novatrix-alb
- **Scheme:** Internet-facing
- **Load balancer IP address type:** IPv4
- **VPC:** novatrix-vpc
- **Availability Zones and Subnets:**
    - **eu-north-1a**
        - novatrix-public
    - **eu-north-1b**
        - novatrix-public-b
- **Security group:** novatrix-alb-sg (ta bort default)
- **Listeners:** HTTP, port 80
    - **Forward to target group:** novatrix-web-tg

Efteråt trycker vi på **Create**. Det finns även en Preview Code-knapp om du vill kunna göra detta via Console.

Vänta sedan tills State är **Active** innan du fortsätter.

Kör efteråt detta kommando då outputet används senare för att peka om WordPress till lastbalanseraren.

```bash
aws elbv2 describe-load-balancers --names novatrix-alb --query "LoadBalancers[0].DNSName" --output text
```

## Uppdatera WordPress

Hämta ditt lösenord från Secrets Manager för databasen.

Använd SSH till vår server. Sedan använder vi följande kommando för att ändra WordPress-inställningarna:

```bash
mysql -h <database endpoint connection> -u admin -p -e "UPDATE wordpress.wp_options SET option_value='http://<load balancer DNSname>' WHERE option_name in ('siteurl','home');"; echo "UPDATE klart"
```

Kontrollera sedan att det fungerade genom följande kommando
vilket ska visa samma https://<loadbalancerdnsname> som vi använde i förra kommandot. 
```bash
mysql -h <database endpoint connection> -u admin -p -e "SELECT option_name, option_value FROM wordpress.wp_options WHERE option_name IN ('siteurl','home');"
```

Detta exempel visar vad `home` och `siteurl` pekar på.

![alt text](image-4.png)

## Auto Scaling

Därefter ska vi gå till **Auto Scaling Groups**.

Välj **Create Auto Scaling group**.

- **Name:** novatrix-web-asg
- **Launch template:** novatrix-web-it
    - **Version:** Default

Gå vidare.

- **VPC:** novatrix-vpc
- **Availability Zones and Subnets:**
    - novatrix-public
    - novatrix-public-b

Gå vidare.

- **Attach to existing load balancer:** Choose from your load balancer target groups: novatrix-web-tg
- **Health checks:**
    - Turn on Elastic Load Balancing health checks
    - **Health check grace period:** (Ändra beroende på User Data kontra AMI-template.)

Gå vidare.

- **Desired capacity:** 2
- **Scaling limits:**
    - **Min desired capacity:** 2
    - **Max desired capacity:** 4
- **Automatic scaling:** Target tracking scaling policy
    - **Metric type:** Average CPU utilization
    - **Target value:** 50
    - **Instance warmup:** 300

Tryck sedan Next tills du kommer till Review-steget, där du sedan trycker på Create.

När gruppen kommer igång ska du kunna se att den startar instanser.

![alt text](image-5.png)

Du kan kontrollera status med följande kommando. Byt bara namn om det skiljer sig från din miljö.

```bash
TG_ARN=$(aws elbv2 describe-target-groups --names novatrix-web-tg --query "TargetGroups[0].TargetGroupArn" --output text); aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --query "TargetHealthDescriptions[].[Target.Id,TargetHealth.State]" --output table
```

Eller kontrollera Auto Scaling-gruppen, där det framgår vilka Availability Zones instanserna befinner sig i och deras status.

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names novatrix-web-asg --query "AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,HealthStatus,LifecycleState]" --output table
```

Vi kan även gå in på webbsidan och se att den fungerar utan att använda en direkt IP-adress. Istället använder vi den nya adressen via lastbalanseraren.

![alt text](image-6.png)

Efter vi har verifierat att allting fungerar och vi inte behöver fixa någonting mer betyder detta att vi inte längre behöver vår gamla webbserver. Därför kan vi köra följande skript, som tar bort webbservern från CloudFormation-stacken.

```bash
aws cloudformation deploy --template-file Uppdateradwebb.yaml --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=novatrix-key DataBucket=novatrix-data-03felsam-01 BackupBucket=novatrix-backup-03felsam --no-execute-changeset
```
Självklart är det no execute changeset så vi dubbelkollar allting inann vi deployar det.

Med kommandot från föregående vecka ser vi att webbservern kommer att tas bort.

![alt text](image-7.png)

## Belastningstest

För att testa att allting fungerar SSH:ar vi in på de två nya servrarna, där vi sedan startar följande kommando:

```bash
for i in 1 2; do timeout 15m yes > /dev/null & done; echo "Load Running for 15 minutres"
```
Detta kommer köra upp våra servrar till 100% cpu usage och säga åt våran auto scaling att starta nya instanser. 


För att senare stoppa belastningstestet kör vi följande kommando men bara efter vi har verifierat att allting fungerar.

```bash
pkill yes; echo "Load stopped"
```

Följande kommando kan senare användas för att se om monitoring av våra instanser är rätt uppsatt.
```bash
aws ec2 describe-instances --filters Name=tag:aws:autoscaling:groupName,Values=novatrix-web-asg Name=instance-state-name,Values=running --query "Reservations[].Instances[].[InstanceId,Monitoring.State]" --output text
```
 ### Verifiering 

Stresstestet kör igång!

![alt text](image-8.png)

Det märks på vårt alarm, som gör att en till instans skapas!

![alt text](image-9.png)

Och sedan ännu en!

![alt text](image-10.png)

Under tiden fungerar även vår webbsida, eftersom trafiken fördelas mellan de nya servrarna och avlastar de instanser som har hög belastning.

Vi kan även se att lösningen har redundans eftersom instanserna sprids över våra Availability Zones.

![alt text](image-11.png)

Slutligen när jag stänge av stresstestet märkte våran miljö att vi hade för många instanser igång så den börjar ta bort dom onödinga.

![alt text](image-12.png)

## Failover-test

För att göra vårat failover test ska vi köra följande kommando som kommer kolla om våran server är uppe varje 2 sekunder ungefär. På detta sättet ser vi hur länge servern blir nere och om det går som planerat borde det bara vara i några sekunder innan det byter till en annan instans.
```bash
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://novatrix-alb-513554954.eu-north-1.elb.amazonaws.com/; sleep 2; done
```

Vad vi kommer att göra är att starta skripten ha den i bakgrunden medans vi terminatar en av dom aktiva instanserna.

Här kan vi se hur servern går ner under några sekunder när jag gjorde det eftersom jag fick en 504 kod istället för en 200 kod. EFtersom 200 betyder lyckad request.

![alt text](image-13.png)


Här kan vi se hur våran Auto scaling också reagerar på att vi tog bort en instans och att den kör igång fler.
![alt text](image-15.png)



![alt text](image-14.png)

## Kostnadsprognos

För att uppskatta kostnaden för lösningen använder jag AWS Pricing Calculator. Jag jämför två scenarier: normal belastning och hög belastning, där Auto Scaling-gruppen kan skala ut när CPU-belastningen ökar.

Kalkylen bygger på de resurser som ingår i vår lösning och de antaganden som anges nedan. Kostnaden är en uppskattning och kan variera beroende på faktisk trafik, användning och val av resurser.

### Antaganden

| Resurs | Normal belastning | Hög belastning |
|---|---:|---:|
| Webbinstanser | 2 | 4 |
| Publika IPv4-adresser | 2 | 4 |
| Application Load Balancer | 1 | 1 |
| EFS och S3-lagring | 10 GB | 20 GB |
| Secrets Manager | 1 secret | 1 secret |
| Databas | 1 instans, Single-AZ | 1 instans, Single-AZ |

Webbinstanserna använder `t3.micro`. Auto Scaling-gruppen har två instanser som minimum och kan skala upp till fyra instanser. Skalningen sker baserat på genomsnittlig CPU-användning med ett målvärde på 50 %.

Databasen körs i Single-AZ. EFS och S3 uppskattas använda 10 GB vid normal belastning och 20 GB vid hög belastning.

### Månadskostnad

| Scenario | Beräknad kostnad per månad |
|---|---:|
| Normal belastning (2 instanser) | 107,38 USD |
| Hög belastning (4 instanser) | 133,45 USD |

Kostnaderna är hämtade från AWS Pricing Calculator och baseras på de resurser och antaganden som har angetts i kalkylen.

### Vad driver kostnaden?

De största kostnadsposterna i lösningen är de resurser som körs kontinuerligt, framför allt databasen, webbinstanserna och Application Load Balancer.

- **EC2:** Kostnaden ökar när Auto Scaling startar fler instanser. Vid hög belastning används upp till fyra webbinstanser istället för två. Det antas att dessa 4 instanser körs 24/7 för maxpris. 
- **Application Load Balancer:** Den är aktiv hela tiden och har en grundkostnad samt en kostnad som kan påverkas av trafik och användning. Så detta är nog den mest varierande kostnaden.
- **RDS:** Databasen körs hela tiden och är en betydande kostnad. Eftersom den är Single-AZ har vi inte kostnaden för en extra standby-instans i en annan Availability Zone.
- **Publika IPv4-adresser:** Varje instans har en publik IPv4-adress enligt kalkylens antaganden. Därför ökar kostnaden när antalet instanser ökar.
- **EFS och S3:** Kostnaden påverkas av hur mycket data som lagras och vilken lagringsklass som används men kommer att växa över tid.
- **Secrets Manager:** Secrets kostar att använda och lagra, även om antalet secrets är begränsat men denna miljö har bara en så länge vilket gör att detta inte spelar någon roll just nu.

### Single-AZ jämfört med Multi-AZ för databasen

Databasen är i nuläget konfigurerad med Single-AZ. Det innebär att den inte har en standby-databas i en annan Availability Zone.

Om vi skulle använda Multi-AZ skulle vi få ökad tillgänglighet för databasen, men också en högre kostnad eftersom AWS behöver tillhandahålla ytterligare databasresurser för standby-lösningen.

Multi-AZ skulle därför förbättra tillgängligheten för databasen, men den kostnaden är inte inkluderad i den nuvarande kalkylen. men uppskattning skulle vara ungefär 50€ om vi kopierar den databas vi har nu.

### Vad ingår inte i kalkylen?

Kalkylen är en uppskattning och ska inte ses som ett exakt pris för alla användningsscenarier.

Faktiska kostnader kan påverkas av:

- Hur mycket trafik webbsidan får.
- Hur mycket data som skickas ut från AWS till internet.
- Hur länge Auto Scaling-gruppen kör fyra instanser.
- Hur mycket lagring EFS och S3 faktiskt använder.
- Om databasen behöver större kapacitet.
- Om databasen i framtiden uppgraderas till Multi-AZ.
- Eventuella extra kostnader för övervakning och CloudWatch.

### Slutsats kring kostnaden

Vid normal belastning uppskattas lösningen kosta **107,38 USD per månad**. När Auto Scaling skalar ut till fyra instanser uppskattas kostnaden till **133,45 USD per månad**.

Den största skillnaden mellan scenarierna är att antalet webbinstanser och publika IPv4-adresser ökar. Samtidigt ligger databasen och lastbalanseraren kvar som kontinuerliga kostnader.

Auto Scaling förbättrar tillgängligheten och ger möjlighet att hantera högre belastning, men innebär också att kostnaden kan öka när fler instanser används.

AWS Pricing Calculator:

https://calculator.aws/#/estimate?id=c8d1bce70a800325efb9c54805f80ef058b0bf52
