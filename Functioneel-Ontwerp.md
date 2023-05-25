## Origineel concept en inspiraties

Project Kaiju, nu titelt Zeebeest, begon als een 3-speler co-op PVE spel waar je gezamenlijk een boot bemande en moest communiceren tussen spelers om nuttige informatie zoals monster locaties, en de benodigde rotatie van het schip kon doorgeven. Dit level aan teamwerk bracht een level aan tactiek in het spel.

## Pivot concept

Nu is Zeebeest een single-player, on-rail shooter. De speler bemand een turret-stijl geweer aan de tip van een kleine boot, klein genoeg om door de kleine havens te varen waar de oktopus aanvalt. In een donkere atmosfeer vecht je met het monster groter dan leven, maak je geen zorgen, de boot houdt zijn koers.

## Gameplay en Doel

Het doel van het spel is om aan het eind van het level te komen. In hun weg worden ze gestopt door tentakels en anderen obstakels. De speler vaart tegen de klok met een kleine levens meter die de speler hoog moet houden met snelle reacties en snellere keuzes. 

## Interacties

Interacties met de tentacles is door het geweer, en wordt hieronder uitgelegd.

```mermaid
flowchart TD;
      idStart(( ))-->idAttack(Tentacle starts attack);
      idAttack-->idLean(Tentacle leans back);
      idLean-->idPause(Tentacle pauses);
      idPause-->idParticle(Show particle effect);
      idParticle-->idCheckPlayerDmg{ };
      idCheckPlayerDmg-->|Player did enough damage during pause|idFlinch(Tentacle flinches and stops it's attack);
      idCheckPlayerDmg-->|Player didn't do enough damage during pause|idResumeAttack(Tentacle attacks player);
      idFlinch-->idStopAnim(Tentacle stops animation);
      idResumeAttack-->idStopAnim;
      idStopAnim-->idStop(( ));
```