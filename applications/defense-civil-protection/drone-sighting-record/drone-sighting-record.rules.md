***Global***
The fields are date_and_time, observer_location, drone_location, quantity, behavior, unverified_info and notes.
The output language is English.
***End Global***
The record is a single entry for the sighting the witness personally saw, and other sightings appear only in notes.
Build the record by filling in the JSON with the data from the input, without changing the keys or their order.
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
date_and_time states the moment the witness saw the drone, as the witness gives it.
observer_location states where the witness was when seeing the drone.
drone_location states where the drone was according to the witness, not where the witness was.
quantity takes only an exact number of drones the witness gives.
A number with about, around, approximately or a range is not an exact number.
A number of lights is not a number of drones.
behavior states what the witness saw and heard of the drone, including lights, sounds, movement and duration.
behavior includes any amount of drones without an exact number and any reason the witness could not count them.
unverified_info states what the witness believes about who operated the drone and for what purpose, and what other people told the witness.
notes states information from the input that fits no other field.
A statement goes in notes only when no other field fits it.
Each text field has at most 2 sentences.
All output is in the output language, even if the input mixes other languages.
Names of people, streets and places keep the exact form of the input.
Every statement comes from the input, without calculating or inferring data the input does not declare.
If the input does not provide the data for a field, that field is null.
The output is only valid JSON, with nothing before or after it.