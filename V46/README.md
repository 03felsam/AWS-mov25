# V46

**Av Felix Samuelsson**  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## YAML Basics
YAML använder vi för att skriva denna miljö 

Nyckel,kolon, mellanslag, värde
- Type: AWS::EC2::VPC

indrag med mellanstag (aldrig tabb) oftast två

listor med bindestreck
- -Key: Name

Kommentarer med #

Text med kolon eller # sätts inom citattecken

Cloudformation tar inte över befintliga resurser den äger bara det som den själv ahr skapat, andbybggda resurser med samma nman krockar

Dock finns det import av befintliga resusrer men allt stöds inte 

Demomiljö 1:
validate
````
aws cloudformation validate-template --template-body file://forsta-temlplate.yaml
````

Bash kommando
````bash
aws cloudformation deploy --template-file file://forsta-temlplate.yaml --stack-name novatrix-demo
````
Powershell kommando
````powershell
aws cloudformation deploy --template-file .\forsta-temlplate.yaml --stack-name novatrix-demo  
````

kör två gånger om det fungerar!
andra gången ska det inte skapa någonting
![alt text](image.png)

För att se resultat kan du kolla i antingen VPC för det vad det vi skapade eller cloudformation för att se allting cloudformation har skapat.

## Tips and tricks


- --parameter-overrides: Ändrar parametrar i scripten!

- !Ref : Ger en parameter dess värde, ref på en resurs ger oftast dess id

- !Sub : Sätter ihop text med värden: ${Prefix}-vpc
- !GetAtt : hämtar en genskap som inte är id:t 
- Export : get värdet ett namn som andra stackar kan läsa.
- ImportValue : hämtar från export
- Pseudoparametrar och !GetAZs : ger regioners availability zones och används för att göra templates användbara i andra regioner.
- AMI skiljer sig mellan regioner och ändras oftas så borde paramatiseras 
- Change Sets : visar vad en deploy skulle göra, antingen typ add modify eller remove per resurs och kan bygga om resursers på nytt.
- Updates requires på typens sida i dokumentationensäger vad som orsakar ett objekt att behövas byggas om helt eller bara uppdateras.
- Rollback : MIsslyckas något rullar Cloudformation tillbaka   

Anvönds för att ta bort stackeni rätt ordning 
````
 aws cloudformatino delete-stack --stack-name namnet
````
- cfn-lint i VS code hittar mycket ver i validering jämfört med de andra. 

- Vi kommer använda Secret manager för vissa lösenord och kostar lite i kostnadstänket så vi är aware. 

Här är länken till dokumentationen!
https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpc.html

## Deploy parametrad

````
aws cloudformation deploy --template-file parametrar.yaml --stack-name novatrix-demo --parameter-overrides Prefix=novatrix-param
````

````
aws cloudformation describe-stacks --stack-name novatrix-demo --query "Stacks[0].Outputs" --output table
````
Lägg till en extra tagg som är 
- Key: Course
    Value: MOV25
kör vi en likadan deploy som tidigare med --no-execute-changeset kommer den att visa vilka ändringar som kommer köras
````
aws cloudformation deploy --template-file parametrar.yaml --stack-name novatrix-demo --no-execute-changeset
````
När du kär detta kommando får du ett tilll kommando du kan köra för att se allting som kommer skapas
![alt text](image-1.png)

Du kan även se detta i CloudFormation genom att gå på Stack -> **Change sets** så kan du se allting men du kan få samma view som kommandot tidigare genom att kolla i **JSON Changes**

och Du kan launcha det från konsollen genom att trycka på **Execute Change Set** uppe i högra hörnet!


För att ta bort stacken kör följande(om du inte lägger till en echo kommer du inte få veta någonting): 
````
aws cloudformation delete-stack --stack-name novatrix-demo; echo "borttagning startad"
````

Vad vi kommer göra är att konfigurera 3 olika stackar för att kunna bygga våran mijö. För enklare hantering och enklare development.

## Ta bort manuell miljö

För att kunna använda cloudformation kan vi inte ha krockande namn så vi ska ta bort allting vi skapade manuellt.

I denna ordning tar jag bort det 

**VI HAR KVAR VÅRA S3 BUCKETS MED BACKUP I**

Resten tar vi bort i denna ordning
1. Instans 
2. Databas (rds)
3. Elastic File system
4. Subnet groups(at database place)
5. VPC
6. Novatrix-ec2-s3-read role


Sedan använder vi våra 3 yaml filer

andreas använder denna koden för hans nätverk yaml
````
aws cloudformation deploy --template-file <name> --stack-name novatrix-natverk --parameter-overrides MyIp=$(curl -s https://checkip.amazonaws.com)/32
````



Andreas command för webb

````
aws cloudformation deploy --template-file <name> --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=din-nyckel Databucket=novatrix-data-80andsve-01 BackupBucket=novatrix-backup-80andsve-01
````

För att få ut lösenordet för ditt databas
````
aws secretsmanager get-secret-value --secret-id arn: <> --query SecretString --output text
````

Vad jag använde för att deploya
````
aws cloudformation deploy --template-file natverk.yaml --stack-name novatrix-natverk --parameter-overrides MyIp=83.251.180.30/32 
````
Deploya webb
````
aws cloudformation deploy --template-file webb.yaml --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=novatrix-key DataBucket=novatrix-data-03felsam-01 BackupBucket=novatrix-backup-03felsam 
````

Få ut outputs för vilken stack du väljer, i detta faller är det novatrix webb men används också för data till exempel
````
aws cloudformation describe-stacks --stack-name novatrix-webb --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table
````

![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)


Konfigurera Wordpress är samma som förut få bara din DBendpoint output och sätt den på database host 


Verifiering är likadant som vecka 45 med att ladda upp en bild på webbsidan och sedan använda kommandon för att se så den finns i databasen och är kopplad.
![alt text](image-5.png)

Sedan för att verifiera att den kan uppdateras ska vi gå till databasen och adda taggen

````
Tags: 
    -Key: Course
    Value: MOV25
````