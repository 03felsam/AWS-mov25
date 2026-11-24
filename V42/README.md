# V42 – Konfiguration av EC2-instans

**Av Felix Samuelsson**  
**Kurs:** Amazon Web Services (AWS)  
**GitHub Repo:** https://github.com/03felsam/AWS-mov25

## 1. Skapa en EC2-instans

Börja med att kontrollera att du befinner dig i rätt AWS-region. Sök efter **EC2** i AWS Console. EC2 används för att skapa och köra virtuella servrar i AWS.

I bilden nedan visas var du hittar instanserna och startar en ny instans.

![alt text](image.png)

När vi startar en instans väljer vi först vilken maskinavbildning (*Amazon Machine Image*, AMI) och arkitektur som ska användas.

I detta fall väljer vi **Amazon Linux 2023 Kernel 6.18 AMI** med **64-bitars arkitektur**.

![alt text](image-1.png)

Det är viktigt att kontrollera att alternativet är märkt som **Free tier eligible**, så att instansen passar inom kursens kostnadsramar.

Vi väljer instanstypen `t3.micro`, som i vårt exempel också är markerad som Free tier eligible. Instanstypen avgör bland annat hur mycket CPU- och minneskapacitet servern får.

![alt text](image-2.png)

## 2. Skapa ett SSH-nyckelpar

Innan instansen startas skapar vi ett SSH-nyckelpar under avsnittet **Key pair login**.

Välj **Create new key pair**, RSA och formatet `.pem`.

![alt text](image-3.png)

Nyckeln kan exempelvis sparas i `C:\Users\samue\.ssh` för enkel hantering av SSH. Dock valde jag istället att spara min nyckel i min AWS-apps mapp.

Den privata nyckeln behövs för att ansluta till servern via SSH. Den ska förvaras säkert och inte laddas upp till GitHub. Detta kan göras genom placering utanför repots länkade folder eller genom git ignore.

## 3. Konfigurera Security Group

Under **Network settings** väljer vi **Edit** för att konfigurera inkommande trafik.

I mitt exempel används följande regler:

- **SSH:** Källan begränsas till `My IP` för att begränsa vilka som kan försöka ansluta via SSH.
- **HTTP:** Öppnas för `Anywhere` så att webbplatsen kan nås via internet.

![alt text](image-4.png)

När inställningarna är klara klickar vi på **Launch instance** för att starta servern.

## 4. Kontrollera instansen

När instansen har startats kan vi se dess status och övriga information i EC2 Console.

![alt text](image-5.png)

Kopiera instansens publika IP-adress. Den används senare för SSH-anslutningen och för att öppna webbplatsen i webbläsaren.

## 5. Anslut via SSH

Öppna PowerShell och gå till mappen där du sparade din privata SSH-nyckel.

Ändra filens behörigheter så att nyckeln inte ärvs med mer öppna behörigheter:

```powershell
icacls .\novatrix-key.pem /inheritance:r
```

```powershell
icacls .\novatrix-key.pem /grant:r "$($env:USERNAME):R"
```

Anslut därefter till EC2-instansen:

```powershell
ssh -i .\novatrix-key.pem ec2-user@13.48.147.74
```

Om anslutningen lyckas får du en terminal på servern. Du kan då köra kommandon på den virtuella maskinen.

Om anslutningen misslyckas kan du kontrollera att IP-adressen är korrekt, att rätt nyckel används och att din aktuella IP-adress tillåts av SSH-regeln i Security Group.

## 6. Installera webbservern

När vi är anslutna till servern uppdaterar vi paketen och installerar Apache HTTP Server (`httpd`).

```bash
sudo yum update -y
```

```bash
sudo yum install httpd -y
```

Starta webbservern:

```bash
sudo systemctl start httpd
```

Kontrollera status vid behov:

```bash
sudo systemctl status httpd
```

Se till att webbservern startar automatiskt när servern startas om:

```bash
sudo systemctl start httpd
```

```bash
sudo systemctl enable httpd
```

Om installationen och konfigurationen fungerar ska standardwebbsidan kunna visas när vi öppnar instansens publika IP-adress med HTTP.

![alt text](image-6.png)

## 7. Skapa en enkel webbsida

För att visa Novatrix information ersätter vi standardwebbsidan med en enkel HTML-sida. Jag använder `echo` för att skriva HTML-innehållet till webbserverns startsida.

```powershell
sudo bash -c 'echo "<!DOCTYPE html><html><head><meta charset=\"utf-8\"><title>Novatrix AB</title></head><body><h1>Novatrix AB</h1><p>Välkommen till Novatrix. Den här sidan körs på en EC2-instans i Stockholm (eu-north-1).</p></body></html>" > /var/www/html/index.html'
```

När kommandot har körts öppnar vi instansens publika IP-adress i webbläsaren. Då ska den nya sidan med Novatrix namn och välkomsttext visas.

![alt text](image-7.png)

## 8. Automatisk provisionering

AWS erbjuder även möjligheten att automatisera konfigurationen av en instans vid uppstart. Detta kan göras med **User data**, som finns under **Advanced details** när instansen skapas.

Där kan vi ange ett skript som automatiskt uppdaterar systemet, installerar webbservern och skapar en enkel startsida.

Exempel:

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo '<h1>Novatrix AB</h1>'> /var/www/html/index.html
```

Detta är ett exempel på hur installation och grundkonfiguration kan automatiseras i stället för att utföras manuellt via SSH.

## 9. Kostnadskontroll med AWS Budgets

För att hålla koll på kostnaderna skapar vi en budget i **AWS Budgets**.

![alt text](image-8.png)

Vi kan börja med en mall för en månadsbudget (*Monthly budget*).

![alt text](image-9.png)

Därefter anger vi ett namn för budgeten och ett budgetbelopp. Vi lägger även till den e-postadress som ska få aviseringar när kostnaderna når budgetens gränser.

För att få aviseringar behöver vi konfigurera larm för både **faktisk kostnad** och **prognostiserad kostnad**, enligt uppgiftens krav.

![alt text](image-10.png)

AWS skickar en verifiering till den angivna e-postadressen. Den behöver bekräftas för att e-postaviseringarna ska kunna tas emot.

![alt text](image-11.png)

