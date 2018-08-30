Briefly, the fields of importance in a `BehaviorSequence` are:

* `EventData2`: The entry points, special events that trigger (parts of) the behavior sequence.
* `BehaviorData2`: The events that are made to happen by the behavior sequence.
* `ConsolidatedOutputLinkData`: The connections between events.
* `VariableData`: The variables, which can be seen as external data available to the behavior sequence.
* `ConsolidatedVariableLinkData`: The definition of how a variable should be used by an event (name, input/output).
* `ConsolidatedLinkedVariables`: The connections between variables (VariableLinkData) and events.

Each of those fields is actually an array that can contain multiple elements of the same type, the index starts at [0].

### Binary encoding

### EventData2

Each element in `EventData2` looks like this:
```py
UserData = (    EventName = "DamagedEnemy",
                bEnabled = True,
                bReplicate = False,
                MaxTriggerCount = 0,
                ReTriggerDelay = 0.000000,
                FilterObject = None
            ),
OutputVariables = (ArrayIndexAndLength = 3211266),
OutputLinks = (ArrayIndexAndLength = 1703937)
```
**`UserData.EventName`** is particularly important, as it constitutes the actual trigger.
Two conditions are necessary for the behavior sequence to start: that an object is connected to the behavior provider, and that this object sends a signal with that particular `EventName`.
There seem to be different types of `EventName`: some are default ones (e.g. "OnDeactivated" for a skill), and some are defined explicitly in the object (e.g. "DamagedEnemy" in the `DamageEvents`).

It is possible to create a new `EventData2` entry, and thus a whole new branch of behavior sequence, as long as you manage to call the BPD with an event that has the same name.
There are probably different possible ways to do this. One is via the `DamageEvent` or `KillEvent` in `SkillDefinition`.
For example, if you add something like this in a skill definition:

```py
set GD_SkillDefinition BehaviorProviderDefinition BehaviorProviderDefinition'GD_BPD:BehaviorProviderDefinition_0'
set GD_SkillDefinition KillEvents ((EventType=SKE_KilledEnemy,EventConstraints=,EventName="AndStayDown"))
```

Then, you could add a new `EventData2` entry in `GD_BPD:BehaviorProviderDefinition_0`, with "AndStayDown" as `UserData.EventName`,
and it would get triggered every time the owner of the skill kills an enemy (provided the skill in question is active). Note that:
* `DamageEvent` and `KillEvent` can be added to SkillDefinition objects, even if they don't already have one (so it doesn't show at all in the data dump)
* It's not possible to create a new BPD, but a pretty cool thing is that it *is* possible to parasite existing ones. For example, a skill that is not linked to a BPD can call the BPD of another skill and trigger separate branches with different `EventName` triggers.
Be careful if there are stuff like "OnActivated" triggers, then it might not be a good idea to link two different objects to a same BPD.
In short: it works, but I haven't explored all the limitations and possible issues that this can create.

**`UserData.bEnabled`** This is probably just an easy way to deactivate the behavior branch by just setting it to `False`. Not very interesting in practice.

**`UserData.bReplicate`** Not sure what this does.

**`UserData.MaxTriggerCount`** This sets a limit on the number of times that the behavior branch can be triggered (per instance of the objet that uses the BPD). It is rarely used in skills, but quite often in story progression (many story events can happen only once).

**`UserData.ReTriggerDelay`** This sets a cooldown on the trigger of the sequence. For example, Salvador's skill *Get Some* activates a behavior sequence when damaging an enemy, but it can only occur once every 3 seconds (`ReTriggerDelay` of 3.00). 

**`UserData.FilterObject`** Don't know what this does.

**`OutputVariables`** links to one or more entries in `ConsolidatedVariableLinkData`. These variables come as output of the event that triggers the BPD sequence (typically, context variables: the vault hunter that triggered the skill, the enemy that got damaged, etc), and are often used within the BPD. They can be unlinked, but it's unclear whether there is a possibility to add something there.

**`OutputLinks`** links to one or more entries in `ConsolidatedOutputLinkData`, i.e. the first events to be triggered by this `EventData2`. This can be modified at will.

