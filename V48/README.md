# V48 

**Av:** Felix Samuelsson  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Cloudwatch

Sök på cloudwatch och sök på classic metrics

På browse ska vi hitta ec2 och sedan trycka på By autoscaling group.
hitta CPUutilization där du kan använda den i graphed metrics för att se användingen

Hitta lastbalanserarens mätvärden och spara numren på sista biten av koden du får ut.
````
aws elbv2 describe-load-balancers --names novatrix-alb --query "LoadBalancers[0].LoadBalancerArn" --output text
````

classic metrics -> browse ApplicationELB -> per AppEL per TG metrics sök sedan på de sista nummren Välj request count och ändra statistic till sum, Gå sedan tillbaka och lägg också till target response time som ska vara på average.

Gå sedan tillbaka och välj healthy host count och unhealthy hostcount som båda ska vara på maximum.

Slutligen kan vi se allting som händer 
![alt text](image.png)

## Cloudwatch agenten

Vi måste lägga till så våran novatrix-ec2-s3-read roll kan nå våran cloudwatch serverpolicy genom att lägga till denna raden.
![alt text](image-1.png)

Deploya detta med no execute changeset och verifiera att vårn roll som vi ändrar har modify på sig och inte replace
````
aws cloudformation deploy --template-file Uppdateradwebb.yaml --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=novatrix-key DataBucket=novatrix-data-03felsam-01 BackupBucket=novatrix-backup-03felsam --no-execute-changeset

````
Verifiera sedan med detta

````
CS=$(aws cloudformation list-change-sets --stack-name novatrix-webb --query "Summaries[0].ChangeSetName" --output text); echo "CS=$CS"; aws cloudformation describe-change-set --stack-name novatrix-webb --change-set-name "$CS" --query "Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]" --output table

````
Om det det står modify webrole false borde allting fungera!
![alt text](image-2.png)

executa sedan changesetttet med följande kommando
````
aws cloudformation execute-change-set --stack-name novatrix-webb --change-set-name "$CS" && aws cloudformation wait stack-update-complete --stack-name novatrix-webb && echo "novatrix-webb UPDATE_COMPLETE"
````

För att verifiera
````
aws iam list-attached-role-policies --role-name novatrix-ec2-s3-read --query "AttachedPolicies[].PolicyName" --output table
````
Om CloudWatchAgentServerPolicy poppar upp fungerar allting

Sök på parameter store
och sedan på Create parameter med följande specifikationer

- Name: AmazonCloudWatch-novatrix
- Tier: Standard
- Type: String
- Data type: text
- Value: kopiera våran agent-config.json fil på fältet,  Den kommer även fårga om du vill använda json i en popup tryck på use without type annars behöver du betala extra.
![alt text](image-3.png)

Sedan kan du skapa parametern!

För att verifiera att allting fungerar kör följande kommando
````
aws ssm get-parmeter --name AmazonCloudWatch-novatrix --query "Parameter.[Name,Version,Value]" --output text | head -5
````
em den funkar och har någon data is sig ska du få detta som svar vilket visar att den har data i sig, eller någontign
![alt text](image-4.png)

## Skapa loggrupper

Cloudwatch -> log management -> create log group

Skapa grupper med namnet i våran agent-config

alltså 
- log group name: /novatrix/httpd/access
- retention: 14 dagar

och en till 
- Log group name: /novatrix/httpd/error
- retention : 14 dagar

## New launch template
Gå till launch templates och välj den vi har skapat tidigare, välj actions -> modify(create new version)

Sätt en description : Cloud watch agent
Source template : 1(default)


gå till advanced och sedan user data och lägg till

````
#!/bin/bash
dnf install -y amazon-cloudwatch-agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config \
-m ec2 -s -c ssm:AmazonCloudWatch-novatrix
````

skapa sedan denna template

gå till actions på våran launch template och set default version till 2

Därefter ska vi navigera till våran auto scaling group och edita våran launch template så denblir version 2. Det fungerar även att sätta den till Default vilket automatisk hämtar rätt verision från våran launch template.

## Instance Refresh
Gå till instance refresh fliken på våran Auto scaling group
Välj Terminate and launch
Healthy Percentage = 50% och sedan start refresh

