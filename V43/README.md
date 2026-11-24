# V43 – Konfiguration av IAM

**Av Felix Samuelsson**  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Skapa användare

För att hantera behörigheter i AWS använder vi tjänsten **IAM (Identity and Access Management)**. Här kan vi skapa användare, grupper och roller samt bestämma vilka resurser de har åtkomst till.

Vi börjar med att söka efter IAM i AWS-konsolen. När vi skapar en ny användare behöver vi konfigurera namn och inloggningsuppgifter.

För att skapa ett administrativt konto använder vi alternativet **Provide user access to the AWS Management Console**.

Därefter kopplar vi en policy direkt till kontot. I det här fallet använder vi **Administrator access**, vilket ger användaren omfattande behörigheter i AWS.

![alt text](image.png)

När kontot har skapats får du en inloggningslänk med ett ID-nummer. Använd denna information för att logga in på det nya kontot.

När du har loggat in bör du konfigurera MFA (Multi-Factor Authentication) genom att gå till **Security credentials**. MFA ger ett extra lager av säkerhet vid inloggning.

Gå sedan tillbaka till root-kontot.

Sök efter **Account** och skrolla ned till **IAM user and role access to billing information**. Aktivera detta för att kunna se faktureringsinformationen från ditt administratörskonto.

Konfigurering och användning av ett administrativt konto är mycket säkrare än att använda root kontot och är anledningen att detta görs.

![alt text](image-1.png)

## Policies

Policies används för att styra vilka åtgärder en användare, grupp eller roll får utföra i AWS. I detta steget följer vi principen **Least Privilege**, vilket innebär begränsa användares access till så lite som möjligt.

För att kunna applicera least privilege måste vi förstå att det finns olika typer av policies:

**Managed policy**
- En fristående och återanvändbar policy som kan kopplas till flera användare, grupper eller roller.

**AWS managed**
- Färdiga policies som tillhandahålls och underhålls av AWS.

**Customer managed**
- Egna policies som du skapar och namnger själv. Dessa ger större kontroll över vilka behörigheter som delas ut.

**Inline policy**
- En policy som är inbyggd direkt i en enskild användare, grupp eller roll.

### Planerade användarroller

För uppgiften ska vi skapa två olika användarroller för Novatrix:

- **Drift:** Ska kunna hantera servrar genom att exempelvis ändra konfigurationer och starta om dem.
- **Utveckling:** Behöver kunna titta på och testa delar av miljön, men ska inte ha administrativa rättigheter.

För att hantera behörigheterna på ett smidigt sätt skapar vi användaren `dev-erik` utan några direkta permissions. I stället kommer vi att hantera användarens behörigheter genom grupper.

Jag går till **IAM user groups** och skapar en grupp som jag döper till `utvecklare`. I det här steget lägger jag inte till några användare eller permissions direkt.

Därefter lägger vi till policyn **AmazonS3ReadOnlyAccess** på gruppen genom att trycka på **Attach policies**.

![alt text](image-3.png)

Den här policyn ger gruppens medlemmar läsbehörighet till S3. Det innebär att de kan lista och läsa information från S3, men inte skapa eller ändra resurser på samma sätt som en användare med skrivbehörighet.

## Skapa S3-bucket

För att kunna testa behörigheterna och verifiera våran nyskapade grupp behöver vi skap en S3-bucket. Vi skapar den genom att gå till S3 i AWS-konsolen och sedan till **General purpose buckets**.

![alt text](image-2.png)

Därefter trycker du på skapa och därefter är det enda du behöver ändra i det här steget att **Block Public Access** är ikryssat och att bucketen har ett unikt namn.

I denna bucket kan du ladda upp filer samt se och hantera det som är lagrat där.

![alt text](image-4.png)

Under **Upload** fliken finns det en destination path till vår bucket. Denna sökväg kommer vi att använda i våra policies så spara den.

![alt text](image-5.png)

### Verifiera gruppens behörigheter

