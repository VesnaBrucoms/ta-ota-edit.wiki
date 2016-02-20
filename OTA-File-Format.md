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

| Element | Description | Data Type |
| --- | --- | --- |
| missionname | The mission name. | string |
| missiondescription | A short description used when selecting the map in skirmish. | string |
| planet | Determines the rotating image used in the mission briefing. | string |
| brief | The name of the .txt file that contains the text that is displayed in the mission brief. | string |
| tidalstrength | Determines how much energy tidal generators produce. | int |
| solarstrength | Determines how much energy solar panels produce. | int |
| lavaworld | Is the water impassable? | bool |