# Lock Interaction Overhaul 1.2.0 - lock skill setting (SE 1.5.97, Njordlinger Test, HandtoHand.esp loaded)

Drive with alio.control; read the skill from a lock's "pick" block ("have").

1. Log head. EXPECTED: version 1.2.0, no error lines; the loaded DLL's hash equals the package's Line-SE-AE16 DLL.
2. `player.setav lockpicking 20`, `player.setav pickpocket 70`. Spawn a locked chest (op spawn), op describe on it.
   EXPECTED: pick.have is 70, and the log says "lock skill: Auto, HandtoHand.esp loaded - picking uses Pickpocket".
3. Settings page, General, "Skill used for picking locks". EXPECTED: Auto selected; the requirement table's header names
   the skill as Hand to Hand renames it (Security).
4. Set it to Lockpicking, describe the chest again. EXPECTED: pick.have is 20.
5. Set it to Pickpocket. EXPECTED: pick.have is 70.
6. Requirements on, auto pick on, an Expert lock whose requirement is between 20 and 70. Lockpicking selected: activate.
   EXPECTED: refused with the message, no lockpick lost. Pickpocket selected: activate. EXPECTED: it opens, one lockpick
   used, and Pickpocket experience rises while Lockpicking's does not.
7. Save the settings, read LockInteractionOverhaul.ini. EXPECTED: uLockSkill=2 under [General]. Set it back to Auto (0).
8. A player choosing Lockpicking with skill gain on: EXPECTED Lockpicking experience rises as in 1.1.1 (regression).
