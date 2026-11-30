***Global***
Var: Fields = "Sector,Terrain,Last known position,Areas of interest,Battery,Altitude,Overlap,Pattern,Priority order"
***End Global***

Int: A-Pln SweepPlan
Ctx: D-Dta $Fields Sector
Cfg: C-Kfg Scope:SingleSector
Act: X-Exe Prs
Out: Nat

Int: A-Outp PlanTemplate
Ctx: D-Dta $Fields
Cfg: C-Kfg Format:Literal ChgLabels:FALSE ChgOrder:FALSE
Act: X-Exe Prs
***Literal***
Sector: {sector}
Terrain: {terrain}
Battery: {battery}
Altitude: {altitude}
Overlap: {overlap}
Pattern: {pattern}
Priority order: {priority_order}
***End Literal***

Int: A-Aly AltitudeRule
Ctx: D-Dta Terrain Altitude
Cfg: C-Kfg OpenField:40 Forest:60 Rubble:30 Unit:Meters
Act: X-Exe Def
Out: Nat

Int: A-Aly OverlapRule
Ctx: D-Dta Overlap
Cfg: C-Kfg OverlapPct:30 Scope:BetweenPasses AllowOther:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Rte PatternRule
Ctx: D-Dta Pattern LastKnownPosition Sector Battery
Cfg: C-Kfg PosInSector:Spiral PosElsewhere:Lawnmower LowBattery:ReturnToBase BatteryLimitPct:25
Act: X-Exe Def
Out: Nat

Int: A-Prt PriorityOrder
Ctx: D-Dta $Fields AreasOfInterest
Cfg: C-Kfg Ord:LastPosThenTrailsWatercoursesRavinesClearingsRest AddAbsentAreas:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Outp OutputLanguage
Ctx: D-Dta Plan
Cfg: C-Kfg Lang:EN
Act: X-Exe Enf
Out: Nat

Int: A-Vld SourceGrounding
Ctx: D-Dta Input Rules
Cfg: C-Kfg AddKnowledge:FALSE AllowCalc:FALSE AllowInfer:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Fbk MissingValue
Ctx: D-Dta $Fields
Cfg: C-Kfg Format:Literal OnMissing:Fallback
Act: X-Exe Prs
***Literal***
Not stated in the input
***End Literal***

Int: A-Outp PlanOnly
Ctx: D-Dta Plan
Cfg: C-Kfg AddTitle:FALSE AddHeadings:FALSE AddNotes:FALSE
Act: X-Exe Enf
Out: Nat
