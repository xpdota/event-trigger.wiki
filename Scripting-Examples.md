These examples use [Groovy](https://groovy-lang.org/) on the "Groovy" tab.

Note that if the script expects data, and you'd like to run the script on a log file, you'll likely want to import *and play* the log file - the script will not advance the log for you.

# Damaging Enemy Abilities (with Damage Types)

To see a report of all instances of damage from enemies, including damage types and amounts:

```groovy
rawEventStorage.getEventsOfType(AbilityUsedEvent.class)
    .findAll{it.source.type == CombatantType.NPC}
    .findAll{it.damage > 0}
    .collect{event -> event.effects
        .findAll{effect -> effect instanceof DamageEffect}
        .collect{effect -> "${event.source.name}'s ${event.ability.name.toString()} (0x${Long.toString(event.ability.id, 16)}) did ${effect.amount} ${effect.damageAspect} ${effect.damageType} damage to ${event.target.name}"}}
    .flatten()
```

Note that this operates on snapshots - change AbilityUsedEvent to AbilityResolvedEvent if you want to restrict it to abilities that actually landed.

The result will be a table that looks like this:

![image](https://user-images.githubusercontent.com/14287379/204051830-339c267e-1d52-4759-9ac4-0ff9d0c0b6f4.png)

# Timeline of Player Abilities

To see abilities that a player used relative to combat start:
```groovy
// Insert the correct pull number here, from the Pulls tab
pull = pullTracker.getPull(1)
// Change this to the player you want
playerName = "WAR Main"

start = pull.start.happenedAt
combatStart = pull.combatStart.happenedAt
end = pull.end.happenedAt

rawEventStorage.getEventsOfType(AbilityUsedEvent.class)
    .findAll{e -> e.happenedAt.isAfter(start) && e.happenedAt.isBefore(end)}
    .findAll{e -> e.source.name == playerName}
.collect{e -> "${e.ability.name},${java.time.Duration.between(combatStart, e.happenedAt).toMillis() / 1000}"}
.join('\n')
```
This will be formatted like a CSV file.

# Previewing Graphical Elements

If the script returns an AWT component, it will be displayed, e.g. to display an HP bar:
```groovy
bar = new gg.xp.xivsupport.gui.tables.renderers.HpBar()
bar.setData(new HitPoints(51677, 51677), 0, 5000)
return bar
```

# Count of Each ACT Line Type

```groovy
Map<Long, Long> results = new HashMap<>();
rawEventStorage.getEventsOfType(ACTLogLineEvent.class).each({
    line = it.lineNumber;
    Long countBefore = results.get(line);
    Long countAfter = null == countBefore ? 1 : countBefore + 1;
    results.put(line, countAfter);
})
return results;
```

This gives you a mapping of line numbers (0, 1, 20, 21, etc) to the count of that line type.

# Dump ActionInfo/StatusEffectInfo

```groovy
[0xB13, 0xB14, 0xB15, 0xB16].collect{StatusEffectLibrary.forId(it)}
```

# Find Lowest HP of a Player During a Pull

Shows the lowest HP of a player during a pull, excluding 0 HP (dead):

```groovy
// Insert the correct pull number here, from the Pulls tab
pull = pullTracker.getPull(3)
// Change this to the player you want
playerName = "Scholar Player"

start = pull.start.happenedAt
combatStart = pull.combatStart.happenedAt
end = pull.end.happenedAt

rawEventStorage.getEventsOfType(HasTargetEntity.class)
    .findAll{e -> e.target.name == playerName}
    .findAll{e -> e.happenedAt.isAfter(start) && e.happenedAt.isBefore(end)}
    .collect{e -> e.target.hp.current}
    .findAll{hp -> hp > 0}
    .min()
```