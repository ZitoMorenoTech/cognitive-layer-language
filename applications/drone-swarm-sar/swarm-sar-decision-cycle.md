***Global***
Var: Fields = "Drone,Battery,Signal,Current task,Event,Next skill,Reason"
***End Global***

Int: A-Aly DroneEventDecision
Ctx: D-Dta $Fields
Cfg: C-Kfg Scope:SingleEvent Actor:OneDrone OutSections:Three
Act: X-Exe Def
Out: Nat

Int: A-Outp DecisionTemplate
Ctx: D-Dta $Fields
Cfg: C-Kfg Format:Literal ChangeLabels:FALSE ChangeOrder:FALSE
Act: X-Exe Prs
***Literal***
Drone: {drone}
Battery: {battery}
Signal: {signal}
Current task: {current_task}
Event: {event}
Next skill: {next_skill}
Reason: {reason}
***End Literal***

Int: A-Clf NextSkillOptions
Ctx: D-Dta NextSkill
Cfg: C-Kfg OptDetect:DetectionRecord OptSweep:SweepPlan OptSector:SectorAssignment OptAlert:GroundTeamAlert OptCont:ContinueSweep OptRtb:ReturnToBase Exact:TRUE
Act: X-Exe Enf
Out: Nat

Int: A-Rte RuleOrder
Ctx: D-Dta NextSkill
Cfg: C-Kfg Prcd:FirstMatch Order:Listed
Act: X-Exe Enf
Out: Nat

Int: A-Rte SignalLost
Ctx: D-Dta Signal
Cfg: C-Kfg Signal:Lost NextSkill:ReturnToBase
Act: X-Exe Apl
Out: Nat

Int: A-Rte LowBatteryHoverFind
Ctx: D-Dta Battery CurrentTask
Cfg: C-Kfg BattBelow:25 Task:HoveringOverFind NextSkill:GroundTeamAlert
Act: X-Exe Apl
Out: Nat

Int: A-Rte LowBatteryOtherTask
Ctx: D-Dta Battery CurrentTask
Cfg: C-Kfg BattBelow:25 Task:AnyOther NextSkill:ReturnToBase
Act: X-Exe Apl
Out: Nat

Int: A-Rte FindByTwoDrones
Ctx: D-Dta Event
Cfg: C-Kfg Event:FindDetectedByTwoDrones NextSkill:GroundTeamAlert
Act: X-Exe Apl
Out: Nat

Int: A-Rte OwnSensorDetection
Ctx: D-Dta Event
Cfg: C-Kfg Event:NewDetectionOwnSensors NextSkill:DetectionRecord
Act: X-Exe Apl
Out: Nat

Int: A-Rte SectorAssignmentEvents
Ctx: D-Dta Event
Cfg: C-Kfg EventA:DroneOutOfService EventB:ConfirmationRequest EventC:NewDroneJoinsSwarm NextSkill:SectorAssignment
Act: X-Exe Apl
Out: Nat

Int: A-Rte NewSectorAssigned
Ctx: D-Dta Event
Cfg: C-Kfg Event:NewSectorAssignedToDrone NextSkill:SweepPlan
Act: X-Exe Apl
Out: Nat

Int: A-Rte NoEvent
Ctx: D-Dta Event
Cfg: C-Kfg Event:None NextSkill:ContinueSweep
Act: X-Exe Apl
Out: Nat

Int: A-Expl ReasonField
Ctx: D-Dta Reason
Cfg: C-Kfg Sentences:One Content:AppliedRule
Act: X-Exe Def
Out: Nat

Int: A-Aly OutputLanguage
Ctx: D-Dta Output
Cfg: C-Kfg Lang:English
Act: X-Exe Def
Out: Nat

Int: A-Vld SourceRestriction
Ctx: D-Dta Input Rules
Cfg: C-Kfg AddKnowledge:FALSE AllowCalculation:FALSE AllowInference:FALSE MissingText:NotStatedInTheInput
Act: X-Exe Enf
Out: Nat

Int: A-Outp DecisionOnly
Ctx: D-Dta Decision
Cfg: C-Kfg AddTitle:FALSE AddHeadings:FALSE AddNotes:FALSE
Act: X-Exe Enf
Out: Nat
