[View online](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbkEgLS0-IHxjb25maWd1cmVzfGp1bXB7QmFuZGFuYX1cbkFbSHVtYW5dIC0tPnxIVFRQfCBqdW1wXG5qdW1wIC0tPnxvcGVuc3wgRHtNYXN0YWRvbkNsaWVudH1cbmp1bXAgLS0-fG9wZW5zfCBFW015V2ViTWFpbF1cbmp1bXAgLS0-fG9wZW5zfCBDYWxbTXlDYWxlbmRhckFwcF1cbmp1bXAgLS0-fG9wZW5zfCBGZWQxe0ZlZGVyYWxpZUNvbnRlbnR9XG5FIC0tPnxqc29ufCBlbWFpbEFwW215IE1haWwgQXBwXVxuRC0tPnxodHRwfCBHW01hc3RhZG9uQ2l0eVBvZF1cbkQtLT58aHR0cHwgSFtNYXN0YWRvbkhvYmJ5UG9kXVxuRS0tPnxzbXRwfCBJKFRoZSBJbnRlcm5ldClcbkNhbC0tPnxodHRwfCBJXG5DYWwtLT58anNvbnwgSVxuanVtcC0tPnxodHRwK25vaXNlIHwgY25uW0NOTi5jb21dXG5qdW1wLS0-fGh0dHArbm9pc2UgfCBueXRbTllUaW1lcy5jb21dIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifX0)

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
