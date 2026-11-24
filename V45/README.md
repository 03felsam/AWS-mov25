# V45 – Uppbyggnad av WordPress-stack i AWS

**Av Felix Samuelsson**  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## Skapa Subnet Group

Vi börjar med att skapa en **DB Subnet Group** för vår RDS-databas. Den anger vilka subnät databasen får använda och gör det möjligt att placera databasen i vårt privata nätverk.

Sök efter **RDS** i AWS-konsolen och gå till **Aurora and RDS**. Navigera sedan till **Subnet groups**.

Skapa en ny Subnet Group som heter novatrix-db-subnets och välj vårt tidigare skapade VPC, `novatrix-vpc`.

Under **Availability Zones** väljer vi `eu-north-1a` och `eu-north-1b`, eftersom det är dessa Availability Zones där vi tidigare har skapat våra subnät.

Under **Subnets** väljer vi `private-a` och `private-b` och inte det publika subnätet. På så sätt förbereder vi databasen för att endast placeras i våra privata nätverksdelar.

## Skapa säkerhetsgrupp för databasen

Nu behöver vi skapa en Security Group som styr vilken trafik som får nå databasen.

Det vi behöver är en inbound rule som tillåter trafik på port `3306`. Detta gör vi genom att välja **MYSQL/Aurora** som typ.

Därefter behöver vi ge åtkomst till vår webbserver. Genom en inbound rule I stället för att öppna porten för hela internet ändrar vi source till vår Security Group för webbservern, `novatrix-web-sg`.

På så sätt tillåts endast instanser som använder webbserverns Security Group att ansluta till databasen.

![alt text](image.png)

## Skapa RDS – vår databas

För att skapa databasen går vi till **RDS → Databases** och trycker på **Create database**. Vi väljer sedan **Full configuration** för att kunna konfigurera databasens inställningar mer detaljerat.

För vår databas behöver vi göra flera val. Här är en sammanställning av inställningarna:

### Databas

- **Engine options:** MariaDB
- **Database creation method:** Full configuration
- **Templates:** Free tier

### Settings

- **Engine version:** MariaDB 11.4.7
- **DB instance identifier:** `novatrix-db`
- **Master username:** `admin`
- **Credentials management:** Self managed
- Ange ett master password.

### Instance configuration

- **Instance type:** `db.t3.micro`

### Connectivity

- **Compute resource:** Don't connect to an EC2 Compute resource
- **Network type:** IPv4
- **Virtual private cloud (VPC):** Vårt tidigare skapade `novatrix-vpc`
- **DB subnet group:** Den vi skapade tidigare, `novatrix-db-subnets`
- **Public access:** No
- **VPC security group:** Choose existing. Välj den vi skapade, `novatrix-db-sg`, och **ta bort default**.
- **Additional Configuration:** Database port `3306`

### Additional Configuration

- **Initial database name:** `wordpress`
- **Enable automated backup**

Därefter trycker vi på **Create database**.

Databasen är nu skapad i vårt privata nätverk. Genom att ställa in Public access till No ser vi till att den inte får en publik åtkomstpunkt.

## NACL behöver två nya regler

Nu behöver vi även se över vår Network ACL så att trafiken mellan webbservern och de nya tjänsterna kan fungera.

Gå till vår tidigare skapade `novatrix-public-nacl`.

Där ska vi ändra **Outbound rules**.

Vi lägger till en regel som tillåter trafik på port `3306` till vårt subnät, vilket är `10.0.0.0/16`.

Därefter lägger vi till ytterligare en regel som tillåter port `2049` till samma subnät, `10.0.0.0/16`.

Port 3306 används för kommunikationen med vår MariaDB-databas och port 2049 används för NFS, vilket EFS använder för filåtkomst.

Eftersom vi har skapat en Inboud rule tidigare som öppnade portarna 1024-65535 behöver vi inte ändra någonting på inbound.

![alt text](image-1.png)

## Verifiering av databas

När databasen har skapats kan vi kontrollera att den är tillgänglig och hitta informationen som behövs för att ansluta till den genom att kolla på Status.

![alt text](image-2.png)

