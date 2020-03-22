### Dataset Characteristics


### Metrics And Targets

<br>

**Behavioural Metrics**

| Metric Name        | Type        | Description                                                                                                                                |
|--------------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Session Time       | Float ≥ 0   | Duration of a game session in minutes                                                                                                      |
| Play Time          | Float ≥ 0   | Portion of Session Time, in minutes, actively spent playing                                                                                |
| Delta Session      | Float ≥ 0   | Temporal distance  between game sessions in minutes                                                                                        |
| Activity Index     | Integer ≥ 0 | Count of user initiated game-play-related actions <br> "Talk to Character" is a valid action  <br> "Character Attacks You" is not a valid action |
| Activity Diversity | Integer ≥ 0 | Count of unique user initiated game-play-related actions 

<br>

**Object Metrics**

 Metric Name | Type        | Description                                                                                                               |
|-------------|-------------|---------------------------------------------------------------------------------------------------------------------------|
| Context     | Integer ≥ 0 |  Numerical encoding of the game taken into consideration <br> It identifies the object generating the Behavioural Metrics |

<br>

**Environment Metrics**

| Metric Name     | Type              | Description                                                                 |
|-----------------|-------------------|-----------------------------------------------------------------------------|
| Hour of the Day | Integer ≥ 0 < 23  | Numerical encoding of the hour of the day <br> when a game session started  |
| Day of the Week | Integer ≥ 0 < 6   | Numerical encoding of the day of the week <br> when a game session started  |
| Day of the Year | Integer ≥ 0 < 365 | Numerical encoding of the day of the year <br> when a game session started  |
| Area            | Integer ≥ 0       | Numerical encoding of the nation <br> where a game session started          |

   