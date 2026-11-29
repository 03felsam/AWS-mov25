# V46 – CloudFormation och stackhantering

**Av:** Felix Samuelsson  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Prepp

### Viktiga saker att veta

Även om du använder klara skriptar validera alltid innan du deployar. 
Exempel på validering är
````
aws cloudformation validate-template --template-body file://webb.yaml 
````

Allt vi skapar går att se i CloudFormation i AWS konsollen.

Vi kommer att köra skript som skapar en stack vilket kommer skapa allting som är i yaml filen. Dessa stacks om de failar behöver du använda följande kommando för att ta bort den gamla och sedan kan du starta om. 

```bash
aws cloudformation delete-stack --stack-name novatrix-demo; echo "borttagning startad"
```

Det vi ska göra är att konfigurera tre olika stackar för att kunna bygga vår miljö nämnligen nätgverk, data och webb.

Om du vill ta bort miljön sedan igen så ska du ta bort först **Webb** sedan **Data** och slutligen **Nätverk** för att allting ska tas bort i rätt ordning.

## Ta bort den manuella miljön

För att kunna använda CloudFormation får vi inte ha resurser med namn som krockar med det vi vill skapa. Därför ska vi ta bort allt som vi tidigare skapade manuellt.

Vi tar bort resurserna i följande ordning så att det inte uppstår några problem. 

Men det viktigaste är **Vi behåller våra S3-buckets med backup i, som vi skapade förra vecka**

Resten tar vi bort i denna ordning:

1. Ec2 Instans
2. Databas (RDS)
3. Elastic File System (EFS)
4. Subnet Groups
5. VPC
6. `novatrix-ec2-s3-read`-rollen

Sedan använder vi våra tre YAML-filer för att skapa våran miljö.

## Skapa miljön

### Deploya nätverk

Detta är kommandot jag använde för att deploya nätverket. Mallen är parametriserad så att det går att använda andra namn än Novatrix om man vill ändra det.

```bash
aws cloudformation deploy --template-file natverk.yaml --stack-name novatrix-natverk --parameter-overrides MyIp=$(curl -s https://checkip.amazonaws.com)/32
```

Vänta tills den föregående stacken är helt klar innan du startar nästa.

### Deploya Data

Data-stack tar extra tid eftersom den skapar en databas. Det kan ta upp till 10 minuter.

```bash
aws cloudformation deploy --template-file data.yaml --stack-name novatrix-data
```

### Deploya Webb
Det viktiga med denna deploy är att du måste ha namnen på dina buckets och namnet på ditt Key pair i azure.
```bash
aws cloudformation deploy --template-file webb.yaml --stack-name novatrix-webb --capabilities CAPABILITY_NAMED_IAM --parameter-overrides KeyName=novatrix-key DataBucket=novatrix-data-03felsam-01 BackupBucket=novatrix-backup-03felsam
```

Här är alla mina skapade stacks!

![alt text](image-2.png)

Kom ihåg att om det går fel och du får en error kan dubehöva ta bort stacken med kommandot tidigare i guiden. 

### Hämta Outputs från en stack

För att få ut Outputs från den stack du väljer använder du följande kommando. Outputs används för konfiguration. I detta fall hämtar vi från `novatrix-webb`, men samma sak kan göras från exempelvis Data-stacken.

```bash
aws cloudformation describe-stacks --stack-name novatrix-webb --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table
```

Här är ett exempel på Outputs från Webb-stacken!

![alt text](image-3.png)

Här är då startpunkten efter att vi har konfigurerat vår miljö. Då vi ska knofigurera och starta wordpress.

![alt text](image-4.png)

Konfigurationen av WordPress är densamma som i föregående uppgift. Hämta bara din DB Endpoint från Outputs och ange den som Database Host.

Verifieringen görs på samma sätt som i vecka 45. Vi laddar upp en bild på webbsidan och använder sedan kommandon för att kontrollera att den finns i databasen och att allt är korrekt kopplat.

![alt text](image-5.png)

## Uppdatera databastaggar

För att verifiera att databasen kan uppdateras ska vi gå till databasen och lägga till en tagg. Detta är för versionshantering.

Du kan även hitta vilka inställningar som inte går att ändra på databasen utan att återskapa den. Detta kan du hitta på AWS dokumentationssida senare under Tips and Tricks.

```yaml
Tags:
    - Key: Course
      Value: MOV25
```

Använd sedan följande kommando för att itne trycka igenom changes direkt utan granska dom innan de gå i effekt:

```bash
aws cloudformation deploy --template-file data.yaml --stack-name novatrix-data --no-execute-changeset
```

På så sätt kan vi se om den kommer att uppdateras på rätt sätt!

![alt text](image-6.png)

Som vi kan se här finns vår tagguppdatering.

Här ser vi att `Course` har blivit uppdaterad.

![alt text](image-7.png)

För att se vad ett --no-execute-changeset komemr att ändra kan du köra fäljande kommando.
````
CS=$(aws cloudformation list-change-sets --stack-name novatrix-webb --query "Summaries[0].ChangeSetName" --output text); echo "CS=$CS"; aws cloudformation describe-change-set --stack-name novatrix-webb --change-set-name "$CS" --query "Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]" --output table
````

## Tips and Tricks

- **`--parameter-overrides`** – Ändrar parametrar i skripten.
- **`!Ref`** – Ger en parameter dess värde. `Ref` på en resurs ger oftast dess ID.
- **`!Sub`** – Sätter ihop text med värden, exempelvis `${Prefix}-vpc`.
- **`!GetAtt`** – Hämtar en egenskap som inte är ID:t.
- **`Export`** – Exporterar ett värde med ett namn som andra stackar kan läsa.
- **`ImportValue`** – Hämtar ett värde från en export.
- **Pseudoparametrar och `!GetAZs`** – Ger regionens Availability Zones och används för att göra templates användbara i andra regioner.
- **AMI** – Skiljer sig mellan regioner och ändras ofta. Därför bör den parametriseras.
- **Change Sets** – Visar vad en deploy skulle göra, exempelvis Add, Modify eller Remove per resurs. Det kan även visa om resurser behöver byggas om.
- **Updates Requires** – På resursens dokumentationssida visar vad som krävs för en uppdatering och om objektet behöver återskapas helt eller bara uppdateras.
- **Rollback** – Om något misslyckas rullar CloudFormation tillbaka ändringarna.
- Används för att ta bort stacken i rätt ordning:

```bash
aws cloudformatino delete-stack --stack-name namnet
```

- **cfn-lint** – Ett verktyg i VS Code som hittar många fel vid validering jämfört med andra verktyg.
- Vi kommer att använda **Secrets Manager** för vissa lösenord. Det medför en viss kostnad, vilket vi behöver vara medvetna om.

Här är länken till dokumentationen:

https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpc.html
