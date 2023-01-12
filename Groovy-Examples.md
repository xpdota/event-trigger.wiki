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

## Retrieve Easy Triggers That Failed To Load

If you have switched branches and some of your Easy Triggers are gone, it may simply be that they are not compatible with the version you switched to.

To retrieve them, do this:
```groovy
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

failed = propertiesFilePersistenceProvider.get("easy-triggers.failed-triggers", String, null)
list = new ObjectMapper().readValue(failed, new TypeReference<List<String>>() {})
return list.toString()
```

You can then copy and paste the output into the "Import Triggers" window. If there is still an error, you may need to remove some of them from the resulting list.

Finally, you can clear out the failed trigger storage by doing `propertiesFilePersistenceProvider.delete("easy-triggers.failed-triggers")`.

## Previewing Graphical Components

If the return value of the script is a `Component`, it will be displayed:

```groovy
bar = new gg.xp.xivsupport.gui.tables.renderers.HpBar()
bar.setData(new gg.xp.xivsupport.models.HitPoints(51677, 51677), 0, 5000)
return bar
```

Note that components can only be in one parent container at a time - if you do this with a component that you did not create, you are "stealing" it from wherever you found it, and it might not return to its proper place until you restart the program.

## Retriving Extended Library Data

Want to see a bit more than just what's in the Library tab? Try something like this:

```groovy
[0xB13, 0xB14, 0xB15, 0xB16].collect{StatusEffectLibrary.forId(it)}
```

## Custom Search Filters

There is an object called `globals` that acts as a global variable namespace. You can insert your own stuff into this. If your object is a closure that takes an Event and returns a boolean, you can use it as a freeform search filter to implement whatever advanced logic you need. In addition, you should check the "Run on Startup" box to always have this available.

Example: I want to see NPC casts and abilities, but also callouts. This would not be possible with the graphical filters.

```groovy
def isNpc(XivCombatant combatant) {
    return combatant.type == CombatantType.NPC || combatant.type == CombatantType.FAKE
}

globals.bossMech = event -> {
    (event instanceof AbilityCastStart && isNpc(event.source))
    || (event instanceof AbilityUsedEvent && isNpc(event.source) && event.name != 'attack')
    || (event instanceof CalloutEvent)
}

globals.noPlayerAbilities = event -> {
	if ((event instanceof HasAbility || event instanceof HasStatusEffect) && event instanceof HasSourceEntity) {
		if (!isNpc(event.source)) {
			return false
		}
	}
	if (event instanceof StatusEffectList && !isNpc(event.target)) {
		return false;
	}
	if (event instanceof TickEvent) {
		return false;
	}
	return true;	
}
```

Don't forget to enable "Run on startup". This defines two scriptlets: The first will display only castbars and ability uses from NPCs (it will also filter out abilities with the name 'attack' i.e. autoattacks, generally uninteresting for trigger debugging), and callouts. The second is more permissive - it will display everything that is *not* a player ability, buff, tick, etc.

You use it like any other function, e.g. `noPlayerAbilities(event)` on its own, or use boolean logic to combine with other conditions. Here is an example of the basic use case:

![image](https://user-images.githubusercontent.com/14287379/209057818-09284d69-6b9f-4787-a714-740ef6e5f7cf.png)

## Sending Data to OverlayPlugin WebSocket

This can be useful while prototyping new OP functionality:

```groovy
// Send pre-formatted JSON (note backslashes must be double-escaped):
actWsLogSource.client.send('{"call":"playSound","file":"C:\\\\Users\\\\Foo\\\\Documents\\\\sonar.wav"}')
// Have Triggevent format the JSON for you, avoid the toothpicks:
callStr = actWsLogSource.mapper.writeValueAsString([call: "say", text: "Foo Bar"])
actWsLogSource.client.send(callStr)
```