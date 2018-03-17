# Attributes
- String agentName
- String operatorID
- String incidentID
- String kind
- String inciName
- String description
- String location
- int state
- String[] tags
- String additionalInfo
- Map<String, String> customFields

## agentName
The name of the Agent that submitted the Incident.
## operatorID
Unique ID representing the operator that has been assigned to the Incident.
## incidentID
Unique ID atomatically assigned to every Incident.
## kind
Kind of the agent that created the incident.
## inciName
Name given to the Incident by the agent that created it.
## description
Description of the Incidet by the agent that created it.
## location
Location of the incident gathered automatically if possible when creating the Incident. The location is represened with gps coordiates separated with ";"
## state
Integer represenig one of the four possible states:
- Open = 0
- In process = 1
- Closed = 2
- Cancelled = 3
## tags
A list of words separated that will allow to categorize  incidents.
## additionalInfo
Some additional information provided by the Agent.
## customFields