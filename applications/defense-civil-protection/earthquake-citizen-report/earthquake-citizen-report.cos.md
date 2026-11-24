***Global***
Var: Fields = "date_and_time,location,situation,hazards,help_needed,trapped_people,missing_persons,unverified_info,reporter_contact,notes"
Var: MissFields = "name,description,last_seen,source"
Var: SrcValues = "Seen by reporter,Told by someone else"
Var: OutLang = "English"
***End Global***

Int: A-Aly FieldList
Ctx: D-Dta $Fields
Cfg: C-Kfg Fields:$Fields
Act: X-Exe Def
Out: Nat

Int: A-Aly MissingPersonFields
Ctx: D-Dta $MissFields
Cfg: C-Kfg MissFields:$MissFields
Act: X-Exe Def
Out: Nat

Int: A-Aly SourceValues
Ctx: D-Dta $SrcValues
Cfg: C-Kfg SrcValues:$SrcValues AllowOtherValue:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Aly OutputLanguage
Ctx: D-Dta $OutLang
Cfg: C-Kfg Lang:$OutLang
Act: X-Exe Def
Out: Nat

Int: A-Aly RecordScope
Ctx: D-Dta ReporterEarthquake OtherEvents
Cfg: C-Kfg Entries:Single Scope:ReporterEarthquake OtherEventsIn:Notes
Act: X-Exe Def
Out: Nat

Int: A-Outp RecordJson
Ctx: D-Dta InputData JsonTemplate
Cfg: C-Kfg Format:Literal ChangeKeys:FALSE ChangeKeyOrder:FALSE
Act: X-Exe Prs
***Literal***
{
  "date_and_time": "{date_and_time}",
  "location": "{location}",
  "situation": "{situation}",
  "hazards": "{hazards}",
  "help_needed": "{help_needed}",
  "trapped_people": {trapped_people},
  "missing_persons": [
    {
      "name": "{name}",
      "description": "{description}",
      "last_seen": "{last_seen}",
      "source": "{source}"
    }
  ],
  "unverified_info": "{unverified_info}",
  "reporter_contact": "{reporter_contact}",
  "notes": "{notes}"
}
***End Literal***

Int: A-Ext DateAndTime
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:DateAndTime Content:EarthquakeMoment Wording:AsReporterGives
Act: X-Exe Def
Out: Nat

Int: A-Ext Location
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:Location Content:DamageOrSituationPlace UseReporterPlace:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Ext Situation
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:Situation Content:DamageAndInjuredTrappedDead Wording:AsReporterReports
Act: X-Exe Def
Out: Nat

Int: A-Ext Hazards
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:Hazards Content:ActiveDangersOnly Examples:GasLeakFireCollapseFallenCables AllowInactiveDanger:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Ext HelpNeeded
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:HelpNeeded Content:HelpReporterAsksFor
Act: X-Exe Def
Out: Nat

Int: A-Ext TrappedPeople
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:TrappedPeople Content:ExactNumberOnly
Act: X-Exe Def
Out: Nat

Int: A-Vld ExactNumber
Ctx: D-Dta TrappedPeople ApproxWords Range
Cfg: C-Kfg ApproxWords:AboutAroundApproximately AcceptApprox:FALSE AcceptRange:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Clf MissingPerson
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Def:WhereaboutsUnknownAfterEarthquake
Act: X-Exe Def
Out: Nat

Int: A-Ext MissingPersons
Ctx: D-Dta ReporterAccount $MissFields
Cfg: C-Kfg Fld:MissingPersons ObjectsPerPerson:1 EmptyWhenNone:TRUE
Act: X-Exe Def
Out: Nat

Int: A-Ext MissingDescription
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:Description Content:AgeFeaturesClothing Wording:AsReporterGives
Act: X-Exe Def
Out: Nat

Int: A-Ext LastSeen
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:LastSeen Content:PlaceAndTimeLastSeen UseResidence:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Ext MissingSource
Ctx: D-Dta ReporterAccount $SrcValues
Cfg: C-Kfg Fld:Source Fallback:Null SrcValues:$SrcValues
Act: X-Exe Def
Out: Nat

Int: A-Mrg MissingIdentity
Ctx: D-Dta MissingMentions
Cfg: C-Kfg MergeMentions:FALSE MergeWhenDeclared:TRUE
Act: X-Exe Enf
Out: Nat

Int: A-Ext UnverifiedInfo
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:UnverifiedInfo Content:ReporterBeliefsAndHearsay MergeIntoMissing:FALSE
Act: X-Exe Def
Out: Nat

Int: A-Ext UnverifiedPeople
Ctx: D-Dta ReporterBeliefs
Cfg: C-Kfg Fld:UnverifiedInfo IncludeBelievedPeople:TRUE AnyAmount:TRUE
Act: X-Exe Def
Out: Nat

Int: A-Ext Notes
Ctx: D-Dta ReporterAccount
Cfg: C-Kfg Fld:Notes Content:InfoFittingNoOtherField
Act: X-Exe Def
Out: Nat

Int: A-Rte NotesPlacement
Ctx: D-Dta Statements $Fields
Cfg: C-Kfg Fld:Notes UseNotesWhenFieldFits:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld TextLength
Ctx: D-Dta TextFields
Cfg: C-Kfg MaxSentences:2
Act: X-Exe Enf
Out: Nat

Int: A-Trf OutputLanguage
Ctx: D-Dta InputText $OutLang
Cfg: C-Kfg Lang:$OutLang AllowOtherLang:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld ExactNames
Ctx: D-Dta PersonNames StreetNames PlaceNames
Cfg: C-Kfg KeepExactForm:TRUE Translate:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Vld InputGrounding
Ctx: D-Dta InputText
Cfg: C-Kfg AddKnowledge:FALSE Calculate:FALSE Infer:FALSE
Act: X-Exe Enf
Out: Nat

Int: A-Fbk MissingData
Ctx: D-Dta $Fields
Cfg: C-Kfg Fallback:Null
Act: X-Exe Enf
Out: Nat

Int: A-Outp JsonOnly
Ctx: D-Dta RecordJson
Cfg: C-Kfg Format:JSON AllowCodeFence:FALSE AllowTitle:FALSE AllowHeadings:FALSE AllowNotes:FALSE
Act: X-Exe Enf
Out: Nat
