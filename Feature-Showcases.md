## [EnemyWave: Jaimy]

### SpawnFirstWave

Dit is een simpele functie die gecalled can worden via een andere script om de wave systeem te activeren en de eerste wave te spawnen

![](https://media.discordapp.net/attachments/1085706917835444226/1111744794708938914/image.png)


### SpawnWave

Deze couroutine is verantwoordelijk voor het inspawnen van de enemy prefabs. Hij zet eerst de Wave Active en telt dan de aantal enemies die de dev van te voren heeft aangegeven in de unity inspector. ( Hij reset ook de spawns voor als het niet de eerste wave is ) 

![](https://cdn.discordapp.com/attachments/1085706917835444226/1111744641600069702/image.png)

Vervolgens gaat ie i.m.v. een for loop iedere enemy inspawnen op een tijd interval die de dev zelf kan instellen via de inspector. Ook voegt ie een Listener toe voor de OnDeath event van de enemy voor de volgende functie.

### HandleEnemyDeath

Via deze functie kan de script detecteren of een enemy neer gehaald is en kan de script de enemy count omlaag zetten 

![](https://media.discordapp.net/attachments/1085706917835444226/1111744722730500268/image.png)

Zodra de enemycount 0 is zet ie de wave op inactive en gaat ie naar de volgende wave index. en als de currentwave index lager is dan het aantal waves in de wave manager object gaat ie de nieuwe wave starten en speelt ie weer de SpawnWave coroutine weer af. maar het de laatste wave is dan invoket hij de onLastWaveCompleted event die weer makkelijk door een andere script gebruikt kan worden.

***
## [MonsterTotalHealth: Jaimy]

### Start

Deze script was gemaakt om een health systeem te maken voor de Enemy door zijn hoofd en tentakels samen toe te voegen aan een totale health bar.

![](https://cdn.discordapp.com/attachments/1085706917835444226/1111744943447359638/image.png)

Hij pakt eerst alle componenten met de tag "Enemy" en voegt ze samen in een globale health bar. vervolgens voegt ie nog 600 health toe en zet hij de totale health als de health voor het monster's hoofd in de EnemyHealth.cs script van dat game object. Ook voegt ie een event listener toe voor de hoofd en tentakels. met deze events kunnen we de volgende functie callen

### TakeTotalDamage

Door middel van deze functie kunnen we de totale health value omlaag brengen. dit had ik gedaan met de hulp van events. Op de Enemyhealth.cs script had ik een kleine aanpassing gemaakt zodat ie de Damage value mee kan nemen in de event en die wordt vervolgens hier gebruikt.

![](https://media.discordapp.net/attachments/1085706917835444226/1111744985386201098/image.png)

Zodra de totalCurrentHealth 0 is called hij de EnemyDeath functie in alle Enemy objecten en heb je het monster verslagen

***
## [ShipMovement: Jaimy] (Unused)

### Input

Omdat deze script physics gebruik had ik de alle inputs booleans laten toggelen zodat het minder zwaar zou zijn om het input te lezen in de FixedUpdate

![](https://cdn.discordapp.com/attachments/1085706917835444226/1111745496529260747/image.png)

Het enige andere is dat bij OnAccelerate de fovOnAccelerate script nog gecalled wordt en die script verhoogd de fov van de speler om de illusie van snelheid de simuleren

(Dit is de functie die die aanroept. het gebruikt Lerp om de fov te verhoogen)

![](https://cdn.discordapp.com/attachments/1085706917835444226/1111754759293112370/image.png)

### FixedUpdate

In de fixed update worden alle physics gehandeld. Een van die dingen is de steering. Dit doet ie door middel van force applyen op een pivot point. maar op de tegengestelde richting zodat de achterkant van de boot wijst naar de richting waar de speler naar toe wilt gaan. 

![](https://media.discordapp.net/attachments/1085706917835444226/1111745565013844079/image.png)

Ook wordt er drag geapplyed als om te remmen. 

### ApplyForceToReachVelocity

Hij zet eerst de velocity door te huidige snelheid van de speler te pakken. daarna Clampt hij de force zodat de zodat hij de max velocity niet overschreid

![](https://media.discordapp.net/attachments/1085706917835444226/1111745643006939256/image.png)

Daarna voegt ie force to aan de speler om em naar voren te duwen. en zal die force applyen totdat ie de maximale velocity berijkt. en dan zal hij niet meer acceleren maar op de zelfde snelheid naar voren gaan

***