Detta kommer ta ungefär 10 minuter men vad du gör är att gå till våran Autoscaling group och sedan till Instance Refresh. Tryck sedan på skapa instance refresh och ändra healthy procentage från 90 till 50. Därefter starta instance refresh

om allting går som planerat kommer instanserna starta om och få med våran nya user data fil som kommer att köras och det kommer dyka upp en ny flik på cloudwatch som heter CWAgent. Där vi kan då se vilken data vi har och att länkningen mellan våran instans och cloudwatch fungerar. 

![alt text](image-5.png)
 

Våran uppsättning fixar även logs! i Logs managemtent i våran Log groups finns det nu logstreams fårn våra datorer som är länkade!

## Log Analytics
gå till log analytics

Där vi väljer villken log group vi vill söka i och själva search querys finns att hitta i log-insights.txt filen 

## larm

### SNS
Gå till amazon simple notificvatoin service 
Sätt ett topic namne jag valde novatrix-larm
välj sedan next step

- Details:  standard
- Name: novatrix-larm
tryck sedan på create topic

Tryck sedan på create subscription
- Protocol : email
- Endpoint: jag skriver i mitt skolmail 
Tryck sedan på create subscription
Därefter måste du confirma ett mail du får för att alarmet ska fungera och seda är den igång!

### CPU Grupplarm
Gå till cloudwatch och sedan alarms
Där du skapar ett alarm
- Datasource : Metrics
- Type: classic
- Select metric: EC2-> By auto scaling group -> CPU utilization
- AutoScalingGroupName : novatrix-web-asg
    - Statistic: Average
    - Period 5 MInutes
    - Threshold Type: Static
        - Whenever cputilization is great than 70 

Tryck next
- Alarm State trigger: in alarm
- Send a notification to the following SNS topic: Select and existing SNS topic
- Send a notification to: novatrix-larm

Tryck Add notification
- Alarm State trigger: OK
- Send a notification to the following SNS topic: Select and existing SNS topic
- Send a notification to: novatrix-larm

Tryck next
- Alarm name: novatrix-cpu-hog
- Alarm description: Average CPU in the web group is high check scaling and Activity

Tryck next och sedan Create

Därefter kommer du få vänta tills den blir status OK och få ett mail. 

## Minne larm

- Datasource : Metrics
- Type: classic
- Select metric: CWAgent -> AutoScalingGroupName -> mem_used_percent
- AutoScalingGroupName : novatrix-web-asg
    - Statistic: Maximum
    - Period 5 MInutes
    - Threshold Type: Static
        - Whenever mem_used_percent is greater than 85 

Tryck next
- Alarm State trigger: in alarm
- Send a notification to the following SNS topic: Select and existing SNS topic
- Send a notification to: novatrix-larm

Tryck next
- Alarm name: novatrix-minne
- Alarm description: used memory for web instans is greater than 85% 

Tryck next och sedan Create

### Disk used %

- Datasource : Metrics
- Type: classic
- Select metric: CWAgent -> AutoScalingGroupName -> disk_used_percent
- AutoScalingGroupName : novatrix-web-asg
    - Statistic: Maximum
    - Period 5 MInutes
    - Threshold Type: Static
        - Whenever disk_used_percent is greater than 85 

Tryck next
- Alarm State trigger: in alarm
- Send a notification to the following SNS topic: Select and existing SNS topic
- Send a notification to: novatrix-larm

Tryck next
- Alarm name: novatrix-disk
- Alarm description: used diskpace for web instans is greater than 85% 

Tryck next och sedan Create

### UnHealthy hosts

- Datasource : Metrics
- Type: classic
- Select metric: ApplicationELB -> Per AppELB, per TG Metrics -> Sök sedan på din lastbalancerares arn genom kommandot vi använde först och hitta UnHealthyHOstCount från den specifika loadbalancern. 
- AutoScalingGroupName : targetgroup/novatrix-web-tg/
    - Statistic: Maximum
    - Period 1 MInutes
    - Threshold Type: Static
        - Whenever UnHealthyHOstCount is greater than 1
        - Additional Configuration: 
            - Datapoints to alarm:  3 out of 3
            - Treat missing data as good (not breaching threshold)

