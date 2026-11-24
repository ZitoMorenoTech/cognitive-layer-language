***Global***
Var: Fields = "date_and_time,observer_location,drone_location,quantity,behavior,unverified_info,notes"
Var: OutLang = "English"
***End Global***

Int: A-Aly OutLang
Ctx: D-Dta $OutLang
Cfg: C-Kfg Lang:$OutLang
Act: X-Exe Def
Out: Nat

Int: A-Aly RecordScope
Ctx: D-Dta Witness Sightings
Cfg: C-Kfg Entries:Single Scope:WitnessPersonalSighting OtherSightings:NotesOnly
Act: X-Exe Def
Out: Nat

Int: A-Outp RecordJson
Ctx: D-Dta $Fields
Cfg: C-Kfg Format:Literal ChangeKeys:FALSE ChangeOrder:FALSE
Act: X-Exe Prs
***Literal***
{
  "date_and_time": "{date_and_time}",
  "observer_location": "{observer_location}",
  "drone_location": "{drone_location}",
  "quantity": {quantity},
  "behavior": "{behavior}",
  "unverified_info": "{unverified_info}",
  "notes": "{notes}"
}
***End Literal***

Int: A-Ext DateAndTime
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:dateandtime Src:WitnessStatement
Act: X-Exe Def
Out: Nat

Int: A-Ext ObserverLocation
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:observerlocation Subj:WitnessPosition
Act: X-Exe Def
Out: Nat

Int: A-Ext DroneLocation
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:dronelocation Subj:DronePosition UseWitnessPosition:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Vld Quantity
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:quantity ExactNumberOnly:TRUE AllowApproximate:FALSE AllowRange:FALSE CountLightsAsDrones:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Ext Behavior
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:behavior IncludeLights:TRUE IncludeSounds:TRUE IncludeMovement:TRUE IncludeDuration:TRUE IncludeInexactAmount:TRUE IncludeCountingObstacle:TRUE
Act: X-Exe Def
Out: Nat

Int: A-Ext UnverifiedInfo
Ctx: D-Dta Witness
Cfg: C-Kfg Fld:unverifiedinfo IncludeBeliefOperator:TRUE IncludeBeliefPurpose:TRUE IncludeHearsay:TRUE
Act: X-Exe Def
Out: Nat

Int: A-Ext Notes
Ctx: D-Dta Input
Cfg: C-Kfg Fld:notes Src:RemainingInfo OtherSightings:TRUE
Act: X-Exe Def
Out: Nat

Int: A-Rte NotesPriority
Ctx: D-Dta $Fields
Cfg: C-Kfg Fld:notes UseNotesIfOtherFieldFits:FALSE Prcd:OtherFieldsFirst
Act: X-Exe Enf
Out: Nat

Int: A-Vld TextLength
Ctx: D-Dta $Fields
Cfg: C-Kfg MaxSentences:2 Scope:TextFields
Act: X-Exe Enf
Out: Nat

Int: A-Trf OutputLanguage
Ctx: D-Dta $OutLang MixedLanguageInput
Cfg: C-Kfg Lang:$OutLang AllowOtherLang:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld ProperNames
Ctx: D-Dta People Streets Places
Cfg: C-Kfg KeepExactForm:TRUE Translate:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld SourceFidelity
Ctx: D-Dta Input
Cfg: C-Kfg AddKnowledge:FALSE AllowCalculation:FALSE AllowInference:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld NullFields
Ctx: D-Dta $Fields
Cfg: C-Kfg MissingValue:Null
Act: X-Exe Enf
Out: Nat

Int: A-Outp JsonOnly
Ctx: D-Dta $Fields
Cfg: C-Kfg Format:JSON ValidJson:TRUE AllowExtraText:FALSE
Act: X-Exe Enf
Out: Nat
