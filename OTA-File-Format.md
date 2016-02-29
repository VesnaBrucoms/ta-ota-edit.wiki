An example .ota file for a multiplayer map:

    [GlobalHeader]
	{
	missionname=Crystal Clear;
	missiondescription=12 x 12 More metal in the centre!;
	planet=Crystal;
	missionhint=;
	brief=;
	narration=;
	glamour=;
	lineofsight=0;
	mapping=0;
	tidalstrength=30;
	solarstrength=15;
	lavaworld=0;
	killmul=50;
	timemul=;
	minwindspeed=0;
	maxwindspeed=2800;
	gravity=112;
	waterdoesdamage=0;
	waterdamage=0;
	numplayers=2, 3, 4;
	size=12 x 12;
	memory=16 mb;
	useonlyunits=;
	DestroyAllUnits=1;
	AllUnitsKilled=1;
	SCHEMACOUNT=1;
	[Schema 0]
		{
		Type=Network 1;
		aiprofile=CrystalClearAI;
		SurfaceMetal=4;
		MohoMetal=30;
		HumanMetal=1000;
		ComputerMetal=1000;
		HumanEnergy=1000;
		ComputerEnergy=1000;
		MeteorWeapon=;
		MeteorRadius=0;
		MeteorDensity=0;
		MeteorDuration=0;
		MeteorInterval=0;
		[specials]
			{
			[special0]
				{
				specialwhat=StartPos1;
				XPos=1790;
				ZPos=1788;
				}
			[special1]
				{
				specialwhat=StartPos2;
				XPos=4355;
				ZPos=4346;
				}
			[special2]
				{
				specialwhat=StartPos3;
				XPos=4346;
				ZPos=1778;
				}
			[special3]
				{
				specialwhat=StartPos4;
				XPos=1785;
				ZPos=4348;
				}
			}
		}
	}

A description of the properties in the order they appear:

| Property | Description | Useful for
| --- | --- | --- |
| missionname | The mission name. | Skirmishes and Campaigns |
| missiondescription | A short description used when selecting the map in skirmish. | Skirmishes |
| planet | Determines the rotating image used in the mission briefing. | Campaigns |
| missionhint
| brief | The name of the .txt file that contains the text that is displayed in the mission brief. | Campaigns |
| narration | The name of the sound file that will be played during the mission brief. | Campaigns |
| glamour | The image displayed on screen after the completion of the mission. Uses the .pcx file format. | Campaigns |
| lineofsight | Whether normal fog of war rules apply (value of 1), or not (value of 0). |
| mapping | Whether the normal sight rules apply (value of 1); i.e. you can't see the enemy unit if you don't know it's there. |
| tidalstrength | Determines how much energy tidal generators produce. | Skirmishes and Campaigns
| solarstrength | Determines how much energy solar generators produce. | Skirmishes and Campaigns
| lavaworld | Is the water impassable? | Skirmishes and Campaigns
| killmul
| timemul
| minwindspeed | Helps determine the lowest amount of energy produce by wind generators. | Skirmishes and Campaigns
| maxwindspeed | Helps determine the highest amount of energy produce by wind generators. | Skirmishes and Campaigns
| gravity | Determines the strength of the map's gravity. Mostly affects projectiles. | Skirmishes and Campaigns
| waterdoesdamage | Will the water gradually damage units touching it? | Skirmishes and Campaigns
| waterdamage | How much the water will damage units touching it. | Skirmishes and Campaigns
| numplayers | The different number of players the map can support. Only used when selecting the map in skirmish. | Skirmishes
| size | How big the map is in 512px^2. Only used when selecting the map in skirmish. | Skirmishes
| memory | The recommended system RAM to play the map. Only used when selecting the map in skirmish. | Skirmishes
| useonlyunits | The name of the .tdf file that determines the units you are limited to using. |
| MoveUnitToRadius | **Victory condition.** Move units of a certain type (or any type) to radius located at X of size Y. | Campaigns
| KillEnemyCommander | **Victory condition.** A value of 1 indicates that the mission is won when the enemy's commander is killed. | Campaigns
| DestroyAllUnits | **Victory condition.** A value of 1 indicates that the mission is won when all enemy units are killed. | Campaigns
| KillUnitType | **Victory condition.** Kill unit of type X, of quantity Y. | Campaigns
| CaptureUnitType | **Victory condition.** Capture unit of type X. | Campaigns
| BuildUnitType | **Victory condition.** Build unit of type X. | Campaigns
| CommanderKilled |  **Defeat condition.** A value of 1 indicates that the mission is lost when the commander is killed. | Campaigns
| AllUnitsKilled | **Defeat condition.** A value of 1 indicates that the mission is lost when all units are killed. | Campaigns
| AllUnitsKilledOfType | **Defeat condition.** The name of the unit that, if killed, will cause defeat for the player. | Campaigns
| SCHEMACOUNT | The number of schemas in the file. Will only be 1-4. | Internal