Tryck next
- Alarm State trigger: in alarm
- Send a notification to the following SNS topic: Select and existing SNS topic
- Send a notification to: novatrix-larm

Tryck next
- Alarm name: novatrix-unhealthy
- Alarm description: Unhealthy hosts have been detected!

Tryck next och sedan Create

## Verifiera Larm


````
aws cloudwatch set-alarm-state --alarm-name novatrix-cpu-hog \
    --state-value ALARM --state-reason "Test av larmkedjan"
````
DEtta skickar ett mail till oss som vi kan se här med anledningen test av larmkedjan 
![alt text](image-6.png)

och det visas även i våran portal
![alt text](image-7.png)

## Dashboard
Det är ett fåtal dashboards man får gratis men kosta om du har många

Gå till cloudwatch -> dashboards -> create dashboard
Jag döper min till novatrix-drift

När du kommer till widgets lägger vi in bara saker fårn cloudwatch, detta gör vi på Datatype: alarms, och sedan alarm status, next, där vi sedan väljer allting vi skapade
![alt text](image-8.png)

Efter du har skapat upp detta tryck på save och sedan den svata plustecknet bredvid save. Därefter lägger vi till Line och hittar allting i våra metric graphs. Alltså 

- EC2-> By auto scaling group -> CPU utilization med average som val 

- CWAgent -> AutoScalingGroupName -> disk_used_percent och mem_used_percent som visar maximum

- ApplicationELB -> Per AppELB, per TG Metrics -> Sök sedan på din lastbalancerares arn, och sedan välj UnHealthyHostCount med Maximum

- Välj Number istället för line graph, och sedan All -> application ELB -> Per AppELB metrics -> sök på lastbalncerarens ARN och hitta RequestCount, Detta vill vi ha sum på varje 60sek.

Så ser det slutligen ut såhär!
![alt text](image-9.png)

## Skapa funktion

Sök på lambda
tryck påp create an event function

Vi kommer konfigurera det på detta sättet
- Author from scratch
- Function name: novatrix-sajtkoll
- Runtime source: aws_managed runtimes
- Runtime: Python 3.12

tryck sedan på create event function

När den är skapad går vi till Code tabben och klistrat in hela innehållet i sajtkoll.py och tryck sedan på deploy

Gå sedan till Configuratoin och editgeneral configuration där vi ändrar timeout tiden från 3 sekunder till 20 sekunder och sparar.

Gå sedan till enviroment vaiable där ni lägger in SITE_URL som key och http länken till eran sida som value

 Sedan lägger ni även till SITE_NAME med value novatrix 

 ![alt text](image-10.png)

 ## Rättighet och Test

 Gå till permissions
 Tryck på Role name, Den borde heta novatrix-sajtkoll-role-(random bokstäver)

 Kopiera inline Policy on the functions role som ligger som en kommentar på sajtkoll.py 

tryck på add permissions create inline policy

Där du sedan går till JSON format och klistrar in inline policy som vi precis kopierade
![alt text](image-11.png)
Så!

Därefter trycket vi pånästa och döper den till put-metric som du därefter trycker på create policy

### Verifiering och retention
Gå tillbaka till våran sajtkoll och tryck på test fliken och sedan på test knappen så får du ett svar om den fungerade eller inte.
![alt text](image-12.png)

Gå sedan till tabben Monitoring och tryck på knappne View cloudwatch logs. 

När du kommer till loggruppen trycker du på actions och retention settings och ändrar det till två veckor

### Schema och larm

På våran sajtkoll tryck på add trigger, lägg eventbridge som den första skapa sedan en ny rule

- Rule name: novatrix-sajtkoll-schema
- Schedule expression: rate(5 minutes)

tryck sedan på add

Gå sedan till cloudwatch -> alarms och skapa ett alarm

Denna gången vi väljer metric finns Novatrix site check där du går in och väljer Available. Med statistic Minimum och static ska vara mindre än 1. Och på additional configuration ska vi välja datapoints to alarm 2 out of 2 och treat missing data as bad.

Skicka sedan den till novatrix larm som vanlig och döp den til novatrix-sajtkoll.

Gå sedan till våran dashboard och tryck på edit och lägg till våran nyskapade sajtkoll