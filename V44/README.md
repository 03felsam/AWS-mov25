# V44 – Konfiguration av VPC och nätverkssäkerhet

**Av Felix Samuelsson**  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Mål

Målet med denna uppgift är att skapa ett säkert och segmenterat nätverk i AWS med hjälp av ett Virtual Private Cloud (VPC).

Vår nätverkslösning ska innehålla:

- Ett VPC som samlar Novatrix nätverksresurser.
- Ett publikt subnät för webbservern.
- Två privata subnät som förberedelse för kommande databas.
- En Internet Gateway kopplad till VPC:t.
- En route table som styr trafiken för det publika subnätet.
- Security Groups och Network ACLs för att begränsa nätverkstrafiken.

Genom att separera publika och privata resurser får vi bättre kontroll över vilka delar av miljön som är tillgängliga från internet.

## Guide

### Skapa VPC

Sök på **VPC** i AWS-konsolen och gå in på tjänsten. Tryck sedan på knappen **Create VPC**.

Välj alternativet **VPC only**. Det innebär att vi först skapar själva nätverket och därefter lägger till subnät, routing och övriga nätverksresurser separat.

Jag skapade ett VPC med namnet `novatrix-vpc` och adressrymden `10.0.0.0/16`.

### Skapa subnät

Vi skapar tre subnät som ska användas för att separera publika och privata resurser.

**Publikt subnät:**

- Namn: `novatrix-public`
- Availability Zone: `eu-north-1a`
- IPv4 subnet CIDR block: `10.0.1.0/24`

**Privata subnät A:**

- Namn: `novatrix-private-a`
- Availability Zone: `eu-north-1a`
- IPv4 subnet CIDR block: `10.0.2.0/24`

**Privata subnät B:**

- Namn: `novatrix-private-b`
- Availability Zone: `eu-north-1b`
- IPv4 subnet CIDR block: `10.0.3.0/24`

Det publika subnätet ska användas för webbservern eftersom den behöver kunna nås utifrån. De två privata subnäten är till för interna resurser, exempelvis databasen som vi kommer att arbeta med senare.

Genom att placera de privata subnäten i olika Availability Zones får vi även en grund för högre tillgänglighet och redundans.

## Internet Gateway och Route Table

För att det publika subnätet ska kunna kommunicera med internet behöver vi en **Internet Gateway**.

Gå in på **Internet Gateways** och skapa en ny gateway med namnet `novatrix-igw`.

Gå sedan till **Actions** och välj **Attach to VPC**. Koppla gatewayen till vårt tidigare skapade VPC.

### Route table

Nu behöver vi konfigurera hur trafiken ska routas mellan vårt VPC och internet.

Edita det route table med namnet `novatrix-public-rt`.

Tryck på**Actions** och sedan **Edit routes** .

Lägg till en route med destinationen `0.0.0.0/0` och välj Internet Gateway som target. Detta innebär att trafik som inte har någon mer specifik route skickas vidare till internet via vår gateway. Välj sedan Novatrix IGW under våran internet gateway. Tryck sedan på spara.

![alt text](image.png)

För att koppla routingen till rätt subnät går vi in till **Subnet associations** på vårat routing table och lägger till vårt publika subnät under **Explicit subnet associations**.



### Kontrollera Resource map

DÄrefter kan vi gå tillbaka till våran VPC och gå in på  **Resource map** där vi kan se hur resurserna i vårt VPC är kopplade till varandra.

Här ser vi att vi har skapat tre subnät. Det publika subnätet är kopplat till en route table som har en route till internet via vår Internet Gateway. De privata subnäten saknar denna internetroute och är därför inte direkt routade till internet på samma sätt.

Vi har även spridit de privata subnäten mellan `eu-north-1a` och `eu-north-1b`, vilket ger en grund för redundans mellan två Availability Zones.

![alt text](image-1.png)

## Från nätverk till säker trafik

Nu när nätverket är uppbyggt behöver vi kontrollera vilken trafik som får passera. AWS har två viktiga funktioner för detta: **Security Groups** och **Network ACLs**.

### Security Group

En Security Group fungerar som en brandvägg på instansnivå och används för att styra vilken trafik som får nå en EC2-instans.

- **Stateful:** Den håller reda på anslutningar. Svarstrafik till en tillåten anslutning tillåts automatiskt.
- **På instansnivå:** Kopplas till exempelvis en EC2-instans.
- **Endast tillåtande regler:** Trafik som inte uttryckligen tillåts blockeras som standard.

### Network ACL

