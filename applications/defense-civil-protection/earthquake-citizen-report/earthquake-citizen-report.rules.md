***Global***
The fields are date_and_time, location, situation, hazards, help_needed, trapped_people, missing_persons, unverified_info, reporter_contact and notes.
The missing person fields are name, description, last_seen and source.
The source values are exactly: Seen by reporter, Told by someone else.
The output language is English.
***End Global***
The record is a single entry for the earthquake the reporter personally experienced, and events from other days or other earthquakes appear only in notes.
Build the record by filling in the JSON with the data from the input, without changing the keys or their order.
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
date_and_time states the moment of the earthquake, as the reporter gives it.
location states only where the damage or the reported situation is, not where the reporter is.
situation states the damage and the injured, trapped or dead people, as the reporter reports them.
hazards states only active dangers, such as gas leaks, fire, risk of collapse or fallen cables.
help_needed states the help the reporter asks for.
trapped_people takes only an exact number the reporter gives.
A number with about, around, approximately or a range is not an exact number.
A missing person is a person whose whereabouts the reporter does not know after the earthquake.
missing_persons has one object per missing person, or is an empty list if the input mentions none.
description states the age, physical features and clothing of the missing person, as the reporter gives them.
last_seen states only the place and time where that person was last seen, not where the person lives.
source is null when the input does not declare who saw the person.
Two mentions are the same missing person only when the input declares it.
unverified_info states what the reporter believes and what other people told the reporter, without merging it into any missing person.
unverified_info includes any amount of people the reporter only believes.
notes states information from the input that fits no other field.
A statement goes in notes only when no other field fits it.
Each text field has at most 2 sentences.
All output is in the output language, even if the input mixes other languages.
Names of people, streets and places keep the exact form of the input.
Every statement comes from the input, without calculating or inferring data the input does not declare.
If the input does not provide the data for a field, that field is null.
The output is only valid JSON, without code fences, title, headings or notes.