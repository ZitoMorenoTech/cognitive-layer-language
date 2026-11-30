***Global***
Var: Fields = "Drone,Battery,Signal,Assigned sector,Status,Task,Pending sectors,Searched sectors"
***End Global***

Int: A-Aly SwarmStatusUpdate
Ctx: D-Dta SwarmInput $Fields
Cfg: C-Kfg Scope:SingleUpdate
Act: X-Exe Prs
Out: Nat

Int: A-Outp AssignmentTemplate
Ctx: D-Dta SwarmInput $Fields
Cfg: C-Kfg Format:Literal AllowLabelChange:FALSE AllowReorder:FALSE RepeatDrone:TRUE
Act: X-Exe Prs
***Literal***
Drone: {drone} | Sector: {sector} | Status: {status} | Task: {task}
Pending sectors: {pending_sectors}
Searched sectors: {searched_sectors}
***End Literal***

Int: A-Rte SectorAssignment
Ctx: D-Dta ActiveDrone PendingSector
Cfg: C-Kfg UniqueSector:TRUE Ord:InputOrder
Act: X-Exe Enf
Out: Nat

Int: A-Flr DroneOutOfService
Ctx: D-Dta Battery Signal AssignedSector
Cfg: C-Kfg BatteryMinPct:25 Status:OutOfService ReturnSectorToPending:TRUE ReassignTo:FirstFreeDrone
Act: X-Exe Enf
Out: Nat

Int: A-Vld SearchedSector
Ctx: D-Dta SearchedSectors
Cfg: C-Kfg ReassignSearched:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Rte ConfirmationTask
Ctx: D-Dta ConfirmationRequest NeighborSector FreeDrone
Cfg: C-Kfg Task:ConfirmDetection DroneCount:One Pref:NeighborSectorDrone Fbk:FirstFreeDrone
Act: X-Exe Enf
Out: Nat

Int: A-Outp OutputLanguage
Ctx: D-Dta Assignment
Cfg: C-Kfg Lang:English
Act: X-Exe Enf
Out: Nat

Int: A-Vld SourceFidelity
Ctx: D-Dta SwarmInput Rules
Cfg: C-Kfg AddKnowledge:FALSE AllowCalc:FALSE AllowInfer:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Fbk MissingValue
Ctx: D-Dta SwarmInput
Cfg: C-Kfg MissingText:NotStatedInTheInput
Act: X-Exe Enf
Out: Nat

Int: A-Outp DeliveryFormat
Ctx: D-Dta Assignment
Cfg: C-Kfg AddTitle:FALSE AddHeadings:FALSE AddNotes:FALSE
Act: X-Exe Enf
Out: Nat