För att hitta databasens endpoint och portinformation som vi ska använda senare ändrar du **Connect using** till **Endpoints** under fliken **Connectivity & Security**.

Endpoint-adressen kommer vi att använda senare när vi konfigurerar WordPress.

## VPC Hostname

För att kunna använda nätverkets DNS-funktioner behöver vi kontrollera att DNS hostnames är aktiverat i vårt VPC.

Gå till vårt VPC och välj sedan **Actions → Edit VPC settings**.

Där trycker du på **Enable DNS hostnames**.

Detta gör att resurser i VPC:t kan använda DNS-värdnamn, vilket är användbart när vi ansluter till exempelvis RDS via dess endpoint.

## EFS Security Group

Nu ska vi skapa en Security Group för vår EFS-lagring.

Gå till EC2 och skapa en ny Security Group.

- **Name:** `novatrix-efs-sg`
- **VPC:** `novatrix-vpc`

Skapa en outbound rule:

- **Type:** NFS – port `2049`
- **Source:** Vår webbservers Security Group, `novatrix-web-sg`

Skapa sedan Security Group.

## Skapa EFS och Mount Target

Nu ska vi skapa vår delade fillagring med hjälp av **Amazon Elastic File System (EFS)**.

Sök efter EFS och tryck sedan på **Create file system**.

Gå därefter in på **Customize**.

Tryck på nästa tills du kommer till **Network**. Här väljer vi Availability Zones `eu-north-1a` och `eu-north-1b` och använder de privata subnäten som vi skapade tidigare.

- I `eu-north-1a` väljer vi `novatrix-private-a`.
- I `eu-north-1b` väljer vi `novatrix-private-b`.

Slutligen väljer vi Security Group på båda Mount Targets till `novatrix-efs-sg`, som vi precis skapade, och tar bort default-gruppen.

![alt text](image-3.png)

Vi kommer inte att använda någon policy i detta steg, så tryck på nästa igen.

Kontrollera slutligen att allting stämmer och tryck på **Create**.

### Hitta EFS File System ID

Kommandot `describe-file-systems` ger dig ID:t till ditt EFS storage, vilket vi kommer att använda senare när vi monterar filsystemet på vår EC2-instans.

```bash
aws efs describe-file-systems --query "FileSystems[?Name=='novatrix-efs'].FileSystemId" --output text
```

## Förbereda instansen

Nu ska vi förbereda vår EC2-instans så att den kan använda EFS.

Börja med att ansluta via SSH till vår EC2-instans.

### Installera EFS-verktyget

Installera verktyget med följande kommando:

```bash
sudo dnf install -y amazon-efs-utils
```

### Skapa WordPress content-mappen

Vi skapar nu mappen där WordPress innehåll ska lagras.

```bash
sudo mkdir -p /var/www/html/wp-content; echo "mappen skapad"
```

### Montera EFS

Nu monterar vi vårt EFS-filsystem på WordPress content-sökvägen.

```bash
sudo mount -t efs -o tls fs-ID:/ /var/www/html/wp-content; echo "mount: kod $?"
```

Monteringen ska ge kod `0` för att ha varit lyckad. Om du får ett annat resultat har någonting gått fel.

![alt text](image-4.png)

### Automatisk montering vid uppstart

För att EFS automatiskt ska monteras varje gång instansen startas behöver vi lägga till en rad i `/etc/fstab`. Så kör:

```bash
sudo nano /etc/fstab
```

lDär öppnas en speciellt editin tool där du ska lägga till följande rad:

```bash
fs-ID:/ /var/www/html/wp-content efs _netdev,noresvport,tls 0 0
```

Detta gör att systemet försöker montera EFS automatiskt vid uppstart. Parametern `_netdev` anger att filsystemet är beroende av nätverket.

Det kommer att se ut så här när du har skrivit in allting:

![alt text](image-5.png)

Tryck `Ctrl + O` för att spara och `Ctrl + X` för att gå ut när du är klar.

För att kontrollera att allting fungerar kan vi avmontera och montera filsystemet igen med följande kommando:

