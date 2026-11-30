***Global***
Var: Fields = "Type,Coordinates,Time,Confirmed by,Confidence,Description,Photo,Drone status,Search progress"
***End Global***

Int: A-Aly FindAlert
Ctx: D-Dta InputData GroundTeam
Cfg: C-Kfg Scope:SingleAlert Aud:GroundTeam
Act: X-Exe Def
Out: Nat

Int: A-Outp AlertTemplate
Ctx: D-Dta InputData Fields:$Fields
Cfg: C-Kfg Format:Literal ChangeLabels:FALSE ChangeOrder:FALSE
Act: X-Exe Prs
***Literal***
Type: {type}
Coordinates: {coordinates}
Time: {time}
Confirmed by: {confirmed_by}
Confidence: {confidence}
Description: {description}
Photo: {photo}
Drone status: {drone_status}
Search progress: {search_progress}
***End Literal***

Int: A-Clf FindType
Ctx: D-Dta DroneDetections
Cfg: C-Kfg Fld:Type TwoDrones:ConfirmedFind OneDrone:PossibleFind
Act: X-Exe Def
Out: Nat

Int: A-Smr PersonDescription
Ctx: D-Dta InputData Position Movement Signs
Cfg: C-Kfg Fld:Description MaxSent:2
Act: X-Exe Smr
Out: Nat

Int: A-Rte DroneStatus
Ctx: D-Dta BatteryLevel
Cfg: C-Kfg Fld:DroneStatus DefaultStatus:HoveringOverPointUntilGroundTeamArrives LowBatteryStatus:ReliefRequested BatteryBelowPct:25
Act: X-Exe Def
Out: Nat

Int: A-Ext SearchProgress
Ctx: D-Dta AreaCoveredPct
Cfg: C-Kfg Fld:SearchProgress CopyExact:TRUE
Act: X-Exe Enf
Out: Nat

Int: A-Outp OutputLanguage
Ctx: D-Dta AlertText
Cfg: C-Kfg Lang:EN
Act: X-Exe Enf
Out: Nat

Int: A-Vld StatementSource
Ctx: D-Dta InputData Rules
Cfg: C-Kfg AddKnowledge:FALSE AllowCalc:FALSE AllowInfer:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Fbk MissingValue
Ctx: D-Dta InputData Fields:$Fields
Cfg: C-Kfg MissingText:NotStatedInTheInput
Act: X-Exe Enf
Out: Nat

Int: A-Outp AlertDelivery
Ctx: D-Dta Alert
Cfg: C-Kfg AddTitle:FALSE AddHeadings:FALSE AddNotes:FALSE
Act: X-Exe Enf
Out: Nat