En Network ACL fungerar som en brandvägg på subnätsnivå och kontrollerar trafik som passerar in i eller ut ur ett subnät.

- **Stateless:** Den håller inte reda på anslutningar. Inkommande och utgående trafik måste därför hanteras separat.
- **På subnätsnivå:** Kopplas till ett eller flera subnät.
- **Tillåt och neka:** Här kan vi skapa både tillåtande och blockerande regler.

Genom att använda båda funktionerna får vi flera lager av säkerhet, vilket kallas **Defense in Depth**. Om en trafiktyp tillåts av en Security Group behöver den fortfarande passera Network ACL-reglerna.

## Skapa Security Group

Gå till EC2 och sedan **Security Groups**.

Skapa en ny Security Group och lägg till följande inbound rules:

- **HTTP:** Anywhere IPv4
- **HTTPS:** Anywhere IPv4
- **SSH:** My IP address

HTTP och HTTPS behövs för att besökare ska kunna nå webbservern. SSH används för administrativ åtkomst, men begränsas till vår egen IP-adress för att inte göra fjärrinloggningen tillgänglig för alla.

![alt text](image-2.png)

## Flytta instans

En EC2-instans kan inte byta VPC i efterhand. Därför är nätverksdesignen något som är viktigt att planera innan man skapar sina instanser.

Eftersom vi redan har en instans från tidigare uppgifter ska vi flytta över den till vårt nya VPC genom att skapa en AMI och starta en ny instans från den.

Första steget är att byta namn på den befintliga instansen så att du enkelt kan skilja mellan den gamla och den nya.

Markera instansen och gå sedan till:

**Actions → Image and templates → Create image**

Du behöver inte ändra någonting utan kan skapa imagen med ett namn som är enkelt att identifiera.

Gå sedan in på **AMIs** och vänta tills imagen inte längre har statusen **Pending** innan du fortsätter.

Markera imagen och tryck på **Launch instance from AMI**.

Välj sedan `t3.micro` som tidigare och använd samma key pair som förra gången.

Öppna **Edit network settings** och gör följande val:

- Välj vårt nya VPC.
- Välj vårt publika subnät.
- Aktivera **Enable auto assign public IP**.
- Välj **Select existing security group** och välj den Security Group som vi skapade tidigare.

![alt text](image-3.png)

Under **Advanced details** ska du välja den IAM instance profile som vi skapade i föregående uppgift.

Slutligen väntar vi tills instansens status checks fungerar och visar `3/3` innan vi fortsätter.

![alt text](image-4.png)

Därefter kan du ansluta till den nya instansen med SSH på samma sätt som tidigare.

## Skapa Network ACL

Nu ska vi lägga till ytterligare ett säkerhetslager genom att skapa en Network ACL.

Gå till **Network ACLs** och skapa en ny. Vi skapade en med namnet `novatrix-nacl`.

### Edit inbound rules

Här konfigurerar vi vilken trafik som får komma in i subnätet.

Vi skapar följande regler:

- Regel 100: HTTP – Allow
- Regel 110: HTTPS
- Regel 120: SSH från My IP address
- Skapa en öppen portregel för Custom TCP `1024–65535`.

![alt text](image-6.png)

### Edit outbound rules

Här konfigurerar vi vilken trafik som får lämna subnätet.

Eftersom Network ACL är stateless behöver även utgående trafik hanteras separat. Det är särskilt viktigt att tänka på svarstrafik när vi tillåter inkommande anslutningar.

![alt text](image-7.png)

Slutligen går vi till **Subnet associations** och kopplar Network ACL till vårt publika subnät.

### Verifiera nätverket

Dubbelkolla att webbsidan fortfarande fungerar via HTTP och att du kan ansluta till instansen med SSH.

Vi kan även testa om en viss port går att nå med följande kommando:

```powershell
Test-NetConnection 13.60.76.164 -Port 3306
```

![alt text](image-8.png)

Detta används för att kontrollera om TCP-anslutning kan upprättas till port 3306 på instansens publika IP-adress. Port 3306 används vanligtvis av MySQL och ska inte vara öppet tillgänglig från internet i vår nuvarande nätverksdesign.

## Nätverskdesign
Skissen visar hur Novatrix är uppbyggt i ett gemensamt VPC med adressrymden 10.0.0.0/16.

Den publika subnätet inehåller våran EC2 instans och är det enda som är kopplat till internet genom våran Internet Gateway. Men även hur Seurity groups och Network ACL används för att begränsa nätverks trafik.

Två privata subnät finns också placerade i två olika availability zones men har ingenting i sig just nu.
![alt text](image-9.png)