```bash
sudo umount /var/www/html/wp-content && sudo mount -a && df -h /var/www/html/wp-content
```

Här är ett exempel på hur det ser ut när monteringen är klar. Om vi ser filsystemet i listan är det monterat mot `wp-content`.

Som tidigare nämnts kommer detta även att sättas upp automatiskt varje gång instansen startas, så vi inte behöver lösa detta manuellt varje gång.

![alt text](image-6.png)

## Skapa S3 Bucket

Nu ska vi skapa en S3-bucket som kan användas för exempelvis backup av databasen och annat statiskt innehåll.

Skapa en ny **General purpose bucket**.

Jag döpte min bucket till:

`novatrix-backup-03felsam`

Kontrollera att **Block Public Access** är ikryssat och skapa sedan bucketen.

Skapa därefter en folder som heter `backup` i bucketen vi precis skapade. Denna mapp kommer att användas för våra databasbackuper.

## Skapa Lifecycle Rule på 14 dagar

För att automatiskt rensa bort gamla backuper använder vi en **Lifecycle Rule**.

Gå till vår backup-bucket och öppna fliken **Management**. Skapa sedan en ny Lifecycle Rule med följande inställningar:

- **Name:** `backup-14-dagar`
- **Rule scope:** Limit the scope of this rule using one or more filters
- **Prefix:** `backup/`
- **Expire current versions of objects:** Ikryssad
- **Days after object creation:** `14`

Tryck sedan på **Create rule**.

Kontrollera att statusen är **Enabled**.

Regeln gör att objekt som omfattas av filtret automatiskt kan tas bort efter 14 dagar. På så sätt behöver vi inte manuellt rensa gamla databasbackuper.

## Verifiera lagring

Nu ska vi verifiera att EFS-ytan syns på webbservern genom att använda `df -h`.

Detta kan göras med följande kommando:

```bash
df -h /var/www/html/wp-content; sudo touch /var/www/html/wp-content/test.txt && ls -l /var/www/html/wp-content && sudo rm /var/www/html/wp-content/test.txt && echo "testfilen borttagen"
```

Kommandot kontrollerar först att EFS är monterat. Därefter skapas en testfil, filen listas och slutligen tas den bort.

Så här ser det ut om allting fungerar:

![alt text](image-7.png)

Verifiera att nätverket för vår bucket och lagring är kopplat till våra subnät med rätt Security Groups. Genom att gå till **EFS** och sedan **Nätverk**

![alt text](image-8.png)

Kontrollera även att **Block Public Access** fortfarande är aktiverat på vår backup bucket.

![alt text](image-9.png)

Lifecycle Rule ska också visa statusen **Enabled**.

![alt text](image-10.png)

## Installera WordPress

Nu är det dags att installera WordPress på vår webbserver.

Det hade varit smart att göra detta genom ett Bash-script, men jag väljer att utföra installationen manuellt.

Börja med att installera de paket som behövs:

```bash
sudo dnf install -y php php-mysqlnd php-gd php-mbstring php-xml mariadb105
```

Gå sedan till `/tmp`:

```bash
cd /tmp
```

Ladda ner senaste WordPress filen:

```bash
wget -q https://wordpress.org/latest.tar.gz
```

Packa upp filen:

```bash
tar -xzf latest.tar.gz
```

Kopiera WordPress-filerna till webbserverns katalog:

```bash
sudo cp -r /tmp/wordpress/* /var/www/html/
```

Behåll samma HTML-sida som tidigare, men döp om den så att den inte längre används som startsida:

```bash
sudo mv /var/www/html/index.html /var/www/html/index-v42.html
```

Ändra sedan ägarskapet för webbserverns filer:

```bash
sudo chown -R apache:apache /var/www/html
```

Aktivera och starta PHP-FPM:

```bash
sudo systemctl enable --now php-fpm
```

Starta om Apache:

```bash
sudo systemctl restart httpd
```

Slutligen ska du kunna gå vidare till WordPress-installationen via webbserverns öppna HTTPS-sida.

Om allting fungerar ska du kunna öppna den publika IP-adressen och se detta:

![alt text](image-11.png)

