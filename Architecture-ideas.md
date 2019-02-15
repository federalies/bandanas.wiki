
```mermaid
graph TD
A --> |configures|jump{Bandana}
A[Human] -->|HTTP| jump
jump -->|opens| D{MastadonClient}
jump -->|opens| E[MyWebMail]
jump -->|opens| Cal[MyCalendarApp]
jump -->|opens| Fed1{FederalieContent}
E -->|json| emailAp[my Mail App]
D-->|http| G[MastadonCityPod]
D-->|http| H[MastadonHobbyPod]
E-->|smtp| I(The Internet)
Cal-->|http| I
Cal-->|json| I
jump-->|http+noise | cnn[CNN.com]
jump-->|http+noise | nyt[NYTimes.com]
```