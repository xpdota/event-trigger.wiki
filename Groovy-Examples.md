# Groovy Console

## Dump Abilities Used By A Player

Dump all abilities in a certain pull and their timestamp relative to the pull start into CSV format. The pull must be finished, so if you are replaying, you will need to make sure you have replayed past the end of the pull.

```groovy
// Insert the correct pull number here, from the Pulls tab
pull = pullTracker.getPull(1)
// Change this to the player you want
playerName = "WAR Main"


start = pull.getStart().getHappenedAt()
combatStart = pull.getCombatStart().getHappenedAt()
end = pull.getEnd().getHappenedAt()

rawEventStorage.getEvents()
.stream()
.filter(e -> e instanceof AbilityUsedEvent)
.filter(e -> e.getHappenedAt().isAfter(start) && e.getHappenedAt().isBefore(end))
.filter(e -> e.getSource().getName().equals(playerName))
.map(e -> "${e.getAbility().getName()},${java.time.Duration.between(combatStart, e.getHappenedAt()).toMillis() / 1000}")
.collect(java.util.stream.Collectors.joining("\n", "Ability,Time\n", ""))
```

## Dump All Settings
```groovy
propertiesFilePersistenceProvider.@properties
```