## WordPress – konfigurera databasen

Välj vilket språk du vill använda. Jag valde engelska.

Tryck sedan på **Let's go!**.

Därefter ska vi fylla i uppgifterna för vår databas.

- **Database name:** `wordpress`
- **Username** admin
- Ändra **Database Host** från `localhost` till vår RDS endpoint.

Endpoint-adressen hittar du i AWS-portalen under databasens anslutningsinformation.

![alt text](image-12.png)

Därefter kan du fylla i resterande uppgifter och skapa den första användaren på webbplatsen.

![alt text](image-13.png)

När installationen är klar kan du logga in på WordPress.

![alt text](image-14.png)

Därefter kan du skapa det innehåll du vill ha och ladda upp bilder för att bygga webbplatsen.

![alt text](image-15.png)

## Verifiera hela stacken

Nu ska vi kontrollera att WordPress är kopplat till databasen och att informationen faktiskt går att läsa.

Vi kan använda följande kommando för att hämta inläggstitlar från WordPress-databasen:

```bash
mysql -h <Endpoint connection> -u admin -p -e "SELECT post_title FROM wordpress.wp_posts;"
```

Så här ser det ut:

![alt text](image-16.png)

Vi kan även kontrollera WordPress-filerna och att EFS fortfarande är monterat:

```bash
ls -R /var/www/html/wp-content/uploads; df -h /var/www/html/wp-content
```

![alt text](image-17.png)

Dubbelkolla även att **Publicly accessible** fortfarande är inställt på **No** för databasen.

## Automatisk backup

Slutligen ska vi förbereda vår EC2-instans så att den kan ladda upp databasbackuper till vår S3-bucket.

Gå till **IAM → Roles** och sök efter vår tidigare skapade roll `novatrix-ec2-s3-read`.

Tryck sedan på **Create inline policy** under **Permission policies**.

![alt text](image-18.png)

Byt till JSON-format och konfigurera backup-policyn ungefär så här. Ändra dock ARN-länken så att den passar din egen miljö.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "WriteBackupsOnly",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::novatrix-backup-03felsam/backup/*"
        }
    ]
}
```

Policyn ger vår EC2-roll tillåtelse att ladda upp objekt till backup-mappen i vår S3-bucket. Den ger inte i sig behörighet att läsa, ändra eller ta bort objekt.

### Skapa databasbackup

Kör sedan igenom dessa kommandon för att skapa en backup av databasen.

```bash
mysqldump --single-transaction -h <din endpoint> -u admin -p wordpress >wordpress-<datum>.sql
```

Ladda därefter upp backup-filen till S3:

```bash
aws s3 cp wordpress-<datum>.sql s3://novatrix-backup-<namn>-01/backup/
```

![alt text](image-19.png)

Kontrollera sedan att filen har skapats i vår bucket!

![alt text](image-20.png)

Ta bort den lokala kopian från vår instans:

```bash
rm wordpress-2026-11-23.sql
```

## Säkerhet i lager

Avslutningsvis sammanfattar vi hur åtkomsten är uppdelad mellan våra olika komponenter.

**Webbserver**
- Publikt placerad i vårt publika subnät.
- HTTP och HTTPS är öppna för besökare.
- SSH är begränsat till vår egen IP-adress.

**Databasen**
- Privat placerad i RDS.
- Inte publikt åtkomlig.
- Port `3306` tillåts endast från webbserverns Security Group.

**EFS**
- Monterad på webbservern för WordPress-filerna.
- Använder NFS via port `2049`.
- Åtkomsten ska begränsas till webbserverns Security Group.

**S3-bucketen**
- Block Public Access är aktiverat.
- Används för att lagra databasbackuper.
- EC2-rollen har behörighet att ladda upp backup-filer till den avsedda backup-mappen.

Grundtanken är att varje komponent endast ska ha åtkomst till de resurser den behöver. Webbservern behöver exempelvis kunna nå databasen och EFS, men databasen ska inte vara direkt åtkomlig från internet.

På så sätt bygger vi vidare på principen Least Privilege och använder flera säkerhetslager för att skydda vår WordPress-lösning.