För att verifiera behörigheterna behöver vi skapa och logga in som en ny användare `dev-erik`. `dev-erik` kommer skapas på tidigare sätt utan en attached policy utan kommer istället läggas in i våran Utveckling grupp och ärva sina rättigheter. Slutligen ska vi även på `dev-erik's` konto navigera till **S3**.

Under **General purpose buckets** kan vi kontrollera om användaren kan skapa en ny bucket. Det ska användaren inte kunna göra med den tilldelade läspolicyn. Däremot ska användaren kunna lista buckets.

![alt text](image-9.png)

Man kan även kontrollera vad en policy innebär i JSON-format genom att navigera till **Access Management** och sedan **Policies**.

Välj den policy du vill undersöka och byt till **JSON view**. Här är ett exempel baserat på **AmazonS3ReadOnlyAccess**:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*",
                "s3:Describe*",
                "s3-object-lambda:Get*",
                "s3-object-lambda:List*"
            ],
            "Resource": "*"
        }
    ]
}
```


## Skapa role

Nu ska vi skapa en IAM-roll som gör det möjligt för en AWS-tjänst att få behörighet till en annan tjänst.

I vårt exempel ska en EC2-instans kunna läsa information från en S3-bucket. På så sätt behöver vi inte lagra några permanenta åtkomstnycklar på själva instansen.

Detta gör vi genom att gå till IAM och sedan till **Roles**, där vi skapar en ny roll.

Vi använder följande val:

- **Trusted entity type:** AWS service
- **Use case:** EC2
- **Managed policy:** Enklast är att använda den färdiga policyn **AmazonS3ReadOnlyAccess**. <br/> För en mer begränsad kontroll kan vi skapa en egen policy som endast ger åtkomst till vår specifika bucket.

Här är vår JSON för rollen vi skapade:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "sts:AssumeRole"
            ],
            "Principal": {
                "Service": [
                    "ec2.amazonaws.com"
                ]
            }
        }
    ]
}
```
## Lägg till roll på dator

För att EC2-instansen ska kunna använda rollen behöver vi koppla den till instansen. Detta gör vi genom att gå på **Actions** -> **Security** -> **Modify IAM role**

![alt text](image-6.png)

Där modifierar vi instansens inställningar och lägger till Novatrix-rollen som vi precis skapade.

När rollen är kopplad kan vi testa åtkomsten till vår S3-bucket från EC2-instansen.

```
aws s3 ls s3://novatrix-data-03felsam-01
```

![alt text](image-7.png)

![alt text](image-8.png)

Här verifierar vi att instansen kan nå bucketen med hjälp av IAM-rollen. Vi kontrollerar även att instansen inte har behörighet att utföra andra åtgärder än de som tillåts av policyn.

## IAM som kod

Det här avsnittet används inte av mig i denna uppgiften men är en notering för framtida användning. Med AWS CLI kan vi skapa och hantera IAM-resurser direkt genom kommandon i stället för att använda AWS-konsolen.

### Skapa användare

```
aws iam create-user --user-name dev-erik
```

### Skapa grupp

```
aws iam create-group --group-name utveckling
```

### Lägg till användare i grupp

```
aws iam add-user-to-group
```

Kan köras som ett helt kommando:

```
aws iam add-user-to-group --user-name dev-erik --group-name utveckling
```

### Koppla policies till grupp

Hitta ARN-länken för att välja vilken specifik policy som ska användas.

```
aws iam attach-group-policy --group-name utveckling --policy-arn <arn>
```

### Skapa egen policy i CLI

```
aws iam create-policy --policy-name novatrix-s3-read --policy-document <sökväg till JSON>
```

### Skapa roll

```
aws iam create-role --role-name novatrix-ec2-s3-read --assume-role-policy-document <sökväg till JSON>
```

### Granska det vi har skapat med kod

Lista roller:

```
aws iam list-roles
```

Se en rolls policies:

```
aws iam list-attached-role-policies
```

Ta bort en koppling:

```
aws iam detach-role-policy
```