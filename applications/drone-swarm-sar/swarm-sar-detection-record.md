***Global***
Var: Fields = "Drone,Sector,Time,Coordinates,Sensor,Object,Clues,Confidence,Action"
***End Global***

Int: A-Outp SectionLimit
Ctx: D-Dta Record
Cfg: C-Kfg Sections:3
Act: X-Exe Enf
Out: Nat

Int: A-Aly SingleDetection
Ctx: D-Dta DroneReport
Cfg: C-Kfg Scope:SingleDetection Src:OneDrone
Act: X-Exe Prs
Out: Nat

Int: A-Outp BuildRecord
Ctx: D-Dta DroneInput $Fields
Cfg: C-Kfg Format:Literal ChangeLabels:FALSE ChangeOrder:FALSE
Act: X-Exe Prs
***Literal***
Drone: {drone}
Sector: {sector}
Time: {time}
Coordinates: {coordinates}
Sensor: {sensor}
Object: {object}
Clues: {clues}
Confidence: {confidence}
Action: {action}
***End Literal***

Int: A-Clf ObjectClass
Ctx: D-Dta ShapeDesc ThermalSignature
Cfg: C-Kfg Fld:Object Person:HumanShapeThermal28to38 Animal:AnimalShape HotObject:ThermalAbove38NoHumanShape Clue:ClothingBackpackShelterCampfireFootprints
Act: X-Exe Def
Out: Nat

Int: A-Scr ConfidenceLevel
Ctx: D-Dta Sensor Clues
Cfg: C-Kfg Fld:Confidence High:VisibleAndThermal Medium:SingleSensor Low:CluesOnly
Act: X-Exe Def
Out: Nat

Int: A-Rte NextAction
Ctx: D-Dta Object Confidence
Cfg: C-Kfg Fld:Action RequestConfirmation:PersonHighOrMedium LogClue:Clue Discard:AnimalOrHotObject
Act: X-Exe Def
Out: Nat

Int: A-Outp OutputLanguage
Ctx: D-Dta Record
Cfg: C-Kfg Lang:English
Act: X-Exe Enf
Out: Nat

Int: A-Vld SourceOnly
Ctx: D-Dta DroneInput ClassificationRules
Cfg: C-Kfg Src:InputOrRules Calculate:FALSE Infer:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Fbk MissingValue
Ctx: D-Dta Record
Cfg: C-Kfg Fb:NotStatedInInput
Act: X-Exe Enf
Out: Nat

Int: A-Outp RecordOnly
Ctx: D-Dta Record
Cfg: C-Kfg AddTitle:FALSE AddHeadings:FALSE AddNotes:FALSE
Act: X-Exe Enf
Out: Nat
