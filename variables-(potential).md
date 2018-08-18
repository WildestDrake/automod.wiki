Const

	OOC ranks
		E-rank
		max stats	= 50
		abilities	= 3
		AP		= 1
		
		D-rank
		max stats	= 100
		abilities	= 5
		AP		= 2
		
		C-rank
		max stats	= 175
		abilities	= 7
		AP		= 4
		
		B-rank
		max stats	= 300
		abilities	= 9
		AP		= 6
		
		A-rank
		max stats	= 525
		abilities	= 11
		AP		= 8
		
		S-rank
		max stats	= 600
		abilities	= 11
		AP		= 10
Let

	Chakra Control						nr = chc
	Genjutsu						nr = tai
	Ninjutsu						nr = nin
	Stamina							nr = stm
	agility 						nr = agi
	all stats combined (Powerlevel) 			nr = pwrlvl
	
	Character Level (power lvl calc)			nr = charlvl
	
	Bloodline or Core Ability 				id = corb
		Bloodline	= 1001 to 1050 
		Core Ability	= 1101 to 1150
	
	Jutsus
	amount of jutsu owned					nr = jutsuowned
	amount of jutsu mastered				nr = masteredjutsu
	
	Secondary
	Melee Accuracy = [(Taijutsu x .7) + (Agility x .3)]	nr = mleacc
	Ranged Accuracy = [(Taijutsu x .6) + (Agility x .4)]	nr = rngacc
	Ninjutsu Accuracy = [(Ninjutsu x .7) + (CC x .3)]	nr = ninacc
	Melee Dodge = [(Taijutsu x .3) + (Agility x .7)]	nr = mledodge
	Ranged Dodge = [(Taijutsu x .2) + (Agility x .8 )]	nr = rngdodge
	Ninjutsu Dodge = [(Ninjutsu x .3) + (Agility x .7)]	nr = nindodge
	Genjutsu Difficulty = [(CC x .3) + (Genjutsu x .7)]	nr = gendif
	Genjutsu Save = [(CC x .6) + (Genjutsu x .4)]		nr = gensave
	
	class
	HP [(class mod1 + character lvl) x stamina]		nr = charhp
	CP [(class mod2 + character lvl) x chakra control]	nr = charcp
	class mod pool max					nr = modpool
		modpool = 90 unless character is veteran then modpool = 100.
		minimum of each mod is 30 unless character is veteran. Minimum is 35.
		
	High secondary (check class bonus table)			ID = 
	Mid Secondary (check class bonus table)				ID = 
	Low Secondary (check class bonus table)				ID = 
		(Evasion (Dodge) and Genjutsu Save are a fixed secondary and are always in average.)
		6 secondaries, 3 fields, max 2 in high, minimum 1 in average.
		1 in high means -10 to modpool
		1 in low means +5 to modpool
	